# GPT-2 微調專案：算命主題問答生成器

這是我第一次進行 GPT-2 模型微調 (Fine-tuning) 的專案。專案目標是訓練一個能夠理解並生成與「算命、風水、八字」等傳統命理主題相關的中文問答模型。

專案使用了 Hugging Face 的 `transformers` 和 `datasets` 函式庫，並在 `Conard/fortune-telling` 資料集上進行訓練。最終，透過 `Gradio` 函式庫建立了一個簡單的互動式網頁介面，讓使用者可以直接與微調後的模型進行互動。

## 專案特色

- **資料集應用**: 使用 Hugging Face Hub 上的公開資料集 `Conard/fortune-telling` 進行訓練。
- **模型微調**: 以 `gpt2` 作為基礎模型，並透過 `Trainer` API 進行有效率的訓練。
- **端到端流程**: 涵蓋了從環境安裝、資料載入、權杖化 (Tokenization)、模型訓練、儲存到最終部署應用的完整流程。
- **互動式展示**: 使用 Gradio 建立了一個 GPT-2 中文生成器的網頁應用，讓成果可以被輕易地展示與分享。

## 專案檔案結構

建議您的專案可以整理成以下結構：

```
.
├── my_gpt2_model           # 訓練完成後儲存的模型權重檔案
├── gpt2tw/                 # Trainer 輸出的訓練過程檔案 (checkpoint 等)
├── 21_gpt2_finetune.ipynb  # 主要的 Jupyter Notebook 檔案
└── README.md               # 專案說明文件
```

## 環境需求與安裝

為了能順利運行此專案，您需要安裝 Python 以及相關的函式庫。

1.  **Python 版本**: 建議使用 `3.9` 或更高版本。

2.  **安裝函式庫**:
    專案主要依賴 `transformers`, `datasets`, `torch` 和 `gradio`。您可以透過 pip 一次性安裝所有套件。建議建立一個 `requirements.txt` 檔案，內容如下：

    **requirements.txt:**
    ```
    transformers
    datasets
    torch
    gradio
    wandb
    ```

    然後在您的終端機 (Terminal) 中運行以下指令進行安裝：
    ```bash
    pip install -r requirements.txt
    ```

## 如何使用

您可以依照 `21_gpt2_finetune.ipynb` 中的儲存格 (Cell) 順序，從上到下依次執行。

1.  **安裝環境**:
    第一個儲存格會安裝所有必要的函式庫。

2.  **載入與預處理資料**:
    - 程式會從 Hugging Face Hub 自動下載 `Conard/fortune-telling` 資料集。
    - 接著，使用 `gpt2` 的 Tokenizer 對資料集中的 `Complex_CoT`、`Response` 和 `Question` 欄位進行權杖化處理，並設定 `max_length=128`。

3.  **模型訓練**:
    - 載入預訓練的 `gpt2` 模型。
    - 設定 `TrainingArguments`，包含訓練週期 (5 個 epochs)、批次大小 (batch size) 等參數。
    - 使用 `Trainer` API 來進行模型訓練。訓練過程的 Loss 會顯示在輸出中，您可以看到 Validation Loss 從 `3.28` 逐步下降至 `1.90`，代表模型學習效果良好。

4.  **儲存與測試模型**:
    - 訓練完成後，模型權重會被儲存到 `./my_gpt2_model` 檔案中。
    - Notebook 中有提供程式碼，可以載入儲存好的模型權重，並輸入提示詞 (prompt) 來測試生成結果。

5.  **啟動 Gradio 網頁應用**:
    - Notebook 的最後一部分程式碼會建立一個 Gradio 介面。
    - 執行後會產生一個公開的網址 (Public URL)，任何人都可以透過這個連結與您訓練好的模型進行互動。

## 訓練結果

模型經過 5 個週期的訓練後，驗證損失 (Validation Loss) 成功從 **3.288** 降低至 **1.906**，顯示模型在算命資料集上學到了特定的語言模式。

| Epoch | Validation Loss |
|-------|-----------------|
| 1     | 3.288780        |
| 2     | 2.787521        |
| 3     | 2.407247        |
| 4     | 2.126830        |
| 5     | 1.906198        |

## 未來可改進的方向

- **增加資料量與多樣性**: 可以整合更多不同來源的命理或對話資料，讓模型學習到更豐富的語言風格。
- **更換基礎模型**: 嘗試使用 `gpt2-medium` 或其他更大型的預訓練模型，可能會得到更好的生成品質。
- **調整超參數**: 調整學習率 (learning rate)、訓練週期 (epochs) 或批次大小 (batch size) 等，找到最佳的模型設定。