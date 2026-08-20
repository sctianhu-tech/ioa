---
name: autosdk-development-skill
description: >-
  Use when 任务属于 AutoSDK 开发 + feature：用户要新增、修改、排查或审查与 AutoSDK650 车机导航 API
  交互的代码（com.autonavi.gbl.* 服务、Controller 门面、Observer 观察者、Request/Response、
  SDK 初始化/生命周期），且涉及的 feature 属于以下任一模块：地图渲染与相机、业务图层
  （组图/覆盖物/鹰眼）、定位（GPS/传感器/主辅路）、导航引导与路线规划（算路/偏航/巡航）、
  用户账户（登录/注册/验证码/头像）、组队车队、消息推送（send2car/组队消息）、POI 搜索
  （关键字/逆地理）、语音播报与语音包、云端服务（微信互联/限行/ETA）、数据同步
  （收藏/轨迹/常去地点）、离线地图/热更新/主题、录制回放/场景组件。
  不要使用于：不涉及与 AutoSDK API 交互的纯业务/纯 UI 开发（普通 Android 页面、列表、网络、数据库、
  算法），以及无 AutoSDK 车机工程上下文的通用开发需求。
---

# 导航 APP 开发综合指南（AutoSDK Navi Development Skill）

## 快速开始

> **激活前提（双条件：AutoSDK 开发 + feature）**：① **AutoSDK 开发**——任务涉及与 AutoSDK650 车机导航 API 交互的代码（`com.autonavi.gbl.*` 服务、Controller 门面、Observer、Request/Response、SDK 初始化/生命周期）；② **feature**——任务涉及下方 13 个模块之一。仅在 AutoSDK 工程内写业务/UI 代码、或非 AutoSDK 车机工程需求，不激活本 Skill。

1. **识别需求**：判断任务属于哪个功能模块（见下方"意图路由表"或 [模块索引](references/00-module-index.md)）。
2. **读取模块参考**：打开对应 `references/XX-*.md` 文件获取模块概览与 API 速查；**详细 API 文档**（方法签名、参数、错误码、示例）位于 `references/api/` 目录（高德 API 说明文档，独立可更新）。
3. **定位源码**：模块参考中的"源码映射"信息直接给出 Controller/关键类路径；架构模式见本文件第 3 章。
4. **实施与验证**：按第 4 章任务流程实施，按第 6 章维护约定做编译验证。

## 意图路由表（语义触发）

| 用户提到（含同义词） | 直达模块参考 | 详细 API 文档（api/） |
|---|---|---|
| 地图、渲染、相机、比例尺、日夜切换、天气特效 | [01-map-rendering](references/01-map-rendering.md) | [map-feature-guide](references/api/map-feature-guide.md) |
| 图层、**组图**、业务图层、覆盖物、鹰眼、样式刷新 | [02-layer-management](references/02-layer-management.md) | [layer-feature-guide](references/api/layer-feature-guide.md) |
| 定位、GPS、漂移、传感器、主辅路、高架、定位上下文 | [03-location](references/03-location.md) | [location-feature-guide](references/api/location-feature-guide.md) |
| **导航**、算路、路线、引导、偏航、巡航、TBT、播报 | [04-navigation](references/04-navigation.md) | [navi-feature-guide](references/api/navi-feature-guide.md)、[route-feature-guide](references/api/route-feature-guide.md) |
| 账号、登录、注册、验证码、二维码、头像、注销、车企绑定 | [05-account](references/05-account.md) | [account-feature-guide](references/api/account-feature-guide.md) |
| **组队**、车队、队伍、成员、昵称、邀请、踢人、解散 | [06-team-group](references/06-team-group.md) | [team-group-feature-guide](references/api/team-group-feature-guide.md) |
| 推送、消息、通知、send2car、MQTT、运营推送、停车支付 | [07-push](references/07-push.md) | [push-feature-guide](references/api/push-feature-guide.md) |
| **搜索**、POI、关键字、联想、逆地理、沿途搜、子到达点 | [08-search](references/08-search.md) | [search-feature-guide](references/api/search-feature-guide.md) |
| 语音、播报、TTS、合成、音色、语音包、暂停播报 | [09-speech](references/09-speech.md) | [speech-feature-guide](references/api/speech-feature-guide.md)、[voicedata-feature-guide](references/api/voicedata-feature-guide.md) |
| 云端、AOS、微信互联、限行、交通、ETA、天气、send2car 云接口 | [10-cloud-service](references/10-cloud-service.md) | [aos-feature-guide](references/api/aos-feature-guide.md) |
| 同步、收藏、轨迹、常去地点、行为数据、冲突合并 | [11-data-sync](references/11-data-sync.md) | [syncsdk-feature-guide](references/api/syncsdk-feature-guide.md)、[behavior-feature-guide](references/api/behavior-feature-guide.md)、[usertrack-feature-guide](references/api/usertrack-feature-guide.md)、[forcast-feature-guide](references/api/forcast-feature-guide.md) |
| 离线地图、地图数据、下载、热更新、审图号、主题、皮肤 | [12-content-upgrade](references/12-content-upgrade.md) | [mapdata-feature-guide](references/api/mapdata-feature-guide.md)、[hotupdate-feature-guide](references/api/hotupdate-feature-guide.md)、[themedata-feature-guide](references/api/themedata-feature-guide.md) |
| 回放、录制、播放器、场景组件、运营 tip、疲劳度 | [13-tools](references/13-tools.md) | [replay-feature-guide](references/api/replay-feature-guide.md)、[scene-feature-guide](references/api/scene-feature-guide.md) |

