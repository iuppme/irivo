# 证据索引与核验方法

截至 2027-01-01（UTC+08:00）。索引只记录可核验材料的类型及文件基名（或逻辑构建名）、实际关键结果，**不附原始工程、原始日志、绝对路径、账户/签名身份、配置或报告中私密数据**。原始证据保留在独立开发归档，由获授权人员另行审查。

| 证据 ID | 原始证据类型/归档基名 | 能支持的结论 | 不能支持的结论 |
|---|---|---|---|
| E01 | 原生外壳 README、handoff-summary.md、phase2-technical-gates.md；0.0.1 Preview/Demo/panel-smoke 的 bundle 元数据 | 原型设计与实际归档版本1，独立 SwiftUI/AppKit 壳、浮窗设计和技术目标 | 完整真实 CEF、真实账户或正式发行验收 |
| E02 | phase2-tabs 阶段工作目录名称与归档 launcher 元数据；smoke.log、smoke2.log、quick-smoke.log、popup-test.log、notify-smoke.log、stable-sign-smoke.log、frameless-tab-smoke.log 等 | 0.0.2–0.0.17 逐版本存在；真实两标签回归、无边框区域、用户触发 popup 收纳、快捷入口、本地通知及稳定签名样本 | 细微 UI 差分不总能对应唯一版本；远程推送、全量媒体/扩展不因此通过 |
| E03 | 1.0-progress-20261231.md、1.0-scope.md | r3–r31 及 B131–133 的同期详细开发/测试与待验收说明 | 合成结果不是生产实站验收；r1–r5 的逐轮界线须审慎 |
| E04 | r1–r31 共31套归档桌面测试 launcher 内部 Info.plist（1.0、B100–130），各轮 build/sign 与隔离 smoke 命名；零散前版源码快照用于校对 | r ↔ build 的实际元数据连续对应（不是按数字猜测），B100–130 存在；历史报告记录的独立功能测试 | 没有逐轮测试证据的版本差分保持未知，不宣称历史生产发行 |
| E05 | 1.0 媒体内部审阅材料中的产品状态、能力证据与安装说明；B131/B132/B133 个人预览构建/独立测试日志 | 独立自包含安装候选、路径编码修复、阅读器/兼容性探针边界及原始签名状态 | Apple Developer ID、公证、真实账号、实站、iPhone扫码并未因此通过 |
| E06 | B133 安全与隐私专项自检报告、05-风险及整改优先级.md、整改边界说明 | 发现上游安全缺失、继承内核联网、内部信任页、密钥/选区、阅读器和供应链边界；提出独立复审要求 | 没有漏洞利用测试或公开安全验收；不得以报告美观代替实际证据 |
| E07 | B134 启动策略 verification.md、独立 clean_build 产物 release-gates.json；B135 交互合并差分、键盘策略测试；B136 localization README/inventory；B137 reader-xpc README、安全清理补丁说明 | B134/B134r2、B135、B136、B137 隔离 clean build/严格签名；分离信任边界、按键策略、多语言静态覆盖、XPC 打包；相应源码和验证确证 | 源码静态/签名/隔离测试不自动证明生产运行保持全部安全，不能宣称完整翻译、所有语言或所有文档安全 |
| E08 | B138-source-handoff.md、B138/B139/B140 clean builds 与 release-gates；native relaunch baseline/result.json；B138 compact drag verification；B139→140 源码差分 | B138 正常个人五语言及清理路径；B139 实际复现并修复二启多窗（1→2 / 修复1→1，第二启动退出码24且已处理回调）；紧凑边轨修复来源；B140 CEF zoom 进入活动网页 | 物理拖拽/高分屏/全部实站、完整历史清理和安全验收仍独立 |
| E09 | B141 原生订阅托盘独立 fixture 与 runtime-popup.log、B141/B142 正常构建 release-gates.json、private-dmg-integrity.json | 自制 MV3 真实 Popup 与消息存储、页内容器/恢复；B142 实际版本显示和 Applications 入口 | Side Panel、真实第三方订阅和任意 popup 尺寸未通过/未验收；上游 CEF P0 未修 |
| E10 | B143/B144 独立 fixture 的 runtime-return.log、runtime-folder.log、runtime-tabs.log、runtime-session-first.log、runtime-session-restart.log、runtime-history-off.log；B144-REGRESSION-REPORT.txt；B144 normal release-gates/DMG integrity | 主线程真实崩溃报告与强嫌疑生命周期机制；两轮原生鼠标/AX 返回、文件夹确认、新标签可见数量；强制终止、普通标签恢复、无痕排除、历史关闭和清洁退出；独立 normal 与 fixture 输入清单字节一致 | 旧 B142 会话无应用快照，不能保证迁移；物理鼠标文件夹不是本次证据；独立 fixture 通过不保证所有真实第三方扩展/账户 |
| E11 | iOS 模拟器 UI 测试系列日志（r1/r2失败、r3/r4通过、r5分享失败、r6/r7通过）、r7 device build 记录、已授权的真机安装回执 | iOS 原型的真实滑条、抽屉、系统分享模拟器交互与个人签装记录 | 不等于 App Store 发布或 Mac 功能对齐；真实翻译/AI/持久化等未验收 |
| E12 | Windows W001/W002 独立端源码清单、装配 README、portable-policy.log、host CEF syntax 日志；私有源归档的摘要 | 两条连续源码移植阶段，B142共享代码的宿主语法/快捷键/拖动边界测试 | 不等于在 Windows 机器上原生编译运行、实机安全/权限验收或可安装产品 |

