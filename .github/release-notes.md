## 构建产物

Flutter 3.27.0 · AGP 8.9.1 · Gradle 8.12，由 GitHub Actions 自动构建。

### Android
| 文件 | 说明 |
| --- | --- |
| `app-release.apk` | 通用包，全部 ABI，约 38 MB |
| `app-arm64-v8a-release.apk` | 真机（644 位 ARM）推荐，约 14 MB |
| `app-armeabi-v7a-release.apk` | 老设备 32 位 ARM |
| `app-x86_64-release.apk` | 模拟器 / x86 设备 |

> 使用 debug 签名（上游 `build.gradle` 的 `signingConfigs.debug`），可直接安装，但无法覆盖官方签名版本。

### Windows x64
`SeewoPan-windows-x64.zip` —— 解压后运行 `seewopan.exe`，需要系统已安装 VC++ 运行库。

### Web
`SeewoPan-web.zip` —— 解压后用任意静态服务器托管（例如 `python -m http.server`），不能直接双击 `index.html`（CanvasKit 需要 HTTP 环境）。
