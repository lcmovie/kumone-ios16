# iOS 开发约定

本目录是 Kumone 的 iOS 16 兼容工程。修改代码时应遵守以下约定。

## 平台与技术

- 最低支持 iOS 16.0。
- 使用 SwiftUI、Swift Concurrency 和 Swift Package Manager。
- 共享状态使用 Combine 的 `ObservableObject`、`@Published`、`@StateObject`、`@ObservedObject` 与 `@EnvironmentObject`。
- 不得直接改回仅支持 iOS 17 的 `@Observable`、`@Bindable` 或类型化 Environment 注入。
- 新 API 必须检查系统可用性，并为 iOS 16 提供功能等价或可接受的降级方案。

## 工程边界

- `KumoneIOS/` 只保留 App 入口和应用级资源。
- 主要业务代码位于仓库根目录 `Sources/Kumone/`。
- `KumoneIOSPackage/` 负责把共享业务模块暴露给 iOS App。
- 构建配置集中在 `Config/*.xcconfig`，不要无必要地直接修改复杂的 Xcode 工程文件。

## 并发与状态

- 更新界面状态的类型和方法应运行在 `@MainActor`。
- 网络和耗时任务使用 `async/await`，避免阻塞主线程。
- 长生命周期共享对象使用 `@StateObject` 或 `@EnvironmentObject`，避免在视图刷新时重复创建。
- 对可取消任务保存引用，并在新任务开始或视图退出时正确取消。

## 发布前验证

- Xcode Release、generic iPhoneOS、arm64 构建成功。
- `MinimumOSVersion` 和 Mach-O 最低系统均为 16.0。
- IPA 中包含正确的 `Payload/*.app` 结构。
- TrollStore 能正常安装和启动。
- 验证扫码登录、首页、搜索、歌单、音频播放、歌词、后台播放以及锁屏控制。

本兼容工程修改自 [missuo/kumone](https://github.com/missuo/kumone)，需继续遵守原项目 LGPL-3.0-only 协议。
