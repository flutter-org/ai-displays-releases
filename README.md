# AI Displays · Releases

本仓库**只放 AI Displays（macOS）的发布产物**——安装包 zip 与 `appcast.xml`，不含源代码。

- 下载最新版：见右侧 **Releases**（`AI-Displays-<版本>-<构建号>.zip`，解压后把 `AI Displays.app` 拖进「应用程序」）。
- 首次打开未公证：右键 → **打开**（ad-hoc 签名）。
- 应用内自动更新（Sparkle 2）读取的 feed：

  https://github.com/flutter-org/ai-displays-releases/releases/latest/download/appcast.xml

- 更新包用 EdDSA 签名校验（公钥内嵌在应用里）；`appcast.xml` 由 Sparkle 的 `generate_appcast` 生成。

系统要求：macOS 12+，Apple Silicon。
