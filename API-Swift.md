# API 参考 · Swift

模块 `OpenHuangguo`，主要类型 `OpenHuangguoClient`。所有网络方法都是 `async throws`：
失败抛 `HuangguoError`，`Task.cancel()` 抛 `CancellationError`。

## 创建客户端

```swift
public static func create(options: ClientOptions = ClientOptions()) throws -> OpenHuangguoClient
```

- `options.base`：线路 origin，默认 `https://huangguoai.com`。支持切到 `https://huangguoai.ai` 或镜像。
- `options.proxy`：显式代理 URL。传空串 `""` 强制直连；不传（nil）走环境变量（`HGHUB_PROXY` / `HTTPS_PROXY` / `ALL_PROXY`，遵循 `NO_PROXY`）。
- `options.credTrustOrigins`：额外的凭据信任 origin 映射（默认已信任 `huangguoai.com` / `huangguoai.ai`）。镜像默认不接收密码 / Bearer。
- `options.tokenStore`：实现 `TokenStoring` 的持久化（Keychain 等）。启动时自动 `load()` 并经 `SetTokenJSON` 恢复。
- `options.logger`：`(String) -> Void`，接收 Core 日志行。

> 创建是 `throws`：base 非法（非 HTTPS 纯 origin）、代理 URL 非法、或恢复的 token origin 与 base 不匹配都会抛错。

```swift
let client = try OpenHuangguoClient.create(
  options: ClientOptions(base: "https://huangguoai.com", tokenStore: myStore)
)
```

## 账号

| 方法 | 返回 | 说明 |
|---|---|---|
| `login(_ username: String, _ password: String)` | `AuthResult` | 登录后 token 写入 store |
| `register(_ username: String, _ password: String, _ email: String = "")` | `AuthResult` | 注册 |
| `logout()` | `Void` | 登出，清 token + generation++ |
| `me()` | `User` | 当前用户 |

`login` / `register` / `logout` 成功后**先写持久化，写入成功才 resolve**；持久化失败会抛错（不会静默成功）。

## 列表 / 详情

| 方法 | 返回 |
|---|---|
| `feed(_ page: Int = 1, _ size: Int = 20)` | `VideoCardPage` |
| `category(_ cate: String, _ page: Int = 1, _ size: Int = 20)` | `VideoCardPage` |
| `rank(_ kind: String = "hot")` | `RankPage` |
| `search(_ q: String, _ page: Int = 1, _ size: Int = 20)` | `SearchResult` |
| `posts(_ page: Int = 1, _ size: Int = 20)` | `PostPage` |
| `post(_ id: Int64)` | `Post` |
| `video(_ id: Int64)` | `Detail` |
| `play(_ id: Int64, _ ep: Int)` | `PlayInfo` |

`play` 会先试新接口（`/episodes/{ep}/playback`），失败或无地址时回退旧接口（`GET /play?ep=`），并回填 `streams`。

## 评论 / 互动

| 方法 | 返回 |
|---|---|
| `comments(_ id: Int64, _ ep: Int, _ page: Int = 1, _ size: Int = 20)` | `CommentPage` |
| `commentSend(_ id: Int64, _ ep: Int, _ text: String, _ replyID: Int64 = 0)` | `String` |
| `like(_ id: Int64, _ ep: Int, _ on: Bool)` | `Void` |
| `collect(_ id: Int64, _ on: Bool)` | `Void` |
| `follow(_ uid: Int64, _ on: Bool)` | `Void` |
| `postLike(_ id: Int64, _ on: Bool)` | `Void` |
| `postCollect(_ id: Int64, _ on: Bool)` | `Void` |
| `postComments(_ id: Int64, _ page: Int = 1, _ size: Int = 20)` | `CommentPage` |

## 线路

```swift
public func setBase(_ base: String) async throws
```

切线路：规范化后更新 base、`generation++`、清空 token 并持久化。成功后需重新登录。

## 媒体纯函数

无状态工具，不发起带鉴权的请求；播放器资源加载（URI 映射 / Range / 子清单递归）由宿主 App 负责。

| 方法 | 返回 | 说明 |
|---|---|---|
| `decryptCover(_ data: Data)` | `Data` | 封面 AES-128-CBC 解密；明文图片透传 |
| `rewritePlaylist(_ upstream: String, _ scheme: String, _ host: String, _ text: String)` | `String` | 改写 HLS 清单 URI 为 `scheme://host/seg?u=<pct>` |
| `fetchSegment(_ url: String, _ headers: [String: String])` | `SegmentResult` | 拉取分片，转发 Range，返回 206 + headers |

`SegmentResult`：

```swift
public struct SegmentResult: Decodable, Sendable {
  public var status: Int          // 206 等
  public var headers: [String: String]
  public var body: String         // base64 编码的字节
}
```

## 配置与错误类型

```swift
public struct ClientOptions: Sendable {
  public var base: String?
  public var proxy: String?
  public var credTrustOrigins: [String: Bool]?
  public var tokenStore: (any TokenStoring)?
  public var logger: (@Sendable (String) -> Void)?
}

public protocol TokenStoring: Sendable {
  func load() throws -> String?
  func save(_ json: String) throws
  func clear() throws
}
```

`TokenStoring` 实现必须线程安全（任意 Go goroutine 可调用）。`json` 为 `{origin, token, generation}` 的序列化串，宿主不解析、原样保存即可。

详细错误码见 [错误码与配置](Errors-and-Config)，数据模型见 [数据模型](Data-Models)。
