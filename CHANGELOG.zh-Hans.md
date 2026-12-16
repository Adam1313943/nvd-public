# Changelog

<p align="right">
  <a href="./CHANGELOG.md">English</a> · <a href="./CHANGELOG.zh-Hant.md">繁體中文</a> · <strong>简体中文</strong> · <a href="./CHANGELOG.ja.md">日本語</a>
</p>

所有重要的版本变更记录在这个文件。

## [1.5.8] - 2026-12-17

### 修复

- **macOS**：AI 字幕识别不再在启动 whisper-cli 时出现“permission denied”而失败。

## [1.5.7] - 2026-12-13

### 新增

- **播放列表下载**：网址包含播放列表时，「列出格式」可选择下载整个列表或只下载这个视频；个别视频没有所选格式时，会自动改用最接近的格式。
- **只下载字幕**：只下载所选语言的字幕（`.srt`），不下载视频。
- **直播录制**：正在直播的视频改走直播录制（需在设置开启），不再卡住；刚结束的直播会从头完整下载。
- **导入媒体库**：导入另一台电脑或 iOS App 导出的 `.nvdlib` 文件，带入来源、合辑、播放列表与观看进度。
- **播放器上一个／下一个**：合辑、播放列表、文件夹与搜索结果会依序播放，提供 ⏮／⏭ 按钮、Shift+N／Shift+P，播完倒数 5 秒自动接下一个。

### 修复

- 在播放列表页面「列出格式」不再等很久后出现 HTTP 502。
- 大量批量下载时画面不再变黑；改为全部完成后只询问一次是否加入媒体库。
- 取消下载或超时后，后台的 yt-dlp 会确实停止。
- 嗅探不再误抓页面上的视频广告，并改善 Cloudflare 保护页面、iframe 播放器与多片源页面的检测。
- 媒体库首页与播放列表内的搜索恢复正常。

## [1.5.4] - 2026-10-17

### 新增

- **导出媒体库**：在媒体库工具栏把媒体库导出成 `.nvdlib` 文件，将来源、合辑、播放列表与观看进度带到 nvd iOS App。文件本体留在原处，只搬管理数据，到另一台设备再重新连接。

## [0.3.9] - 2026-06-24

### 新增

- **暂停 / 继续**（原生 HLS 下载）：下载中可暂停并保留进度，之后从当前进度续传
- **提前完成并保存**：下载卡住、或不想等整支完成时，把已下载的部分合并成可播放的视频
- 匿名使用统计，帮助诊断下载失败原因（可在设置中关闭）

### 改进

- 改善对更多流媒体网站的探测与兼容性（MacCMS 类播放器直接从页面源码解析 m3u8）

## [0.3.6] - 2026-06-10

### 新增

- **字幕**：可手动勾选 / 指定字幕语言；「all」改成只抓原始字幕，避免被限流
- **yt-dlp 分段并行下载**（默认 4），长视频大幅加速
- 任务列表：**清除已完成**

### 变更

- **免费版改制**：7 天免费试用 + 画质上限 1080p（取代旧的 10 分钟 / 100 MB 限制）；Pro 解锁 4K/8K、截取片段、内嵌播放

### 修复

- 截取片段：长度显示成整支、进度卡 0%、字幕只抓到英文
- Pro 从截取片段下载被误当免费版限制

## [0.3.5] - 2026-05-29

### 新增

- **License + Pro 升级系统**:支持 NVD-XXXX-XXXX-XXXX 授权码激活,使用 Keychain 安全存储
  - 设备绑定(同一份授权可在 3 台 Mac 激活)
  - 7 天离线宽限期
- **欢迎引导**:首次启动 4 页 onboarding,介绍工具与功能
- **系统 Chrome 检测**:启动时检测 Chrome / Brave / Edge / Arc / Vivaldi,没装会在主界面显示提示横幅引导下载
- **错误信息友好化**:17 种常见错误类型对应友好提示,可展开技术细节
- **免费版限制**:视频长度上限 10 分钟 / 单次下载上限 100 MB
- **设置 → 授权**:可看到当前授权状态、停用、升级入口

### 改进

- **UI polish**:JobsView 加 hover lift 效果、状态 chip 加 SF Symbol 动态 icon
- **SubmitView 重设计**:hero header + 加大 URL 输入框 + 按钮层次重排
- **Empty states**:任务 / 文件页没内容时显示 ContentUnavailableView

### 移除

- **设置 → 区段剪辑**:这个全局设置残留值会偷偷砍下载长度,移到 ClipPickerWindow 内当下决定

### 修正

- 对 BunnyCDN 等短期 token 站的自动续期与重试逻辑
- m3u8 stream-proxy 强制回 200 + 不转发 Range,修正 AVPlayer 反复 retry master 卡住问题
- gzip 自动解 Content-Encoding
- isAccessExpired 改 case-insensitive

## [0.3.4] - 2026-05-27

- 通用 token-refresh download retry(BunnyCDN shortcut + 通用 sequence-align fallback)
- 移除设置内 sections 残留值砍下载长度的 bug

## [0.3.3] - 2026-05-26

- HLS stream-proxy 多 candidate sniff + DVR 模式
- 短期 token 自动续期

## [0.3.2] - 2026-05-26

- Sniff fallback 给 PlayerWindow / ClipPickerWindow

## [0.3.1] - 2026-05-25

- Collision-safe filename
- 按钮视觉改进
- yt-dlp generic 加上 `--extractor-args generic:impersonate`

## [0.3.0] - 2026-05-25

- 进入 Tier 1-3 完整 SwiftUI 主界面
- Sparkle 自动更新集成
- Apple Developer ID 签署 + Notarize
