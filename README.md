# Sherry's Developer Portfolio

周珉瑄（Sherry）的個人作品集網站，用「日系插畫誌 × 莫蘭迪色」打造的一頁式 Developer Portfolio。

🔗 **網站：https://sherry-0712.github.io/sherry-profile/**

A bilingual (Traditional Chinese / English) one-page developer portfolio, designed like a Japanese illustrated lifestyle magazine in a soft Morandi palette.

---

## 網站內容

| 區塊 | 內容 |
|---|---|
| Hero | 個人照片、簡介、GitHub 與 Email |
| 關於我 | 自我介紹、學歷、個人特質、語言能力 |
| 經歷 | 工作與學歷時間軸、證照、榮譽獎項、互動式證照相簿 |
| 技術能力 | 依類別整理的技術標籤 |
| 精選作品 | 揪點 Pinmate、偶像節奏 StageBeat、看歌詞學日文 LyricLingo、餐盤小幫手 PlatePal |
| GitHub | 其他專案與學生時期作品 |
| 聯絡 | Email、GitHub |

## 功能

- 繁體中文 / English 語言切換（會記住上次的選擇）
- 響應式設計，支援桌機、平板、手機
- Sticky 導覽列、捲動淡入、回到頂端按鈕
- 證照相簿：可左右翻頁，支援鍵盤方向鍵與手機滑動
- 小彩蛋：可點擊的插畫貼紙、隨機漂浮的小信件
- 支援深色模式與「減少動態效果」設定

## 技術

- 純 HTML / CSS / JavaScript，不使用框架、不需要建置
- 字型：Noto Serif TC、Noto Sans TC、Cormorant Garamond（Google Fonts）
- 部署：GitHub Pages

## 檔案結構

```
sherry-profile/
├── index.html      # 整個網站（樣式、內容、程式都在這裡）
├── img/            # 照片、插畫、作品截圖、證書圖片
└── README.md
```

## 如何修改內容

所有內容都集中在 `index.html` 最下方的 `<script>` 裡：

| 想改的東西 | 位置 |
|---|---|
| 圖片路徑 | `IMG` 物件 |
| Email、GitHub 帳號 | `ME` 物件 |
| 中英文文案（簡介、經歷、證照…） | `T.zh` / `T.en` |
| 精選作品 | `WORKS` 陣列 |
| 技術標籤 | `SKILLS` 陣列 |
| 證照相簿（順序與說明） | `CERTS` 陣列 |
| GitHub 區的其他 Repository | `REPOS` 陣列 |

換圖片時，只要用相同檔名覆蓋 `img/` 裡的檔案即可。

## 關於製作方式

網站的構想、內容規劃與驗收由我負責，程式碼與 Claude 協作完成，插畫素材使用 Gemini 生成。

## 隱私說明

證書圖片中的出生日期、身分證字號、准考證號等個人資料皆已遮蔽。網站內容僅供求職與作品展示使用，請勿轉載。

© 2026 周珉瑄 Sherry Chou
