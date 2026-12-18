# 用 Markdown 改「工作」區的內容（mengyahh.com/work/）

```
content/work/about.md                 工作頁 /work/（做什麼、做過的專案、合作方式、聯絡）
content/work/appsheet.md              /work/ 裡的 AppSheet 區塊：介紹、提供的方式、既有作品卡片（自動產生）、收合的說明
content/work/products/invoice.md      作品頁：內部請款系統
content/work/products/freelance.md    作品頁：自由工作收支管理系統
content/work/products/case.md         作品頁：個案管理系統
content/work/products/poultry.md      作品頁：白肉雞養殖紀錄系統
content/work/portfolio/*.md           作品集頁 /work/portfolio/<名稱>/（檔名開頭是 _ 的不會發布）
assets/work/portfolio/                作品集圖片（寫在 .md 裡時從 portfolio/ 開始）
assets/work/screenshots/              各作品的 App 畫面（寫在 .md 裡時從 screenshots/ 開始）
```

導覽列、頁尾等整個網站共用的文字在 `scripts/build.py`（`STRINGS`）。

**不要直接改產生出來的 HTML**（`work/` 底下的 `index.html`）：下次建置會被蓋掉。改上面的 `.md`。

## 日常流程

1. 改 `.md` 檔（記事本、VS Code 都能開）
2. 雙擊 `preview.bat`，瀏覽器開 http://localhost:8000/work/，存檔後按 F5 就看得到
3. 滿意了，雙擊 `publish.bat`，確認後上傳到 mengyahh.com

（也可以用 `python scripts/preview.py`、`python publish.py`。）

## 關於頁 `content/work/about.md`

開頭是設定，接著是一段一段的「區塊」，每個區塊用 `::: 類型 小標` 開頭、單獨一行 `:::` 結尾。**區塊的順序就是頁面的順序**，可以搬動。

```
---
title: 工作                              ← 瀏覽器分頁標題
description: 搜尋結果下面的那一兩句簡介
email: mengyahh@gmail.com               ← 聯絡區塊的 email
---
```

| 區塊 | 寫法重點 |
|---|---|
| `::: hero` | 第一行是小字標題；`# ` 開頭是大標題，`**粗體**` 的部分會變成綠色強調；後面的文字是簡介 |
| `::: skills 能力` | `## ` 大標、下面一段是簡介；每個 `### 名稱` 是一張卡片（文字一段、`> ` 開頭是灰色備註、`- 標籤：內容` 條列會排成兩欄）；單獨一行 `---` 之後的那一段是「合作單位…」；`#### 常用工具` 底下 `- 類別：A、B、C` 會變成一個個小標籤 |
| `::: projects 專案類型` | `## ` 大標、簡介；每個 `### 專案名稱` 是一列，**同一行最後面可以放連結** `[名稱](網址)`，下一行用「、」隔開的是標籤；`---` 之後那段是結語 |
| `::: process 合作方式` | 每個 `### 步驟名稱` 後面一段說明，依序自動編號；`---` 之後那段是補充 |
| `::: services 名稱` | 寫法和 `skills` 一樣；卡片裡的條列沒有「：」時就是一般條列 |
| `::: tools 名稱` | `## ` 大標、段落、條列（可放連結），只有一個連結的段落會當成「看更多」 |
| `::: why 為什麼找我` | `- **標題**：說明` |
| `::: name 名稱` | 一段文字（目前沒有使用） |
| `::: contact` | `## ` 標題、一段說明，`- [文字](網址)` 是下面的連結 |

專案連結的網址如果是 `http` 開頭，會自動加上「↗」（另開網站）；如果是站內的（例如 `portfolio/lecheng/`），會加上「→」。

## 作品頁 `content/work/portfolio/<網址名稱>.md`

檔名就是網址：`lecheng.md` → `mengyahh.com/work/portfolio/lecheng/`（檔名請用英文、數字、`-`）。