> 路由原则：关键词模糊或跨模块（如"组队图层"）时，先读 [00-module-index](references/00-module-index.md) 确定模块归属；跨模块任务（如"组队后地图显示队友位置"）需同时读 06 与 02。
>
> **自包含声明**：本 Skill 的全部内容已内嵌于包内——模块概览与速查在 `references/` 各模块文件，高德 API 说明文档在 `references/api/` 目录（21 篇）。任何环境下独立运行，不依赖项目 docs/ 目录或其他外部文件。

## 架构全景

### 3.1 模块总览（13 模块 / 21 份指南全量归并）

```
┌───────────────────────────── 导航 APP（AutoSDK650）────────────────────────────┐
│                                                                                │
│  UI 层（sdk_module_user）  Presenter/View/Fragment（MVP），EventBus 事件分发        │
│  ─────────────────────────────────────────────────────────────────────────────  │
│  业务 M 层（sdk_module_business）  单例 Controller 门面（见下表）                   │
│  ─────────────────────────────────────────────────────────────────────────────  │
│  高德 gbl 服务层（com.autonavi.gbl.*）  Service + Request/Response + Observer     │
│                                                                                │
└────────────────────────────────────────────────────────────────────────────────┘
```

| 模块 | Controller（业务门面） | 高德服务 | 交互模式 |
|---|---|---|---|
| 01 地图渲染 | MapController | MapService | 操作器（Posture/Gesture/Style/Business/Weather/Scale） |
| 02 图层管理 | LayerController | BizControlService | 图层对象 + 控制对象 |
| 03 定位服务 | LocationController | PosService | 传感器注入 + IPosLocInfoObserver |
| 04 导航引导 | NaviController / RouteRequestController | RouteService + GuideService | 观察者 + NaviMessenger |
| 05 用户账户 | AccountController | AccountService | ①请求对象 + Observer |
| 06 组队社交 | UserGroupController | GroupService | ①请求对象 + Observer |
| 07 推送通知 | PushController | MsgPushService | Observer + 监听器分发 |
| 08 搜索 | SearchController | SearchService | ②taskId + Callback |
| 09 语音交互 | SpeechSynthesizeController / VoiceDataController | SpeechSynthesizeService / VoiceService | 观察者 / ④自实现观察者转发 |
| 10 云端服务 | AosController | BLAosService | ②taskId + Callback（单次有效） |
| 11 数据与同步 | SyncSdkController / BehaviorController / UserTrackController | SyncSDK/Behavior/UserTrack/ForcastService | ③同步调用 + Observer |
| 12 内容与升级 | MapDataController / HotUpdateController / ThemeDataController | MapData/HotUpdate/ThemeService | ④自实现观察者转发 |
| 13 工具能力 | ReplayController / SceneModuleService | RecorderService / SceneModuleService | 懒加载工具 / 模块获取 |

### 3.2 四种统一交互模式（全模块通用范式）

