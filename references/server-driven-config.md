# 服务端下发 UI：推广、弹窗、Tab 栏、远程重开（server-driven-config）

> **何时加载**：要去掉闪屏、弹窗、公告、某个 Tab，**而且在包里找不到任何广告 SDK**。
> 本篇给出：服务端签发配置的形态、如何与客户端本地标志区分、以及会把你补丁撤掉的「远程重开」。

> 来源：方法论改写自 [zzusec/apk-reverse](https://github.com/zzusec/apk-reverse) 的上游原文 `server-config-and-updates.md`（MIT），
> 工具替换为本技能脚本与 proot 环境可用命令。

## 0. 两个改变全盘结论的事实

- **去找广告 SDK 会一无所获，而且这在算术上是对的。** 再怎么翻符号也翻不出来。尽早认出这个形态，及时停手。
- **这个行为可以被服务端远程重新打开，不用发新版客户端。**
  任何「让配置不被读取」的补丁都是运营可以撤销的补丁。**持久的修法在客户端的判断路径里，不在数据里。**

## 1. 两层拉取：本地默认，再远端覆盖

最好用的诊断（而且是运行时观察，不是静态看出来的）：**配置对象在启动过程中改过一次值**。

```
网络往返前：   SplashConfig(enabled=true, duration=5, image=<内置 drawable>)
约 1 秒后（配置响应）： SplashConfig(enabled=true, duration=5, image=https://<cdn>/<promo>.png)
```

看到这对值同时证明三件事：这屏是配置驱动的；内置资源只是离线兜底；实际展示的内容来自服务端。
**设计任何补丁之前先把两个状态都抓到**——hook 配置类型的构造/工厂方法 + 它的 `toString()` 通常就够了
（data class 的 `toString()` 在 R8 之后仍保留真实字段名，这正是它好用的原因）。

如果你只看到内置默认值，那是离线或尚未拿到配置的状态，你还没观察到真实行为。

## 2. 定位配置面

DTO 通常是整个 app 里最好找的锚点，因为 data class 会序列化自己的字段名。

```sh
# 解码目录里直接 grep 字符串类字段名（比反编译便宜）
grep -rhoE '"(splash|noticePopup|tabbar|banner|promo)[A-Za-z]*"' smali* | sort -u | head -30
python3 "$SK/scripts/find_api_calls.py" "<解码目录>"      # 本技能脚本：接口/URL/认证参数
```

值得 grep 的字段名（写成复数是它们常成组出现）：

```
splash, splashImage, splashSkip, splashLogo, launchScreen, bootAd
noticePopup, announcementPopup, updatePopup, forceUpdate, upgradeDialog
tabbar, tabs, items, enabled, showMode, startAt, endAt, showOnce
promo, promotion, banner, bannerList, featured, sponsored
```

`*Config` / `*Popup` / `*Banner` 后缀 + 一个 `enabled` 布尔 = 你就在这一层。
**`enabled` 的极性不由名字决定**——见 §3 那个真实案例。

然后找**消费点**，那才是 patch 的地方：读这个标志并做决定的方法。
DTO 本身通常不可变且共享，改它既脆弱又没必要。

## 3. patch 判断，不 patch 数据

由持久到不持久：

| 做法 | 持久？ | 为什么 |
|---|---|---|
| 中和消费 `enabled` 的客户端分支 | **是** | 服务端发什么都行，客户端不再据此行动 |
| 在解析时把配置字段强制成「关」值 | 部分 | 撑到出现第二条解析路径或缓存为止 |
| 屏蔽配置端点 / 返回 404 | **否** | 通常把共用该请求的整屏搞挂（`pitfalls-digest.md` D5） |
| 删本地兜底资源 | 否 | 只影响离线场景 |

**怎么正确中和一个分支**：把条件跳转替换成 `nop`，让执行走 fall-through，而不是重定向跳转。
强行跳到指定一侧会新增控制流边，可能触发 verifier（见 `patch-patterns.md`）。

**动手前必做：把分支两侧都反编译出来，写下各自做什么。字段名会骗人。**
一个真实案例：字段叫 `enabled`，分支结构是

```smali
iget-boolean v, obj -> Config.enabled
if-nez v, :countdown        # enabled == false 时跳走
invoke startMainScreen()    # fall-through：直接进 app
:countdown   ...            # 跳转目标：展示推广 N 秒
```

也就是说 **`enabled == true` 才是跳过推广的那个值**。照名字理解去「打开跳过」，产出的包每次启动都展示广告——
而且它启动得干干净净，没人会发现问题，直到有人真的看屏幕。

## 4. 先界定「去掉」的范围

服务端配置通常一次控制好几样东西，它们不都是广告。像对待 UI 元素一样逐个分类：

| 字段形态 | 通常是 | 通常不是 |
|---|---|---|
| 启动图 + 倒计时、无法关闭 | 推广 | 功能性闪屏 |
| 带频道/群链接 + `showOnce` 的弹窗 | 推广 | |
| 带更新日志 + `force` + 外链的弹窗 | 更新催促 → `protection-map.md` / §7 交付说明 | |
| `enabled=false` 的 Tab 项 | 运营主动关掉的 | |
| 服务端本来就关着的公告 | 没东西可去 | |

用户说「不要广告」时，删掉一个真正的品牌启动页是判断，不是自动得分——自有 logo、无第三方内容的启动屏严格说不算广告。
说明你删了哪个；需求含糊时，更安全的默认是**只删服务端来源的推广内容，留下纯本地品牌屏**。

## 5. 三层验证，不是一个

配置驱动的行为需要比一行日志更多的证据：

1. **逐帧前后对比**——冷启动过程的界面变化 + 首屏可见时间的差异（本机用 `scripts/device_ui.sh` 截图序列）。
2. **运行时配置对象的真实取值**——app 若打日志或你能 hook，把它收到的值展示出来。
   这区分「服务端不发了」和「客户端不再听了」——两个不同的结论。
3. **正确的否定**：标志以 `enabled=true` 到达而什么都不发生，这才是强结果。
   如果它以 `enabled=false` 到达，你对补丁**什么都没验证**。

## 6. 远程重开：持久性问题

有两条通道能在不发新版的情况下撤销你的客户端改动：

- **配置端点本身**。补丁必须在判断路径里，这样将来 `enabled=true` 仍被忽略。一个「读了标志、今天恰好有效」的补丁不持久。
- **热更新 / 动态资源通道**（下载的 bundle、patch dex、远端加载的布局）。找不是配置缓存的缓存目录，
  或启动期的「下载后加载」路径。存在的话，补丁必须能扛过它——而这通常也意味着补丁本该打在判断处，
  因为远端资源很少替换编译后的逻辑。

还要检查配置是否**落盘缓存**（SharedPreferences、JSON 快照、DataStore 文件）。
有缓存意味着改完之后 app 可能离线沿用旧行为一次，看起来像补丁失败。
实验时清掉缓存，并在报告里写明你清过。

## 7. 报告模板

```
推广/弹窗面：    <字段>（<DTO 类>）  | 来源：服务端配置 <端点或未知>
改前观察：       <精确取值，含 enabled 是 true 还是 false>
改后观察：       <精确取值 / 缺失>
补丁：           <类#方法，字节偏移，改前 -> 改后字节>
持久性：         <为什么将来服务端改动也恢复不了>
未删除：         <有意留下的字段及原因>
副作用：         <共用同一配置或代码路径的东西>
未验证：         <任何没有直接观察到的部分>
```
