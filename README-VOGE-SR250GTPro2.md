# CarWithin + 无极 26 款 SR250GT Pro 二代（VOGE）

在 [xmz28/CarWithin](https://github.com/xmz28/CarWithin) **上游 v1.0.9**（tag `v1.0.9`，commit `427c759`）基础上，为 **VOGE 无极 26 款 SR250GT Pro 二代** 增加了一个可直接选用的车型入口，并针对该车实车上出现的「间歇性断连、几秒后自动恢复」做了专门处理。

- 源码：本仓库（完整可编译工程，AGPL-3.0）
- 成品：见 [Releases](https://github.com/lsyhhh-blip/CarWithin-VOGE-SR250GTPro2/releases) 里的 `CarWithin-VOGE-1.0.9-SR250GTPro2-r7-unsigned.ipa`（**未签名**，已内置 MFi 三件套）
- 补丁：`voge-109.patch`（可直接 `git apply` 到上游 `v1.0.9`）

## 一、这台车加了什么

| 项 | 值 |
| --- | --- |
| 菜单位置 | 输出设置 → 分组「无极」：DS800X → DS625X → **无极 26 款 SR250GT Pro 二代（实验）** → SR150C |
| 协议 | 与 DS625X 完全一致，走 `VogeConnection`（VOGE 专属会话） |
| 画面尺寸 | 编码与 CarPlay 均为 **1024×500**，2 像素对齐，无位移 |
| 仪表实际要求 | 1024×608（0x0010 采集配置），握手时按「取小 + 对齐」回 1024×500 |
| 端口 | 控制 10922 / 媒体 10921 / 图像 10920，敲门 10930 |
| 唤醒 | 手机连仪表 10930 发 `0x70000010`，仪表回 `0x70000011` 后自行回连三条通道 |
| 包名 | `com.caigetuxun.app.gugu` |

实车验证过：握手 `1024×500@30`、编码 30 FPS / 4.2 Mbit/s、帧号连续递增不出错。

## 二、断连问题怎么修的

原始症状：投屏 2~4 分钟后断一次，几秒后自己回来。

日志定位到的关键事实：

1. `TCP10922 读取超时`（控制通道挂了）；
2. **但 `10920`（出图通道）还在正常逐帧拉取，控制断开之后还有 9 秒画面完全正常**；
3. 旧逻辑在心跳连续失败 3 次后调用 `fail()`，把仍在出图的整条会话拆掉重建 —— 黑屏其实是自己拆出来的。

修复策略（对应 `App/VogeConnection.swift`）：

1. **控制通道掉线不再拆会话**。只要 10920 还在出帧，画面继续推、CarPlay 会话不动，只把控制标记为掉线。
2. **图像断流看门狗**：只有 10920 连续 5 秒没有成功送帧，才真正重建会话并快重连（重试间隔 0.3s 起）。
3. 控制掉线后补敲门**只做一次**（投屏期间仪表 10930 是关的，回 ECONNREFUSED 61 属正常，不再刷屏）。
4. 记录当前在用的控制连接，旧连接上的心跳 / 画面参数定时器自动停手，避免对已死 socket 反复写入触发误判。

实车结果：控制通道掉线后画面连续 2 分钟以上无中断（帧号 5700 → 9000 一路递增），CarPlay 全程正常。

## 三、与上游 v1.0.9 的差异

| 文件 | 改动 |
| --- | --- |
| `App/VogeConnection.swift` | 新增。VOGE 专属会话：敲门/回连、握手裁剪尺寸、心跳、逐帧供帧、控制掉线保出图、图像断流看门狗 |
| `App/InstrumentVideoSession.swift` | 新增。会话协议抽象（mediaSize / start / waitForH264Request / sendH264 / checkHealth） |
| `App/MotorcycleProfile.swift` | 新增 `vogeSR250GTPro2`：1024×500、`vogeAlign = 2`、详情与说明文案、`pxcProfile` 走 VOGE 通道 |
| `App/ReceiverViewController.swift` | 新增 `VehicleKind.vogeSR250GTPro2 = 51`；「无极」分组加入该车型；菜单顺序数组同步补入；`menuIndex` 由强解包改为容错（少了会启动闪退） |
| `App/CfmotoOutput.swift` | VOGE 重连延迟 0.5/1.5/3.0 → 0.3/0.8/1.5/3.0 |
| `App/TailingSocket.swift` | 读取超时 / 端口复用相关调整 |
| `App/Info.plist` | 版本保持 1.0.9 / build 21；加 `UIFileSharingEnabled`、`LSSupportsOpeningDocumentsInPlace`（方便导出诊断日志） |
| `TDSCarKit.xcodeproj/project.pbxproj` | 两个新文件加入编译目标 |

## 四、安装（未签名 IPA）

包是**未签名**的，需要用你自己的证书重签后再装：

- **Sideloadly / AltStore / 爱思助手**：导入 ipa → 选你的 Apple ID（免费账号 7 天有效）→ 安装；
- 或 Xcode `Devices and Simulators` 拖入安装；
- 包里已带 MFi 三件套（`certificate.p7b`、`leaf.cer`、`private.x963`），**不要删除**，否则 CarPlay 认证会失败；
- 首次启动需要在「设置 → 通用 → VPN与设备管理」里信任证书。

## 五、使用步骤

1. iPhone 在系统设置里连上仪表广播的 Wi-Fi（热点网段一般是 `192.168.13.x`，仪表 `192.168.13.1`）；
2. 仪表打开「手机互联」页面；
3. App 里选「无极 26 款 SR250GT Pro 二代」，IP 留空（按本机网段 `.1` 推断），启动投屏；
4. 仪表自动跳转投屏页。若一直停在车机页，检查 App 是否被系统杀掉、Wi-Fi 是否掉回 4G。

## 六、已知限制

- 该车型按 DS625X 的 VOGE 协议适配，属**实验性**支持，不同仪表固件（本车 `sdkVersion 1.0.13.2`）行为可能不同；
- 投屏中仪表的 10930 是关闭的，所以控制通道掉了之后不会自动重连（画面不受影响）；
- 声音仍由 iPhone 或蓝牙设备输出，音频通道未接入；
- 上游 `v1.0.9` 本身的一些限制（如音频、车把控制）与本次改动无关。

## 七、来源与许可

- 上游：<https://github.com/xmz28/CarWithin>，**AGPL-3.0**，本仓库保留原 `LICENSE`、`LICENSES/`、`THIRD_PARTY_NOTICES.txt`；
- 本仓库的修改同样以 AGPL-3.0 发布，完整源码随仓库公开，符合 AGPL 要求；
- 本项目与无极（VOGE）、亿连（EasyConn）、Apple 均无隶属关系；仅用于个人设备互联研究，请自行承担使用风险，遵守当地法规。
