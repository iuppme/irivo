# irivo — 历史版本沿革 / Changelog

归档日期：2027-01-02（UTC+08:00）。

本文件追溯原型、桌面测试修订、个人预览、独立安全候选与移植试验，不是正式发行公告，也不包含源码、安装包、账户资料、签名私钥或原始运行日志。**归档记录日期不是历史 Git 提交日期**：本仓库首次归档时间据 Git 实际记录，历史日期来自当时的构建及测试材料，不伪造/backdate 提交。

## 状态用语

- **Prototype / Engine demo / Signed desktop preview**：开发原型或测试启动器，早期“稳定”仅指个人开发基线，不是公开发行。
- **Signed personal preview / Signed private DMG**：个人开发身份签名的成品或安装包；签名/只读挂载校验不等于苹果公证、完整安全验收或公开分发许可。
- **Isolated fixture / candidate**：独立合成测试构建，测试范围限定，未安装用户日常版本。
- **Native Windows fixture / regression ongoing**：Windows x64 原生编译和初步启动有直接证据；独立运行回归仍在进行，不代表可安装发行或功能全验收。
- **Source-only fixture port**：源码准备或宿主语法验证，不能当作 Windows 已编译可安装产品。
- 时间、版本号、功能迁移分别依据归档元数据、独立变更记录、源差分和合成测试；只在可核对时才给出单轮改动。没有直接逐轮证据的地方明确注明。


## macOS：0.0.x 原型与引擎

| 版本／构建 | 日期 | 状态 | 主要变更与证据 | 未验收／边界 |
|---|---|---|---|---|
| 0.0.1 / 1 | 2026-12-31 | Prototype | SwiftUI/AppKit 原生外壳、可移动 AI 卡片原型、毛玻璃、左栏/文件夹与浏览视图插槽；独立面板拖动实验。〔E01〕 | 仅为原型；浏览内核尚为占位，不代表浏览器产品已可用。 |
| 0.0.2 / 1 | 2026-12-31 | Engine demo | CEF ARM64 原生引擎/Views 接入阶段，保留沙箱架构。〔E01 E02〕 | 0.0.2 的独立功能差分记录不全；该版本归档元数据确证。 |
| 0.0.3 / 1 | 2026-12-31 | Engine demo | 真实多标签阶段；独立浏览视图、侧栏激活与关闭复验。第一次标签 smoke 失败，后续通过。〔E02〕 | 版本关联来自归档顺序与阶段日志，而非独立发行说明。 |
| 0.0.4 / 1 | 2026-12-31 | Engine demo | 网页无外边框、快捷网页添加/保存与网站图标的早期试验。〔E02〕 | 试验数据；历史快捷页功能之后取消。 |
| 0.0.5 / 5 | 2026-12-31 | Engine demo | UI/玻璃视觉打磨；无边框及标签切换隔离回归。〔E02〕 | 独立设计差分未完整归档。 |
| 0.0.6 / 6 | 2026-12-31 | Engine experiment | AppKit 原生毛玻璃侧栏实验；验证原生视图挂接。〔E02〕 | 实验路径，不表示最终界面采用。 |
| 0.0.7 / 7 | 2026-12-31 | Engine experiment | 无边框、原生玻璃和独立浮窗继续迭代；后续 popup 专项基线。〔E02〕 | 精确单项差分未找到，不推定完整能力。 |
| 0.0.8 / 8 | 2026-12-31 | Engine demo | 保留正常 Chromium 弹窗并将部分用户触发的网页新标签纳入自家侧栏；合成 popup 已实际收纳。〔E02〕 | 仅限已列证据范围 |
| 0.0.9 / 9 / 10 | 2026-12-31 | Signed demo | 主页快捷入口编辑、重排、历史/恢复等阶段；稳定开发签名复测。归档中同版本含 build 9 和 10。〔E02〕 | 两个 build 的逐项差分不完整。 |
| 0.0.10 / 11 | 2026-12-31 | Signed demo | 底部 dock 工具导航调整；独立侧栏/标签布局继续打磨。〔E02〕 | 归档 dock 专项与版本顺序关联；未找到逐项发行说明。 |
| 0.0.11 / 12 | 2026-12-31 | Signed demo | 通知及相关玻璃交互阶段：本地合成通知实际显示，Service Worker 与 PushManager 可见；窗体拖动/样式优化。〔E02〕 | 远程 Web Push 不等于本地通知测试通过。 |
| 0.0.12 / 13 | 2026-12-31 | Signed demo | AI 独立卡片专项；实现方向为可脱离主窗并保持自主选择。〔E02〕 | 阶段目录证据；未声称真实供应商或官方订阅集成。 |
| 0.0.13 / 14 | 2026-12-31 | Signed demo | 珍珠色磨砂玻璃、视觉层次迭代。〔E02〕 | 阶段目录证据，精确视觉差分缺失。 |
| 0.0.14 / 15 | 2026-12-31 | Signed demo | AI 卡片边缘拖动/定位专项。〔E02〕 | 阶段目录证据，具体边界尚未完整归档。 |
| 0.0.15 / 16 | 2026-12-31 | Signed demo | 焦点与原生工具交互专项。〔E02〕 | 阶段目录证据，独立发行说明缺失。 |
| 0.0.16 / 17 | 2026-12-31 | Signed demo | 提示气泡与界面细节专项。〔E02〕 | 阶段目录证据，独立发行说明缺失。 |
| 0.0.17 / 18 | 2026-12-31 | Signed demo baseline | 统一标签及浏览器壳版本；0.0.17 被保留作为独立 1.0 开发时的历史基线。〔E02 E03〕 | 归档签名 launcher 元数据确认；不是公证正式发行版。 |

## macOS：1.0 Test（r1–r31 / B100–B130）

