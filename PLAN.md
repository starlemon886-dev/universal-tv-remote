# Flutter 局域网万能电视遥控器 — 技术设计方案与开发计划

> **状态**：方案已确认，准备进入 Phase 0 落地开发  
> **目标平台**：iOS + Android 双端同步跑通与上线  
> **核心策略**：Flutter (Dart) 统一承载 UI 与全部局域网协议驱动，采用插件化驱动架构分批覆盖全球与国内主流智能电视。

---

## 0. Agent 落地执行指引（Handoff Guide）

如果你是接手本仓库进行开发的 Agent，请按以下约束推进：

1. **优先保证双端可编译运行**：从 Phase 0 开始同时维护 `ios/` 与 `android/` 原生配置，不要只跑通单端再回补另一端。
2. **协议与 UI 严格解耦**：所有品牌协议均须实现统一的 `TvDriver` 抽象接口并注册到 `DriverRegistry`，UI 仅依赖 `TvCapabilities` 与统一 `RemoteKey`。
3. **无真机也可自测**：每实现一个协议驱动，同步在 `test/mock_tv_servers/` 下编写对应的本地虚拟电视测试桩和单元测试，确保握手、配对、按键发送、断线重连均可自动化验证。
4. **提前预留审核可测性**：保留内置 `MockTvDriver`（虚拟演示电视模式），便于无实体电视环境下完整演示所有交互，同时满足 App Store / Google Play 审核需求。

---

## 1. 产品目标与设计原则

- **纯局域网（Wi-Fi / LAN）控制**：不依赖手机红外发射器，iPhone 与绝大多数 Android 手机均可直接使用。
- **驱动插件化**：将“设备发现”、“品牌协议”与“遥控 UI”彻底解耦。新增一个电视品牌只需新增一个 Driver 模块并注册，无需改动主流程与界面代码。
- **开箱即用 + 兜底机制**：优先自动扫描发现（mDNS + SSDP）+ 一键配对；在路由器隔离多播或老旧机型场景下，提供“手动输入 IP 智能探测”与“无线 ADB / DLNA 通用兜底”。
- **双端审核友好**：提前规避 iOS 多播权限审批、ATS 本地网络安全配置及商标合规风险。

---

## 2. 系统分层架构

```mermaid
flowchart TD
    UI["UI 表现层 (Flutter)"]
    State["状态与业务编排层 (Riverpod)"]
    Disc["设备发现与指纹引擎 (Discovery)"]
    Mgr["驱动注册中心与连接管理 (DriverRegistry / SessionManager)"]
    Store["本地安全存储层 (SecureStorage + SQLite)"]
    Native["轻量原生桥接 (MethodChannel)"]

    D1["Android TV v2 Driver"]
    D2["Samsung Tizen Driver"]
    D3["LG webOS Driver"]
    D4["Roku ECP Driver"]
    D5["国内/通用扩展 Drivers (小米 / ADB / Sony / DLNA / Vizio / VIDAA)"]
    WoL["Wake-on-LAN 唤醒服务"]

    UI --> State
    State --> Disc
    State --> Mgr
    State --> Store
    Disc --> Native
    Disc -->|"输出标准化的 DiscoveredTv 列表"| State
    Mgr --> D1
    Mgr --> D2
    Mgr --> D3
    Mgr --> D4
    Mgr --> D5
    Mgr --> WoL
    Mgr --> Store
```

### 各层职责划分

| 层级 | 核心职责 | 关键设计要点 |
| :--- | :--- | :--- |
| **UI 表现层** | 设备雷达页、配对引导弹窗、遥控器主面板（按键 / 触控板 / 数字盘 / 软键盘 / 快捷应用）、设置与演示模式 | 根据当前驱动的 `TvCapabilities` 动态显隐按钮（例如不支持触控板的设备隐藏触控页，避免无效按钮） |
| **业务编排层** | 当前连接状态机、自动重连策略、震动反馈、按键防抖与长按连发（音量/方向键） | 统一管理 `Disconnected → Connecting → Pairing → Connected` 状态流 |
| **发现与指纹层** | 并行执行 mDNS + SSDP + 手动 IP 探测，提取型号/MAC/协议并按 IP/MAC 去重 | 一台电视可能同时暴露多个协议（如索尼同时支持 Android TV、IRCC-IP、DLNA），按优先级选主协议并保留备选 |
| **协议驱动层** | 封装各品牌通信细节（TLS、WebSocket、Protobuf、SOAP、ADB RSA 认证等） | 所有品牌实现同一 `TvDriver` 抽象接口，纯 Dart (`dart:io`) 为主 |
| **本地存储层** | 持久化已配对电视列表、Token、LG `client-key`、Android TV 客户端 TLS 证书/私钥、MAC 地址 | 凭证与证书存入系统钥匙串（iOS Keychain / Android Keystore），实现二次打开秒连 |
| **轻量原生桥接** | Android 获取/释放 `WifiManager.MulticastLock`；iOS 原生 Bonjour/本地网络权限状态检测 | 将原生代码量控制在极小范围（< 200 行 Kotlin/Swift） |