| E13 | Windows W003 官方 SDK 下载完整性、x64 原生 CEF 沙箱 clean build 结果、PE/DLL 版本、原生 HWND/AX 启动及进程 token 检查（独立 Windows 测试记录，由运行验证负责人提供摘要） | 官方 CEF 156 SDK 哈希已校验，x64 沙箱开启并成功编译，1.0.142.3 未签名 fixture 原生启动；renderer restricted token integrity RID 0、GPU 低完整性受限 | 首次崩溃后启动仍出现游离 Chromium 窗口；完整恢复/交互/安全回归正在进行，未验收、不构成公开发行 |

| E14 | B145 地址菜单独立 fixture 运行回归、正常候选签名与 DMG 完整性记录 | 活动可信地址栏原生菜单加入、实际上下文菜单两轮、合成 URL 与搜索解析、标签/文件夹回归 | 没有实测真实剪贴板或第三方账户，正常退出工作区缺陷随后确认 |
| E15 | B146 工作区独立 fixture：升级恢复、正常退出/重启、工作区编辑、历史关闭、清历史与惰性加载 NetLog；正常候选签名与 DMG 验证 | 真实退出与保留普通标签/分组、两种重启验证、选中仅目标合成站请求、未选中目标零请求、编辑后正确持久化 | 继承内核后台联网仍存在；不代表全网无外联、所有敏感URL识别或真实账号验收 |

| E16 | Windows W004-W007 独立原生构建、窗口回归、WinHTTP/Credential Manager localhost 组件测试、原生模拟 AI 及五语/界面记录（Windows 独立验证负责人提供摘要） | W004 返回卡同一 Browser/toolbar、窗口可见性；W005 本地13项组件测试；W006 本地模拟 AI 可见回复及退出0；W007 x64实际运行、1.0.0.7 PE 及五语5/5，原生 CEF/官方 bootstrap 哈希不变 | 无真实账户/正式安装签名/完整功能与上游安全验收；此前窗口回归不等于完整会话与扩展兼容 |

| E17 | iOS r8 专用模拟器实际 UI 两测试、手势单测、Release ARM64 Personal Team 签名校验与 IPA ZIP 完整性记录（独立 iOS 负责人提供摘要） | 五项交互/提示与共享面板验证；2/2 UI、7/7手势；签名保持原身份及 entitlements 且严格验证通过 | 未部署真实手机，个人签名限时，尚非 App Store 或桌面完整功能版本 |