| 版本／构建 | 日期 | 状态 | 主要变更与证据 | 未验收／边界 |
|---|---|---|---|---|
| 1.0 Test r1 / B100 | 2026-12-31 | Signed desktop preview | 独立 1.0 桌面 Test 启动器/内核的首个留档；保留 0.0.17 基线。累计设计包含 CEF、书签、历史、API 卡片、设置及原生下载。〔E03 E04〕 | 累计进度文档不能证明每项从 B100 当天首次加入。 |
| 1.0 Test r2 / B101 | 2026-12-31 | Signed desktop preview | 独立桌面候选第二轮构建保留；继续 1.0 功能集与交互迭代。〔E03 E04〕 | 未找到逐项独立变更说明。 |
| 1.0 Test r3 / B102 | 2026-12-31 | Signed desktop preview | 折叠栏、文件夹/标签工作区开始第三至五轮集中验证。〔E03 E04〕 | r3–r5 共同记录，不能确认每项精确落在哪一版。 |
| 1.0 Test r4 / B103 | 2026-12-31 | Signed desktop preview | 延续 r3–r5 工作区、阅读、设置/清理集中迭代。〔E03 E04〕 | 分阶段归档确认，单轮差分不完整。 |
| 1.0 Test r5 / B104 | 2026-12-31 | Signed desktop preview | 集中功能基线：紧凑栏、文件夹拖放/排序/折叠、网站图标及本地文件夹标识、网页阅读模式、历史清理/恢复默认设置；合成回归。〔E03 E04〕 | 跨会话标签恢复当时未验收；完整下载安全验收待做。 |
| 1.0 Test r6 / B105 | 2026-12-31 | Signed desktop preview | 书脊式紧凑轨、淡线层级、网站自有 favicon；设置按钮单行自适应、关于品牌释义；合成 favicon/布局测试。〔E03 E04〕 | 当时品牌原画尚未转为系统图标。 |
| 1.0 Test r7 / B106 | 2026-12-31 | Signed desktop preview | 地址栏书本按钮移到收藏星左侧、底部五枚工具对齐；仍为已验证网页阅读模式。〔E03 E04〕 | 独立文件阅读器和更复杂文件格式尚待下一阶段。 |
| 1.0 Test r8 / B107 | 2026-12-31 | Signed desktop preview | PDF/TXT 独立阅读窗，本地及显式 HTTPS 读文件；双语翻译服务/语言选择和本地模拟 API；字体、组合键、壁纸/快捷入口、工作区视觉合并；多项合成回归。〔E03 E04〕 | EPUB 暂缓；真实 Apple 翻译语言包、Finder 手动拖入、真实 API/账号未验收。 |
| 1.0 Test r9 / B108 | 2026-12-31 | Signed desktop preview | 品牌原图 ICNS 处理、整条低饱和色带构成文件夹，展开与缩略图形协调；编译/签名验证。〔E03 E04〕 | 视觉用户验收另计。 |
| 1.0 Test r10 / B109 | 2026-12-31 | Signed desktop preview | 整条文件夹磨砂玻璃；取消自定义文件夹换图入口但原数据保留；统一透明渐层。〔E03 E04〕 | 视觉实机验收待定。 |
| 1.0 Test r11 / B110 | 2026-12-31 | Signed desktop preview | 紧凑态中心轴、层级细线和扁平选中，去厚重背景；隔离对齐/层级/favicon 通过。〔E03 E04〕 | 仅限已列证据范围 |
| 1.0 Test r12 / B111 | 2026-12-31 | Signed desktop preview | 紧凑文件夹/网站图标放大，统一选中细线；修复 favicon 候选及同源回退/版本参数限制，5项策略测试。〔E03 E04〕 | 真实站点登录体验未验收；不使用第三方 favicon 查询服务。 |
| 1.0 Test r13 / B112 | 2026-12-31 | Signed desktop preview | 文件夹统一为中性低饱和烟灰系，展开/缩略同调色板。〔E03 E04〕 | 仅视觉调整。 |
| 1.0 Test r14 / B113 | 2026-12-31 | Signed desktop preview | 统一柔光磨砂、图标大小、语言适配；网页阅读与独立阅读器入口分离；持久化翻译默认设置；原生 API 管理器逐条显示与删除确认；合成布局及模拟接口管理通过。〔E03 E04〕 | 真实 API、真实密钥删除未验收。 |
| 1.0 Test r15 / B114 | 2026-12-31 | Signed desktop preview | 阅读器窗口精简/主题同步、favicon 光学校正、约205ms侧栏动画、紧凑栏鼠标拖入拖出文件夹；隔离 CEF 布局与指针事件测试。〔E03 E04〕 | 物理鼠标拖拽和实站图标实际观感另计。 |
| 1.0 Test r16 / B115 | 2026-12-31 | Signed desktop preview | 紧凑文件夹成员数字嵌入居中，取消外圈 badge；承继 r15 逻辑。〔E03 E04〕 | 仅限已列证据范围 |
| 1.0 Test r17 / B116 | 2026-12-31 | Signed desktop preview | 紧凑顶部阅读、翻译、收起键同尺寸统一笔画；折叠键居右。〔E03 E04〕 | 仅限已列证据范围 |
| 1.0 Test r18 / B117 | 2026-12-31 | Signed desktop preview | 翻译入口改为网页边缘独立原生纵向胶囊；明确触发、页面授权、可取消恢复；合成流程/DOM/无 Cookie 通过。〔E03 E04〕 | 不表示真实服务或语言包完成。 |
| 1.0 Test r19 / B118 | 2026-12-31 | Signed desktop preview | 优先高清 favicon、保守浅边背景裁切而保留彩色比例；合成光学测试与拖放复验。〔E03 E04〕 | 仅限已列证据范围 |
| 1.0 Test r20 / B119 | 2026-12-31 | Signed desktop preview | 纵向翻译胶囊统一珠白柔光、调整宽高与右距，去重阴影与不一致字体；隔离模拟 API/恢复通过。〔E03 E04〕 | 仅限已列证据范围 |
| 1.0 Test r21 / B120 | 2026-12-31 | Signed desktop preview | 已打开文档的 head 图标元数据有限读取、内存缓存和文档世代防迟到回调；搜索引擎同源 favicon 回退专项。〔E03 E04〕 | 实际 Google 登录场景未验收。 |
| 1.0 Test r22 / B121 | 2026-12-31 | Signed desktop preview | 翻译胶囊横放右下角、小型原/译滑块；取消翻译段数显示；隔离回归发现请求编号冲突。〔E03 E04〕 | 此轮不是完整修复验收。 |
| 1.0 Test r23 / B122 | 2026-12-31 | Signed desktop preview | CEF 实际分配请求 ID、观察器及时结束及准备超时保护；阅读/选区同机制修正；隔离原文/翻译/恢复通过。〔E03 E04〕 | 仅限已列证据范围 |
| 1.0 Test r24 / B123 | 2026-12-31 | Signed desktop preview | 公开脚注/页脚说明漏译修复，正文提取预算和分批并发、控件/导航/敏感区域排除；合成公开脚注与原文恢复通过。〔E03 E04〕 | 真实服务和真实公开网站的完整视觉回归仍待验收。 |
| 1.0 Test r25 / B124 | 2026-12-31 | Signed desktop preview | 25种翻译样式与实时预览；地址栏系统分享；独立临时私密浏览上下文，Cookie/Storage/历史/关窗隔离及普通会话重启模拟测试。〔E03 E04〕 | 私密不等于匿名；无痕下载、密码管理器及系统痕迹未完整验证。 |
| 1.0 Test r26 / B125 | 2026-12-31 | Signed desktop preview | 批准的日/夜机械虹膜图标，生成透明画布 ICNS；实际隔离运行时深色图标载入。〔E03 E04〕 | Finder 刷新及动态切换视觉验收未完成。 |
| 1.0 Test r27 / B126 | 2026-12-31 | Signed desktop preview | 取消独立三点按键，保留底部扩展入口；五工具及分享/隐私入口隔离测试。〔E03 E04〕 | Finder 图标外观待验收。 |
| 1.0 Test r28 / B127 | 2026-12-31 | Signed desktop preview | 原生日夜图标采用 Apple Icon Composer 资源，实际编译 Assets.car + fallback ICNS、核对 Aqua/DarkAqua 层；签名候选。〔E03 E04〕 | 未改系统外观设置，实际 Finder 动态刷新仍待验收。 |
| 1.0 Test r29 / B128 | 2026-12-31 | Signed desktop preview | 私密标签烟灰紫视觉区别、普通/隐私眼睛状态及统一品牌；隔离上下文/无历史/普通会话保留回归。〔E03 E04〕 | 仅限已列证据范围 |
| 1.0 Test r30 / B129 | 2026-12-31 | Signed desktop preview | WebAuthn/跨设备 passkey 原生扫码探索；本机本地页面测试日志存在。〔E03 E04〕 | 独立通过结论于 B130 才记录，B129 不宣称真实扫码成功。 |
| 1.0 Test r31 / B130 | 2026-12-31 | Signed desktop preview | 实际 Chromium 原生跨设备 Passkey 二维码、取消流程及能力探针；增加 Bluetooth 权限用途说明；宣传素材内部审阅。〔E03 E04 E05〕 | Apple 系统通行密钥授权缺失；真实 iPhone 扫码认证未完成。 |