```
---
title: 【樂城生活節】藝文市集             ← 頁面大標題
description: （選填）搜尋結果的簡介
---

## 社群圖片製作                          ← 每個 ## 是一列：左邊是說明、右邊是作品
這一列的說明文字（可以有好幾段）

⮕ [文字](https://網址) 也可以放連結

![](portfolio/11.webp)                  ← 作品圖片（一行一張）
![](portfolio/12.webp "圖片說明")       ← 加引號＝圖片下方的說明文字
[![](portfolio/24.webp "說明")](https://網址)   ← 圖片本身連到外部網址（不放大，另開頁面）
![](youtube:qbjOpJ7ApBo "說明")         ← YouTube 影片（按了播放才載入）
```

- 圖片放在 `assets/portfolio/`，小圖用 `xx-t.webp`；影片的封面圖是 `assets/portfolio/yt-影片代碼.webp`。
- 加新圖片：`python scripts/photo.py D:\照片\a.jpg`（需要 `pip install pillow`），它會縮小、去掉 EXIF（含 GPS 位置）、編號，並印出要貼進去的那幾行。
- 新增一個作品頁：複製一個現有的 `.md` 改內容，檔名取新的網址名稱；記得到 `about.md` 的專案列表加上連結。
- 想暫時不發布：檔名前面加 `_`。

## AppSheet 的內容 `content/work/appsheet.md`

這個檔案是 AppSheet 服務內容的**唯一來源**，同時用在兩個地方：

- **`/appsheet/`（獨立一頁）**：完整內容——開頭介紹、`::: offers` 提供方式、`::: systems` 既有作品卡片、`::: details` 誰適合／功能與特色。
- **`/work/` 的 AppSheet 區塊**：只放前面 `short:` 的幾句話、四張作品卡片，和一個連到 `/appsheet/` 的按鈕（文字是 `more:`）。

```
---
title: AppSheet 管理系統
cta: 來信申請試用                 ← 獨立頁面開頭那顆按鈕的文字
short: 兩三句話……                 ← /work/ 的 AppSheet 區塊裡顯示的文字
more: 看完整介紹 →                ← /work/ 區塊最後那顆按鈕的文字
---

開頭介紹（兩段，顯示在 /appsheet/ 最上面）。

::: offers 我如何提供服務？       ← 條列會變成並排的卡片（每項 **標題：** 後面接說明）
- **完全客製化製作：**說明
- **購買既有作品：**說明

**保固服務：**…                  ← 卡片下面的一行補充（一般段落）
:::

::: systems 既有作品              ← 底下自動列出 content/work/products/ 裡的每個作品卡片
這一行是卡片上方的說明文字。
:::

::: details 誰適合使用 AppSheet 製作的系統？   ← 條列（在 /appsheet/ 是一個區塊）
- ...
:::
```

作品卡片上只顯示作品名稱和適用對象，來自各作品頁最上面的 `title`、`for`，順序是 `order`（`summary` 目前不顯示在卡片上；想顯示的話，在 `appsheet-page.md` 最上面加一行 `card_summary: yes`）。

`/work/` 頁面最上面的「能力｜專案類型｜…｜AppSheet｜聯絡」頁內導覽會依區塊自動產生；AppSheet 區塊在 `about.md` 裡的 `::: appsheet` 那一行決定位置（目前在「為什麼找我」和聯絡區之間）。

「做過什麼樣的專案」目前全部顯示。想收合的話，把 `scripts/work.py` 的 `PROJECTS_VISIBLE` 改成數字（例如 5）。

## 產品頁 `content/work/products/<網址名稱>.md`

每個產品一頁：`freelance.md` → `mengyahh.com/work/appsheet/freelance/`。首頁只放產品的簡短說明（小卡片），完整介紹在這裡。

