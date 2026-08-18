# Civ6 Workshop Uploader（文明6创意工坊上传器）

基于 Firaxis 官方上传工具反编译重构的增强版，修复原版中文乱码问题并扩展功能（自编译版，Synora Optimized）。

An enhanced rebuild of Firaxis' official Steam Workshop uploader for Civilization VI — fixes Chinese encoding bugs, adds multi-language upload, text conversion and image compression.

---

## 功能特性 / Features

- **修复中文乱码**：基于新版 Steamworks.NET（20.2.0），解决标题/描述在非英文系统上传变乱码的问题
- **多语言上传**：自动读取 modinfo 的 `<LocalizedText>`，逐语言提交标题与描述（支持 civ6 语言 tag，如 `zh_Hans_CN` / `zh_Hant_HK`）
- **文明6 富文本转换**：上传前自动清除 `[ICON_XXX]` 图标、`[COLOR_*]` / `[Color:*]` / `[ENDCOLOR]` 颜色、`[SIZE_*]` 字号标签，`[NEWLINE]` 转真实换行
- **预览图自动压缩**：超过 1MB 时自动处理——静态图优先保持原尺寸降质、必要时二分缩放；动态 GIF 用 ffmpeg 缩放并保留动画
- **GIF 动态封面**：支持上传 GIF 预览图
- **Mod 列表乱码修复**：工坊物品列表中文正常显示
- **系统语言自适应**：欢迎页按系统语言显示中文或英文

## 运行 / Usage

**环境要求**：Windows + .NET Framework 4.8 + Steam 客户端已登录。

1. 下载本仓库 `release/` 目录内全部文件，放入同一文件夹
2. 双击 `Firaxis.SteamWorkshop.exe`
3. Steam 初始化成功后，选择 `.modinfo` 文件上传（上传内容为 modinfo 所在目录）

> 动态 GIF 压缩依赖 `ffmpeg`（需在 PATH 中）；未安装时静态图压缩不受影响。

## 致谢 / Credits

- [Firaxis](https://www.firaxis.com/) 原版上传工具
- [Steamworks.NET](https://github.com/rlabrecque/Steamworks.NET)
- Steam 主页：https://steamcommunity.com/profiles/76561198147378701

> 本项目为个人学习研究用途，与 Firaxis / Valve 无隶属关系。