---

## 3. 设备发现与指纹识别机制

采用 **“三通道并行 + 主动指纹补全”** 策略：

```mermaid
flowchart LR
    A["启动扫描"] --> B["通道 1: mDNS / Bonjour"]
    A --> C["通道 2: SSDP / UPnP 多播"]
    A --> D["通道 3: 手动 IP 端口探测"]
    B --> E["候选设备池 (按 IP 聚合)"]
    C --> E
    D --> E
    E --> F["HTTP 指纹补全 (拉取 Device Info / MAC / Model)"]
    F --> G["协议匹配与优先级排序"]
    G --> H["输出去重后的 DiscoveredTv"]
```

### 3.1 发现协议特征清单

1. **mDNS / Bonjour（通过原生封装插件 `nsd` / `bonsoir` 调用）**
   - `_androidtvremote2._tcp` → Android TV / Google TV（最高优先级）
   - `_googlecast._tcp` → 辅助识别 Chromecast / Android TV / 智能电视
   - `_roku._tcp` → Roku 设备
   - `_airplay._tcp` → Apple TV 及支持 AirPlay 的三星/LG/索尼电视（辅助识别品牌）
2. **SSDP / UPnP（UDP `239.255.255.250:1900`）**
   - 定时发送多组 `M-SEARCH` 请求：`ssdp:all`、`urn:dial-multiscreen-org:service:dial:1`、`urn:samsung.com:device:RemoteControlReceiver:1`、`urn:lge-com:service:webos-second-screen:1`、`roku:ecp`、`urn:schemas-upnp-org:device:MediaRenderer:1`。
   - 异步请求响应头中的 `LOCATION` XML，解析 `manufacturer`、`modelName`、`friendlyName`、`UDN`。
3. **轻量指纹补全与 MAC 获取（为远程开机 WoL 做准备）**
   - Samsung：`GET http://<ip>:8001/api/v2/` 获取机型名称、Token 认证支持及 **MAC 地址**。
   - Roku：`GET http://<ip>:8060/query/device-info` 获取机型、网络类型及 MAC。
   - 小米老款：`GET http://<ip>:6095/request?action=isalive` 验证接口可用性。
   - Sony：`POST http://<ip>/sony/system` (`getSystemInformation`) 获取机型与 MAC。
4. **手动输入 IP 智能识别**
   - 用户输入电视 IP 后，并发短超时探测特征端口（`6467`, `8002`, `8001`, `3000`, `3001`, `8060`, `6095`, `7345`, `5555`），自动匹配可用驱动。

### 3.2 同设备多协议优先级规则
1. 品牌原生遥控协议（`Android TV v2` / `Samsung Tizen` / `LG webOS` / `Roku ECP` / `Vizio` / `Xiaomi HTTP`）
2. 厂商控制协议（`Sony IRCC-IP` / `Hisense VIDAA`）
3. 通用调试兜底（`ADB over Wi-Fi`）
4. 基础媒体兜底（`DLNA / UPnP`）

---

## 4. 统一驱动抽象设计

### 4.1 能力声明（`TvCapabilities`）
- `pairingMode`：`none` / `tvConfirm` / `pinCode` / `psk` / `adbAuth`
- `supportsNavigation` / `supportsVolume` / `supportsPowerOff` / `supportsPowerOnWoL`
- `supportsTouchpad`（LG webOS 飞鼠、部分 Android TV / Samsung）
- `supportsTextInput`（软键盘直输文字）
- `supportsAppList` / `supportsAppLaunch`
- `supportsVolumeReadback`