| E18 | B147 独立 fixture 五语实际 native menu/DOM/窗口检查、缩略侧栏原生区域命中及实际侧栏指针事件回归、B146→B147 合成工作区/Cookie 迁移、正常签名与只读 DMG 核验 | 五语真实结果5/5、原生菜单和地址、无过期可见品牌文字、缩略四段高度宽背景及控件中心保护、拖入拖出、合成Cookie继续有效；fixture/normal输入清单完全一致 | 不是全局物理手势、真实账号、完整实站或第三方扩展兼容；继承 CEF 安全审计阻断项仍存 |

| E19 | B148 构建元数据增量、B147→B148所有 Mach-O section/dependency、资源、签名与 XPC 权限比较，实际 DMG 只读挂载与完整性记录 | 仅构建元数据增加至148，所有12个可执行文件同原开发签名、代码与资源一致、权限不变，实际包名与版本匹配、已知敏感文件名扫描0 | 不是新功能或重新完整运行验收，不代表 Developer ID、公证、正式发行或上游内核修复 |

| E20 | W008/W009 Windows 原生x64独立工作区五阶段测试、解析13/13、正常候选启动/退出、236项安装SHA记录（独立 Windows 负责人提供实际结果） | 普通工作区/分组、正常退出/crash、未选目标无请求、明确选择、合成Cookie、历史设置/清理、正常私人安装完整性 | 未运行真实profile、真实公共网站/登录/AI/扩展全生态；未正式签名，内核安全门槛仍存 |

| E21 | B149 真实原生胶囊按钮与合成翻译DOM/保护页面检查；真实Chromium无账号MV3/内容脚本/扩展注册表及托盘详情、设置、标签切换、无痕隔离测试；正常签名与只读DMG核验 | 普通胶囊原生显隐与翻译还原、未开自动调用0、受保护页拒绝；实际安装扩展列表/内容脚本及真实管理详情，整条原生工具栏不出现，设置和多标签正确 | 不代表真实翻译服务、任意扩展 action/popup 自有宿主、订阅集成或正式安全发行，CEF上游风险仍在 |

## 核心回归证据摘要

- **B141**：自制 MV3 的实际 Popup document/context、worker 与 storage 在官方 Chromium 原生入口验证；独立 Sidebar 容器并非伪造第三方账户。Side Panel 没有获得真实宿主验收。
- **B142 崩溃**：2027-01-01 16:15 本机系统诊断报告确认实际 build 142 的主线程 EXC_BAD_ACCESS/SIGSEGV；调用栈经过 Chromium 与 AppKit AX PerformAction。源代码显示原按钮回调同步销毁所属 overlay，强烈支持生命周期根因；没有把这一推断包装成精确符号级 Chromium 定位。
- **B143/B144 Return**：隔离应用自身的原生 NSWindow 鼠标事件（非外部全局鼠标）与真实 AXPress 两轮都完成，返回同一真实 Browser 与原工具栏对象，overlay 关闭，进程退出码0。文件夹二次确认通过原侧栏命令链，先保留、后删除文件夹且保留网页。新标签真实 Browser 两个，当前可见壳窗一个；切回和关闭通过。应用底层仍使用每标签独立窗口承载并隐藏其它标签，不宣称同一个 NSWindow。
- **B144 crash-only session**：独立合成三标签（两个普通、一个无痕），只生成两个普通标签的 0600 快照，去查询/片段及识别的敏感页面，不写入无痕、账号凭证或 AI 订阅状态。只强制终止测试进程。重启同一隔离资料实际恢复两个同文件夹普通标签，当前可见壳窗1、游离 Chromium 标题窗口0，正常退出快照不存在；关闭本地历史时不生成快照。此前版本既有 CEF 原生 Sessions 未读取/删除，不保证旧会话自动迁移。
- 普通签名候选 B144 的正常构建与独立 fixture 输入清单完全相同；12个 Mach-O 严格签名验证通过，11个有独立参照的二进制段对应校验通过。Reader XPC 的签名与 entitlement 证明不替代完整运行态安全复审。

