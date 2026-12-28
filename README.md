# Col de Givre — SS4 (1986 Snow Rally)

A single-file 3D procedural Group B snow rally racing game inspired by *art of rally*, built with Three.js (`0.170.0`) — zero external models or textures.

**Live demo (GitHub Pages):** https://no0osee.github.io/snow-rally/

1986 年阿爾卑斯山黃昏賽段風格（致敬《art of rally》與 Group B 拉力賽）的單檔 3D 程序化雪地拉力賽車遊戲，無需任何外部模型或貼圖。

## Controls / 操作方式

- `WASD` / 方向鍵：加速、煞車/倒車、轉向
- `Space`：手煞車漂移
- `C`：切換視角（Chase / Hood / Far）
- `R`：重置回賽道
- `P` / `Esc`：暫停 / 繼續
- `M`：靜音切換
- `F1` / `` ` ``：開啟隱藏的 **Render Debug** 面板（可切換全部 12 項視覺技術與 `Low / Med / High` 畫質）
- 行動裝置 / 窄螢幕會自動顯示觸控按鈕

## Highlights / 特色

- **1986 Group B 賽車與經典塗裝**：倒角車身（`RoundedBoxGeometry`）、4 顆車頭輔助燈組、車頂進氣口、前後擋泥板、雙圓尾燈／煞車燈、下緣泥雪髒污與動態累積積雪。
- **虚構車手陣容與 WRC 轉播風 HUD**：`S. Moretti (ITA)`、`K. Lindqvist (SWE)`、`M. Rautanen (FIN)`、`J. Bérard (FRA)`，搭配 `Barlow Condensed` 斜切角計時塔、弧形 SVG 轉速表、領航員路書提示（Pace Notes）與分段時間差（Split 1 / Split 2）。
- **黃昏光影與環境敘事**：正對夕陽鞍部的三層阿爾卑斯山脊、卷層雲天空球、暖色空氣透視霧、`UnrealBloomPass` 輝光、群聚式 3 樹種雪林、起跑村莊（計時木屋、車隊帳篷、旗幟、觀眾與 3D 紅綠燈架）。
- **雪地物理與細節**：暖灰褐碎石壓實雪路、非平行雜訊胎痕、冰湖結霜反光（`Reflector` + FBM 積雪斑塊）、持久雪地胎痕、雪堤碰撞雪塊爆開與雙層飄雪。
- **F1 Render Debug 面板**：內建 12 項可即時開關的視覺技術與 `Make it look real` 總開關，預設隱藏以維持純粹遊戲畫面。