## macOS：个人预览与安全整改（B131–B144）

| 版本／构建 | 日期 | 状态 | 主要变更与证据 | 未验收／边界 |
|---|---|---|---|---|
| 1.0 Personal Preview / B131 | 2026-12-31 | Signed private DMG | 首个独立可安装的自包含 CEF 应用，脱离旧 launcher；独立 profile/Keychain、路径脱敏与便携测试；只读挂载校验及 Applications 快捷入口。〔E03 E05〕 | 仅私人 Apple Silicon 预览；非 Developer ID、无公证、公开分发与完整许可审查未通过。 |
| 1.0 Personal Preview / B132 | 2026-12-31 | Signed private DMG | 修复安装资料路径含空格导致 URL 编码不一致、设置/首页命令被原守卫拒绝；隔离含空格路径验证中英切换及保留设置。〔E03 E05〕 | 仅限已列证据范围 |
| 1.0 Personal Preview / B133 | 2027-01-01 | Signed personal preview + security audit | 新增非 DRM 流式 EPUB 2/3 原生解析与合成边界测试；PDF/TXT 保留；本机受信测试页才允许 UA 兼容预览，离开则阻止；新版安全隐私审计识别内核 P0、内部页与扩展边界、凭据授权、供应链等问题。〔E03 E05 E06〕 | 不支持完整指纹伪装、固定布局/DRM EPUB；未通过公开发行验收。 |
| 1.0 Security candidate / B134 | 2027-01-01 | Isolated security build | 生产与 fixture 启动路径分离、参数白名单、沙箱强制；自有设置迁入独立信任域、明确真实手势；AI/翻译目的地绑定和用户确认边界；清理行为准确披露；快捷入口/壁纸停用，纯净首页；fresh helper、签名前路径扫描和哈希清单。〔E06 E07〕 | B134 与 B134r2 私有隔离构建、ad hoc 签名与静态检查确证；上游内核 P0 未修，全面运行态/公开签名均未通过。 |
| 1.0 Interaction candidate / B135 | 2027-01-01 | Isolated production-policy build | 扩展入口为原生托盘及扩展管理入口；快捷键改为显式键盘组合捕获、冲突和系统保留键防护，不截取裸键与编辑字段；独立 policy 测试和清洁构建。〔E07〕 | 没有宣称 Chrome 扩展全生态或外部服务已验收。 |
| 1.0 Localization candidate / B136 | 2027-01-01 | Isolated fixture | 加入法语、西语、繁体中文，与英/简中形成同代码五语言；C++/Swift 共享词表、语言门控及界面静态检查；静态配对400项及初始侧栏66项覆盖。〔E07〕 | 仅隔离 fixture 预览门控，系统菜单、Chromium 原生页及完整 GUI 未通过全量验收。 |
| 1.0 Reader candidate / B137 | 2027-01-01 | Isolated fixture | PDF/EPUB 向独立 Reader XPC 解析服务移出；服务独立沙箱 entitlement、Hardened Runtime、宿主身份校验及源码/签名追溯；保留 TXT，远程读取安全暂缓。〔E07〕 | 组件静态、签名和集成 fixture 证据；完整恶意文档/运行安全仍需独立审计。 |
| 1.0 Personal Preview / B138 | 2027-01-01 | Signed personal preview | 自有设置单独清理访问、最近关闭、结束下载列表、普通 Cookie、HTTP cache；异步完成才提示，不声称拭除全部原生记录。个人版打开五语言顺序英法西繁简，纯净主页保留，Reader XPC 路径保留；清洁正常+fixture 签名。〔E07 E08〕 | 普通用户版未完成正式安全审计及公证；五语言原生系统/内核菜单仍待验收。 |
| 1.0 Personal Preview / B139 | 2027-01-01 | Signed personal preview | 修复 CEF 单实例 relaunch 多建默认 Chromium 窗：基线同 profile 二次启动可见窗1→2，修复1→1且 handled=true；活动标签重开；折叠区空白边/底部 native AppKit 真实鼠标拖动补救及实际坐标边界。〔E08〕 | 正常认证/支付/独立弹窗不一律关闭；全物理交互与跨场景回归仍有边界。 |
| 1.0 Personal Preview / B140 | 2027-01-01 | Signed personal preview | 新增活动网页真实 CEF 缩放比例、−/+、100%复位，位于新标签/文件夹行右侧；缩略栏隐藏，不缩放侧栏及应用内部设置。〔E08〕 | 版本源差分及签名清洁构建确证；不在本文声称全量比例 GUI/跨站性能验收。 |
| 1.0 Personal Preview / B141 | 2027-01-01 | Signed private DMG | CEF 原生扩展工具栏通过同页 overlay 承载：订阅扩展只能原生用户点按、停靠页内；API/本地卡片仍可脱离；自制 MV3 Popup 真正上下文、worker/存储与复开验证。〔E09〕 | 真实第三方 AI 账户未验收，Side Panel 不通过，任意 Popup 尺寸不保证完全页内。 |
| 1.0 Personal Preview / B142 | 2027-01-01 | Signed private DMG | 关于与设置页直接读取实际运行包中的版本号；DMG 卷名区分 B142，恢复 Applications 拖装快捷入口；12个 Mach-O 严格验签/只读挂载验证。〔E09〕 | 随后 B142 真实崩溃报告确认，见 B143/B144。 |
| 1.0 Regression candidate / B143 | 2027-01-01 | Isolated fixture only | 修复原生返回卡片按钮同步销毁所属控件的生命周期问题（延迟到 UI task 并校验对象）；同侧栏文件夹二次确认保留网页；新标签仅显示活动壳窗。隔离 AppKit 鼠标事件/AX 两轮、文件夹/标签回归 exit0。〔E10〕 | 没有独立 B143 正常发行包；合并至 B144。文件夹测试不是物理鼠标或真实用户文件夹。 |
| 1.0 Personal Preview / B144 | 2027-01-01 | Signed private DMG | 承继 B143；新增仅在本地历史开启时的普通标签崩溃快照，去 URL 查询/片段并排除已识别验证页，无痕/AI/账户凭证不写入。隔离三标签强制结束后恢复两个普通同文件夹标签、可见壳窗1、游离 Chromium 0；正常退出快照消失，历史关闭不生成；所有 B143 回归通过。稳定侧栏菜单避免普通图标/标题更新重建。〔E10〕 | B142 既有崩溃会话无壳快照，不保证自动迁移；现有 Chromium Sessions 未读取/删除。独立签名 DMG 核验，未公证公开发行。 |

