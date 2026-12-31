# 退休計算機

澳門退休每月缺口計算機。填年齡、退休年齡同每月使費，即時睇到社保養老金、敬老金同自己要準備幾多。

- 一個 `index.html` 就係全部，唔使安裝、唔使伺服器，亦冇用任何外部檔案。
- 所有計算喺訪客部機進行，唔會上傳或者儲存任何資料。
- `og.png` 係 WhatsApp／Facebook 分享時嘅預覽圖；`wechat.jpg` 係微信二維碼。
- Facebook、Instagram、小紅書連結同微信號喺 `index.html`，搵 `class="me"` 同 `albertlam25`。

## 放上 GitHub Pages

1. 開一個公開 repository，上傳呢個資料夾入面嘅檔案。
2. Settings → Pages → Source 揀「Deploy from a branch」→ `main`、`/ (root)` → Save。
3. 如果 repository 名或者帳戶唔係 `albertlam-insurance/macau-retirement-calculator`，改 `index.html` 最上面 `og:url` 同 `og:image` 兩行。

## 更新政府金額

改 `index.html` 入面嘅 `GOV`，同埋「點樣計？資料來源」嘅文字。現時金額截至 2026 年 12 月：養老金每月 MOP 3,900（一年 13 個月）、敬老金每年 MOP 10,000。

結果只供參考，唔構成財務建議。呢個網頁唔係政府網站。
