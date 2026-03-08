# API 規格文件｜MegaPort VJ — 即時視覺生成系統

> 版本：v0.2 ｜ 2026-03-06
> Base URL: `http://<host>:8000/api/v1`

---

## 端點總覽

| 方法 | 路徑 | 說明 |
|------|------|------|
| POST | `/prompt` | 提交新的生成 prompt |
| GET (WS) | `/stream` | WebSocket 即時幀串流 |
| POST | `/control` | 運行時參數控制 |
| GET | `/health` | 系統健康檢查 |
| GET | `/metrics` | Prometheus 格式指標 |

---

## 1. POST `/prompt`

提交觀眾或 VJ 的 prompt，進入排程佇列。

### Request

```json
{
  "prompt": "賽博龐克城市天際線，霓虹燈雨夜",
  "priority": "normal",
  "blend_mode": "crossfade",
  "blend_duration_sec": 1.5,
  "style_preset": "cyberpunk",
  "negative_prompt": "blurry, low quality",
  "metadata": {
    "source": "audience",
    "user_id": "anon-382"
  }
}
```

| 欄位 | 型別 | 必填 | 說明 |
|------|------|------|------|
| prompt | string | ✅ | 生成用文字描述 |
| priority | enum | ❌ | `low` / `normal` / `high` / `vj_override`，預設 `normal` |
| blend_mode | enum | ❌ | `crossfade` / `hard_cut` / `morph`，預設 `crossfade` |
| blend_duration_sec | float | ❌ | 混合過渡秒數，預設 1.5 |
| style_preset | string | ❌ | 預設風格名稱（對應後端 prompt template） |
| negative_prompt | string | ❌ | 負面提示詞 |
| metadata | object | ❌ | 自訂附加資訊 |

### Response `202 Accepted`

```json
{
  "id": "prompt-a1b2c3",
  "status": "queued",
  "position": 3,
  "estimated_apply_sec": 4.5
}
```

### 錯誤

| 狀態碼 | 情境 |
|--------|------|
| 400 | prompt 為空或超過長度限制 |
| 429 | 佇列已滿，請稍後重試 |
| 503 | 系統暫停生成中 |

---

## 2. GET `/stream` (WebSocket)

建立 WebSocket 連線，接收即時生成幀與系統事件。

### 連線

```
ws://<host>:8000/api/v1/stream?token=<optional-auth-token>&format=jpeg&quality=80
```

| 參數 | 型別 | 必填 | 說明 |
|------|------|------|------|
| token | string | ❌ | 認證 token |
| format | enum | ❌ | `jpeg` / `png` / `webp`，預設 `jpeg` |
| quality | int | ❌ | 壓縮品質 1-100，預設 80 |

### 伺服器推送事件（Server → Client）

所有訊息為 JSON text frame，二進位幀為圖片資料。

#### 事件：`frame`（二進位）

直接推送 binary frame（圖片 bytes），前一個 text frame 帶 metadata：

```json
{
  "event": "frame_meta",
  "frame_id": 1042,
  "timestamp_ms": 1709740800000,
  "prompt_id": "prompt-a1b2c3",
  "generation_ms": 320,
  "provider": "bytedance"
}
```

緊接一個 binary message = 該幀圖片。

#### 事件：`prompt_applied`

```json
{
  "event": "prompt_applied",
  "prompt_id": "prompt-a1b2c3",
  "prompt": "賽博龐克城市天際線",
  "blend_progress": 0.0
}
```

#### 事件：`blend_progress`

```json
{
  "event": "blend_progress",
  "from_prompt_id": "prompt-x1y2z3",
  "to_prompt_id": "prompt-a1b2c3",
  "progress": 0.65
}
```

#### 事件：`system_status`

```json
{
  "event": "system_status",
  "fps": 3.1,
  "queue_depth": 2,
  "active_provider": "bytedance",
  "buffer_health": "ok"
}
```

#### 事件：`error`

