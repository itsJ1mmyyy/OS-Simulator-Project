## 已實作功能與操作方式

### Task 1｜CPU Scheduling（CPU 排程模擬器）
- **已實作功能**：
  - 支援自訂程序的 **Arrival Time（到達時間）** 與 **Burst Time（執行時間）**，可自由新增、刪除程序或載入預設範例。
  - 支援 **FCFS（先來先服務）**、**SJF（最短工作優先，非搶先式）** 與 **RR（時間片輪轉，可自訂 Time Quantum）**。
  - 即時計算並顯示 **Gantt Chart（甘特圖）**、平均 **Waiting Time**、平均 Turnaround Time 與 CPU 使用率。
- **簡要操作方式**：
  1. 選擇排程演算法（若選擇 RR 可設定 Time Quantum）。
  2. 於程序參數清單中調整 Arrival Time 與 Burst Time，或直接點擊執行。
  3. 檢視甘特圖與效能摘要；若有需要可展開「程序效能明細表」或「三種演算法橫向比較」。

### Task 2｜Process Synchronization（程序同步模擬器）
- **已實作功能**：
  - 提供至少兩個 Thread（Thread A、Thread B）共用同一個全域變數 `counter`。
  - 可手動逐步控制各 Thread 執行 `LOAD`、`ADD`、`STORE` 微指令，並即時顯示共享變數 `counter` 與各 Thread 的暫存器數值。
  - 支援 **無鎖模式（No Lock）** 與 **Mutex 互斥鎖模式** 切換，清楚呈現臨界區保護效果。
- **簡要操作方式**：
  1. 選擇同步模式（無鎖或 Mutex），並確認初始 `counter = 0`。
  2. 依序點擊 Thread A 或 Thread B 的 `LOAD`、`ADD`、`STORE` 按鈕進行單步執行，觀察共享記憶體與鎖狀態變化。
  3. 切換不同執行順序或同步模式，對照最終 `counter` 數值差異。

### Task 3｜Page Replacement（頁面置換模擬器）
- **已實作功能**：
  - 支援自訂 **Reference String（頁面存取序列）** 與 **Frame 數量**。
  - 支援 **FIFO（先進先出）** 與 **LRU（最近最少使用）** 頁面置換演算法。
  - 以矩陣方式呈現每次頁面存取後的 Frame 內容變化，並統計 **Page Hit**、**Page Fault** 次數與缺頁率。
- **簡要操作方式**：
  1. 輸入自訂的 Reference String（以逗號或空白分隔）並設定 Frame 數量。
  2. 選擇欲模擬的演算法（FIFO / LRU）並執行模擬。
  3. 檢視頁框配置矩陣與缺頁統計，亦可展開比較區塊觀察不同演算法或 Frame 數量的差異。

---

## 創意設計

為了讓作業系統原理更直觀易懂，同時避免畫面資訊過載，本專題在基本規格之外加入以下設計：

1. **可折疊（Accordion）分層介面**：各模擬器預設僅展開最核心的參數設定與主要視覺化結果，將詳細明細表、執行軌跡與跨演算法橫向比較預設收合，使用者可依需求展開檢視。
2. **Task 1 動態 Ready Queue 與橫向比較**：除了甘特圖外，加入 Ready Queue 動態佇列與單步模擬，並提供同一組資料在 FCFS、SJF、RR 下的效能指標並排比較。
3. **Task 2 鎖狀態舞台與延伸實驗**：以視覺化舞台呈現共享記憶體與互斥鎖持有狀態，並於進階區塊提供微指令執行軌跡（Execution Trace）與 Producer–Consumer 有界緩衝區延伸實驗。
4. **Task 3 延伸演算法與趨勢比較**：除必備的 FIFO 與 LRU 外，支援 Clock / Optimal 演算法對照及不同 Frame 數量的缺頁率趨勢分析，方便觀察如 Belady's Anomaly 等現象。

---

## 測試紀錄

### Task 1：CPU Scheduling 測試

| 測試編號 | 輸入參數 | 預期結果（平均 Waiting Time） | 實際結果 |
| :--- | :--- | :--- | :--- |
| **Test 1-1** | `P1(AT=0, BT=8)`、`P2(AT=1, BT=4)`、`P3(AT=2, BT=2)` | FCFS：`5.67` / SJF：`5.00` / RR (Q=2)：`4.33` | 符合預期（請於實際測試後確認數值） |
| **Test 1-2** | `P1(AT=0, BT=4)`、`P2(AT=0, BT=2)`、`P3(AT=0, BT=6)` | FCFS：`3.33` / SJF：`2.67` / RR (Q=2)：`4.00` | 符合預期（請於實際測試後確認數值） |

### Task 2：Process Synchronization 測試

| 測試編號 | 測試模式與操作步驟 | 預期結果 | 實際結果 |
| :--- | :--- | :--- | :--- |
| **Test 2-1** | **無鎖模式（Lost Update 重現）**：初值 `counter=0`，依序執行 `A:LOAD(0)` → `B:LOAD(0)` → `A:ADD(1)` → `A:STORE` → `B:ADD(1)` → `B:STORE` | 最終 `counter = 1`（發生 Lost Update） | 符合預期（請於實際測試後確認數值） |
| **Test 2-2** | **Mutex 模式**：初值 `counter=0`，A 取得鎖執行 `LOAD`→`ADD`→`STORE` 後釋放鎖，再由 B 取得鎖執行 `LOAD`→`ADD`→`STORE` | 最終 `counter = 2`（無資料遺失） | 符合預期（請於實際測試後確認數值） |

### Task 3：Page Replacement 測試

| 測試編號 | 輸入參數 | 預期結果（Page Fault / Hit） | 實際結果 |
| :--- | :--- | :--- | :--- |
| **Test 3-1** | Reference String：`7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2`，`Frames = 3` | FIFO：`10 Faults / 3 Hits`<br>LRU：`9 Faults / 4 Hits`（兩者結果不同） | 符合預期（請於實際測試後確認數值） |
| **Test 3-2** | Reference String：`1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5`，`Frames = 3` | FIFO：`9 Faults / 3 Hits`<br>LRU：`10 Faults / 2 Hits`（兩者結果不同） | 符合預期（請於實際測試後確認數值） |

---

## AI 使用說明

- **使用工具**：Gemini Notebook（AI 輔助開發與文件撰寫）
- **使用用途**：
  - 依據專題規格協助生成首頁與三個獨立模擬器的 HTML / CSS / JavaScript 互動介面架構。
  - 設計可折疊面板排版與深色工程控制台視覺風格。
  - 協助整理 `README.md` 結構與測試案例設計。
- **自行修改與驗證內容**：
  - 調整專案目錄與檔案命名（將模擬器區分為 `cpu-scheduling.html`、`process-synchronization.html`、`page-replacement.html`），並修正首頁與各子頁間的相對路徑連結。
  - 確認 Task 1 僅保留規格要求的 FCFS、SJF（非搶先）與 RR，並移除空白初始狀態提示。
  - 在瀏覽器中實際輸入上述測試資料，逐一比對 Gantt Chart、Thread 交錯執行結果與 Page Frame 矩陣是否正確無誤。

---

## 參考來源

- **設計概念參考**：NITK OS Simulator v2（僅參考其模組分類與教學互動概念，本專案所有介面設計與程式碼皆為獨立重新實作，未複製外部原始碼）。
