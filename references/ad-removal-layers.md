# 去广告：先分层，再找收敛点（ad-removal-layers）

> **何时加载**：用户要「去广告 / 干掉广告条 / 广告太多」，或 §4 定位到广告但不确定该动哪一层。
> 与 `ad-sdk-signatures.md` 分工：那篇查**是谁**（SDK 符号表），本篇定**在哪一层**、打哪一处。

> 来源：方法论改写自 [zzusec/apk-reverse](https://github.com/zzusec/apk-reverse) 的上游原文 `ad-removal.md`（MIT），
> 工具调用已换成本技能的本机脚本与 proot 环境可用命令。仅用于自有/已获授权应用。

## 0. 核心结论（先记住，省几小时）

1. **「广告」不是一件事**，至少四种形态，补丁位置完全不同。不先枚举就动手 = 猜。
2. **每多补一处就多一个回归点**。正确做法是找到那个**唯一收敛类**，别处一概不动。
3. **「广告不出现」是弱结论，「广告子系统根本没启动」才是可证的强结论**（§4）。
4. 打补丁前先看 `pitfalls-digest.md` 的 D5 / D6（杀接口整屏崩、补共享 helper 破坏无关功能）。

## 1. 分层枚举（Step 1，必做）

### 形态 A：SDK 内嵌广告

app 自己调广告 SDK。先按 `ad-sdk-signatures.md` 的包名表扫一遍：

```sh
# 解码目录里扫 SDK 特征（符号表见 ad-sdk-signatures.md）
grep -rlE 'com/(google/android/gms/ads|bytedance/sdk/openadsdk|qq/e|kwad|baidu/mobads|mbridge|unity3d/ads|applovin|ironsource)' \
  smali* --include='*.smali' | sed 's|/.*||' | sort | uniq -c
python3 "$SK/scripts/analyze_ads.py" "<解码目录>"     # 本技能自带：SDK/广告位/开关候选
```

**聚合器要注意**：AnyThink/TopOn 这类是**壳**，底下真正的广告网络是它们的 adapter，不是 app 代码。
单独 patch 某个网络的类是白费——聚合器照样跑、照样连。

### 形态 B：动态插件广告（SDK 不在 APK 里）

聚合器越来越多把 SDK 做成运行时插件：首启下载一个 APK 到私有目录，用插件 ClassLoader 加载。

```
/data/data/<包名>/files/<sdk>_p/<plugin.pkg>/version-*/apk/base-1.apk
/data/data/<包名>/files/<sdk>_p/<plugin.pkg>/version-*/lib/<abi>/*
```

推论（很重要）：

- **删 `assets/`、删 `lib/*.so`、删 dex 里的 SDK 类都杀不掉它**：下次启动加载器会重新下载，删一半比不删更糟。
- **唯一开关是 init 门**（§2）。杀掉 init 后连工作目录都不会被创建——这是最强的验证信号（§4 第 3 条）。
- 插件也可能随包内置；两份副本仍然只有**一个 init 门**，patch 门，不 patch 载荷。

### 形态 C：服务端下发广告 / 软文位

服务端返回广告数据，客户端渲染。**这是现代 app 里最常见的形态，而且通常最容易去**，不是最难。
完整做法见 `server-driven-config.md`，要点：

- 找 `/adverts`、`/adv`、`/banner`、`/config`，或 DTO 名 `Advertisement*` / `Banner*` / `Promotion*`，
  更常见的是**通用 `*Config` payload** 里带 `splash` / `noticePopup` / `updatePopup` / `tabbar` / `banner` 分块。
- 客户端保留了完整的「不显示」分支（运营要能关掉），**中和那一个分支**就是一处很小的本地改动。

### 形态 D：广告闸门 UI（不是广告，但拦人）

「看广告解锁」「跳过/继续」「冷却提示」——里面可能根本没有广告位。目标是「app 能用」时它们算广告：

- 读的是本地时间戳 → 时间戳补丁已覆盖（§3 第 4 层）。
- 读的是布尔 / `canUnlock()` → patch 那个判定。
- **业务耦合入口先查证**：用 `scripts/call_graph.py` 找调用方，看入口通向**服务端请求**还是**本地权益写入**。
  服务端签发的权益客户端造不出来，放开闸门只是骗 UI。

### 「一个 SDK 都没找到」意味着什么

dex grep 完、运行时类枚举过、logcat 里 SDK 标签计数为 0 —— 三个信号全零，就是**没有 SDK**。
继续找是死路，不是「更彻底」。立刻按形态 C 重新分类。

### 长得像广告的正经内容（先验证）

`/adverts?position=banner` 返回的是漫画标题 + 封面图 → 那是首页轮播，不是广告。删了就是删功能。

## 2. 找唯一收敛点（Step 2）

几乎每个带广告的 app 都把 SDK 包在**一个单例 helper** 里，下列方法全在同一个类：

```
helper.init(Application)              -> Sdk.init(appId, appKey); Sdk.start()   // 含插件下载
helper.showSplash(Activity, ViewGroup, onClose: () -> Unit)
helper.showInterstitial(Activity)
helper.showReward(Activity, onStart: () -> Unit, onFinish: (Boolean) -> Unit)
helper.preload*(Activity)
helper.canShow*(Activity): Boolean    // == isReady / isLoaded / isAdReady
```

**首选打法：就绪判定恒假 + init 置空。**

1. 就绪判定改成常量 `false`（`isReady` / `canShow*` / `isLoaded` / `isAdReady`）。
2. `init` 改成空方法（`return-void`），SDK 不再建网络栈、不再请求插件。
3. 只有在 show/load 绕过判定时才动 show/load。

为什么这个顺序对：

- 就绪判定的调用方**本来就带着「没有广告可用」的分支**，而且是随包发布、测过的。返回 `false` 把所有广告位都导进那条现成路径：不崩、不卡、不新增代码路径。
- 杀 init 才真正断掉 SDK 的网络、缓存、下载。这是「广告被藏起来」和「广告子系统从未启动」的分界，**只有后者可证**。
- 逐个广告位 patch（这周闪屏、下周插屏）会让 SDK 一直活着、一直下载，除非某个位无视就绪判定，否则别这么做。

方法分类（定位到 helper 后按表下手）：

| 方法 | 内容 | 补丁 |
|---|---|---|
| Init | `Sdk.init(...)` + `Sdk.start()`、插件下载 | 方法体 → `return-void` |
| 就绪/闸门 | `isAdReady`、`canShow`、`isLoaded` | 返回 `false` / `0` |
| 显示闪屏/插屏 | 构造广告对象、`loadAd()` / `show()` | `return-void`，**但必须保留完成回调** |
| 显示激励 | 同上，另有成功/失败 lambda | `return-void`；奖励给不给要**有意识地决定** |
| 预加载/预热 | `RewardVideoAutoAd.init(...)`、缓存预热 | `return-void` |

### 回调陷阱（这个会卡死启动）

闪屏/loading 广告通常接一个**完成 lambda**，app 的启动状态机在等它回来才关闪屏。

**把方法劈成裸 `return-void`，lambda 永不触发，闪屏永久卡住。**「去掉广告却冻在闪屏」就是这个 bug，不是重打包问题。

正确形状（跳过广告但完成流程）：

```smali
.method public final showSplash(Landroid/app/Activity;Landroid/view/ViewGroup;Lkotlin/jvm/functions/Function0;)V
    .registers N
    invoke-interface {p3}, Lkotlin/jvm/functions/Function0;->invoke()Ljava/lang/Object;
    return-void
.end method
```

**打补丁前先证明契约**：读方法里构造的 listener 类，找出哪个回调会触发完成 lambda（`onAdDismiss`？`onAdError`？`onAdLoadTimeout`？）。
这决定你该在成功时调、失败时调、还是无条件调。

激励广告的 lambda 是 `(onStart, (Boolean) -> Unit)` 时，客户端 `onFinish(true)` 就是「视为已获得奖励」——这是选择，
先确认奖励是否服务端校验，再决定给不给（见 `paywall-authority.md`）。

### 全局时间戳闸门（一次写入，多广告位全灭）

有些「免费阅读 + 广告」的 app 不按广告位设卡，只存**一个本地时间戳**，所有广告位、冷却、间隔检查都读它：
闪屏、章节间插屏、解锁提示、「N 分钟后再看广告」。

- **找它**：dump 偏好键，过滤广告味儿的名字（`ad`、`free`、`cooldown`、`interval`、`end_time`、`expire`、`next_`）；
  再 hook `SharedPreferences.getLong/getInt/getString`，看广告位出现前一刻读的是哪个键。跨多个界面都被读的那个就是。
- **改它**：在 `Application.onCreate()` 里尽早写入远期值，例如 `4102444800000L`。
  别用 `Long.MAX_VALUE`——实现常做 `end - now`，极值会被判错。一次写入同时关掉所有读取方，比逐个改消费点稳得多。
- **app 之后又写回**：观察不同启动顺序下它写回什么。单次启动写入对 app 会重申的键不自动永久，那就改**写方**或**读方**。
- **同一个键两套语义**：「免广告至 <日期>」和「冷却/间隔」都吃这一招，但值不一样。冷却键写远期 = 「下一次广告永远不到期」，正是要的；
  但同一键若被签到/进度流程读，行为会怪。
- **副作用必须写进交付说明**：这个键常被复用为业务字段（新人免广告窗口锚点、剩余次数）。强行拉到远期会改这些业务判断。
  对去广告通常无害，但要明说，并确认相关页面没显示成坏状态。

## 3. 选补丁层（Step 3，由稳到险）

1. **杀 SDK init**（§2）——SDK 从不启动，网络/缓存/插件下载全不发生。单点收益最高。验证没有别的东西静默依赖 init。
2. **中和就绪闸门**——`isReady`/`canShow` 返回 false，走现成的「无广告」分支。
3. **置空 show/preload**——只在 1、2 不够时，且必须保留回调。
4. **全局闸门状态**——一次启动写入覆盖所有读取方（上面那套时间戳/偏好键）。
5. **在消费层过滤服务端下发的广告数据**——进 UI 状态前丢掉目标位置的条目。
6. *尽量不用* **渲染层压制**——只有组件确实广告专用时才可用。先看 `pitfalls-digest.md` D6。
7. *尽量不用* **传输层拦截**——`pitfalls-digest.md` D5。

## 4. 验证：三类独立证据（Step 4）

只靠 logcat 安静是弱证据。可信的「广告没了」需要三类证据齐全：

1. **UI 逐屏**——闪屏、首页 banner、详情页、阅读器/播放器、激励按钮、解锁提示。前后截图（`device-verify.md`）。
2. **日志**——SDK 特征标签**完全消失**，不是变安静：`anythink`、`ATSDK`、`Pangle`、`TTAd`、`GDT`、`ksad`……
   **要计数，不要凭印象**。聚合器在探测接了哪些网络时会打一串可识别日志（「SDK id N not integrated」样式，每个网络一条）。
   取原始包和你改的包**同样长度的窗口**做对比：`8 -> 0` 是测量，「我没看见」不是。
   标签变安静但没归零，通常意味着 SDK 仍启动、只是这次没加载到广告——比「子系统没启动」弱一档。
3. **文件系统（最强信号）**——app 私有目录里**根本没有广告 SDK 的工作目录**：

```sh
bash "$SK/scripts/adb_device.sh" shell "ls -la /data/data/<包名>/files/"   # 有 root 通道时
```

动态插件 SDK 的 `<sdk>_p` 树不存在，就证明 init 门从未跑过。这不是藏个 view 能伪造的产物。
树若存在：说明还有东西在初始化 SDK——init 补丁没生效，或存在第二条 init 路径。

补充低成本证据：

4. **DNS/socket 层**——运行时 hook `InetAddress`。改前一片广告/追踪域名，改后没有。很多广告 SDK 绕系统代理，
   代理日志会漏，这个不漏。
5. **把原本有广告的界面都走一遍**，确认图片、播放、列表、分页、下载、登录都没回归。
6. **干净安装**——先卸载再装。上一次运行留下的数据会掩盖失败的 init 补丁（`pitfalls-digest.md` D11）。

**结论要按强度说**：「广告被藏起来了」 vs 「广告子系统从未启动」。只有 3、4 支持后者。

## 5. 通常去不掉的（别为追它把 app 弄坏）

- **深埋在某功能自身数据 payload 里的推广位**，且该屏加载依赖同一个请求。
  与「独立配置块」区分：若推广装在 `splash`/`banner`/`popup` 独立字段、带自己的 `enabled`，就属于形态 C，可去；
  只有当那份 list 既是内容又是广告、没有标记可分辨时，才是真难。
- **以内容形式投放的广告**（软文、无 SDK 标记的原生卡片）——不做运行时追踪时与真内容无法区分。
- **SDK init 顺带启用了别的功能**——杀 init 可能弄坏静默依赖它的功能。先验证再交付；
  一个能跑但剩一条广告的 app，好过一个坏掉的 app。
- **看广告才给的服务端权益**——闸门能放开，权益造不出来。
- **纯本地品牌启动页**——只有 app 自己的 logo、没有第三方图、没有网络来源，那是启动页不是广告。
  删不删是判断，交付时说明你删的是哪个，别把「启动画面」静默当「广告」。

追不掉就在交付里说清楚**是什么耦合挡住了它**。这比一个坏 APK 有价值。