```
---
title: 自由工作收支管理系統
eyebrow: 作品 · 自由接案管理          ← 標題上方的小字
description: 搜尋結果的簡介（記得自然帶入使用者會搜尋的關鍵字）
order: 2                              ← 總覽頁與首頁小卡片的順序（數字小的在前）
for: 自由工作者、接案工作者            ← 適用對象（頁面標題下方、總覽頁都會顯示）
summary: 一句話介紹                    ← 總覽頁與首頁小卡片上的文字
status: 作品                          ← 首頁小卡片上的狀態小標籤
status_style: open                    ← （選填）標籤用強調色
---

開頭一兩段介紹文字（不需要區塊符號）。

::: features                       ← 功能卡片：每個 ### 是一張（標題＋下一段說明）
### 接案追蹤
記錄合作單位、專案、費用方式。
:::

::: screens App 實際畫面             ← 畫面截圖：圖片一行一張，引號裡是圖說；--- 之後那段是備註
![畫面說明](screenshots/xxx.png "圖說")
---
畫面中的資料皆為測試資料。
:::

::: note                            ← 灰色小字的補充說明
:::

::: callout open                    ← 結尾的行動方塊（open ＝ 邊框用強調色；所有作品頁用同樣的說法）
**想用這套系統？**……

- [按鈕文字 →](https://網址)          ← 列表會變成按鈕，第一個是主要按鈕
:::
```

新增作品：複製一個現有的 `.md` 改內容（最好保持同樣的區塊：適用對象、功能卡片、結尾方塊），首頁卡片與 AppSheet 總覽頁的清單會自動多一項；導覽列下拉選單要到 `scripts/build.py` 的 `nav_html()` 加上。所有作品的規格要一致。首頁本身現在也是 Markdown（`content/work/about.md`）。

## 獨立的 AppSheet 頁面（/appsheet/）

給「搜尋 AppSheet 客製化、管理系統」的人看的一頁式頁面，**網站名稱和導覽列都不顯示**（只有語言選單），也沒有放在首頁或導覽列裡。四個作品頁（`/appsheet/invoice/` 等）用同樣的簡潔版頭。

- 服務內容（提供方式、既有作品卡片、誰適合、功能與特色）直接用 `appsheet.md` 的內容，跟 `/work/` 的 AppSheet 區塊是同一份，改一處兩邊都會變。
- 頁面自己的部分寫在 `content/work/appsheet-page.md`（英日文版在 `en/`、`ja/` 底下）：

```
---
title: AppSheet 客製化管理系統開發    ← 頁面上的大標題
seo_title: AppSheet 製作｜…           ← 瀏覽器分頁與搜尋結果的標題（盡量帶入大家會搜尋的字）
eyebrow: AppSheet
headline: 一句話主張，**粗體**會變綠色
nav: 提供方式 | 既有作品 | 誰適合 | 功能與特色 | 常見問題 | 關於製作人 | 聯絡   ← 頁內導覽的七個標籤，順序固定
description: 搜尋結果下面的簡介
---

::: faq 常見問題                   ← 每個 ### 是一個問題，下面一段是答案（也會自動產生搜尋用的結構化資料）
### 問題？
答案。
:::

::: about 關於製作人               ← 結尾的簡短自我介紹
段落……

=> [認識我還能做什麼 →](/work/)    ← 連回工作頁的按鈕
:::
```

- 舊網址 `/work/appsheet/…` 保留轉址，會轉到 `/appsheet/…`。

## 英文版與日文版

英文放在 `content/work/en/`、日文放在 `content/work/ja/`，結構和中文一樣：

```
content/work/en/about.md           工作頁（/en/work/）；::: appsheet 那一行的位置、區塊順序都跟中文版一致
content/work/en/appsheet.md        AppSheet 區塊
content/work/en/products/*.md      四個作品頁（檔名跟中文版相同）
content/work/ja/...                日文版，結構相同
```

- 作品集頁也有英日文版（`content/work/en/portfolio/`、`content/work/ja/portfolio/`，檔名跟中文版相同，圖片行照抄、只翻譯標題和文字）。
- 缺哪個檔就不會產生那一頁；語言切換只會列出有該頁的語言。
- 英日文版的 App 畫面：把截圖放進 `assets/work/screenshots/en/` 或 `assets/work/screenshots/ja/`，檔名跟中文版同名，就會自動取代中文介面的截圖。
- 頁面上的固定文字（「適用對象」「了解更多」「複製 email」等）在 `scripts/work.py` 最上面的 `STR`。
- 中文內容改了，英日文版要一併更新，不然三個語言的說法會不一致。

## 出錯時

`preview.py` / `build.py` 會直接說是哪個檔案、哪裡有問題（例如找不到圖片、區塊類型打錯）。
