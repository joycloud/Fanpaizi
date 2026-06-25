# 翻牌子 · 後宮承幸

《甄嬛傳》主題的「翻牌子」隨機選妃小程式，使用 Vue 3 + Vite。

## 功能
- 漆盒 + 翠玉綠頭牌的清宮翻牌子視覺
- 「隨機」按下後停頓 2 秒呈牌，跑馬燈動畫繞一圈多後定格在中選的嬪妃
- 牌身依位分高低呈現不同質感（皇后鑲金雙框 → 妃／貴妃描金 → 嬪淡金邊 → 貴人素面 → 常在／答應樸素）
- 收錄《甄嬛傳》劇中 21 位嬪妃，外加蘇培盛彩蛋牌
- 20% 機率被退牌，並比照劇情隨機顯示退牌台詞（落了灰、撤下去、皇上乏了等）
- 手動點牌可單張翻面查看（一次只翻一張）

## 開發 / 執行

需要 Node.js 18+。

```bash
# 安裝相依套件
npm install

# 啟動開發伺服器（預設 http://localhost:5173）
npm run dev

# 打包成靜態檔（輸出到 dist/）
npm run build

# 預覽打包結果
npm run preview
```

## 專案結構

```
fanpaizi/
├── index.html          進入點
├── package.json
├── vite.config.js
├── src/
│   ├── main.js         掛載 App
│   ├── App.vue         主元件（模板 + 邏輯 + 樣式）
│   └── style.css       全域樣式（背景、reset、CSS 變數）
└── standalone.html     免建置的單檔版本，雙擊即可用瀏覽器開啟
```

## 不想安裝環境？

直接用瀏覽器開啟 `standalone.html` 即可，該檔透過 CDN 載入 Vue，無需 npm。