**模式 ① 请求对象 + executeRequest + 观察者回调**（组队、账号）
```java
XxxRequest request = new XxxRequest();   // 组装参数
request.xxx = value;
mXxxService.executeRequest(request);      // 发起
// 结果：service 观察者 onNotify(int type, long taskId, XxxResponse)
```
要点：回调在**非 UI 线程**，必须 `TaskManager.post()` 切主线程；`type` 区分同一服务的不同请求类型。

**模式 ② taskId + Callback 封装**（搜索、AOS）
```java
int taskId = controller.xxxSearch(param, callback);  // taskId 自增（搜索从 5000 起）
// 结果：callback.onResult(taskId, data) / onError(...)；内部已切主线程
```
要点：回调**单次有效**（AOS 回调后自动置空）；taskId 用于中断（`interruptRequest(taskId)`）。

**模式 ③ 同步调用 + Observer**（收藏、轨迹、常去地点）
```java
ErrorCode code = controller.syncMethod(...);   // 直接返回结果/错误码
// 异步变化：XxxObserver.onNotify(...)（收藏变更、同步事件、轨迹状态）
```
要点：区分"同步错误码"与"异步事件"两套错误通道；云同步事件由 SyncSdk 中转（`notifyFromSyncServer`）。

**模式 ④ 控制器自实现观察者 + 转发**（地图数据、热更、主题、语音数据）
```java
// Controller implements IXxxServiceObserver 注册到 gbl 服务，
// 收到回调后转发给业务层通过 setXxxObserver(...) 注入的观察者
```
要点：业务观察者可能为 null，转发时需判空；初始化后可能自动触发一次动作（热更自动检查）。

**特殊模式：NaviMessenger 消息机制**（导航引导）
BL 线程的全部算路/引导/巡航/播报回调由 NaviController 接收后转为**主线程 Message** 分发，业务层观察者永远在 UI 线程收到回调。

### 3.3 模块依赖关系

- 05 账号 → 06 组队（组队需登录态；`RESULT_UID_IS_NULL`=2000 时需触发登出 `LoginEvent(MapConst.MAIN_LOGOFF_SUCCESS)`）
- 02 图层 → 01 地图（图层挂载在 `SDKMapSurfaceView` 上，按 `SurfaceViewID` 复用）
- 07 推送 → 06 组队（组队消息经 MQTT 推送通道到达 `TeamMessageListener`）
- 11 数据同步 → 云同步通道（SyncSdk 承载收藏/轨迹的增量同步与冲突合并）
- 04 导航 → 03 定位（引导依赖定位引擎输出的车机位置）、08 搜索（目的地来源）

## 开发任务流程（四类任务）

### 4.1 新功能开发
1. 需求归类到模块（跨模块则拆分任务）；
2. 读模块参考确认 Controller/请求类型与交互模式（3.2）；
3. 按模式套用代码骨架，观察者按 2.4 节（见模块参考）成对注册；
4. UI 层 MVP：Fragment 路由用 `FragmentIntent` + `FragmentContainerManagerService.startFragment(ForResult)`；
5. 编译验证（见 6.2）。

### 4.2 功能修改
1. 定位方法（模块参考"源码映射"表）→ 读方法完整上下文；
2. **影响面分析**：观察者是否成对、是否有缓存需同步、是否发 EventBus 事件、是否涉及图层清理；
3. 按 3.2 模式判断回调线程，改动后补回归点清单。

### 4.3 缺陷修复
1. 用错误码定位（各模块参考"错误处理"表 + 通用错误码：成功=1、0=异常、2000=uid 为空）；
2. 沿"请求→服务回调→切主线程→UI 更新"链排查；
3. 对照模块 FAQ 常见坑位（如：回调未切线程、观察者未注册、缓存未清理）。

### 4.4 代码审查
- 观察者成对注册/注销；回调线程切换；缓存清理与本地同步；EventBus 事件成对；_ai 标记改动隔离；字符串资源 vs 硬编码；错误码全覆盖（成功分支、失败分支、空数据分支）。

## 最佳实践与 FAQ（跨模块）

### 5.1 线程模型
- 所有 gbl 回调默认**非 UI 线程**；模式①用 `TaskManager.post()`、模式②内部已切、特殊模式 NaviMessenger 已切。
- 禁止在回调中直接操作 View/Toast/Dialog。

