## 1. `createWasm` 失败的影响

### 同步失败（返回 `false`）
在 `PluginConfig` 构造函数中调用时，若同步返回 `false`，直接**抛出 `WasmException`**，导致 xDS 配置更新失败，插件无法加载。

### 异步失败（回调传入 `nullptr`）
`cb(nullptr)` 的触发场景：
- 代码为空（`code.empty()`）
- Wasm VM 无法创建（`!wasm || wasm->wasm()->isFailed()`）
- 远端代码在 negative cache 期内（10 秒内）
- `nack_on_code_cache_miss = true` 时 cache miss

后续行为取决于 `failure_policy`：

| failure_policy | 影响 |
|---|---|
| `FAIL_OPEN` | 跳过该 filter，流量正常转发（静默失败） |
| `FAIL_CLOSED`（默认） | 所有请求返回 `503 ServiceUnavailable`（`wasm_fail_stream`） |
| `FAIL_RELOAD` | 按 backoff 间隔尝试从 `base_wasm_` clone，**不重新 fetch** |

---

## 2. 相关 Stats 指标

### Remote Load 指标（前缀 `wasm.`）

| 指标名 | 类型 | 含义 |
|---|---|---|
| `wasm.remote_load_cache_hits` | Counter | 远端代码缓存命中 |
| `wasm.remote_load_cache_negative_hits` | Counter | 命中 negative cache（fetch 失败期内） |
| `wasm.remote_load_cache_misses` | Counter | 缓存未命中 |
| `wasm.remote_load_fetch_successes` | Counter | 远端代码拉取成功 |
| `wasm.remote_load_fetch_failures` | Counter | 远端代码拉取失败 |
| `wasm.remote_load_cache_entries` | Gauge | 当前缓存条目数 |

### `UnableToCreateVm` 没有对应指标
`UnableToCreateVm` 是 `WasmEvent` 枚举值，在 `CreateStatsHandler::onEvent` 中落入 `default` 分支，**不递增任何计数器**。观测 VM 创建失败应通过：
- 日志：`"Unable to create Wasm"`（trace 级别）
- 插件加载时抛出的 `WasmException`

---

## 3. Fetch 失败重试机制

### Negative Caching
```
fetch 失败 → e.code = "" 写入 cache
              ↓
下次 createWasm 被调用
              ↓
now - fetch_time < 10s (CODE_CACHE_SECONDS_NEGATIVE_CACHING)
    ├─ YES → RemoteLoadCacheNegativeHit，cb(nullptr)，不重试
    └─ NO  → fetch = true，重新发起 fetch
```

- fetch 失败后 **10 秒内**不会重新发起网络请求
- 重试是**被动触发**的，依赖下一次 `createWasm` 调用
- **没有主动定时重试机制**

---

## 4. `createWasm` 的触发时机

| 触发时机 | 是否调用 `createWasm` | 说明 |
|---|---|---|
| xDS 推送新配置 | ✅ | 重建 `PluginConfig`，可触发新一轮 fetch |
| Envoy 服务器启动 | ✅ | `onServerInitialized` 调用一次 |
| `FAIL_RELOAD` 重载 | ❌ | 只从已有 `base_wasm_` clone，不重新 fetch |
| 请求到来 | ❌ | 不触发 |
| 定时器 | ❌ | 不存在 |

> **结论**：若初始 fetch 失败，唯一能触发重试的方式是**收到新的 xDS 配置更新**（重新推送 Listener/FilterChain）或**重启 Envoy**。
