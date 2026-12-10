# NEON BEAT

四軌節奏遊戲：跟著節拍敲擊落下的音符，累積分數與連擊。

## 開始遊玩

直接以瀏覽器開啟 `index.html`。先選擇三首授權歌曲之一，再選簡單、普通或困難；選擇會保存在目前瀏覽器。每局 60 秒，會依歌曲 BPM 顯示四拍倒數並同步播放音樂與譜面，音樂開始後兩拍出現第一個命中點。簡單每兩拍一音、判定 ±85／190ms；普通每拍一音、判定 ±65／150ms；困難每半拍一音、判定 ±40／100ms。用鍵盤 `D F J K` 或點擊畫面底部四個軌道。命中線跟著歌曲節拍閃爍，聲音開關也會控制歌曲與音效。輸入補償預設 `0ms`，可按 5ms 步進調整 ±120ms；遊戲中可按 HUD 暫停鈕或 `Escape`，背景分頁也會自動凍結播放與遊戲時鐘。最高分與設定保存在本機瀏覽器。

## 專案文件

- `knowledge/plan.md`：產品願景、狀態與開發路線圖。
- `knowledge/experience.md`：可重用的實作經驗與適用範圍。
- `knowledge/decision.md`：待決策項目與推薦方案。

## 發布

GitHub Actions workflow 位於 `.github/workflows/pages.yml`。推送到 `main` 後會先執行 `npm test`，通過後再把靜態網站部署到 GitHub Pages。首次使用時，需在 GitHub repository 的 **Settings → Pages → Build and deployment** 選擇 **GitHub Actions** 作為來源。

## 執行 smoke check

執行 `npm test` 可在 Node.js 中驗證節拍提示、點擊與鍵盤命中、分數、失誤、結算，以及 HTML 結尾沒有孤立文字。測試不需要額外套件。

## 音樂與授權

曲目為 Purrple Cat 的 **Starry Night**（約 112 BPM）、**The Midnight Diner**（約 127 BPM）與 **3 A.M. Radio**（約 120 BPM），音訊由 [Free Game Music 的 Neon District 曲目目錄](https://www.freegamemusic.com/zones/city/)託管並採 [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) 授權。音源使用第三方 HTTPS 播放，遊戲需要網路連線；曲目 BPM 是目錄估值，實際偏差可用輸入補償調整。

授權要求的署名：**Music by Purrple Cat (purrplecat.com), licensed under CC BY 4.0: creativecommons.org/licenses/by/4.0/.**
