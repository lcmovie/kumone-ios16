# Kumone iOS 工程说明

这是 Kumone 的 iOS 16 兼容工程，采用 Xcode Workspace 与 Swift Package Manager 组织代码。

## 系统要求

- 最低系统：iOS 16.0
- 推荐构建环境：Xcode 16.4
- 设备架构：arm64
- 界面框架：SwiftUI
- 状态管理：Combine、`ObservableObject`、`@Published`
- 并发：Swift Concurrency

## 工程结构

```text
ios/
├── Config/                         # XCConfig、Info.plist 与权限配置
├── KumoneIOS.xcworkspace/          # 推荐使用此文件打开工程
├── KumoneIOS.xcodeproj/            # iOS App 外壳工程
├── KumoneIOS/                      # App 入口、图标和颜色资源
├── KumoneIOSPackage/               # iOS 功能桥接 Package
└── KumoneIOSUITests/               # UI 自动化测试
```

主要业务代码位于仓库根目录的 `Sources/Kumone/`，由 `KumoneIOSPackage` 引入。

## 构建

```bash
xcodebuild \
  -workspace ios/KumoneIOS.xcworkspace \
  -scheme KumoneIOS \
  -configuration Release \
  -destination 'generic/platform=iOS' \
  -derivedDataPath build/DerivedData \
  CODE_SIGNING_ALLOWED=NO \
  CODE_SIGNING_REQUIRED=NO \
  CODE_SIGN_IDENTITY='' \
  build
```

生成的 `.app` 位于：

```text
build/DerivedData/Build/Products/Release-iphoneos/KumoneIOS.app
```

将其放入 `Payload/` 目录并打包为 ZIP，即可得到供 TrollStore 安装的 IPA。

## 版本配置

以下位置的最低系统版本应保持一致：

- `Package.swift`
- `ios/KumoneIOSPackage/Package.swift`
- `ios/project.yml`
- `ios/Config/Shared.xcconfig`

应用版本号和构建号由 `ios/Config/Shared.xcconfig` 中的 `MARKETING_VERSION` 与 `CURRENT_PROJECT_VERSION` 控制。

## 注意事项

- iOS 16 兼容代码不得直接使用 iOS 17 的 Observation 注入方式。
- 新增 SwiftUI API 时应检查可用系统版本，并提供 iOS 16 回退实现。
- 构建成功不等于实机功能完整，发布前需要验证安装、登录、播放、歌词、后台音频和锁屏控制。
- 本工程修改自 [missuo/kumone](https://github.com/missuo/kumone)。