- **W003 Windows**：官方 CEF 156 SDK 哈希及沙箱 x64 编译、PE/DLL 版本 1.0.142.3、原生 HWND/AX、本地 renderer/GPU 进程权限检查有实际证据；首次崩溃后启动仍出现游离 Chromium 窗口，运行回归未完成。无签名、未进行真账号测试、未公开分发。此条为独立 Windows 运行验证负责人提供的状态摘要。

- **B145**：两轮隔离测试通过实际地址栏 CEF 右键原生菜单模型和明确选择命令；普通 Paste 仍存在。合成 localhost URL 实际导航，合成搜索配置验证解析后拦截外发。未读取真实剪贴板。
- **B146**：合成 B145 快照→B146 真实升级重启，普通标签及分组复原；正常退出再次重启不清除工作区。关闭历史与清除浏览清单不删除已保留的工作区，移动组/删组保留页面/明确关页/新标签均实际验证通过。未选择恢复页面时目标测试站点请求 0，选择仅产生该目标页及 favicon 请求；Chromium 默认后台通信仍出现。个人安装升级和本地恢复另经用户授权完成，真实第三方账户不在测试范围。

- **B147**：最终 fixture 的五语实际页面/原生菜单、设置地址、新旧受信任地址精确兼容、AI/Reader相关窗口验证通过；缩略态原生登记区域在四段高度均可拖背景，所有五个实际控件中心及网页排除，合成拖入/拖出均通过。B146普通同组标签及合成持久 HttpOnly Cookie 在 B147 复原且服务端实际收到原Cookie；未选目标页0请求，历史/清单清理不破坏工作区。严格签名及只读挂载验证，正常与fixture输入清单逐字节一致。真人物理拖动与真实账号仍未验收。

- **B148**：从实际合格 B147 私人候选仅更新包的构建元数据至148，12/12 Mach-O 全部同原 Apple Development 证书重新严格验签，代码／数据段、链接库、非代码资源与 Reader XPC entitlement 全部一致。已知私密文件名模式扫描0，第三方许可证不变；实际只读挂载验证 app 名、构建及 Applications 链接。没有宣称独立完整运行回归或正式发行验收。

- **B149**：独立实际原生按钮、合成双语 DOM 原文/译文、恢复、滚动/重载/导航、未授权与受保护/无痕/内部拒绝均通过；无自动正文调用。真实 Chromium 管理注册表取回合成已装 MV3，普通真实 content script 执行，隐藏查询不出现游离窗，托盘点击仅原生实际详情并直达设置；切换多标签/无痕拒绝通过。任意 popup/action 不支持，非全插件兼容。最终 fixture 与正常签名输入清单相同，签名及只读挂载核验。

## 关键制品摘要（仅证据，不提供制品）

| 私人构建 | 包格式 | 字节数 | SHA-256 |
|---|---|---:|---|
| B141 | ARM64 DMG | 173650822 | `4c3367005bb7e9194cafcfa48ef100c4fbb4d9ada1c8a95c8c3a705a8b895442` |
| B142 | ARM64 DMG | 173652649 | `1f5fd9afa997e38d9e059ef58da7df807523d650a9aeaf2d322e1752336d739d` |
| B144 | ARM64 DMG | 173656676 | `111944bbeef222d97538ff778f547bb34460b20d904b6a82ed280a8d67bd05b1` |
| B145 | ARM64 DMG | 173571752 | `065d2e6e6ac4e0f80ec89683872d0831d1f9455f19a019c772d05be7a670e0ca` |
| B146 | ARM64 DMG | 173572438 | `331648a35e2959f2e5904959f75d87fa7528d51c00714af95c4873afa44cbe28` |
| B147 | ARM64 DMG | 173578509 | `52a9c0138c99c7c8cd54fe0b5a3c4c4e63bc37700f00b548fa2d79306c6bf156` |
| B148 | ARM64 DMG | 173577884 | `a1bf383b43f85a73a848a6ec9c15b4c623e9e4ce9884e050f74a88138c536345` |
| B149 | ARM64 DMG | 173582327 | `61b60d3286729f22e94c0c5dd05e55150164969e8c4ee543d36d862dc50f0a62` |
| W002 | 私有源码 ZIP，仅内部核验，不附文件 | 164058 | `7935b5077cf2728968e3e0df01f94c56580dde7bd9f77a5aaf72a59b750ed19b` |

