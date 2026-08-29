# GalleryVault

> [English](Home-EN) · 中文

GalleryVault 是一个私有、自托管的本地画廊库管理器。它将 Ehviewer 导出目录、CBZ/CBR 压缩包与普通图片文件夹索引为可搜索的 Web 画廊库，并可选地从 ExHentai 同步标签与元数据、下载画廊、监控收藏文件夹以及翻译标签。支持 **中文 / English** 双语界面。

## 功能特性

- **本地画廊库**：扫描 Ehviewer 导出目录、CBZ/CBR 文件与普通图片文件夹，建立持久化、可搜索的索引（PostgreSQL）。
- **标签云与搜索**：带命名空间的标签体系、词频加权标签云与即时标签自动补全。
- **标签翻译**：自动获取最新 [EhTagTranslation/Database](https://github.com/EhTagTranslation/Database) 数据库，中文输入反向匹配翻译表。
- **双语界面**：完整的中文与 English 界面；中文界面下标签显示翻译（多值标签只显示翻译部分）。
- **ExHentai 集成**：使用自有 cookie 获取每个画廊的元数据、分类与标签。
- **下载管理**：类似 Ehviewer 的并发分页下载、实时进度、可续传重试、部分下载（`max_pages`）、取消与批量重试；每页惰性解析全新 keystamp 图片地址，长画廊不再因预签名 URL 中途过期而中断。
- **日志页面**：统一展示后台任务（扫描/标签同步/缩略图/收藏元数据）进行中与已完成状态，可取消。
- **收藏夹监控与管理**：监控十个 ExHentai 收藏文件夹自动下载、独立列表、查重扫描与忽略误报。
- **阅读器与历史**：逐页流式加载、键盘/空格/点击翻页、自动跳转下一画廊、自动保存阅读位置。
- **Telegram 通知**：下载、扫描、收藏同步时发送通知（下载通知默认汇总为摘要，可配置级别）。
- **安全与隐私**：PBKDF2 认证、按真实 IP 的登录限速、跨域校验与域名白名单、可选的静态加密（AES-256-GCM）、非 root 运行。

## 快速开始

```bash
mkdir galleryvault && cd galleryvault
curl -fsSL https://raw.githubusercontent.com/ResidualBlood/galleryvault/main/docker-compose.yml -o docker-compose.yml
docker compose up -d
```

打开 `http://<host>:8000`，使用默认密码 `p1a2s3s4` 登录（登录后请立即在设置中修改）。详见 [部署](Deployment)。

### 推荐使用流程

1. **登录 ExHentai**：设置 → ExHentai，填 `ipb_member_id` / `ipb_pass_hash` / `igneous` 并「测试登录」（cookie 加密存库，勿写进 compose）。
2. **只读收藏夹（不下载）**：「收藏夹」页先把模式设为「仅监控」，再「同步收藏夹名称」→「立即检查所有」，把收藏元数据（标题/标签/封面/大小）缓存入库并记录收藏集合，**不下任何画廊**。
3. **扫描库**：把已有画廊放进库目录，点「扫描库」入库，直接复用步骤 2 的元数据缓存。
4. **先查重**：同一作品多版本用「收藏夹管理 → 扫描重复画廊」分组处理（云端与本地一起比较，可先取消收藏/忽略重复），避免下载后再去重；多目录同 gid 副本用「重复副本」页清理。
5. **开始下载**：模式切到「强制下载」→「立即检查」，把文件夹里**不在本地库**的画廊一次排入下载（已在本地的自动跳过）。
6. **切回增量 + 定时**：存量下完切回「增量下载」，设置打开 **download favorites**、间隔按需（如 10 分钟）；新加收藏自动下载。

### 适用范围

本项目**首要面向 [Ehviewer_CN_SXJ](https://github.com/xiaojieonly/Ehviewer_CN_SXJ) 下载的画廊**：下载目录为 `<gid>-<标题>/` 图片文件夹 + `.ehviewer` 元数据文件（SpiderInfo VERSION1/VERSION2，含 gid/token 与每页 pToken），扫描器据此精确还原画廊身份。

`.ehviewer` 源自 Hippo Seven 的 EhViewer（`com.hippo.ehviewer.spider.SpiderInfo`），**同源客户端写出的格式完全兼容**，可直接入库：

- **EhViewer 原版**（[seven332/EhViewer](https://github.com/seven332/EhViewer)，已弃用）；当前主流分支 [**FooIbar/EhViewer**](https://github.com/FooIbar/EhViewer)（MD3）、[**Ehviewer-Overhauled/Ehviewer**](https://github.com/Ehviewer-Overhauled/Ehviewer)、[**EhViewer-NekoInverter/EhViewer**](https://github.com/EhViewer-NekoInverter/EhViewer)、[**exzhawk/EhViewer**](https://github.com/exzhawk/EhViewer)、[**AdNotFound/EhViewer**](https://github.com/AdNotFound/EhViewer)、[**WarnError/Ehviewer-NekoWhite**](https://github.com/WarnError/Ehviewer-NekoWhite)、[**NotFaceGUI/EhViewer-Auto-Translation-Ver**](https://github.com/NotFaceGUI/EhViewer-Auto-Translation-Ver)、[**axlecho/MHViewer**](https://github.com/axlecho/MHViewer) 等。
- 跨平台移植：[**EhViewer-Apple**](https://github.com/felixchaos/EhViewer-Apple)（iOS/macOS）、[**Ehviewer_OHOS**](https://github.com/suibianqwe/Ehviewer_OHOS)（鸿蒙）。
- 周边工具：[**LRReader**](https://github.com/Xslx98/LRReader)（Android·LANraragi 客户端）、[**exhentai-manga-manager**](https://github.com/SchneeHertz/exhentai-manga-manager)、[**ehviewer_manga_manager**](https://github.com/Schweik7/ehviewer_manga_manager)（Python CLI）、[**LANraragi**](https://github.com/Difegue/LANraragi) 的 `Ehviewer.pm` 元数据插件。

其余格式：

- **[JHenTai](https://github.com/jiangtian616/JHenTai)**（全平台 Flutter，Android/iOS/Windows/macOS/Linux）下载目录**原生支持**：`<gid> - <标题>/` + `metadata` JSON，扫描直接还原完整身份（gid/token/标签/分类/发布时间）。**该格式支持较新，尚未大量实测**，如遇解析异常请附样例 `metadata` 提交 issue。
- 按能力降级支持：无 `.ehviewer` 的 `<gid>-<标题>` 图片文件夹、**CBZ/CBR**（gid 需在文件名开头）。无 gid 的画廊可浏览，但**无法参与下载/查重/重复副本解析**。

## 文档导航

- **[部署](Deployment)** — compose 部署、数据目录、容器名、库挂载、安全加固
- **[使用指南](Usage)** — 浏览、阅读器、标签、下载、收藏夹、日志、设置
- **[备份与恢复](Backup)** — pg_dump 备份脚本与恢复
- **[静态加密](Encryption)** — ENCRYPTION_KEY 加密与密钥丢失恢复
- **[API 参考](API)** — 完整 REST API
- **[开发指南](Development)** — 架构、项目布局、开发约定
- **[常见问题](FAQ)** — 排查与技巧
- **[界面截图](Screenshots)** — 画廊库、标签云、收藏夹、下载、阅读器、日志、设置（中英文对照）
