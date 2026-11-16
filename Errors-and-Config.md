# 错误码与配置

## 错误对象

所有失败经 Core 转换成统一信封，移动端抛出的错误包含 4 个字段：

```json
{ "code": "TRANSPORT", "message": "...", "retryable": true, "retryAfterMs": 0 }
```

Swift 为 `HuangguoError`，Kotlin 为 `HuangguoException`，字段相同。

## 错误码

| code | 含义 | 典型场景 |
|---|---|---|
| `CANCELLED` | 调用被取消 | Swift `Task.cancel()` / Kotlin 协程取消 |
| `AUTHENTICATION_REQUIRED` | 需要登录 / 鉴权失败 | HTTP 401/403；未登录调用需鉴权接口；恢复的 token origin 与 base 不匹配 |
| `API_ERROR` | 业务错误 | 服务端 `status != 1` 且带 `msg` |
| `INVALID_BASE` | base / 凭据配置非法 | 非 HTTPS 纯 origin；向镜像发送密码或 Bearer |
| `RETRYABLE` | 可重试的失败 | HTTP 408/425/429/5xx；临时网络错误 |
| `TRANSPORT` | 传输层错误 | 连接失败、超时；目标 / 代理守卫拒绝 |
| `UNKNOWN` | 其他 | 响应体异常、解码失败等 |

`retryable` 指示是否可重试；`retryAfterMs` 为服务端建议的重试等待（当前版本恒为 0）。

## 重试策略

- 只有**无 body 的 GET**（允许带 token）与播放接口 POST 参与重试；登录 / 注册 / 写操作不重试。
- HTTP 408 / 425 / 429 / 5xx 与临时网络故障（超时、连接重置）可重试；401/403 及其他 4xx 不重试。
- 默认最多 3 次尝试，带退避抖动。
- 用户取消（CANCELLED）永不重试。

## 线路与凭据

- base 规范化为 **HTTPS + 纯 origin**（无路径 / query / userinfo）。
- 默认信任 `huangguoai.com` 与 `huangguoai.ai`；可用 `credTrustOrigins` 追加。
- **镜像默认只供游客**：不会向非信任 origin 发送密码或 Bearer。媒体请求从不自动携带鉴权。
- 切线路（`setBase`）会 `generation++` 并清空 token——旧 token 不会跨域名使用；需重新登录。
- token 与 origin 绑定：恢复时若 token 的 origin 与当前 base 不一致，直接拒绝（抛出 AUTHENTICATION_REQUIRED）。

## 代理

优先级：`options.proxy`（显式）> `HGHUB_PROXY` > `HTTPS_PROXY`/`ALL_PROXY`/`HTTP_PROXY`。

- `options.proxy = ""`（显式空串）强制直连。
- 环境变量回退遵循 `NO_PROXY`（支持端口、CIDR、前导点子域、`*`）；显式代理不走 NO_PROXY。
- 拒绝 SOCKS 代理；代理 URL 与目标 URL 分开校验；错误 / 日志中凭据已脱敏。
- 内网 / 回环目标一律拒绝；媒体重定向逐跳校验，最多 5 跳，禁止 HTTPS→HTTP 降级。

## Token 持久化边界

- 默认内存 store；移动端由宿主接 Keychain / Keystore（经 `SetTokenJSON` / `GetTokenJSON` 桥接）。
- **Clear / Save 失败一律视为硬错误上报，不静默成功**：持久化失败时磁盘仍可能留有旧 token + generation，首版不保证跨重启的登出 / 切域名退出生效，宿主须重试 / 上报。
- 登录 / 注册 / 登出 / 切线路的 async 流程必须「先写持久化成功，再 resolve」。