### 5.2 观察者管理
- 注册与反注册必须成对（`addObserver`/`removeObserver` 或 Fragment onResume/onPause 对称）。
- 观察者回调的 `type` 参数用于区分请求类型，务必先判断 type 再强转 Response。

### 5.3 缓存与数据一致性
- 响应类（如 `GroupResponseSetNickName`）**不含队伍数据**时，用"成功回调同步本地缓存 + 广播事件"替代"全量网络刷新"（参见 06 模块 FAQ：昵称修改增量刷新）。
- 跨页数据同步用 EventBus `TeamEvent/LoginEvent` 等，常量集中在 `UserConst`。

### 5.4 错误处理分级
- 2000（uid 为空）→ 触发登出流程；0（异常）→ 通用异常提示；其他 → 查 `TeamResultCode.RESULT_MESSAGE` 映射表，无映射给兜底文案。

### 5.5 常见坑位速查
| 现象 | 原因 | 对策 |
|---|---|---|
| 回调里更新 UI 崩溃/无反应 | 回调在 BL 线程 | TaskManager.post 切主线程 |
| 页面退出后仍收到回调 | 观察者未注销 | Fragment 生命周期对称注册 |
| 修改昵称后列表不刷新 | 原实现等 `reqGroupInfo` 全量刷新 | 本地缓存同步 + 增量刷新 |
| 搜索断网失败 | 在线模式无兜底 | 断网自动切 `SEARCH_MODE_OFFLINE_ONLY`（框架已内置） |
| 图层切日夜不生效 | 样式未刷到该视图全部控制对象 | 用 `updateStyle` 遍历刷新（含鹰眼 isNight） |

## 维护约定

### 6.1 文档结构与解耦性
- **Skill 完全自包含**：模块概览/速查在 `references/`（13 个文件），高德 API 说明文档在 `references/api/`（21 篇独立指南，145 个功能场景），任何环境下独立运行，不依赖项目 docs/ 目录或任何外部文件。
- **API 文档与模块索引解耦**：`references/api/` 下的指南是独立资源文件，可单独替换/更新，无需改动模块索引文件；模块索引仅引用 api/ 文档。
- 更新指南时：直接替换 `references/api/` 下对应文件即可；源指南文档位于仓库 `docs/` 目录（用于构建与升级 Skill）。

### 6.2 编译验证
> 原则:验证流程环境无关——不预设 JDK 路径、目录名与 OS,由执行者按以下步骤自适应探测;文末命令仅为 AutoSDK650 内部标准开发机示例,非通用契约。

1. **定位构建根**:查找含 `settings.gradle(.kts)` 的目录(不预设 `sdk_android_gradle` 目录名);
2. **反推 JDK 要求**:读 `gradle/wrapper/gradle-wrapper.properties` 与根 `build.gradle` 确定 Gradle/AGP 版本(AGP 8.x→JDK17,7.x→JDK11),用 `java -version` 校验 `JAVA_HOME`;不匹配时按 OS 探测常见安装路径(Homebrew/sdkman/apt/Windows JDK),仍缺失则明确报告并给安装指引;
3. **探测 Android SDK**:优先 `local.properties` 的 `sdk.dir`,其次 `ANDROID_HOME`/`ANDROID_SDK_ROOT`;
4. **入口与验证单元**:Unix 用 `./gradlew`,Windows 用 `gradlew.bat`;任务随改动模块选择(默认 `:sdk_module_user:compileDebugJavaWithJavac`,改动 Controller 层时改用 `:sdk_module_business`),任务名不可用时用 `assembleDebug` 或 `gradlew tasks` 适配;
5. **失败分级处理**:JDK 不符→切换对应版本;依赖下载失败→检查 maven 私服/镜像配置;私有依赖(gbl)不可达→降级为改动文件语法级检查,并向用户声明验证级别。

> 内部标准开发机示例(非通用契约):
>
> ```bash
> export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
> cd sdk_android_gradle && ./gradlew :sdk_module_user:compileDebugJavaWithJavac
> ```

### 6.3 AI 改动标记约定
- 所有 AI 新增/修改的类名、变量名、方法名加 `AI修改` 注释，便于审查对比。
