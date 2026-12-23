# 窗邊的房間

**初版** ｜ 打開：<https://wherespoon.github.io/Room/>

手機用的陪伴房間網頁。房間裡的虛擬角色會待機、揮手、換手抱書，點她會有互動；窗外跟著現在時間和天氣變化。

## 功能

- 時鐘、日期和即時天氣（資料來源 Open-Meteo，城市可在設定更換）
- 清晨、白天、黃昏、夜晚的光線依日出日落變化，夜晚窗外是夜景
- 雨、雪、霧、雷雨只出現在窗外
- 和角色聊天：好朋友語氣的預設回覆，附表情符號和原創兔子貼圖，不連網、不用 AI
- 右側按鈕可以自己新增、修改和排序

iPhone 用 Safari 打開，按「分享 → 加入主畫面」，就能全螢幕使用。

## 隱私

名字、城市、按鈕和對話只存在你的裝置裡，不會上傳。查天氣時會把城市座標送到 Open-Meteo。「鬧鐘」按鈕需要先在 iPhone「捷徑」App 建立名為「開鬧鐘」的捷徑。

## 檔案

- `index.html`：整個網頁
- `v/`、`v/n/`：白天和夜晚的角色影片；`v/occ.json`：角色擋住窗戶的輪廓
- `i/`：圖片與圖示；`m/`：背景音樂（在設定裡開關，可選 `piano.mp3` 純鋼琴或 `guitar.mp3` 民謠吉他版卡農）

## 音樂取樣來源

鋼琴是原創曲；吉他是帕海貝爾《D 大調卡農》（公版）的重新編曲。琴音使用以下開放授權取樣（皆為 [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)，有剪輯與調音）：

- 鋼琴：Salamander Grand Piano V3，Alexander Holm
- 吉他：[tonejs-instruments](https://github.com/Makefully-Studios/tonejs-instruments) 的 guitar-acoustic