| 1.0 Personal Preview / B145 | 2027-01-01 | Signed private DMG | 地址栏原生右键“粘贴并前往”仅限活动可信本地地址框、显式选择才读纯文本；五语菜单，隔离剪贴板两轮实际入口通过；合成网址已导航、合成搜索解析通过且未外发。新标签/文件夹回归通过。〔E14〕 | 普通系统剪贴板内容未参与；非地址区域物理点选未验收。随后发现正常退出或升级时工作区页丢失。 |
| 1.0 Personal Preview / B146 | 2027-01-01 | Signed private DMG / workspace recovery | 修复普通工作区在退出/升级时丢失；普通标签及组顺序独立于历史记录设置持久保存，退出前冻结快照，无痕排除，URL去查询/片段并过滤已识别敏感路径。延迟加载，只有选择时访问保存站点。隔离升级、正常重启、历史关闭/清理、移动/删除组保留页面、显式关闭、新标签、合成目标站点请求验证通过。〔E15〕 | 继承内核后台联网仍有证据，不等于无外联。旧工作区恢复仅按保留证据，实际站点的会话状态未验收；当前个人预览非公开发行。 |

| 1.0 Personal Preview / B147 | 2027-01-01 | Signed private DMG / isolated regression pass | 统一产品界面、五语设置/侧栏、原生菜单、AI与本地阅读器相关窗口及安装应用名称；地址栏 irivo://settings 真实显示并安全进入受信任内部设置。缩略侧栏扩大可移动窗口的非交互背景，四段高度与实际控件排除、文件夹拖入拖出隔离测试通过。B146→B147 合成普通分组/标签/持久 HttpOnly Cookie 真实迁移，未选页面保持延迟加载。〔E18〕 | 真人物理拖动与真实第三方账号未验收；个人 Apple Development 严格签名而非 Developer ID/公证，CEF 上游修补缺口仍存在；未宣称全部第三方扩展兼容。 |

| 1.0 Personal Preview / B148 | 2027-01-01 | Signed private DMG / metadata-only increment | 构建号提升为148，实际应用名 irivo、版本1.0；已验证的 B147 应用只调整真实运行包构建元数据，12/12原证书重签，全部 Mach-O 代码／数据段和链接库哈希、非代码资源与软链接、Reader XPC 沙箱权限保持一致。实际只读挂载并核验签名、应用版本和 Applications 链接。〔E19〕 | 不新增功能，不等同独立全量运行回归；未经正式公开发行验收，非 Developer ID、未公证，上游 CEF 安全修补缺口未解除。 |

| 1.0 Personal Preview / B149 | 2027-01-01 | Signed public experimental DMG / maintenance install verified | 修复普通网页翻译胶囊在主文档回调顺序、缓存及 App 激活下的显示；真实原生按钮触发合成mock、双语DOM、原文恢复、滚动重载导航均通过；敏感/内部/无痕隐藏，未开启不扫描/请求正文。扩展入口改为自有托盘，实际 Chromium 管理器真实注册扩展元数据；合成MV3真实加载、普通网页 content script 通过、真实详情/设置/标签切换/无痕控制通过且不露整条原生工具栏。 本机构建147已正常退出，备份原应用及完整383个资料文件；149已实际安装并启动，标签、分组、历史、设置、快捷记录五份JSON逐字节一致，383个资料文件数量不变。公开实验预览的GitHub release资产SHA与本地签名包一致，匿名资产列表可见；此前B148安装包已撤下，仅保留沿革。〔E21；E22〕 | 未支持任意扩展原生 action/popup 的独立执行；每项为实际管理详情入口，普通 content-script 有证据但不代表全部插件/订阅AI兼容。翻译使用合成mock，未验证真实第三方账户/模型。Apple Development 非 Developer ID/公证；CEF 上游安全缺口仍存，未作正式公开发行验收。 本次公开仅为实验预览，不等同正式安全发行。 |

