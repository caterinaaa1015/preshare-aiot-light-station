# PreShare 拍攝光線感測站

**物聯網概論與應用｜第十二組｜AIoT 期末實作 Part 1**

以既有的 SSAT++ 照片轉妝研究原型為基礎，規劃加入 **Ameba Pro Mini（報告標註 AMB82 MINI）＋BH1750**，記錄拍攝前的環境照度，改善拍攝條件缺少紀錄的問題。

> **目前進度：Part 1。感測器尚未接線，沒有硬體實測結果。** 既有影像系統已能產生自然轉妝與局部候選，但尚未證明穩定的隱私防護效果。

## 已完成與待完成

| 工作 | 狀態與證據範圍 |
| --- | --- |
| 單張照片卸妝估計、妝容轉移 | 既有 Demo 與圖片交接包已跑通；本庫提供不含權重的程式快照 |
| 眼唇合成、濃淡調整、前後比較與下載 | 既有 Demo 已完成；本庫快照為精簡圖片版本，與完整研究網站功能不完全相同 |
| 局部候選最佳化 | Part 1 設定：IR-SE50、25 步、8/255；逐張最佳化，不重訓模型 |
| CompreFace 代表案例 | 已有報告數值，見下表；不是成功率，也不是同一人的機率 |
| Chrome 擴充套件 | PDF 記載連線與三張結果預覽已通過；本庫不包含擴充套件封裝 |
| BH1750 選型與接線規劃 | Part 1 已整理，硬體未實作 |
| I²C Scan、LED、四種感測情境 | Part 2 待實作，沒有執行紀錄 |
| MQTT、Dashboard、光線不合格時阻止送模型 | 加分規劃，尚未整合 |
| 課程 Demo 影片 | 待錄製，沒有影片網址 |

## 系統架構

```mermaid
flowchart LR
  subgraph Planned[Part 2 規劃：尚未接線]
    L[BH1750 照度感測] --> M[Ameba Pro Mini]
    M --> S[Serial Monitor 與紅綠 LED]
    M -.未整合.-> R[拍攝條件紀錄]
  end
  subgraph Existing[既有圖片研究原型]
    A[來源照片與參考妝容] --> B[SSAT++ 卸妝估計]
    B --> C[重新分割與妝容轉移]
    C --> D[眼唇合成與自然度檢查]
    D --> E[上眼局部候選最佳化]
    D --> F[CompreFace 與下游換臉評估]
    E --> F
  end
  R -.未整合.-> A
```

## Part 1 代表案例

以下是報告引用的 **2026-11-26 單一代表案例**，由使用者提供的報告轉錄，本次未重新呼叫 CompreFace。所有「同人照」均指同一張獨立同人參考照。

| 配對 | CompreFace 相似度 |
| --- | ---: |
| 同人照 vs 原圖 | 0.96997 |
| 同人照 vs 自然轉妝 | 0.98034 |
| 同人照 vs 候選 | 0.94213 |
| 同人照 vs 原圖換臉輸出 | 0.55053 |
| 同人照 vs 候選換臉輸出 | 0.55584 |
| 目標照 vs 候選換臉輸出 | 0.98581 |

候選相較原圖下降 **0.02784**，但候選換臉輸出相較原圖換臉輸出反而上升 **0.00531**。不能據此宣稱防護成功；未校準驗證門檻，不能計算 Attack Success Rate。

- [完整結果解讀](docs/results.md)
- [資料 CSV](data/part1_metrics.csv)
- [研究限制與證據狀態](docs/progress.md)
- [本次整理的驗證紀錄](docs/validation.md)

## 快速使用

### 不需 GPU：重算報告數值

只需 Python 3.10 以上，不需安裝第三方套件。

```bash
python3 analysis/reproduce_part1_metrics.py
python3 -m unittest discover -s tests -v
python3 tools/check_source.py
```

Windows 可將 `python3` 換成 `py -3`。

### 執行既有圖片原型

程式在 [`ai_snapshot/`](ai_snapshot/README.md)。這是 2026-11-27 圖片交接包的程式快照，對應 Part 1 的 8/255、25 步設定，**不含模型權重與人臉照片**。請先依該目錄說明準備環境、權重和有權使用的照片；僅下載本庫不能立即推論。

本次檢查程式語法、必要相依檔案與報告數值；沒有在移除權重的新快照上重跑模型。舊交接包的成功測試不等同新電腦安裝驗證。

### 準備 Part 2

1. [接線與板卡核對](docs/hardware-plan.md)。
2. [四種硬體測試計畫](docs/test-plan.md)。
3. 實測後填寫 [`hardware/test-results-template.csv`](hardware/test-results-template.csv)，保留 Serial log、照片與影片。
4. 再實作 MQTT 與網站接合；本庫目前沒有已驗證的感測器韌體。

## 目錄

```text
ai_snapshot/       既有圖片原型程式，不含模型與照片
analysis/          報告數值重算工具，僅使用標準函式庫
data/              報告中已存在的匿名數值
hardware/          BOM 與未執行的測試紀錄模板
docs/              架構、進度、硬體規劃、結果及參考資料
firmware/          Part 2 待實作入口說明（沒有已跑通韌體）
tests/             報告數值與資料格式檢查
tools/             程式語法與公開內容檢查
```

## 範圍、來源與公開內容

本庫以《AIoT 期末實作 Part 1：PreShare 拍攝光線感測站》PDF 為進度依據。報告與本庫不把 AI 卸妝估計當成真實素顏，不把局部降分當成穩定防護，也不把照度門檻當成經驗證的照片品質標準。

原 PDF 含學號與人像，不直接納入公開版本；模型權重、個人照片、API 金鑰、私人服務位址與歷史輸出亦排除。個人資料與模型授權應另行確認，見 [NOTICE](NOTICE.md)。

[參考資料與授權](docs/references.md) · [AI 使用紀錄](docs/ai-use.md) · [後續工作](docs/roadmap.md)
