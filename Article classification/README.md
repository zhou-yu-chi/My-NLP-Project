# 基於 BERT 的中文情感分類模型

這是一個使用 Hugging Face `transformers` 函式庫對 **BERT** 模型進行微調 (Fine-tuning) 的專案，目標是建立一個能夠判斷中文文本情感（正面/負面）的分類器。

專案使用了 `weibo_senti_100k.csv` 資料集進行訓練，並最終透過 **Gradio** 建立了一個簡單的互動式網頁介面，讓使用者可以輸入任意中文句子，並得到即時的情感分類結果。

## 專案特色

- **經典分類任務**: 實現了NLP領域最常見的二元分類任務（正面/負面情感分析）。
- **預訓練模型**: 使用了強大的 `bert-base-chinese` 作為基礎模型，並在其上進行微調，以適應特定的資料集。
- **端到端流程**: 涵蓋了從資料讀取、預處理、轉換為 PyTorch Dataset、模型訓練、儲存、還原到部署應用的完整機器學習流程。
- **互動式展示**: 使用 Gradio 建立了一個簡單直觀的網頁應用，讓非技術人員也能輕鬆測試模型的分類效果。

## 專案檔案結構

建議您的專案可以整理成以下結構：

```
.
├── test_trainer/             # Trainer 輸出的訓練過程檔案 (checkpoint 等)
├── my_model1                 # 訓練完成後儲存的模型權重檔案
├── weibo_senti_100k.csv      # 訓練用的資料集
├── Article classification.ipynb # 主要的 Jupyter Notebook 檔案
└── README.md                 # 專案說明文件
```

## 環境需求與安裝

為了能順利運行此專案，您需要安裝 Python 以及相關的函式庫。

1.  **Python 版本**: 建議使用 `3.8` 或更高版本。

2.  **安裝函式庫**:
    專案所需的主要套件都已列在 Notebook 中。您可以將它們整理成 `requirements.txt` 檔案，內容如下：

    **requirements.txt:**
    ```
    transformers
    datasets==2.0.0
    accelerate
    torch
    pandas
    gradio
    wandb
    ```

    然後在您的終端機 (Terminal) 中運行以下指令進行安裝：
    ```bash
    pip install -r requirements.txt
    ```
    *請注意，此專案在 Notebook 中特別安裝了 `datasets==2.0` 版本，建議保持一致以確保程式碼相容性。*

## 如何使用

您可以依照 `Article classification.ipynb` 中的儲存格 (Cell) 順序，從上到下依次執行。

1.  **準備資料**:
    -   此專案原先設計為下載 `waimai_10k.csv`，但實際程式碼讀取的是 `weibo_senti_100k.csv`。請確保 `weibo_senti_100k.csv` 檔案與 Notebook 檔案在同一個目錄下。
    -   程式會讀取 CSV 檔案，並將欄位 `label` 和 `review` 分別重新命名為 `labels` 和 `text` 以符合後續處理需求。

2.  **資料預處理**:
    -   使用 `datasets` 函式庫將 pandas DataFrame 轉換為 PyTorch Dataset 格式。
    -   使用 `bert-base-chinese` 的 Tokenizer 對文本進行權杖化 (Tokenization)，並進行填充 (padding) 與截斷 (truncation)。

3.  **模型訓練**:
    -   載入預訓練的 `bert-base-chinese` 模型，並指定 `num_labels=2` 以進行二元分類。
    -   設定 `TrainingArguments`，定義訓練過程中的超參數，例如輸出目錄和評估策略。
    -   使用 `Trainer` API 進行模型訓練。專案中取了 200 筆訓練資料和 2000 筆驗證資料進行示範訓練。

4.  **模型評估與儲存**:
    -   訓練過程中，每個 epoch 完成後會計算一次準確率 (Accuracy)。從結果中可以看到，模型在驗證集上的準確率達到了 **97.9%**。
    -   訓練完成後，模型權重會被儲存到 `./my_model1` 檔案中。

5.  **啟動 Gradio 網頁應用**:
    -   Notebook 的最後一部分會載入儲存好的模型權重。
    -   接著建立一個 Gradio 介面，執行後會產生一個公開的網址 (Public URL)。
    -   您可以透過這個連結，輸入任何中文句子，模型會即時判斷為「正評」或「負評」。

## 訓練結果

模型經過 3 個週期的訓練後，在驗證集上取得了優異的表現：

| Epoch | Validation Loss | Accuracy |
|-------|-----------------|----------|
| 1     | 0.107541        | 0.975500 |
| 2     | 0.106347        | 0.976500 |
| 3     | 0.096394        | 0.979000 |

這證明了透過微調 BERT 模型，我們可以在情感分類任務上達到非常高的準確度。

## 未來可改進的方向

- **使用完整資料集**: 專案中只使用了小部分資料進行示範，使用完整的 10 萬筆資料進行訓練，可以讓模型更具泛化能力。
- **調整超參數**: 嘗試不同的學習率 (learning rate)、訓練週期 (epochs) 或批次大小 (batch size) 來進一步提升模型性能。
- **更換模型**: 可以嘗試其他更先進或更輕量級的中文預訓練模型，例如 `hfl/chinese-roberta-wwm-ext` 或 `uer/chinese_roberta_L-12_H-768`。