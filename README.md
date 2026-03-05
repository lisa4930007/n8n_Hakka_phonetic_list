# 客語發音自動產生器 (Hakka Phonetic Page Generator)

本專案利用 **n8n** 自動化工作流，結合 **Python** 腳本與 **萌典 (MoeDict)** 數據，將儲存於 Google Drive 的客語詞彙清單轉化為美觀且具備即時語音播放功能的 HTML 網頁。



## 🚀 專案成果展示

<table style="width: 100%; border-collapse: collapse; border: none;">
  <tr style="border: none;">
    <td style="width: 50%; border: none; vertical-align: top;">
      <strong>1. n8n 工作流 (Workflow)</strong><br/>
      <img src="https://github.com/user-attachments/assets/b3e8c771-4446-42ad-b387-b9b04031f039" width="100%">
    </td>
    <td style="width: 50%; border: none; vertical-align: top;">
      <strong>2. 產出的 HTML 列表 (Result)</strong><br/>
      <img src="https://github.com/user-attachments/assets/a36a75ef-fa8b-4183-8b48-eb155bccc633" width="100%">
    </td>
  </tr>
</table>

## 🛠️ 技術關鍵點
* **自動化流程控制**：使用 n8n 串接 Google Drive 與 HTTP Request，實現自動化的檔案下載、解析、抓取與上傳。
* **Python 邏輯處理**：在 n8n Code Node 中編寫 Python 腳本，利用正則表達式 (Regex) 精準提取萌典中的語音路徑與拼音。
* **RWD 網頁生成**：自動產生具備 CSS 樣式的響應式 HTML 表格，並整合 `<audio>` 標籤實現線上播放。

## 📖 使用說明

### 1. 準備原始檔案
請先**下載**本儲存庫中提供的 `.txt` 範例檔案（如 `頭前.txt` 或 `細妹按靚.txt`）。

### 2. 上傳至 Google Drive
將下載的 `.txt` 檔案**自行上傳**到您個人的 Google Drive 資料夾中，並取得該檔案的 **File ID**。

### 3. 設定 n8n 工作流
1. 將本專案中的 `n8n_Hakka_phonetic_page.json` 匯入您的 n8n 平台。
2. 在 **"Download file"** 節點中，連結您的 Google Drive 帳號，並貼上您剛才上傳檔案的 **File ID**。
3. 在 **"Create file from text"** 節點中，設定產出 HTML 檔案的目標儲存路徑。

### 4. 執行與產出
點擊 **"Execute Workflow"**。完成後，工作流會自動在您的 Google Drive 生成一個對應的 HTML 網頁。
