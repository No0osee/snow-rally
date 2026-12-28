# Alpine Dusk: Snow Rally

A single-file 3D procedural snow rally racing game built with Three.js (`0.170.0`) — zero external models or textures.

**Live demo (GitHub Pages):** https://no0osee.github.io/snow-rally/

使用 Three.js 打造的單檔 3D 程序化雪地拉力賽車遊戲，無需任何外部模型或貼圖。

## Controls / 操作方式

- `WASD` / 方向鍵：加速、煞車/倒車、轉向
- `Space`：手煞車漂移
- `C`：切換視角（Chase / Hood / Far）
- `R`：重置回賽道
- `P` / `Esc`：暫停 / 繼續
- `M`：靜音切換
- 行動裝置 / 窄螢幕會自動顯示觸控按鈕

## 12 Toggleable Visual Techniques / 12 項即時視覺技術開關

Click **Visuals (12/12)** in the top-right corner to toggle each effect live, or flip **Make it look real** to compare all 12 off vs on:

1. Procedural noise (FBM 雪地地形與表面變化)
2. Normal maps (輪胎壓痕與雪面細紋法線貼圖)
3. Roughness maps (冰面光滑、雪地與輪胎霧面粗糙度貼圖)
4. Ambient occlusion (烘焙環境光遮蔽與接觸陰影)
5. HDRI sky (程序化黃昏漸層天空球與環境反射)
6. Soft shadows (跟隨玩家的 PCFSoft 柔和陰影)
7. Planar reflection (結冰湖泊即時平面鏡面反射)
8. Subsurface scattering (雪地背光暖色次表面散射)
9. Particles (車輪雪霧、排氣煙霧與持續飄雪)
10. Volumetric light (體積感頭燈光錐與黃昏大氣霧)
11. Motion blur (隨車速調整的輕量徑向動態模糊)
12. Color grade (ACESFilmic 色調映射、青橘電影調色、暗角與底片顆粒)
