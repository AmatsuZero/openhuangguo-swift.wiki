# OpenHuangguoCore

黄果（HGhub）平台的 Go SDK 与移动端绑定。Core 以 gomobile 编译为 iOS `xcframework` 与 Android `AAR`，覆盖 HGhub 全部业务接口，并提供无状态的媒体工具纯函数。

- 源码与分发：https://github.com/AmatsuZero/openhuangguo-swift
- 本仓库与上游红果 `openhongguo` 完全独立，不共用版本号、不互相覆盖。

## 能力

- 账号：登录 / 注册 / 我的 / 登出
- 内容：feed / 分类 / 排行 / 搜索 / 帖子列表 / 帖子详情 / 视频详情 / 播放
- 互动：评论 / 发评论 / 点赞 / 收藏 / 关注 / 帖子点赞 / 帖子收藏 / 帖子评论
- 媒体：封面解密、HLS 播放列表改写、分片拉取（Range/206）
- 线路切换（`setBase`）与代理 / 凭据守卫

> 说明：Core 只提供**无状态媒体纯函数**，不含本地 HTTP 代理服务。URI 映射、Range 拼接、播放器资源加载由宿主 App 的壳层负责（见 `PlayerResourceLoader.swift` / `PlayerDataSourceFactory.kt`）。

## 安装

### Swift（SwiftPM）

根 `Package.swift` 声明 `OpenHuangguoCore` 二进制目标与 `OpenHuangguo` 源码壳：

```swift
// Package.swift
dependencies: [
  .package(url: "https://github.com/AmatsuZero/openhuangguo-swift.git", from: "0.1.0")
],
targets: [
  .executableTarget(name: "App", dependencies: [
    .product(name: "OpenHuangguo", package: "openhuangguo-swift")
  ])
]
```

### Android（AAR）

从 [Releases](https://github.com/AmatsuZero/openhuangguo-swift/releases) 下载 `huangguo-release.aar`（自 `hg-xcf-v0.1.1` 起提供）。这是**完整壳 AAR**，内含 Kotlin `OpenHuangguoClient`、Go `core.jar` 与 jni 库。

```kotlin
// build.gradle.kts
dependencies {
  implementation(files("huangguo-release.aar"))
  // 壳的传递依赖需 App 侧另行声明：
  implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.10.2")
  implementation("androidx.media3:media3-datasource:1.11.1")
}
```

minSdk 23+（media3 1.11.x 要求；native 库向下兼容到 21）。

## 快速开始

### Swift

```swift
import OpenHuangguo

let client = try OpenHuangguoClient.create(
  options: ClientOptions(base: "https://huangguoai.com")
)
let page = try await client.feed(1, 20)
for card in page.items { print(card.title) }

let info = try await client.play(card.id, 1)
```

### Kotlin

```kotlin
val client = OpenHuangguoClient.create(
  ClientOptions(base = "https://huangguoai.com")
)
val page = client.feed(1, 20)
page.items.forEach { println(it.title) }

val info = client.play(card.id, 1)
```

## 文档索引

- [API 参考 · Swift](API-Swift)
- [API 参考 · Kotlin](API-Kotlin)
- [数据模型](Data-Models)
- [错误码与配置](Errors-and-Config)
