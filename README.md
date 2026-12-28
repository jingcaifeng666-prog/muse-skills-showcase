# LiveContainer 模块源清单（2026-12-28 实测）

## 先说清格式（查的官方/插件文档，不是猜的）

- **LiveContainer 官方本体没有「模块 JSON 源」这种格式。** 官方「源」只吃 AltStore 格式 JSON（应用源，`name` + `apps[]`，每条含 `bundleIdentifier`、`versions[].downloadURL` 等），也支持 `livecontainer://source?url=<源地址>` 深链加源。官方模块（Tweaks）是手动导入 `.dylib` / `.deb` / `.framework` 文件到模块页，再点签名。
- **一键导入模块是宿主增强插件的功能**（截图里那个「管理 / JSON 软件源 / GitHub 仓库 / 复制源列表 / 导入源」界面就是这类插件，如 LCAppUpdater、LC三合一）。以 LCAppUpdater 官方 README 为准：
  - 添加源：多行文本框，**一行一个 JSON 源 URL 或一个 GitHub 仓库**，可批量粘贴导入，自动校验去重。
  - GitHub 仓库统一入口：填 `owner/repo`（或 `https://github.com/owner/repo`、或其 `/releases` 地址），按 Release 资产自动分流——`.ipa` 资产变成应用源，**`.dylib` / `.deb` 资产直接导入为模块**，两者都有会让你选。
  - 模块页也可走「模块 → + → 从 GitHub 仓库导入」。
  - 每个模块的更新源可绑 GitHub 仓库（可指定资产名）、`.dylib` 直链或 `.deb` 直链。
- 所以**模块一键导入清单 = Release 里带 .dylib/.deb 的 GitHub 仓库清单**，就是同目录 `modules.txt`（每行一个 `owner/repo`，整段复制粘贴导入）。`github-repos.txt` 是同样的仓库写成完整 URL 版（后面附了应用类仓库）。`sources.txt` 是普通 IPA 的 JSON 软件源（次要，附带）。

## 模块仓库（14 个，2026-12-28 逐个实测最新 Release 带 .dylib/.deb）

| 仓库 | 是什么 | 实测最新版 / 资产 |
|---|---|---|
| RainHuih/LCAppUpdater | 源管理+更新（截图那套界面同类） | v2.0.1，LCAppUpdater.dylib |
| boshao1996/LC-SanHeYi | 三合一：悬浮坞+源管理+桌面主题 | v3.5，LC-SanHeYi_v3.5.dylib |
| boshao1996/LC-iOSNative | iOS 原生桌面插件 | v1.4，LC-iOSNative_v1.4.dylib |
| 123huaiyy/LCModHub | 悬浮 Mod 工坊 | v1.6.3，LCModHub.dylib |
| 123huaiyy/LCAnimeTheme | 二次元主题 | v1.4.4，LCAnimeTheme.dylib |
| 123huaiyy/LCQuickSwitcher | 双指双击快速切换悬浮球 | v1.1.0，LCQuickSwitcher.dylib |
| HHYWYH/LC-Source-Browser | 源浏览器（同时有 IPA 和 dylib，导入时会让你选，选 dylib） | v1.17.0，LCSourcesPlugin.dylib/.ipa |
| asac123/lc-update-module | 更新模组框架 | v1.0.0，LCTweakTemplate.dylib |
| dompling/LC-SS-widget-export | 悬浮菜单（另有 SideStoreTranslator） | 1.0.49，LCFloatingMenu.dylib |
| oilycn/LCSwitcher | 应用切换 | v1.3.6，LCSwitcher.dylib + .deb |
| Kan9e/LCGridLayout | 网格布局 | v0.0.6，LCGridLayout_v0.0.6.dylib |
| tqmane/gunshot | 应用插件 | v0.3.1，GunshotJailed.dylib + deb |
| fkun1754/livecontainer-live3d | 裸眼 3D | v1.0.2，Live3D.dylib |
| Tsuuko/iOS-App-Dylib-Patches | 应用 dylib 补丁合集 | build 版，多个 .dylib |

### 冲突警告（别一股脑全装）

- LC三合一已经合并了 LCAppUpdater + 悬浮菜单 + LCAnimeTheme，**和这三个独立版同时装会类名/Hook 冲突、LiveContainer 一启动就闪退**（作者 README 明说）。三合一、LCAppUpdater、LC-iOSNative 这类宿主增强**只选一套**。
- 宿主类模块要开开发者模式「注入到 LiveContainer 自身 / 向 LiveContainer 加载模块」，导入后点签名、完全退出重开才生效。装坏了打不开 LiveContainer 时，用文件 App 删/改名容器 `Documents/Tweaks/` 里出问题的 dylib。
- 全局模块只有一个条目时可能被跳过加载，保留至少两个条目。

### zip 形态模块（没放进一键清单，手动导入）

最新 Release 只有 zip、没有裸 .dylib/.deb，插件自动识别不保证，下载解压后手动导入模块页：

- Lemon-2333/DuoAdapter（v116，折叠屏适配）
- Lemon-2333/HongguoAdapter（v36）
- GreenglassT/Graft（v2.8.1）

## JSON 软件源（33 个，次要附带，2026-12-28 逐个实测为 AltStore 格式 JSON）

`sources.txt` 每行一个，可整段复制到添加源多行框批量导入。实测应用数：

- 官方/开发者源：AltStore 官方 6、UTM 2、Provenance 4、iSH 1、Dolphin(OatmealDome) 2、StikDebug 1、Kernarium 1、LiveContainer Nightly 1、Camlo 1、AirCard Next 1、Coda 1、两仪 Twoyi 1、SideStore 社区 23、AltGallery 147、Kevin/KB01111 55。
- 中文聚合源：小王全量 3629 / 工具 2761 / 游戏 187 / 影音 384 / 其他 297（你手机里已有这 13 个里的这批）、Tony 源 153、thunderfireCN 影音娱乐 3 / 阅读听书 2 / 实用工具 5。
- 社区/改版源：Quantum 38、Quantum++ 35、CyPwn 210、AppTesters 11098、Omni 116、IPALibrary 834、RandomBlock 8、Burrito 7、DriftyWinds 10。

### 验证失败剔除的（没进清单）

- Flycast 官方源 `flyinghead.github.io/flycast-builds/altstore.json`：404，已失效。
- Starfiles `repo.starfiles.co/public?gbox`：返回的不是 JSON。
- Tony 源 jsdelivr 地址连不上，已换 raw 地址（实测 153 个应用）进清单。
- AppTesters 的 `repo.apptesters.org` 连不上，已换 `repository.apptesters.org`（实测 11098 个）进清单。

## 风险提示

- 聚合源（小王、AppTesters、CyPwn、Quantum 等）里多是砸壳/改版包，可能被加料：**只登小号，别用主力微信/QQ/银行账号登来历不明的包**，装前看包名和版本。
- 模块 dylib 是注入宿主/应用的代码，权限比普通 App 大，只装上面这种有公开仓库、Release 资产可核对的；来历不明的 dylib 不要装。
- GitHub 仓库源未配 Token 时每小时限 60 次 API（你截图里也提示了），仓库加多了刷新会撞限流，要么配只读 Token，要么分批加。
