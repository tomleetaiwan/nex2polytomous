# nex2polytomous

將 [PAUP*](https://paup.phylosolutions.com/) 所使用之 [NEXUS](https://en.wikipedia.org/wiki/Nexus_file)（.nex）形態特徵矩陣，自動轉換為多分叉檢索表的小工具，支援 Markdown（預設）與 HTML 表格輸出。

程式會讀取 .nex 檔中的物種（Taxa）與形態特徵矩陣，先讓使用者選擇要納入檢索表的物種（預設全選），再依所選物種移除含有缺失符號（?）、間隙（-）、多態（如 `(0 1)`）或不確定狀態（如 `{0 1}`）之特徵欄位，最後以資訊增益（Information Gain）準則自動找出最具區辨力的特徵組合。每個保留的單一狀態會建立獨立分支，最後輸出成傳統分類學上常見的編號縮排格式（如 1a.、1b.、1c.、2a.…）。

測試用 NEXUS 檔案: 2009-early-and-middle-devonian-phacopidae-of-south-moroccan.nex 取自於 [MorphoBank](https://www.morphobank.org/project/2702/matrices) 是摩洛哥南部泥盆紀鏡眼三葉蟲支序分類論文 [Palaeontographica Canadiana No. 28: Early and Middle Devonian Phacopidae (Trilobita) of southern Morocco is a 2009 scientific monograph written by Ryan C. McKellar and Brian D. E. Chatterton.](https://www.researchgate.net/publication/232196035_Early_and_Middle_Devonian_Phacopidae_Trilobita_of_southern_Morocco) 當時以支序分類軟體 PAUP 分析時所使用之 NEXUS 檔案。

## 功能特色

- 使用 Python 標準函式庫解析 NEXUS，不依賴 Biopython，並支援 MorphoBank 常見的 TAXLABELS、CHARLABELS、STATELABELS 與非交錯 MATRIX 格式。
- TAXLABELS、CHARLABELS、STATELABELS 與 MATRIX 均為必要內容，缺少任一項時會停止處理並顯示錯誤。
- 解析時會驗證 NTAX、NCHAR、物種名稱、矩陣列長度及狀態符號；若格式不完整或使用尚未支援的選項，會顯示明確錯誤，避免產生錯誤資料。
- 若檔案包含 STATELABELS，會解析各字元的狀態說明，並在檢索表的狀態編號後顯示其實際意義。
- 處理前可從互動清單選擇要納入檢索表的物種，直接按 Enter 預設全選。
- 僅依所選物種自動偵測並移除含有缺失符號、多態或不確定狀態的特徵欄位，避免未選取物種減少可用特徵。
- 支援小括號多態寫法 `(01)`、`(0 1)`、`(0, 1)`，以及大括號不確定狀態 `{01}`、`{0 1}`、`{0, 1}`，每組算一個特徵值。小括號表示具有多種狀態，大括號表示無法確定候選狀態中的哪一個；兩者均不轉成 `?`，但本工具採用相同的整欄排除策略，不將它們硬當成單一狀態建立分支。
- 若排除特徵後仍有物種彼此完全相同、無法區分，檢索表會將這些物種並列顯示（如 物種A / 物種B），而不會遺漏；可用特徵減少可能增加無法區分的群組。若所有特徵都被排除，會將所選物種全部並列顯示。
- 執行時可依序指定容易觀察或必要的特徵；指定特徵優先使用完畢後，其餘節點仍採用資訊增益最高者優先。
- 可選擇輸出為傳統編號縮排格式或 Markdown 表格；兩種格式皆依步驟編號排序（如 1a、1b、2a），最終物種名稱皆以粗斜體顯示。縮排格式每個步驟行尾會加入 Markdown 硬換行，確保預覽時逐項換行。
- 亦可輸出為 HTML 表格，產生包含 UTF-8 編碼設定的完整網頁，直接用瀏覽器開啟即可查看；同樣依步驟編號排序並以粗斜體顯示物種名稱，資料中的 HTML 特殊字元會自動跳脫。

## 特徵選擇演算法

本工具採用**資訊增益（Information Gain）最高的特徵優先**策略。這是一種類似決策樹 ID3 的貪婪式特徵選擇方法，但本工具並不是完整的 ID3 分類器。

### Entropy

Entropy 用來表示目前物種集合的不確定程度：

```text
H(S) = -Σ pᵢ log₂(pᵢ)
```

其中 S 是目前節點中的物種集合，pᵢ 是各物種在集合中所占的比例。當每個物種名稱均唯一時，包含 n 個物種的集合其 entropy 為 log₂(n)。

### Information Gain

對每個候選特徵，程式會依其狀態值（如 0、1、2）將目前的物種分組，再計算分組後剩餘的加權 entropy：

```text
Remainder(S, A) = Σ (|Sᵥ| / |S|) H(Sᵥ)
IG(S, A) = H(S) - Remainder(S, A)
```

其中 A 是候選特徵，Sᵥ 是特徵狀態 v 對應的物種子集合。Information Gain 越高，表示該特徵越能降低目前的不確定性。程式通常會偏好能產生較多且分布較平均之群組的特徵。

例如 8 個物種的分組效果：

| 分組結果 | Information Gain |
|---|---:|
| 4 / 4 | 1 bit |
| 7 / 1 | 約 0.544 bit |
| 2 / 2 / 2 / 2 | 2 bits |

### 實際選擇流程

程式會在檢索表的每個節點依下列順序選擇特徵：

1. 排除所有在目前物種集合中只有單一狀態、無法產生分支的特徵。
2. 若使用者指定必要特徵，依輸入順序選擇第一個能區分目前物種集合的必要特徵。
3. 若必要特徵均不適用或已在目前路徑使用，選擇 Information Gain 最高的候選特徵。
4. 若多個特徵的 Information Gain 完全相同，選擇原始 NEXUS Matrix 中排列較前的特徵。
5. 依選定特徵的狀態建立分支，並在各子集合中重複上述流程；同一路徑不會重複使用同一特徵。

這是逐節點選擇當下最佳特徵的**貪婪演算法（Greedy Algorithm）**，不會窮舉所有可能的特徵排列。因此它不保證產生全域步驟最少或平均鑑定路徑最短的檢索表。使用者可透過必要特徵功能，優先安排容易觀察的特徵、觀察成本較低的特徵或分類上重要的特徵，再由 Information Gain 處理其餘選擇。

## 系統需求

- Python 3.9 以上（開發與測試環境為 Python 3.12）
- 套件：
  - pandas

## 安裝方式

1. 下載或 clone 本專案到本機。
2. （建議）建立並啟用虛擬環境：

   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```

3. 安裝相依套件：

   ```powershell
   pip install -r requirements.txt
   ```

   或手動安裝：

   ```powershell
   pip install pandas
   ```

## 使用方式

1. （選用）若不透過命令列指定輸入檔案，可開啟 [nex2polytomous.py](./nex2polytomous.py) 修改預設輸入檔案路徑；輸出路徑也可自訂：

   ```python
   NEXUS_FILE_PATH = "your_data.nex"              # 未指定命令列參數時使用
   OUTPUT_MD_PATH = "generated/polytomous_key.md"  # 👈 輸出的 Markdown 檔案路徑（可自訂）
   OUTPUT_HTML_PATH = "generated/polytomous_key.html"  # HTML 輸出檔案路徑（可自訂）
   ```

2. 執行程式，可將 `.nex` 檔案路徑作為第一個參數傳入。未提供路徑時，程式會使用 `NEXUS_FILE_PATH` 的預設值；未指定輸出格式時，預設產生 Markdown 表格：

   ```powershell
   python nex2polytomous.py path\to\your_data.nex
   ```

   若省略檔案路徑，就會使用程式中的預設值：

   ```powershell
   python nex2polytomous.py
   ```

   若要產生傳統編號縮排格式，請使用 `--output-format indented`（或簡寫 `-f indented`）：

   ```powershell
   python nex2polytomous.py path\to\your_data.nex --output-format indented
   ```

   亦可省略檔案路徑並明確指定表格格式：

   ```powershell
   python nex2polytomous.py --output-format table
   ```

   若要產生 HTML 表格，請使用 `--output-format html-table`（或簡寫 `-f html-table`）：

   ```powershell
   python nex2polytomous.py path\to\your_data.nex --output-format html-table
   ```

   HTML 會儲存至 `OUTPUT_HTML_PATH`（預設為 `generated/polytomous_key.html`），不會覆寫 Markdown 檔案。省略 `--output-format` 時仍輸出 Markdown 表格至 `OUTPUT_MD_PATH`。

   若要預留欄位供日後自行編輯增添註解，可加上 `--notes`（或簡寫 `-n`，預設不啟用）：

   ```powershell
   python nex2polytomous.py path\to\your_data.nex --notes
   python nex2polytomous.py path\to\your_data.nex -f html-table -n
   ```

   兩種表格皆會依序顯示「編號、特徵、狀態、註解、結果」，每列的註解欄初始為空白。可自行編輯輸出的 Markdown 或 HTML 檔案填入註解；此選項不影響 `indented` 縮排格式。重新產生檢索表會覆寫輸出檔案，請先另存已填寫註解的版本。

3. 成功讀取資料後，程式會先列出所有物種。輸入以逗點分隔的序號可只為指定物種製作檢索表，連續序號可用 `-` 簡寫，例如 `1,3-9,12` 代表選取 1、3、4、5、6、7、8、9、12；直接按 Enter 則全選。程式會依所選物種移除含缺失值的特徵，再列出所有可用特徵並要求輸入必要特徵的序號：

   ```text
   正在讀取並解析 NEX 檔案: your_data.nex...

   可選擇的物種：
   1. Species A
   2. Species B
   3. Incomplete fossil

   請輸入要製作檢索表的物種序號（以逗點分隔，連續序號可用 -，例如 1,3-9,12）；直接按 Enter 則全選：1,2
   已選擇 2 個物種：Species A、Species B
   🧹 已移除 N 個含有缺失符號、多態或不確定狀態的特徵欄位，共保留 M 個。
   ✅ 成功載入！共選取 2 個物種，M 個形態特徵（已排除所選物種中含缺失符號、多態或不確定狀態的特徵）。

   可用的形態特徵：
   1. Glabellar width [1 modified]
   2. Occipital ring width [3]
   3. Tubercles on glabella [8 modified]

   請依優先順序輸入必要特徵的序號（以逗點分隔）；直接按 Enter 則完全採用資訊增益：3,1
   必要特徵優先順序：Tubercles on glabella [8 modified] → Glabellar width [1 modified]
   🎉 轉換完成！檢索表已儲存至：generated/polytomous_key.md
   ```

   輸入的先後順序就是必要特徵的優先順序。若某個必要特徵無法區分目前分支中的物種，程式會跳至下一個必要特徵；必要特徵都不適用或已使用後，便恢復選擇資訊增益（Information Gain）最高的特徵。若不需要指定必要特徵，直接按 Enter 即可完全採用原本的資訊增益策略。

4. 完成後，即可在指定路徑找到輸出的檢索表；HTML 檔案可直接用瀏覽器開啟。--output-format indented 的格式範例如下：

   ```markdown
   1a. 特徵名稱：狀態為 0（狀態 0 的實際意義） -----------------> 前往步驟 2
   1b. 特徵名稱：狀態為 1（狀態 1 的實際意義） -----------------> 前往步驟 5
   1c. 特徵名稱：狀態為 2（狀態 2 的實際意義） -----------------> 👉 ***物種 C***
      2a. 另一特徵：狀態為 0（狀態 0 的實際意義） -----------------> 👉 ***物種 A***
      2b. 另一特徵：狀態為 1（狀態 1 的實際意義） -----------------> 👉 ***物種 B***
   ```

   ![傳統編號縮排格式輸出範例](./images/indented.png)

   預設的 --output-format table 則會將編號、特徵、狀態與結果分欄：

   ```markdown
   | 編號 | 特徵 | 狀態 | 結果 |
   |---|---|---|---|
   | 1a | Tubercles on glabella [8 modified] | 狀態為 0（tubercles absent or bordering on granule-size） | 前往步驟 2 |
   | 1b | Tubercles on glabella [8 modified] | 狀態為 1（large tubercles present） | 👉 ***物種 A*** |
   ```

   ![Markdown 表格格式輸出範例](./images/table.png)

## 常見問題

- **為什麼有些特徵在輸出中不見了？**
  因為該特徵在至少一個所選物種上為缺失值（?）、間隙（-）、小括號多態（如 `(0 1)`）或大括號不確定狀態（如 `{0 1}`），程式會在建立分類樹前先整欄移除。多態表示已知具有多種狀態，不確定狀態表示無法確定候選狀態中的哪一個；整欄排除只是本工具避免將它們硬當成單一狀態建立分支的策略。未選物種的缺失符號、多態或不確定狀態不影響可用特徵。

- **為什麼有兩個（或多個）物種名稱同時出現在同一個判定結果？**
  代表在排除含缺失符號、多態或不確定狀態的特徵後，這些物種在剩餘的所有特徵上完全相同，現有資料已無法再進一步區分它們，因此會並列顯示，而不是隨機選一個。

- **哪些 NEXUS 矩陣格式尚未支援？**
  目前僅支援 DATATYPE=STANDARD、單字元整數狀態及非交錯矩陣，小括號多態（如 `(01)`）與大括號不確定狀態（如 `{01}`）可解析並依所選物種整欄排除。INTERLEAVE、TRANSPOSE、TOKENS、MATCHCHAR、EQUATE 尚未支援；程式遇到這些格式時會停止並顯示錯誤，不會嘗試猜測資料。狀態群組若括號不匹配、內容為空、使用巢狀括號或含未宣告的狀態符號，也會顯示錯誤。

## 授權

本專案原始碼採用 [MIT License](./LICENSE) 授權，可自由使用、修改與散布。
惟本專案所附範例 .nex 資料檔案僅供測試展示之用，請依你實際所使用的 NEXUS 資料檔案本身之授權條款使用。
