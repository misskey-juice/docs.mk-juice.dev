# 託管遊戲

可以在 Misskey Games 頁面遊玩放在伺服器上的 HTML 遊戲(用 [TurboWarp](https://turbowarp.org/) 匯出的 Scratch 遊戲等)的功能。

## 遊玩

- 導覽列的「Misskey Games」(`/games`)中,會列出放在伺服器上的遊戲。選擇遊戲後,會開啟該遊戲的頁面(`/games/<名稱>`)。
- 遊戲頁面上會顯示遊戲的說明・作者・操作方式。透過「全螢幕」,可以放大到整個畫面遊玩。
- 在遊戲頁面上,字母・數字・符號鍵會用於操作遊戲。開啟搜尋的「S」等 Misskey 快速鍵不會生效。點擊遊戲以外的文字或按鈕之後,第一次按鍵會回到遊戲,之後的按鍵會傳到遊戲中。
- 未登入也可以遊玩。

## 存檔

- 登入後,遊戲的存檔和設定會儲存在帳號中。在其他裝置上也可以接續遊玩。
- 未登入時,只會在頁面開啟期間保留(關閉頁面後就會消失)。
- 在 2 台裝置上同時玩同一個遊戲時,會保留後儲存的那一份。
- 存檔過大時不會儲存,遊戲頁面上會顯示提示。

## 給伺服器管理員: 新增遊戲

在放置 Misskey 的資料夾(`package.json` 所在的資料夾)的 `juice-games/<名稱>/` 中,將遊戲的檔案和 `juice-game.json` 連同資料夾一起放入。放入後約 1 分鐘,就會列在 Misskey Games 頁面上(不需要重新啟動)。如果沒有 `juice-games` 資料夾,則不會顯示任何內容。

- `<名稱>` 會用於 URL。可使用半形小寫英數字・`-`・`_`,最多 64 個字元(開頭須為英數字)。
- `juice-games` 資料夾不受 git 管理。更新時不會消失,但遷移伺服器時請自行複製。
- 符號連結的資料夾,以及名稱以 `.` 開頭的檔案・資料夾不會對外提供。

`juice-game.json` 的範例:

```json
{
	"title": "遊戲名稱",
	"description": "遊戲說明",
	"entry": "index.html",
	"thumbnail": "thumbnail.png",
	"width": 480,
	"height": 360,
	"authors": [
		{ "name": "作者", "acct": "@user@example.com" }
	],
	"controls": [
		{ "keys": "← / →", "action": "移動" },
		{ "keys": "空白鍵", "action": "跳躍" }
	],
	"order": 0
}
```

| 項目 | 內容 |
| --- | --- |
| `title` | 遊戲名稱(必填) |
| `description` | 遊戲說明 |
| `entry` | 最先開啟的 HTML(省略時為 `index.html`) |
| `thumbnail` | 顯示在清單中的圖片。若為像素畫,同時寫上 `"thumbnailPixelated": true`,就會不模糊地放大顯示 |
| `width`・`height` | 遊戲畫面的寬度和高度(用於長寬比。省略時為 16:9) |
| `authors` | 作者。除了 `name`(必填)之外,還可以填寫 `acct`(`@user` 或 `@user@host`)・`url` |
| `controls` | 操作方式。列出 `keys`(要按的按鍵或按鈕)和 `action`(可以做的事)的組合 |
| `order` | 排列順序(較小的排在前面。省略時為 0) |

### 關於安全性

- 遊戲會在帶有 sandbox 的 iframe 中執行。遊戲的程式碼無法讀取 Misskey 的登入資訊。
- 不過,遊戲本身可以與外部伺服器通訊。**請只放置已確認過內容的遊戲。**

### 存檔機制

- 遊戲寫入 `localStorage` 的內容會作為存檔儲存。無法使用 `sessionStorage`・IndexedDB・Cookie。
- 每個遊戲最多可儲存鍵和值合計約 26 萬個字元、1000 個項目。

### 大型檔案

wav 等大型檔案,會在第一次提供時於同一資料夾中建立以 brotli 壓縮的檔案(`<檔案名稱>.br`),之後則回傳該檔案。如果執行 Misskey 的使用者無法寫入遊戲的資料夾,則不經壓縮直接提供。