| 1.0 Personal Preview / 150 | 2027-01-01 | Signed private DMG / installed; user-reported critical workspace regression | 原生粘贴并前往地址栏10/10；同源favicon及普通工作区缓存、懒恢复零目标请求；白色承载画布保留网站自身色彩；缩略侧栏24标签布局、自动滚动、拖放；五语移除内核恢复设置；官方商店原生权限确认、真实低权限扩展安装、卸载通过。签名DMG与实际本机升级完成。〔E24 E25〕 | 实际升级后用户报告全部工作区标签未恢复；已从受授权备份恢复，根因修复进行中。暂不公开B150。实体滚轮未验证，安装扩展偶有内核新标签窗；官方CEF H.264/AAC不支持，上游安全和公证不满足。 |

| 1.0 Workspace reliability candidate / 151 | 2027-01-01 | Isolated native fixture / integrated follow-up pending | 旧schema迁移和最后有效工作区保留；启动/导航瞬态不写空，普通窗口异常销毁不清空；显式关闭最后标签才写空标记。单次真实原生Quit菜单与红色关闭键均10页正常退出并重启10/10；真实beforeunload取消和恢复、重新退出均通过；合成崩溃重启3/3。〔E29〕 | 未独立正式打包、未覆盖B150；崩溃恢复仍有1次/favicon.ico请求，不可宣称完全零联网；尚需最终合并与正常候选验收。 |

| 1.0 Personal Preview / 152 | 2027-01-01 | Signed public experimental pre-release / maintenance install verified | B151工作区保护累计回归、10页单次正常退出及重启、提示取消、主备恢复、显式空防复活；真实跨标签最大化/恢复/系统全屏；深浅网页自动侧栏、透明及无痕回退；声明图标同源限定参数PNG、恶意CRC和重定向拒绝；真实维护升级前8普通标签与升级后三次8/8分组顺序一致，其他根资料不变。〔E31〕 | Apple Development非Developer ID、未公证；上游CEF安全修补缺口及H.264/AAC/HEVC能力缺失，实际用户报告官网扩展安装失败或出现独立Chromium窗口，原因继续调查，崩溃重启1 favicon请求；实体滚轮及真实站点完整兼容未验收。公开资产已匿名读取并与本地SHA一致，非正式发行。 |

| 1.0 Personal Preview / 153 | 2027-01-01 | Signed private candidate / registry feedback fixture verified | 真实Chromium扩展登记反馈：原生下载结束仅为待确认，匹配真实自制MV3登记ID才提示成功；缺失三次后未确认，取消不误报，整条原生工具栏保持隐藏。官网路由17/17，实际128KiB普通下载、明确链接导出、敏感链不持久化通过。追加真实DNR合成MV3拦截11/11，扩展自身角标7→2，单插件角标未能接入托盘。正常私有DMG签名及12/12可执行文件校验。〔E32〕 | 未安装、未公开；真实官方商店未重新安装，原生安装通知仍可能打开独立Chromium窗口，任意扩展popup/side panel不支持。上游安全缺口、非Developer ID、未公证、实际媒体网站兼容仍未解除。 |

| 1.0 Personal Preview / 154 | 2027-01-01 | Signed private media compatibility candidate / integrated fixture pass | 独立系统WebKit兼容播放窗口，仅符合严格规则的普通B站/YouTube公开视频地址显示一次点击入口；25/25原生URL策略、真实CEF侧栏点击和独立WebKit MSE原创静音H.264/AAC分片10/10集成测试通过，可信播放手势、结束无错误、原CEF标签未变、合成Cookie双向隔离、关闭重开临时会话、无痕按钮隐藏。正常私有DMG签名、12/12可执行文件、CRC验核。〔E33〕 | 用户自行安装后报告实际B站入口缺失、原网页不能播放，并反馈黑白闪跳；此次未公开且暂停发布。真实站点/账号/可见流畅度未验证。独立原生WebKit测试12/12帧，隐藏集成测试仅3个呈现回调，不是帧率结论；不改CEF核心、不复制凭证，不代表HDR/DRM或全部网站兼容。上游安全修补缺口、非Developer ID及未公证仍存在。 |

| 1.0 Personal Preview / 155 | 2027-01-01 | Signed private B155 / local regression passed / actual website failure | 兼容播放入口改为地址栏下清晰文字按钮；严格公开视频URL规范化，仅由已验证主机和公开视频ID构建干净地址，保留有限合法p/t并剥离追踪及未知参数，41/41原生策略通过。实际合成tracking原页点击均只请求清理后的地址，H.264/AAC双轨可信手势真实播完。侧栏、背板固定白色，主CEF普通和私密网页原生浅色偏好，网站固有深色CSS保持；17/17合并实际fixture通过。正常私有DMG签名及完整性校验。 追加同一实际内核本地身份模式8/8与41种媒体能力探测；默认真实Chrome/Chromium156身份，仅localhost身份配置测试。〔E34〕 | 用户自行安装后，真实B站普通视频兼容入口可见但独立窗口不保留登录、仅有声音且画面不动；直播提示浏览器版本偏低。用户明确拒绝该播放体验，暂停公开发行；YouTube未完成验收。实际检测H.264/H.265/AAC/杜比能力不支持，WebM VP8/VP9/AV1与Opus等仅能力检测通过，不代表实际站点播放。上游CEF安全修补缺口、非Developer ID、未公证仍存在。 |

