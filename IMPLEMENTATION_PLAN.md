# 實作計畫｜MegaPort VJ — API-First 即時視覺生成

> 版本：v0.2 ｜ 2026-03-06

---

## 里程碑總覽

| 階段 | 名稱 | 時程 | 交付物 |
|------|------|------|--------|
| M0 | API 驗證 | 1 週 | Provider adapter POC，確認延遲與品質可行 |
| M1 | 核心管線 | 2 週 | Generation Loop + Prompt Queue + 單一輸出 |
| M2 | 串流與控制 | 1 週 | WebSocket 串流 + /control 端點 + 雙緩衝 |
| M3 | 連貫性 | 1 週 | Prompt 漸變 + img2img 回饋 + seed 控制 |
| M4 | 舞台整合 | 1 週 | NDI/Syphon 輸出 + VJ 軟體對接測試 |
| M5 | 壓力測試 | 1 週 | 30 分鐘以上連續運行 + 故障恢復驗證 |

總計約 7 週，可依實際狀況壓縮或平行。

---

## M0：API 驗證（1 週）

目標：確認 ByteDance Seedream API 在舞台場景下可用。

### 任務

1. 註冊 Volcengine / BytePlus 帳號，取得 API key
2. 實作 `ByteDanceSeedreamProvider` adapter
3. 跑 benchmark：50 張圖，記錄 P50/P95 延遲
4. 同步實作 `ReplicateProvider` 作為對照組
5. 產出比較報告：延遲、品質、成本

### 通過條件

- 單張生成 P95 < 800ms
- 圖片品質主觀評分 ≥ 7/10（3 人盲測）
- API 穩定度：連續 100 次呼叫無 5xx 錯誤

### 風險與對策

| 風險 | 對策 |
|------|------|
| ByteDance API 尚未正式開放 | 改用第三方代理（如 AIML API / Novita AI）存取 Seedream |
| 延遲超標 | 降低解析度（512x512）或切換 provider |
| 帳號審核耗時 | 平行申請多個 provider |

---

## M1：核心管線（2 週）

目標：建立可持續運行的生成迴圈。

### 任務

1. FastAPI 專案骨架 + `/prompt` `/health` `/metrics` 端點
2. Prompt Queue（asyncio.Queue + 節流邏輯）
3. Generation Loop（獨立 asyncio task，定頻觸發）
4. Provider Router（BaseProvider ABC + 健康檢查 + 自動 failover）
5. Frame Buffer（in-memory ring buffer，保留最近 16 幀）
6. 基本 logging + structured JSON log

### 通過條件

- 送 prompt 後 < 5 秒內開始反映在輸出
- Generation Loop 可穩定跑 10 分鐘不中斷
- Provider 掛掉時 < 3 秒自動切換備援

---

## M2：串流與控制（1 週）

目標：前端可即時看到畫面，VJ 可即時調參。

### 任務

1. `/stream` WebSocket 端點（binary frame 推送）
2. `/control` 端點（update_params / pause / resume / switch_provider）
3. 簡易 Web 預覽頁面（純 HTML + JS，接 WebSocket 顯示幀）
4. 連線管理（心跳、斷線重連、最大連線數限制）

### 通過條件

- WebSocket 連線穩定 30 分鐘無斷線
- `/control` 調參後 < 1 秒反映在輸出
- 同時 10 個 WS 連線不影響生成效能

---

## M3：連貫性（1 週）

目標：舞台畫面不跳動、不閃爍。

### 任務

1. Prompt 漸變混合（新舊 prompt 加權過渡）
2. img2img 回饋迴路（上一幀作為下一幀的 init_image）
3. Seed 鎖定與漸變控制
4. BPM 同步參數映射（denoise_strength / guidance 隨節拍變化）

### 通過條件

- 切換 prompt 時無硬切跳幀（主觀評估）
- 幀間 SSIM > 0.6（相鄰幀結構相似度）
- BPM 模式下視覺節奏與音樂節拍同步

### 風險與對策

| 風險 | 對策 |
|------|------|
| API 不支援 img2img | 改用 prompt interpolation + seed 控制替代 |
| 漸變效果不自然 | 調整 blend_duration 與 denoise_strength 曲線 |

---

## M4：舞台整合（1 週）

目標：實際接上 VJ 軟體與投影設備。

### 任務

1. NDI 輸出模組（使用 ndi-python）
2. Syphon 輸出模組（macOS，使用 syphon-python）
3. Resolume / TouchDesigner 接收測試
4. 多螢幕 / 多解析度適配

### 通過條件

- Resolume 可穩定接收 NDI 串流
- 投影解析度 1920x1080 下不掉幀
- 端到端延遲（prompt → 投影可見）< 3 秒

---

## M5：壓力測試與故障恢復（1 週）

目標：確保演出當天不出事。

### 任務

1. 30 分鐘連續運行測試（模擬觀眾持續送 prompt）
2. Provider 故障模擬（斷網、5xx、超時）→ 驗證 failover
3. 記憶體洩漏檢測（tracemalloc）
4. 網路不穩模擬（tc netem）
5. 制定演出當天 runbook（故障排除 SOP）

### 通過條件

- 連續 60 分鐘運行，FPS 波動 < 20%
- Provider 故障後 < 5 秒恢復輸出
- 記憶體使用量穩定（無持續增長）

---

## 風險控制總表

| 風險 | 影響 | 機率 | 對策 |
|------|------|------|------|
| ByteDance API 未開放或限流 | 高 | 中 | 多 provider 備援 + 第三方代理 |
| API 延遲波動大 | 中 | 中 | 預生成緩衝 + 動態調整 FPS 目標 |
| 演出現場網路不穩 | 高 | 中 | 本地 fallback provider + 預快取幀 |
| API 成本超預算 | 中 | 低 | 設定每小時呼叫上限 + 降低解析度 |
| WebSocket 大量連線導致效能下降 | 低 | 低 | 連線數上限 + 幀推送節流 |
| img2img 不被 API 支援 | 中 | 中 | 純 prompt interpolation 替代方案 |

---

## 技術棧

| 層級 | 選擇 |
|------|------|
| 語言 | Python 3.11+ |
| Web 框架 | FastAPI + uvicorn |
| 非同步 | asyncio + httpx（API 呼叫） |
| 佇列 | asyncio.Queue（MVP）→ Redis（正式） |
| 緩衝 | in-memory ring buffer → Redis |
| 監控 | prometheus-client + structlog |
| 輸出 | ndi-python / syphon-python / WebSocket |
| 容器 | Docker（部署用） |
