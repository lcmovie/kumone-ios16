<div align="center">

<img src="docs/icon.png" width="140" alt="Kumone" />

# Kumone iOS 16

**适配 iOS 16 的原生网易云音乐客户端**

[![Platform](https://img.shields.io/badge/platform-iOS%2016%2B-blue?logo=apple)](#安装)
[![Upstream](https://img.shields.io/badge/upstream-missuo%2Fkumone-black?logo=github)](https://github.com/missuo/kumone)
[![License](https://img.shields.io/badge/license-LGPL--3.0--only-orange)](LICENSE)

</div>

## 项目说明

本项目修改自 [missuo/kumone](https://github.com/missuo/kumone)，在保留原项目主要功能的基础上，将 iOS 最低系统要求由 iOS 18 降至 **iOS 16.0**。

主要兼容改造包括：将 iOS 17 Observation 状态管理回退至 `ObservableObject` / `@Published`，替换 iOS 17/18 专属 SwiftUI API，并使用 Xcode 16.4 对 iPhoneOS arm64 目标进行完整构建。

本仓库专注于 iOS 16 兼容版本。项目名称、图标、业务实现及上游版权仍归原项目作者及对应贡献者所有。

## 主要功能

- 网易云音乐 App 扫码登录、手机号短信验证码登录，Cookie 本地保存和自动续期
- 单设备扫码登录支持切换 App 后恢复轮询
- v0.2.6 修复短信验证码接口、收藏导航、随机播放按钮和 iOS 灰色歌曲解锁
- 每日推荐、推荐歌单、雷达歌单、排行榜、新碟和推荐歌手
- 私人 FM / 私人漫游、红心歌曲与听歌打卡
- AVPlayer 音频播放，支持播放队列、随机、单曲循环和列表循环
- 标准至 Hi-Res 音质选择及不可用音质自动回落
- 灰色歌曲识别和第三方音源匹配
- 沉浸式播放页、同步歌词、歌词翻译与点击跳转
- 我喜欢的音乐、创建/收藏歌单、收藏专辑、关注歌手、最近播放和音乐云盘
- 新建、删除、收藏歌单，以及添加、移除和收藏歌曲
- 综合、单曲、歌手、专辑和歌单搜索
- 后台音频、锁屏和控制中心 Now Playing 控制
- iPhone 与 iPad 界面，支持简体中文和英文

## 实机验证

以下环境已由用户实机验证通过：

- 设备：iPhone 13
- 系统：iOS 16.0
- 安装方式：TrollStore
- 架构：arm64
- 结果：v0.2.3 IPA 可正常安装、启动和使用主要功能；v0.2.5 可安装运行但短信接口失效；v0.2.6 待本次测试确认

> 实机验证针对 Releases 中提供的 IPA。不同账号、网络环境和网易云接口状态可能影响登录、推荐或音源解析结果。

## 安装

1. 从 [Releases](https://github.com/lcmovie/kumone-ios16/releases/latest) 下载 `Kumone-iOS16-v0.2.6.ipa`。
2. 在 iOS 16 设备上使用 TrollStore 打开并安装。
3. 首次启动后使用网易云音乐 App 扫码登录。

IPA 为未附带开发者描述文件的 arm64 iPhoneOS 构建，由 TrollStore 在安装时处理签名。

设置 → 关于 → **检查更新** 会查询本兼容仓库的最新版本并提供下载链接；下载新 IPA 后覆盖安装即可保留登录状态和设置。

## 构建

要求 macOS、Xcode 16.4 或兼容版本：

```bash
xcodebuild \
  -workspace ios/KumoneIOS.xcworkspace \
  -scheme KumoneIOS \
  -configuration Release \
  -destination 'generic/platform=iOS' \
  CODE_SIGNING_ALLOWED=NO \
  build
```

工程的最低系统版本在以下位置统一设置为 iOS 16.0：

- `Package.swift`
- `ios/KumoneIOSPackage/Package.swift`
- `ios/project.yml`
- `ios/Config/Shared.xcconfig`

## 上游与协议

- 原项目：[missuo/kumone](https://github.com/missuo/kumone)
- 当前兼容版本基线：Kumone `v0.2.6`
- 本项目继续采用 [LGPL-3.0-only](LICENSE) 协议，并保留 [GPL-3.0](COPYING) 文本

仅供学习和个人使用。音乐数据与版权归网易云音乐及对应音源平台所有。