| 1.0 Personal Preview / 156 | 2027-01-01 | Independent media research only / CEF integration stopped | 独立原生AV视频渲染测试：原创静音MP4与回环HLS均72帧解码及72种真实视图像素采样，时间轴/resize/滚动/seek及评论位置验证。独立WebKit同窗网页原型13/13：实际48帧变化、5张不同快照、合成网页弹幕/评论交互、持久与无痕隔离、官方清除数据并验证marker消失。〔E35〕 | 均非真实irivo站点验收。实际CEF原位集成首次编译Werror后停止；WebKit双网页引擎方案经产品决定停止，未编译正式候选。保留单一Chromium网页引擎，不维护私有内核源码分支；播放器设计双选AVPlayer/mpv。B站真实视频流、弹幕授权接口及macOS可分发mpv依赖未验证；不安装、不发布、未生成正常DMG。 |

| 1.0 Personal Preview / 157 | 2027-01-01 | Signed private rollback candidate / no independent runtime acceptance | 基于B155 仅撤除实站失败的独立网页兼容入口和WebKit触发路径，保持官方CEF、白壳及原有其它功能，完成干净编译、12/12签名、严格DMG完整性。〔E36〕 | 仅私人回滚候选，独立二进制运行未验收；不安装或公开。 |

| 1.0 Personal Preview / 158 | 2027-01-01 | Signed public experimental pre-release / isolated 8-item runtime pass | 独立原生AVPlayer SDR浮窗：显式本地文件或直接HTTPS MP4/MOV/M4V；真实CEF侧栏入口、原创静音本地视频实际动态像素11/25/38解码帧、暂停、定位1.25秒、关闭回原标签；主CEF白色、真实VP8 WebM 15帧15色；10标签3组单次退出后主备一致并重启完整恢复。8/8实际隔离检查通过，12/12签名、两次DMG验证，官方SDK无修改，未捆绑mpv或测试文件。公开实验预览资产已匿名核验大小及SHA，用户明确批准此状态发布。〔E36〕 | 未维护安装真实用户资料；B站真实视频、弹幕及登录画质未解决，YouTube、远程直链与重定向、HDR/杜比/DRM及真实扩展/翻译未完成验收。mpv官方测试包未通过Gatekeeper，未执行、未安装、未捆绑，UI明确不可用；非双真实播放器。CEF H.264/AAC/HEVC能力缺失，上游安全补丁差距、非Developer ID、非公证仍存在；仅用于隔离尝鲜，不适合敏感或日常浏览。 |

| 1.0 Personal Preview / 158 (r2) | 2027-01-01 | Signed B158 same-version public experimental revision / local maintenance install verified | 修复目标窗口显示前几何准备、同帧交接与旧窗退场，保护最大化前普通恢复尺寸；稳定左栏深浅主题、缩略栏240ms规律缓动。隔离三轮真实原生检查：四种普通/缩略/最大化/恢复页切换frame与page位置一致、每次采样有native ready窗；缩略宽296→96共15个单调级，14次同站干扰151采样保持深色；实际合成页面可信键入、文件夹/工作区及无痕回归、正常退出通过。12/12签名，DMG两次验证；从旧版维护升级前完整校验备份，替换.app后原用户Profile逐文件SHA保持一致。〔E37〕 | 应用版本号保持158；无新增内核改动或mpv/B站兼容。仅隔离合成页面测试，真实实体滚轮与网站主题体验待用户验收，实际维护安装后未主动启动浏览器；原公开B158安装包与SHA未覆盖。公开B158 release内r2独立资产已匿名验大小、SHA和说明。 |

| 1.0 Personal Preview / 159 | 2027-01-02 | Signed public experimental pre-release / integrated isolated dual-engine and workspace pass | 官方 CEF 与系统 WebKit 双引擎自动分流；符合视频站规则的顶层页面直接新建 WK，普通页面保留 CEF。跨引擎正常关闭旧宿主后重建，保留逻辑标签；真实 irivo 隔离地址栏4次双向切换、同一标签ID、4次几何匹配、3轮实际WK变化帧18/19/19，CEF视频请求0，正常退出无新崩溃。购物公开直链视频右键原位播放，37次位置更新、17次剪裁（1次出屏），原CEF页面、表单、交互不变，2次媒体请求仅WK。 高级菜单/默认关闭手动入口6/6独立运行通过；原格式10标签3分组菜单退出和红点退出后重开保留10页，主档/last-good相同，无痕排除、旧档迁移、损坏主档回滚与正常退出通过。正常签包12/12严格签名、DMG CRC、只读挂载275文件及链接一致，未带用户Profile；173678130字节，匿名GitHub资产已核对同一SHA，2027-01-02 07:56已发布为实验预览。〔E38〕 | 仅合成隔离网页及原创静音媒体；未验收真实网站登录、受保护流、DRM、HDR、真实购物站或实体滚轮；不等于所有网站兼容。手动引擎开关默认关闭。保留首次宿主、购物和清理夹具失败记录；高级清理按站 Chromium 仅准确主机 Cookie（不含域 Cookie），按站缓存/网站资料仅 WebKit，Chromium 内部历史不保证完整清除。数据清理实测是隔离记录/回调、未接触真实用户资料。未实际维护安装个人配置。上游CEF安全补丁缺口、非Developer ID、未公证仍适用；实验版不用于日常或敏感浏览。 |
| 1.0 Personal Preview / 159-r2 | 2027-01-02 | Signed B159 same-version public experimental revision / dual-engine scoped HTTP cache pass | B159同版本维护修订：高级菜单真实可信点击及原生确认接入 Chromium 精确 HTTP(S) origin HTTP 缓存清理。五来源15阶段真实集成：目标重新取资源、同主机不同端口及其他四来源均保持缓存，合成Cookie/localStorage保持；独立五来源24阶段验证、网页伪造及内置资源篡改负例通过。WebKit独立持久测试双来源6阶段，目标刷新、另一来源原缓存及Cookie/存储保持。12个Mach-O严格签名、DMG验证与只读挂载全文件SHA一致，官方CEF及五helper字节不变，未含用户资料。2027-01-02 08:28 在v1.0-b159追加公开r2资产，匿名核验大小、SHA和说明，原包保留。〔E39〕 | 缓存清除不是Cookie或站点存储删除；Chromium按精确 scheme/host/port，不等同整个域名或所有子域；WebKit按网站资料记录。真实用户资料、账号及商品站未测试，未维护安装。上游CEF安全补丁缺口、非Developer ID、未公证仍适用；仅实验预览。 |

## iOS：独立原型

