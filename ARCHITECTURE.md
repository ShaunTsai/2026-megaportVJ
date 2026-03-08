# 系統架構文件｜MegaPort VJ — API-First 即時視覺生成

> 版本：v0.2 ｜ 2026-03-06
> 策略：以 ByteDance Seedream 系列 API 為主要推理後端，架構保持 provider-agnostic 可抽換。

---

## 系統總覽圖（文字版）

```
┌─────────────────────────────────────────────────────────────┐
│                      觀眾端 / VJ 操作端                       │
│  (Web UI / Telegram Bot / MIDI Controller / OSC)            │
└──────────────┬──────────────────────────────┬───────────────┘
               │ HTTP POST /prompt            │ WebSocket
               │ HTTP POST /control           │ (事件推送)
               ▼                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    API Gateway (FastAPI)                     │
│                                                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────┐  │
│  │ /prompt  │ │ /stream  │ │ /control │ │ /health       │  │
│  │          │ │ (WS)     │ │          │ │ /metrics      │  │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └───────────────┘  │
│       │             │            │                           │
│       ▼             ▼            ▼                           │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Orchestration Engine                    │    │
│  │  - Prompt Queue（節流 + 平滑混合）                    │    │
│  │  - Generation Loop（定頻觸發 API 呼叫）               │    │
│  │  - Provider Router（抽象層，切換不同 API）             │    │
│  └──────────────────────┬──────────────────────────────┘    │
└─────────────────────────┼───────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│  ByteDance   │ │  Replicate   │ │  Self-hosted │
│  Seedream    │ │  / fal.ai    │ │  (fallback)  │
│  API         │ │  API         │ │              │
└──────┬───────┘ └──────┬───────┘ └──────┬───────┘
       │                │                │
       └────────────────┼────────────────┘
                        ▼
              ┌──────────────────┐
              │  Frame Buffer    │
              │  (Redis / 記憶體)  │
              └────────┬─────────┘
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
   ┌───────────┐ ┌──────────┐ ┌──────────┐
   │ WebSocket │ │ NDI/     │ │ WebRTC   │
   │ Stream    │ │ Syphon   │ │ Stream   │
   └───────────┘ └──────────┘ └──────────┘
          │            │            │
          ▼            ▼            ▼
   ┌─────────────────────────────────────┐
   │   舞台投影 / LED Wall / VJ 軟體      │
   │   (Resolume / TouchDesigner)        │
   └─────────────────────────────────────┘
```

---

## 核心元件說明

### 1. API Gateway（FastAPI）

- 所有外部請求的單一入口
- 負責認證、限流、請求驗證
- WebSocket 管理（串流幀推送 + 控制事件）

### 2. Orchestration Engine

核心排程器，負責：

| 子模組 | 職責 |
|--------|------|
| Prompt Queue | 接收觀眾 prompt，做節流（throttle）與平滑混合（interpolation） |
| Generation Loop | 以固定頻率（目標 2-4 FPS）觸發 API 呼叫，維持輸出不中斷 |
| Provider Router | 抽象化 API 呼叫介面，支援熱切換不同 provider |
| Continuity Manager | 管理 img2img 回饋迴路、seed 控制、prompt 漸變權重 |

### 3. Provider Adapter（抽象層）

```
BaseProvider (ABC)
├── ByteDanceSeedreamProvider   ← 主要
├── ReplicateProvider           ← 備援
├── FalAIProvider               ← 備援
└── LocalInferenceProvider      ← 緊急 fallback
```

每個 adapter 實作統一介面：
- `generate(prompt, params) → image_bytes`
- `health_check() → bool`
- `get_latency_estimate() → float`

### 4. Frame Buffer

- 雙緩衝設計：前台播放 / 後台生成
- 儲存最近 N 幀供 img2img 回饋使用
- 可用 Redis 或 in-memory ring buffer

### 5. 輸出層

| 輸出方式 | 用途 |
|----------|------|
| WebSocket binary | Web 前端即時預覽 |
| NDI / Syphon | 專業 VJ 軟體串接 |
| WebRTC | 遠端監控 / 多螢幕同步 |

---

## 環境變數（佔位）

```env
# === Provider: ByteDance / Volcengine ===
BYTEDANCE_API_KEY=<your-api-key>
BYTEDANCE_API_BASE_URL=<volcengine-or-byteplus-endpoint>
BYTEDANCE_MODEL_ID=seedream-3.0

# === Provider: Replicate (備援) ===
REPLICATE_API_TOKEN=<your-replicate-token>

# === Provider: fal.ai (備援) ===
FAL_KEY=<your-fal-key>

# === 系統設定 ===
REDIS_URL=redis://localhost:6379
TARGET_FPS=3
PROMPT_BLEND_WINDOW_SEC=1.5
MAX_CONCURRENT_API_CALLS=2
WS_MAX_CONNECTIONS=50
```

---

## 設計原則

1. Provider-agnostic — 任何 text-to-image API 都能透過 adapter 接入
2. 不中斷 — Generation Loop 獨立於 prompt 輸入，永遠有幀輸出
3. 漸變不硬切 — prompt 更新走平滑混合，避免舞台畫面跳動
4. 可觀測 — 每個環節都有 metrics 與 health check
5. 低耦合 — 輸出層與生成層分離，VJ 軟體可自由選擇串接方式