```json
{
  "event": "error",
  "code": "PROVIDER_TIMEOUT",
  "message": "API 回應逾時，已切換備援",
  "fallback_provider": "replicate"
}
```

### 客戶端指令（Client → Server）

```json
{
  "action": "ping"
}
```

```json
{
  "action": "set_quality",
  "quality": 60
}
```

---

## 3. POST `/control`

運行時調整生成參數，供 VJ 操作員使用。

### Request

```json
{
  "action": "update_params",
  "params": {
    "target_fps": 4,
    "denoise_strength": 0.6,
    "guidance_scale": 7.5,
    "seed_lock": true,
    "seed": 42,
    "style_preset": "abstract_fluid",
    "bpm": 128,
    "beat_sync": true
  }
}
```

### 支援的 action

| action | 說明 |
|--------|------|
| `update_params` | 更新生成參數（部分更新，只傳要改的欄位） |
| `pause` | 暫停生成（輸出凍結在最後一幀） |
| `resume` | 恢復生成 |
| `clear_queue` | 清空 prompt 佇列 |
| `switch_provider` | 手動切換 API provider |
| `snapshot` | 將當前幀存檔 |

### `switch_provider` 範例

```json
{
  "action": "switch_provider",
  "provider": "replicate"
}
```

### Response `200 OK`

```json
{
  "status": "applied",
  "action": "update_params",
  "applied_at": "2026-03-06T20:00:00+08:00"
}
```

---

## 4. GET `/health`

### Response `200 OK`

```json
{
  "status": "healthy",
  "uptime_sec": 3600,
  "generation_loop": "running",
  "active_provider": "bytedance",
  "providers": {
    "bytedance": { "status": "ok", "latency_ms": 310 },
    "replicate": { "status": "ok", "latency_ms": 520 },
    "local": { "status": "unavailable" }
  },
  "queue_depth": 1,
  "ws_connections": 5,
  "buffer_frames": 8
}
```

若任一關鍵元件異常，回傳 `503`。

---

## 5. GET `/metrics`

Prometheus 格式，供 Grafana 等監控工具抓取。

```
# HELP megaportvj_frames_generated_total Total frames generated
# TYPE megaportvj_frames_generated_total counter
megaportvj_frames_generated_total{provider="bytedance"} 12042

# HELP megaportvj_generation_latency_ms Frame generation latency
# TYPE megaportvj_generation_latency_ms histogram
megaportvj_generation_latency_ms_bucket{le="200"} 1020
megaportvj_generation_latency_ms_bucket{le="500"} 11800
megaportvj_generation_latency_ms_bucket{le="1000"} 12040

# HELP megaportvj_prompt_queue_depth Current prompt queue depth
# TYPE megaportvj_prompt_queue_depth gauge
megaportvj_prompt_queue_depth 2

# HELP megaportvj_provider_errors_total Provider error count
# TYPE megaportvj_provider_errors_total counter
megaportvj_provider_errors_total{provider="bytedance",type="timeout"} 3

# HELP megaportvj_ws_connections Active WebSocket connections
# TYPE megaportvj_ws_connections gauge
megaportvj_ws_connections 5

# HELP megaportvj_fps Current output FPS
# TYPE megaportvj_fps gauge
megaportvj_fps 3.1
```

---

## 認證（預留）

目前 MVP 階段不強制認證。正式部署時：

- `/prompt` — 可選 Bearer token 或 API key header
- `/stream` — query param `token` 或首次 WS 訊息帶 auth
- `/control` — 必須認證（VJ 操作員專用）
- `/health` `/metrics` — 內網存取或 basic auth

```
Authorization: Bearer <MEGAPORTVJ_API_TOKEN>
```

---

## 速率限制

| 端點 | 限制 |
|------|------|
| `/prompt` | 每 IP 10 req/min（觀眾）；VJ override 無限制 |
| `/control` | 30 req/min |
| `/stream` | 最多 50 同時連線 |