| 版本／构建 | 日期 | 状态 | 主要变更与证据 | 未验收／边界 |
|---|---|---|---|---|
| 0.1 prototype r1 / 未单独确认 | 2027-01-01 | Simulator experiment | WKWebView 原型，抽屉仅通过左滑条拉出、右侧翻译胶囊设计；首次模拟器手势断言失败。〔E11〕 | 非完整 Mac 等功能移植。 |
| 0.1 prototype r2 / 未单独确认 | 2027-01-01 | Simulator experiment | 左侧抽屉手势第二轮迭代；模拟器测试仍有失败。〔E11〕 | 逐项独立差分未完整记录。 |
| 0.1 prototype r3 / 未单独确认 | 2027-01-01 | Simulator pass | 仅滑条开启侧栏、相对侧翻译胶囊的模拟器 UI 用例首次通过，含展开与收起。〔E11〕 | 翻译入口为外观原型，不代表真实翻译/AI。 |
| 0.1 prototype r4 / 未单独确认 | 2027-01-01 | Simulator pass | 文件夹视觉重新设计；滑条/胶囊用例通过。〔E11〕 | 仅限已列证据范围 |
| 0.1 prototype r5 / 未单独确认 | 2027-01-01 | Simulator experiment | 原生分享入口专项测试，首次分享 sheet 断言失败。〔E11〕 | 仅限已列证据范围 |
| 0.1 prototype r6 / 未单独确认 | 2027-01-01 | Simulator pass | 分享 sheet 调整后模拟器用例通过。〔E11〕 | 分享外部目的地由用户决定。 |
| 0.1 prototype r7 / 7 | 2027-01-01 | Personal device test build | 地址栏下置、系统分享及导航；模拟器回归通过，个人开发签名真机安装成功记录存在。〔E11〕 | WKWebView 原型；真实翻译、AI、扩展、完整持久化及 macOS 功能对齐未完成，个人签名有时效。 |

| 0.1 prototype r8 / 8 | 2027-01-01 | Signed personal test build / simulator pass | 0.1 Build8，应用显示名/名称/可执行文件一致，原有 Bundle ID、签名团队与 entitlements 保持一致。专用模拟器原生侧栏交互、设置/AI预览提示、翻译胶囊、系统分享和正常空白页UI 2/2；手势单测7/7。Release ARM64 Personal Team 严格签名通过。〔E17〕 | 未安装或覆盖真实手机；个人签名有时效，嵌入 provisioning 存在但不读取具体到期时间。仍为 WKWebView 原型，未宣称完整 Mac 功能或正式发行。 |

## Windows：独立移植线

| 版本／构建 | 日期 | 状态 | 主要变更与证据 | 未验收／边界 |
|---|---|---|---|---|
| W001 / B140 基线 | 2027-01-01 | Source-only fixture port | 迁移 CEF Views 核心界面/标签/缩放，本机开发 profile、受限写入与 Windows x64 官方沙箱 bootstrap 装配；初版私有源码归档。〔E12〕 | Windows 原生编译/运行未证实，下载等功能隔离，未打包。 |
| W002 / B142 基线 | 2027-01-01 | Source-only fixture port | 三方合并共享侧栏、版本号及原生订阅托盘停靠逻辑；Windows 窗口控件、显式组合键、受限 C: fixture、模拟 MV3；相同 CEF 头文件的共享 C++ 语法和 portable 策略测试通过。〔E12〕 | 截至本档案对应证据仅为源码+宿主语法/策略，不是 Windows 原生编译及安装包；AI/翻译/阅读器等未验收。 |

| W003 / 1.0.142.3 | 2027-01-01 | Native Windows fixture / regression ongoing | 官方 CEF 156 SDK 哈希校验，Windows x64 沙箱配置启用并原生编译通过；PE/DLL 版本 1.0.142.3；原生 HWND、AX 本地控件、渲染进程实际出现，renderer restricted token integrity RID 0、GPU 低完整性受限。〔E13〕 | 未签名；首次崩溃后启动仍出现游离 Chromium 窗口，原生运行回归进行中；未使用真实账号，未公开发行，AI/翻译/阅读器等完整能力未验收。 |

| W004 / 未独立确认 | 2027-01-01 | Native Windows fixture | x64 官方沙箱构建，延迟原生 AI 托盘返回代理；实际同一 Browser/toolbar 恢复；两个标签仅一个可见窗口、无游离 Chromium 窗口。〔E16〕 | 未验证实际鼠标点击及第三方扩展兼容；仅隔离构建，无正式安装和公开签名。 |
| W005 / 未独立确认 | 2027-01-01 | Isolated Windows component fixture | 独立 WinHTTP 与 Windows Credential Manager 测试限定 localhost；13项通过，包括拒绝重定向和不安全端点、删除合成凭证。〔E16〕 | 组件级隔离测试不代表完整浏览器运行、真实API/账户或公开安装。 |
| W006 / 未独立确认 | 2027-01-01 | Native Windows fixture | 实际 Windows 原生应用编译，使用本地模拟接口的 AI 卡片获得可见回复，正常退出0。〔E16〕 | 不代表真实第三方 API 或账户、翻译/阅读器全部功能；无公开安装签名验收。 |
| W007 / 1.0.0.7 | 2027-01-01 | Native Windows fixture | x64 实际编译并运行，PE 产品名为 irivo，DLL 1.0.0.7；主窗口、AI窗口、侧栏、设置、地址栏品牌展示，五语渲染5/5；本地模拟 AI 仍可用，正常退出0。官方 bootstrap/native CEF 二进制哈希保持不变。〔E16〕 | 未签名公开安装包，未实际安装，未验证真实服务、完整功能或上游内核安全修复。 |

| W008 / 未独立确认 | 2027-01-01 | Native Windows isolated workspace fixture | Windows x64 工作区持久化和惰性恢复独立五阶段（seed、quiet、edit、crash、verify）通过；正常退出与合成强制崩溃后未选择保存页面的本地 marker 请求均0，明确选择仅请求目标A，无痕排除，合成Cookie保留，删除/移组/顺序/活动索引与历史开关分离。〔E20〕 | 无真实公网或账户、正式签名与完整功能验收；仅独立测试候选。 |
| W009 / 1.0.0.9 | 2027-01-01 | Native Windows private user-level install | 正常候选 x64，真实包 PE DLL 1.0.0.9、显示1.0 Preview；CEF 正常 HTTP(S) 安全解析与 pending guard；独立五阶段及13/13解析用例重复通过，正常候选本地起始页实际启动并退出0。用户授权 C 目录个人安装，236个运行文件全部SHA匹配。〔E20〕 | 未启动真实用户profile、未验证公网/实际登录/API/全部扩展；全部未正式签名，上游CEF安全阻断项不变。 |

