# CSL Interactives

靜態中文學習互動入口網站。根目錄的 `index.html` 是入口頁；每個活動皆位於 `games/<activity-name>/`，並保有自己的程式碼與媒體檔案。

目前活動：

## 課程資源

- [小黑熊的故事｜有聲互動繪本](games/csl2-black-bear-story/)：CSL2 故事閱讀，17 張 16:9 圖片與 17 段真人 MP3 配音，支援點擊／鍵盤翻頁、逐頁播放和手機橫向沉浸閱讀（iOS 瀏覽器介面可能仍顯示）。可見版本：**v1.1.0**。
  - 入口：`games/csl2-black-bear-story/index.html`
  - 圖片：`games/csl2-black-bear-story/images/image_01.jpg` 至 `image_17.jpg`
  - 配音：`games/csl2-black-bear-story/Audio/csl2_black_bear_story-0001.mp3` 至 `-0017.mp3`
  - 使用相對路徑，可在 GitHub Pages 的 repository 子路徑中執行；更換單頁圖片或配音可直接替換對應檔案。
  - 本活動目前為公開網站內容；發布音訊前應確認錄音者與相關家長的公開分享同意。瀏覽器可能限制非使用者操作觸發的自動播放，提供手動播放按鈕。
- [最棒的就是你｜四頁有聲跟讀](games/csl2-you-are-the-best/)：CSL2 中文歌詞跟讀教材，四頁 16:9 版面，提供漢語拼音、英文翻譯、簡潔插圖與真人配音同步逐短句高亮。可見版本：**v1.1.0**。
  - 入口：`games/csl2-you-are-the-best/index.html`
  - 配音：`games/csl2-you-are-the-best/Audio/page-0001.mp3` 至 `page-0004.mp3`
  - 支援點擊句子從該位置播放、翻頁、重聽及手機橫向沉浸閱讀。
  - 歌詞對齊時間為初版標記，尚未進行逐字精準對齊；手機瀏覽器自動播放可能受限制。
- 課程資料夾：Google Drive，共享教材與課堂資源。
- 課堂簽到：Google Forms。


- `games/csl2-rolling/`：CSL2 中文轉球抽題
- `games/csl2-sentence-challenge/`：CSL2 中文句子挑戰（v1.1.0；44 道句型題＋動態數字朗讀、七種題型；老師控制、口頭作答、無網頁計分）
- `games/misc-falling_gifts/`：中文禮物大作戰（語音版）
- `games/misc-writing-gifts/`：中文寫字禮物大作戰（打字／實驗性手寫辨認）
- `games/misc-fox-hunt/`：狐狸藏哪裡？（六天邏輯挑戰；自選檢查洞穴、狐狸逐夜移動、候選位置推理、必勝策略動畫演示；v1.0.0）

寫字禮物遊戲每回合 2 分鐘，同時最多 2 個禮物，漏接不扣命；結束顯示總分、三色收藏數與成功答對字數。打字支援中文輸入法組字；iPhone/iPad 可在打字模式切換系統中文手寫鍵盤。網頁內 Canvas 辨認依賴瀏覽器的 Handwriting Recognition API 與繁體中文模型，沒有 API 時會停用該選項；有 API 也不保證支援繁體中文，尚未完成真實 iOS 裝置驗證。

新增活動時，請建立獨立資料夾、在入口首頁加入 tile，並確認活動內有清楚的「返回入口」連結。所有路徑都必須使用相對路徑，以支援 GitHub Pages 等靜態網站部署。

## 桌遊輔助工具

- `games/tetris-dealer/`：Tetris 桌遊發牌器（v1.2.2）。2–4 玩家單排 HOLD / MINOS / READY、主次分明的 NEXT / PLAY NOW、底部同排狀態燈與下一輪。修正 SVG 預覽溢出，窄版手機使用雙欄玩家區以保留觸控空間。NEXT / PLAY、下一輪、復原、新局、7-Bag 或完全隨機、可設定有限牌堆及本機進度保存。預設 Physical Deck 固定 28 張、七種各四張一起洗牌；2025 版官方總牌數已確認，個別分布尚待實物核對。7-Bag 與完全隨機仍可選擇不限或自訂牌數。既有儲存局保留原模式與進度；每次載入，新局設定預設 Physical Deck／28 張，Reset 套用新局設定。

Tetris HOLD 狀態：EMPTY → HOLD（保留本輪方塊）→ USE（取出並標記 USED）；暫採每局一次，不允許重複保留。HOLD / USE 並排，READY 獨立下一列。舊存檔與 Undo 快照會保留既有 HOLD、MINOS、READY 狀態。
