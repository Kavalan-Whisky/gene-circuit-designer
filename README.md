# 合成基因電路設計器 Gene Circuit Designer

拼裝啟動子 / RBS / 抑制子元件，以 Hill 函數常微分方程（RK4 積分）模擬
toggle switch（雙穩態開關）、repressilator（三基因振盪器）與單基因負回饋，
並做穩態求解與 Jacobian 特徵值穩定性分析。

## 功能

- 三種電路拓撲與元件拼裝圖（啟動子強度 × RBS 效率 → 有效 α，元件參數匹配）
- 可調 α、Hill 係數 n、洩漏表現 α₀、蛋白降解率 β、模擬時間
- 時間序列圖、toggle 相平面與零斜線（含穩態點穩定性標記）、repressilator 相平面
- 動力學狀態判定（雙穩態 / 單穩態 / 極限環振盪）、振盪週期與振幅分析
- 誘導脈衝：壓制 toggle 佔優勢抑制子，觀察狀態翻轉與記憶效應
- 單一自包含 `index.html`，零外部相依，zh-Hant 介面，行動裝置優先響應式設計
- `window.__app` 暴露 `simulateToggle`、`steadyStatesToggle`、`eigenvalues2x2` 等核心邏輯供測試

## 免責聲明

非營利教育用途之教學模型。Hill 函數 ODE 為簡化示意，未含隨機性、生長稀釋、
資源競爭與宿主負擔；參數未對應任何真實生物元件，不應作為濕實驗設計或生物安全決策依據。
