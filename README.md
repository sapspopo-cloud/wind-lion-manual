# 《風獅爺的緊急召集令：金門防災大冒險》3D 場景版遊戲說明書

- **製作人**：薛奕龍
- **遊戲網址**：https://sapspopo-cloud.github.io/11512
- **版次**：2026 年 12 月

---

## 📁 資料夾結構

```text
kinmen_wind_lion_manual/
├── index.html          # 遊戲說明書網頁主檔（純靜態 HTML + CSS + JS，免後端）
├── .nojekyll           # 關閉 Jekyll 處理，確保 GitHub Pages 原樣發佈靜態檔
├── README.md           # 本說明與 GitHub Pages 發佈步驟
└── assets/
    ├── cover.jpg       # 封面插圖
    ├── level1.jpg      # 第一關：水頭聚落防颱插圖
    ├── level2.jpg      # 第二關：地下民防坑道插圖
    ├── level3.jpg      # 第三關：登太武山授勳插圖
    └── qr-code.png     # 遊戲連結 QR Code
```

---

## 🚀 發佈到 GitHub Pages 步驟

### 方法一：直接用瀏覽器上傳到 GitHub（免安裝 Git，最快）

1. 登入您的 GitHub（例如 `sapspopo-cloud`），點擊右上角 **`+`** → **`New repository`**。
2. `Repository name` 輸入想要的網址名稱（例如 `wind-lion-manual` 或 `11512-manual`），選擇 **`Public`**，點 **`Create repository`**。
3. 在新建立的 Repository 頁面點 **`uploading an existing file`**。
4. 將 `kinmen_wind_lion_manual` 資料夾**裡面**的所有檔案與資料夾（`index.html`、`.nojekyll`、`README.md`、`assets` 資料夾）拖曳進網頁中，點 **`Commit changes`**。
   > ⚠️ 請確定 `index.html` 是放在 Repository 的**最上層根目錄**，而不是再包一層 `kinmen_wind_lion_manual/`。
5. 進入 Repository 上方的 **`Settings`** → 左側 **`Pages`**：
   - `Source` 選擇 **`Deploy from a branch`**
   - `Branch` 選擇 **`main`**、資料夾選擇 **`/ (root)`**，點 **`Save`**。
6. 等約 1～2 分鐘重新整理，就會出現您的公開網址：
   `https://sapspopo-cloud.github.io/<您的Repository名稱>/`

### 方法二：如果要放進現有的 `11512` 遊戲專案子資料夾

如果您希望說明書網址是 `https://sapspopo-cloud.github.io/11512/manual/`：
1. 在 `11512` Repository 中建立 `manual/` 資料夾，將本資料夾內容放入 `manual/` 內。
2. 發佈後即可透過 `https://sapspopo-cloud.github.io/11512/manual/` 開啟。
