# Universal TV Remote (Flutter · iOS & Android)

跨平台局域网万能电视遥控器（Flutter），目标双端（iOS & Android）同步落地与上线，通过可扩展的协议驱动框架覆盖全球及国内主流智能电视与电视盒子。

## 给接手开发 Agent 的快速指引

- **完整架构与开发计划**：请先完整阅读根目录下的 [PLAN.md](./PLAN.md)。
- **目标平台**：iOS & Android **双端同步跑通**（Flutter + Dart `dart:io` 实现跨平台协议核心，原生桥接控制在最小范围）。
- **推荐启动顺序**：
  1. **Phase 0**：初始化 Flutter 工程结构、配置 iOS (`Info.plist` + Multicast Entitlement) 与 Android (`AndroidManifest.xml` + `WifiManager.MulticastLock` MethodChannel)。
  2. **Phase 1**：搭建 `TvDriver` 抽象层、mDNS/SSDP/手动 IP 发现引擎、安全凭证存储、暗黑优先遥控器 UI 与 `MockTvDriver` 演示模式。
  3. **Phase 2**：按 `Roku ECP → LG webOS → Samsung Tizen → Android TV Remote v2 + WoL` 顺序实现首批 4 大协议，并同步补齐 `test/mock_tv_servers/` 自动化测试桩。
  4. **Phase 3**：扩展国内生态与兜底协议（小米 `6095`、纯 Dart 无线 ADB、Sony IRCC-IP、DLNA/UPnP）。
  5. **Phase 4**：真机验证、中英文国际化、Demo 审核模式与双端提审打包。