### 4.2 统一按键体系（`RemoteKey`）
- **导航**：`up`, `down`, `left`, `right`, `select`, `back`, `home`, `menu`, `exit`
- **电源与信号源**：`powerToggle`, `powerOn`, `powerOff`, `inputSource`
- **音量与频道**：`volumeUp`, `volumeDown`, `mute`, `channelUp`, `channelDown`
- **媒体控制**：`playPause`, `play`, `pause`, `stop`, `rewind`, `fastForward`, `previous`, `next`
- **功能键**：`search`, `settings`, `info`, `num0`–`num9`, `red/green/yellow/blue`

### 4.3 `TvDriver` 抽象契约
- `Future<PairingResult> startPairing(TvDevice device)` & `Future<PairingResult> submitPin(String pin)`
- `Future<void> connect(TvDevice device, DriverCredentials creds)` & `Future<void> disconnect()`
- `Stream<TvConnectionState> get stateStream`
- `Future<void> sendKey(RemoteKey key, {KeyPressType type = KeyPressType.click})`
- `Future<void> sendText(String text)`
- `Future<void> movePointer(double dx, double dy)` / `clickPointer()`
- `Future<List<TvApp>> fetchInstalledApps()` & `Future<void> launchApp(String appId)`
- `Future<void> wakeOnLan(String macAddress)`

---

## 5. 全球 + 国内电视协议分批接入矩阵

### 第一批（MVP 核心：覆盖全球 ~75–80% 主流智能电视）

| 驱动 | 覆盖品牌 / 机型 | 通信协议与端口 | 配对机制 | 开发关键点与注意事项 |
| :--- | :--- | :--- | :--- | :--- |
| **Android TV Remote v2** | 索尼、TCL、海信海外版、飞利浦、小米国际版/盒子、Chromecast、Shield、当贝海外等 | TLS TCP `6467`（配对）+ `6466`（控制），Protobuf 二进制帧 | 6 位十六进制 PIN 码 | 客户端自动生成自签名 X.509 RSA 证书并持久化；配对需校验客户端与服务端证书哈希组成的 Secret；支持应用深链启动与电源状态回报 |
| **Samsung Tizen (2016+)** | 绝大多数三星智能电视 | WSS `8002`（自签名证书）/ WS `8001`（旧款），JSON | 电视弹窗点击“允许”，返回 `token` | App 名称需 Base64 编码拼入 URL；需忽略电视自签名证书校验；通过 `:8001/api/v2/` 获取 MAC 支持 WoL |
| **LG webOS** | 绝大多数 LG 智能电视 | WS `3000` / WSS `3001`（SSAP 协议） | 电视弹窗确认，返回 `client-key` | 主 WS 负责音量、通知、关机、应用启动；**方向键与触控板光标**必须先调用 `getPointerInputSocket` 建立第二条专用 WebSocket 发送 `type:button` / `type:move` 指令 |
| **Roku ECP** | Roku 盒子及北美大量 Roku TV（TCL/Hisense/Onn 等） | HTTP `8060` REST | 无需配对（即连即用） | 协议最简单，适合作为首个打通端到端链路的标杆驱动；文字输入通过 `/keypress/Lit_<URL编码字符>` 实现 |
| **Wake-on-LAN (WoL)** | 跨品牌通用开机辅助 | UDP 广播 `255.255.255.255:9` + 子网广播 `:9` | 需提前记录电视 MAC 地址 | 连续发送 3 帧 Magic Packet（6 字节 `0xFF` + 16 次 MAC）提高唤醒成功率 |

### 第二批（国内市场深度覆盖 + 通用兜底）

| 驱动 | 覆盖品牌 / 机型 | 通信协议与端口 | 配对机制 | 开发关键点与注意事项 |
| :--- | :--- | :--- | :--- | :--- |
| **小米电视 (MiTV HTTP)** | 小米电视 / 红米电视 / 小米盒子（开放 6095 端口的机型） | HTTP `6095` | 无需配对 | `/controller?action=keyevent&keycode=...` 响应极快；若新款澎湃 OS 关闭 6095，自动降级引导至 ADB 或 Android TV 协议 |
| **无线 ADB 通用驱动** | 国内几乎所有 Android 电视/投影/盒子（创维、海信、TCL、长虹、康佳、极米、坚果、当贝、小米新款等） | TCP `5555`（纯 Dart 实现 ADB 协议 + RSA 公私钥认证） | 电视弹窗勾选“始终允许调试” | App 内置按品牌分类的 3 步图文开启引导，作为国产封闭系统的强力兜底 |
| **Sony BRAVIA (IRCC-IP)** | 非 Android 系统老款索尼电视及部分新款增强控制 | HTTP `80`（JSON-RPC + SOAP IRCC） | PSK 预共享密钥 或 4 位 PIN 码（Cookie） | 补齐老款索尼电视，并提供精准 HDMI 信号源切换与音量读取 |
| **DLNA / UPnP 兜底** | 几乎所有支持投屏的智能电视 | HTTP SOAP (`RenderingControl` / `AVTransport`) | 无需配对 | 至少提供音量调节、静音、播放/暂停基础控制 |