| W010 / 未独立确认 | 2027-01-01 | Independent icon candidate | Windows 图标独立候选：使用现有日夜品牌原图生成多尺寸原生应用/窗口图标资源，保持官方 CEF bootstrap 原样。〔E23〕 | 独立候选，未单独安装验收；动态暗色切换未实测，未正式签名。 |
| W011 / 未独立确认 | 2027-01-01 | Native Windows private maintenance install | 原生图标及左栏三键独立运行验证通过；保持原官方 bootstrap 不变。用户授权私人升级已实际安装，238项运行文件清单验证通过，246个用户资料文件无变化。〔E23〕 | 动态暗色图标切换未实测；未正式签名，上游CEF安全风险未解除，不代表真实第三方账户或全部兼容性验收。 |

| W012 / 1.0.0.12 | 2027-01-01 | Native isolated candidate | 原生双语胶囊、localhost模拟模型、正文与脚注实际翻译、原文恢复；取消及同URL重载丢弃迟到结果；敏感页阻断，测试请求仅3次，退出0。〔E26〕 | 未覆盖W011，真实模型质量、远程API未验证。 |
| W013 / 1.0.0.13 | 2027-01-01 | Native isolated candidate | 真实Chromium管理WebUI注册信息、侧栏托盘、原生详情、自家设置和无痕拒绝，合成MV3实际测试退出0；未弹整条工具栏。〔E26〕 | 非官网实际安装；真实Action Popup/Side Panel未实现，未覆盖W011。 |
| W014 / 未达到运行验收 | 2027-01-01 | Reader isolation experiment blocked | 临时零能力AppContainer及LPAC前置隔离访问对照通过；子进程（包括最小CRT测试）执行前 DLL_INIT_FAILED；临时profile清理完成。〔E27〕 | 真实文件与联网隔离未验证；不接入不安全阅读器，不降低沙箱。 |
| W015 / 1.0.0.15 | 2027-01-01 | Native isolated candidate R2 | 可配置本机AI卡、多轮会话、切换普通标签、模型/端点隔离、清除会话与迟到结果拒绝，隐私入口五语5/5，无痕阻止，独立mock通过并退出0。〔E26〕 | 未实际接入远程API、真实模型或订阅账号，未覆盖W011。 |
| W016 / 1.0.0.16 | 2027-01-01 | Native isolated candidate | 移植官网CRX原生安装委派条件17/17；原创静音H.264 MP4真实不支持，VP8 WebM真实播放；H.264/AAC/HEVC能力检测不支持，VP9/AV1能力检测支持，退出0。〔E28〕 | Windows未真实商店安装，普通下载动态回调未通过，未覆盖W011。 |
| W017 / 未通过 | 2027-01-01 | Native download candidate / failing regression | 普通下载恢复真实原生Save As入口，独立测试确实进入下载回调；连续未处理原生对话框后测试异常退出。〔E28〕 | 保存、取消、无痕尚未通过；不得安装或分发此候选，继续修复。 |

| W018 / 1.0.0.18 | 2027-01-01 | Native isolated workspace candidate | 真实10阶段回归：退出冻结、部分恢复失败保护、晚到blank事件、意外窗口销毁、普通关闭、历史/分组及合成Cookie、受控崩溃恢复通过；主文件损坏时恢复上一代且不覆盖损坏原文件。〔E30〕 | 上一代可能落后一次操作，未安装；W017失败下载未合入。 |
| W019 / 1.0.0.19 | 2027-01-01 | Native dual-generation candidate / partial test | 双代校验快照、显式空墓碑、10个旧版页面迁移及损坏/缺失主文件时10页恢复；镜像落后纠正，空墓碑防旧页复活。〔E30〕 | 空状态测试退出辅助超时；schema2旧版不兼容，未安装，转W020兼容改造。 |
| W020 / 1.0.0.20 | 2027-01-01 | Native Windows private maintenance install / 20-item isolated workspace pass | schema1兼容主文件、代际镜像/墓碑、10页完整升级、旧W011源真实读写再升级、损坏/缺失与镜像故障、空墓碑防复活共20项完成。实际私人维护安装W020；238运行文件校验，原246资料文件字节保持。〔E30〕 | 未正式签名、不公开分发；普通下载、远程API、本地阅读器未达到完整验收。真实用户网站及账号未测试。 |

## 跨版本安全与发布边界

- 目前固定的桌面 CEF 156.0.35 / Chromium 156.0.8078.149 基线存在后续官方安全修复缺口（官方扩展稳定版 156.0.8078.159 已披露高危修复）。截至此次归档，无相应支持稳定 CEF 版本已完成升级复测的证据，当前任何候选均不应被称为安全验收通过的公开发行版。
- 本项目不建立强制账号、广告或推荐流，不承诺“绝无联网/绝对无遥测”：继承内核必要通信与隐私边界仍须实际审计。无痕不等于匿名。真实扩展全生态、官方 AI 订阅/AUTH、Apple 系统 Passkey、远程 Web Push、媒体兼容及自动同步均按各自实现与实测边界说明。
- 所有历史记录使用合成/隔离测试或已有的用户授权个人预览证据。没有凭证、浏览资料、真实账号测试记录、签名私钥、个人路径、源码或安装包被放入本档案。
- B159-r2 是当前最新 macOS 桌面公开实验预览，不代表正式安全发行；B148 安装包已撤下，iOS 与 Windows 独立路线尚不能宣称功能齐全。

证据类型与索引见 [EVIDENCE.md](EVIDENCE.md)，结构化记录见 [versions.json](versions.json)。


- 最新公开 macOS 实验预览 B159（2027-01-02 07:56）：https://github.com/iuppme/irivo/releases/tag/v1.0-b159 。此前公开历史附件保留。
