# GPT-2 產業主題文本生成專案 (含 Scrapy 爬蟲)

這是一個完整的 AI 文本生成專案，包含兩個主要階段：

1.  **資料爬取**: 使用 **Scrapy** 框架編寫爬蟲，從「聯合新聞網 (udn.com)」爬取指定主題的新聞文章作為訓練資料。
2.  **模型訓練**: 使用爬取到的資料，對 **GPT-2** 模型進行微調 (Fine-tuning)，使其能夠生成與產業、行業相關的中文文本。

## 專案流程

```
[ Scrapy 爬蟲 ]     ->     [ *.jl 資料檔案 ]     ->     [ Jupyter Notebook ]     ->     [ 微調後的 GPT-2 模型 ]
(keyword1.py 等)         (keyword1.jl 等)          (模型訓練與生成)               (gpt2_finetuned_industry)
```

---

## 第一部分：使用 Scrapy 爬取新聞資料

此部分使用 `keyword1.py`, `keyword2.py`, 和 `others.py` 三個爬蟲程式，從 UDN 新聞網獲取訓練資料。

### 爬蟲介紹

-   **`keyword1.py`**
    -   **功能**: 爬取 UDN 新聞。
    -   **關鍵字**: `行業`。
    -   **說明**: 只會儲存標題或內文中包含「行業」關鍵字的新聞。

-   **`keyword2.py`**
    -   **功能**: 爬取 UDN 新聞。
    -   **關鍵字**: `產業`。
    -   **說明**: 只會儲存標題或內文中包含「產業」關鍵字的新聞。

-   **`others.py`**
    -   **功能**: 爬取 UDN 新聞特定分類下的所有文章。
    -   **關鍵字**: 無。
    -   **說明**: 不篩選關鍵字，會爬取目標分類下的所有新聞文章。

⚠️ **重要注意事項**
> 這三個爬蟲的名稱 (spider name) 都被設定為 `'udn'`。在同一個 Scrapy 專案中，爬蟲名稱必須是唯一的。若要同時使用，請修改檔案中的 `name = 'udn'`，給它們不同的名稱，例如 `'udn_keyword1'`, `'udn_keyword2'` 等。

### 如何運行爬蟲

您需要在終端機 (Terminal) 中使用 Scrapy 指令來運行這些爬蟲。指令格式如下：

```bash
scrapy runspider [爬蟲檔案名稱] -o [輸出的檔案名稱]
```

**範例：**

1.  **運行 `keyword1.py` 並將結果存為 `keyword1.jl`**:
    ```bash
    scrapy runspider keyword1.py -o keyword1.jl
    ```

2.  **運行 `keyword2.py` 並將結果存為 `keyword2.jl`**:
    ```bash
    scrapy runspider keyword2.py -o keyword2.jl
    ```

執行完畢後，您就會得到 `keyword1.jl` 和 `keyword2.jl` 這兩個檔案，它們將作為第二部分模型訓練的輸入資料。

---

## 第二部分：微調 GPT-2 模型

此部分使用 `21_gpt2_finetune_modified.ipynb` 這個 Jupyter Notebook 檔案，讀取由爬蟲產生的 `.jl` 檔案，來訓練 GPT-2 模型。

詳細的模型訓練流程、參數設定與生成結果，請參考 Notebook 內的說明與程式碼。

---

## 完整使用步驟

1.  **安裝所有環境需求**:
    建立一個 `requirements.txt` 檔案，並貼上以下內容：
    ```
    Scrapy
    transformers
    torch
    tqdm
    jupyter
    ```
    然後執行安裝指令：
    ```bash
    pip install -r requirements.txt
    ```

2.  **執行爬蟲以產生資料集**:
    ```bash
    scrapy runspider keyword1.py -o keyword1.jl
    scrapy runspider keyword2.py -o keyword2.jl
    ```

3.  **運行 Jupyter Notebook 進行模型訓練**:
    -   打開 `21_gpt2_finetune_modified.ipynb`。
    -   依照儲存格 (Cell) 的順序從上到下依次執行。
    -   Notebook 會自動讀取 `keyword1.jl` 和 `keyword2.jl`。
    -   訓練完成後，模型會儲存在 `gpt2_finetuned_industry` 資料夾中。

## 專案檔案結構

```
.
├── gpt2_finetuned_industry/  # 訓練完成後儲存模型的資料夾
├── 21_gpt2_finetune_modified.ipynb  # GPT-2 訓練主程式
├── keyword1.py             # 「行業」關鍵字爬蟲
├── keyword2.py             # 「產業」關鍵字爬蟲
├── others.py               # 無關鍵字通用爬蟲
├── keyword1.jl             # 爬蟲輸出的資料檔案
├── keyword2.jl             # 爬蟲輸出的資料檔案
├── generated_results.txt   # 模型生成的文本範例
└── README.md               # 專案說明文件
```