### 第三批（海外长尾与进阶生态）

| 驱动 | 覆盖品牌 / 机型 | 通信协议 | 说明 |
| :--- | :--- | :--- | :--- |
| **Vizio SmartCast** | 北美 Vizio 智能电视 | HTTPS `7345` + PIN 配对 | 出海北美重点补充 |
| **Hisense VIDAA** | 海信 VIDAA 系统（RemoteNow） | MQTT over TLS (`36669`) + PIN | 覆盖国内外非 Android 系统的海信 VIDAA 机型 |
| **Philips JointSpace** | 飞利浦非 Android TV 机型 | HTTP/HTTPS `1925 / 1926` | JSON REST 接口，接入成本低 |
| **Apple TV** | Apple TV 4K / HD | Companion Link / AirPlay 2 (SRP + ChaCha20) | 规划在 v2.0 评估用 Rust (`flutter_rust_bridge`) 或原生桥接实现 |

---

## 6. Flutter 技术栈与依赖选型

| 领域 | 推荐方案 | 选型理由 |
| :--- | :--- | :--- |
| **框架与语言** | Flutter (3.24+ / Dart 3.5+) | 双端一致体验，`dart:io` 原生支持 Socket/TLS/UDP/WebSocket |
| **状态管理** | `flutter_riverpod` | 适合管理多异步流（扫描流、连接状态流、设备列表）与驱动依赖注入 |
| **路由管理** | `go_router` | 声明式路由，方便后续支持桌面小组件/深链唤起特定电视 |
| **mDNS 发现** | `nsd` 或 `bonsoir` | 底层直接调用 iOS `NSNetServiceBrowser` 与 Android `NsdManager` |
| **网络信息** | `network_info_plus` | 获取当前 Wi-Fi IP、子网掩码，用于计算子网广播地址（WoL） |
| **协议序列化** | `protobuf` + `xml` | Android TV v2 使用 Protobuf；SSDP/DLNA/Roku/Sony 使用 XML |
| **加密与证书** | `pointycastle` + `cryptography` | 纯 Dart 生成 Android TV v2 所需自签名 X.509 证书及 ADB 所需 RSA 2048 密钥对 |
| **安全与数据存储** | `flutter_secure_storage` + `drift` (SQLite) | Token/密钥存系统钥匙串；已保存设备、排序、快捷应用配置存 SQLite |

---

## 7. 推荐工程目录结构

```text
universal-tv-remote/
├── README.md
├── PLAN.md
├── android/                         # Android 原生配置 + MulticastLock Plugin
├── ios/                             # iOS Info.plist + Multicast Entitlement
├── lib/
│   ├── main.dart
│   ├── app/                         # 路由、主题（暗黑优先）、全局 Provider
│   ├── core/
│   │   ├── models/                  # TvDevice, RemoteKey, TvCapabilities, TvApp
│   │   ├── network/                 # Subnet 工具, WakeOnLanService, TLS 证书生成器
│   │   └── storage/                 # 设备仓库, 安全凭证仓库
│   ├── discovery/
│   │   ├── discovery_engine.dart    # 聚合调度器 + 去重与优先级仲裁
│   │   ├── mdns_scanner.dart
│   │   ├── ssdp_scanner.dart
│   │   ├── manual_ip_prober.dart
│   │   └── device_fingerprinter.dart
│   ├── drivers/
│   │   ├── base/                    # TvDriver 抽象类, DriverRegistry, DriverException
│   │   ├── android_tv/              # Protobuf 定义 + TLS 配对与控制
│   │   ├── samsung/                 # Tizen WSS/WS 驱动
│   │   ├── lg/                      # webOS SSAP + Pointer Socket 驱动
│   │   ├── roku/                    # Roku ECP 驱动
│   │   ├── xiaomi/                  # MiTV 6095 驱动
│   │   ├── adb/                     # 纯 Dart ADB over Wi-Fi 驱动
│   │   ├── sony/                    # BRAVIA IRCC-IP 驱动
│   │   ├── dlna/                    # UPnP 通用媒体兜底驱动
│   │   └── mock/                    # 虚拟演示电视（用于开发调试与商店审核）
│   └── features/
│       ├── radar/                   # 设备发现与管理页
│       ├── pairing/                 # PIN 码 / 电视确认 / ADB 引导页
│       ├── remote/                  # 遥控主面板（按键、触控板、数字键盘、应用抽屉）
│       └── settings/                # 震动、连发、语言、故障排查助手
└── test/
    ├── drivers/                     # 各协议单元测试
    └── mock_tv_servers/             # 本地虚拟电视服务端（模拟真实电视响应）
```

