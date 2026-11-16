# API 参考 · Kotlin

包 `dev.openhuangguo`，主类 `OpenHuangguoClient`。所有网络方法是 `suspend` 函数：失败抛 `HuangguoException`，协程取消会取消底层 Go 调用。

## 创建客户端

```kotlin
fun create(options: ClientOptions = ClientOptions()): OpenHuangguoClient  // companion，@JvmStatic @JvmOverloads
```

`ClientOptions`：

```kotlin
data class ClientOptions(
  val base: String? = null,                       // 默认 https://huangguoai.com
  val proxy: String? = null,                      // 显式代理；"" 强制直连；null 走环境变量
  val credTrustOrigins: Map<String, Boolean>? = null,
  val tokenStore: TokenStore? = null,             // Keystore 等持久化
  val logger: ((String) -> Unit)? = null,
)
```

启动时若 `tokenStore.load()` 有值，自动经 `SetTokenJSON` 恢复。base 非法 / 代理非法 / token origin 不匹配都会抛 `HuangguoException`。

```kotlin
val client = OpenHuangguoClient.create(
  ClientOptions(base = "https://huangguoai.com", tokenStore = myStore)
)
```

`TokenStore`（须线程安全）：

```kotlin
interface TokenStore {
  fun load(): String?
  fun save(json: String)
  fun clear()
}
```

`json` 为 `{origin, token, generation}`，原样保存即可。

## 账号

| 方法 | 返回 |
|---|---|
| `login(username, password)` | `AuthResult` |
| `register(username, password, email = "")` | `AuthResult` |
| `logout()` | `Unit` |
| `me()` | `User` |

`login` / `register` / `logout` 成功后先写持久化再返回；写失败抛异常。

```kotlin
data class AuthResult(val user: String = "")   // user 为原始 JSON 字符串
```

## 列表 / 详情

| 方法 | 返回 |
|---|---|
| `feed(page = 1, size = 20)` | `VideoCardPage` |
| `category(cate, page = 1, size = 20)` | `VideoCardPage` |
| `rank(kind = "hot")` | `RankPage` |
| `search(q, page = 1, size = 20)` | `SearchResult` |
| `posts(page = 1, size = 20)` | `PostPage` |
| `post(id: Long)` | `Post` |
| `video(id: Long)` | `Detail` |
| `play(id: Long, ep: Int)` | `PlayInfo` |

## 评论 / 互动

| 方法 | 返回 |
|---|---|
| `comments(id: Long, ep: Int, page = 1, size = 20)` | `CommentPage` |
| `commentSend(id: Long, ep: Int, text: String, replyId: Long = 0)` | `String` |
| `like(id: Long, ep: Int, on: Boolean)` | `Unit` |
| `collect(id: Long, on: Boolean)` | `Unit` |
| `follow(uid: Long, on: Boolean)` | `Unit` |
| `postLike(id: Long, on: Boolean)` | `Unit` |
| `postCollect(id: Long, on: Boolean)` | `Unit` |
| `postComments(id: Long, page = 1, size = 20)` | `CommentPage` |

## 线路

```kotlin
suspend fun setBase(base: String)
```

切线路：更新 base、清 token 并持久化。成功后需重新登录。

## 媒体纯函数

| 方法 | 返回 | 说明 |
|---|---|---|
| `decryptCover(data: ByteArray)` | `ByteArray` | 封面 AES 解密，明文透传 |
| `rewritePlaylist(upstream, scheme, host, text)` | `String` | 改写 HLS 清单 URI |
| `fetchSegment(url, headers: Map<String, String>)` | `SegmentResult` | 拉分片，Range/206 |

```kotlin
data class SegmentResult(
  val status: Int = 0,
  val headers: Map<String, String> = emptyMap(),
  val body: String = "",        // base64 字节
)
```

## 集成注意

- 产物是完整壳 AAR（`huangguo-release.aar`），内含 Kotlin 壳 + `core.jar` + jni。
- 需在 App 侧声明传递依赖：`kotlinx-coroutines-core:1.10.2`、`androidx.media3:media3-datasource:1.11.1`。
- minSdk 23+。

详细错误码见 [错误码与配置](Errors-and-Config)，数据模型见 [数据模型](Data-Models)。