| W004 | 私有源码归档（仅摘要） | 未独立确认 | `85db9490c7bf5f8fa6eadbce5807baaca745ebc6a3c83beb7a1a9a234abc5381` |
| W004 | 原生 DLL（仅摘要） | 未独立确认 | `650685c7db0c3a9d9c6658573f701b6ed38955e0e6dd55e6a90cea575e3ce0a1` |

| W005 | 独立测试日志（仅摘要） | 未独立确认 | `2d136e52c9664417c5a55ee17e8768e439162cf5ca273a0ebe8e9a72147e7ef1` |
| W006 | 原生 DLL（仅摘要） | 未独立确认 | `d2d0baa0e196188effe4561dffa8500c879208a0f4a2bb0d35e10010fc0af195` |
| W006 | 独立运行日志（仅摘要） | 未独立确认 | `de85f368a7637e31908cab50e24907f467f890cf6ee8b8836c424d64b8d3654d` |
| W007 | 私有源码归档（仅摘要） | 162536 | `e69bee2286787756869ca7346c24881be1c21ae224b11c2a360814b8f23e695d` |
| W007 | 原生 DLL（仅摘要） | 未独立确认 | `6fd1ac54a95843fae14c0660385bd45311b816f2e9ae7c6436fef23c468d1af7` |
| W007 | 独立运行日志（仅摘要） | 未独立确认 | `1cdddc27328218b29bc15b1228f3281216faa12090580d8c2e093bc4c7af3b87` |
| W007 | 独立报告（仅摘要） | 未独立确认 | `14ba87c882ea4675caf2aaadf7419bcc80eefb6c52a047ea5a6d3b460a381018` |
| iOS B8 | ARM64 IPA | 176900 | `03b24f1d2a9bea6c3c17d1024a81648f0d12b0fbf83db8f6388fa7c1d81198f6` |

| W008 | x64 normal DLL（仅摘要） | 未独立确认 | `6f2abcf2a2162dcb57c82ea6d728fb078c207f00ec3206fdf37a7e889871c10a` |
| W008 | 独立候选ZIP（仅摘要） | 未独立确认 | `6d46c741f5566064a9de2f3d703b1bb07557002d0b032440bc21380960e37a07` |
| W009 | x64 normal DLL（仅摘要） | 未独立确认 | `869ee3057dfa21c8bcaf513ddf38281935e39f79add021984d9fe046349ad11d` |

其他版本的原始档案有各自元数据及材料，但在本文件没有追溯到可靠安装包摘要时不补造。摘要不代表公开授权、安全许可、完整 SBOM 或可重复构建证明。

## 公开发行状态

所有版本均没有在本档案中提供正式公开发行验收。桌面基线 CEF 156.0.35 / Chromium 156.0.8078.149 的后续安全修补仍未达到当时已知官方修复基线。参考：
- CEF 官方构建索引：https://cef-builds.spotifycdn.com/index.json
- CEF 官方支持分支：https://chromiumembedded.github.io/cef/branches_and_building.html
- Chrome 官方安全更新：https://chromereleases.googleblog.com/2026/12/ （2026-12-17 Extended Stable Update）

须另完成内核升级与隔离复测、完整隐私安全/依赖审查、签名公证及独立复审，再讨论发行。私人 Git 历史档案不改变这些门槛。