---

## 8. 双端上架合规与关键避坑清单

1. **iOS 多播权限申请必须在 Phase 0 启动**：
   - 真机运行 SSDP 多播必须申请 `com.apple.developer.networking.multicast` 权限（Apple Developer 后台提交，通常 3–7 个工作日批复）。
2. **iOS `Info.plist` 配置**：
   - `NSLocalNetworkUsageDescription`：说明用途为发现并控制同一 Wi-Fi 下的智能电视。
   - `NSBonjourServices`：声明 `_androidtvremote2._tcp`, `_googlecast._tcp`, `_roku._tcp`, `_airplay._tcp`。
   - ATS 仅开启 `NSAllowsLocalNetworking = true`，禁止全局开启 `NSAllowsArbitraryLoads`。
3. **Android 权限与多播锁**：
   - 声明 `INTERNET`、`ACCESS_WIFI_STATE`、`ACCESS_NETWORK_STATE`、`CHANGE_WIFI_MULTICAST_STATE`。
   - 扫描期间通过原生 Kotlin 持有 `WifiManager.MulticastLock`，扫描结束或退后台立即释放。
4. **商店审核合规**：
   - 避免商标侵权（不使用厂商官方名称/Logo 冒充官方 App，明确标注第三方独立应用免责声明）。
   - 内置 **Demo 虚拟电视模式**，并附真机演示视频供审核员测试。

---

## 9. 测试验证策略

1. **本地虚拟电视测试桩（`test/mock_tv_servers/`）**：
   - 用 Dart 编写本地模拟服务端，分别模拟 Roku HTTP、Samsung WSS Token 握手、LG SSAP + Pointer 双 Socket、Android TV v2 TLS/Protobuf 配对以及 SSDP 广播响应。
2. **真机与 Beta 众测**：
   - 优先用手头实体电视跑通闭环；上架前通过 TestFlight 与 Play Internal Testing 进行多品牌众测，并在 App 内置匿名协议诊断日志导出功能。

---

## 10. 分阶段开发路线图（预计 7 周）

| 阶段 | 周期 | 核心交付物 | 验收里程碑 |
| :--- | :--- | :--- | :--- |
| **Phase 0：基础与权限** | 2–3 天 | 初始化 Flutter 工程、配置 iOS/Android 权限、实现 Android `MulticastLock` 桥接、提交 Apple 多播权限申请 | 双端空白工程可真机编译运行，具备局域网收发包能力 |
| **Phase 1：骨架、发现与 UI** | 1.5 周 | `TvDriver` 抽象层、mDNS + SSDP + 手动 IP 发现引擎、安全存储层、完整遥控器 UI + Mock 演示驱动 | 打开 App 能扫出局域网设备并识别品牌，用虚拟电视跑通全套交互 |
| **Phase 2：全球 4 大协议** | 2 周 | 依次实现：**Roku ECP → LG webOS → Samsung Tizen → Android TV v2 + WoL** + 对应 Mock 测试桩 | 4 大协议单元测试全部通过，实测对应品牌控制流畅 |
| **Phase 3：国内与通用兜底** | 1.5 周 | 实现 **小米 6095 + 无线 ADB（含品牌开启引导）+ Sony IRCC-IP + DLNA 兜底** | 国内主流电视及盒子可通过原生协议或 ADB 稳定遥控 |
| **Phase 4：打磨与双端上线** | 1 周 | 中英文国际化、故障排查助手、Demo 审核模式、隐私政策、TestFlight & Play 内测与提审 | App Store 与 Google Play 双端提交审核并上线 v1.0 |
| **Phase 5：后续扩展** | 持续迭代 | Vizio / 海信 VIDAA / Philips / Apple TV；桌面小组件、Siri 快捷指令、按键宏 | 按用户设备反馈持续扩充驱动库 |
