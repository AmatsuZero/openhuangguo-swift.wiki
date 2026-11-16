# 数据模型

接口返回类型由 `bindings/huangguo/sdk/model` 的具名 Go 类型定义，生成器产出 Swift（`Types.swift`）与 Kotlin（`Types.kt`）版本。

- **JSON wire 名**为 snake_case（下表所列），Go 使用原名。
- Swift / Kotlin 生成类型把它们转成 camelCase（如 `episode_count` → `episodeCount`、`video_id` → `videoId`），并实现 `Codable` / `Hashable` / `Sendable`（Swift）、`fromJson`（Kotlin companion）。

## 分页

```go
type Pagination struct {
  page, pages, size, total int
}
```

分页返回都是「`items` + `pagination`」结构：

| 类型 | items 元素 | 额外字段 |
|---|---|---|
| `VideoCardPage` | `VideoCard` | — |
| `PostPage` | `Post` | — |
| `CommentPage` | `Comment` | `ep`, `revision?`, `reset?` |
| `SearchResult` | `VideoCard` | `keyword` |
| `RankPage` | `RankItem` | `type`（榜种） |

## 视频卡片 · VideoCard

`id, title, cover, description?, tags[], score, episode_count, total_episodes, duration?, hot, like_count, collect_count, comment_count, is_finished, is_original, created_at?, last_ep_at?, new_at?, author?(Author)`

`Author`：`id, name, avatar?, followers?`

## 详情 · Detail

`id, title, description, cover, tags[], tag_links?[](TagLink), score, episode_count, total_episodes, episodes[](Episode), counts(DetailCounts), author(DetailAuthor), interaction?(Interaction), video_url?, video_url_hevc?, is_finished, is_original, video_type?, duration?, created_at?`

- `Episode`：`ep_num, title, duration, status`
- `TagLink`：`name, url`
- `DetailCounts`：`collect, comment, hot, like`
- `DetailAuthor`：`id, name, avatar?, is_following?, following?, like_count?`
- `Interaction`：`collected, liked, liked_ep?`

## 播放 · PlayInfo

`id, ep_num, duration, title, video_url, video_url_hevc?, streams?(Streams)`

- `Streams`：`main?, hevc?, preview?`

`play()` 保证 `streams` 回填（新接口缺字段时用 `video_url` 等补齐）。

## 排行条目 · RankItem

`rank, video_id, title, cover, tags[], score, cate_name, episode_count, is_finished, metric_label, metric_value, metrics(RankMetrics)`

`RankMetrics`：`collect, comment, like, play`

## 评论 · Comment

`id, user_id, nickname, avatar, avatar_color, text, time, created_at?, like_count, liked, reply_count, reply_id, reply_list?[](Comment), is_pinned?, ip_region?`

`reply_list` 是递归的回复列表。

## 帖子 · Post

`id, title, desc?, content?, cover, tags[], hot, video_url?, video_id?, author?(PostAuthor), counts?(PostCounts), created_at?, publish_time?`

- `PostAuthor`：`id, name, avatar?, is_following?`
- `PostCounts`：`like, comment, collect, share?, hot?`

## 用户 · User

`id, username, nickname, avatar, avatar_color, sign?, desc?, user_type?, counts?(map[string]int64), interactions?(UserInteractions)`

- `UserInteractions`：`like_video_ids[], favorite_video_ids[], follow_user_ids[], like_video_episodes[](LikeVideoEpisode)`
- `LikeVideoEpisode`：`video_id, ep`

## 账号结果 · AuthResult

登录 / 注册返回 `AuthResult`，其 `user` 是用户对象的原始 JSON（Swift 为 `Data`，Kotlin 为 `String`）。token 本身不在此结构里——它由 Core 写入原生 `TokenStore`。
