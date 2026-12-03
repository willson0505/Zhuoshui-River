# 濁水溪流域 3D 歷史地形圖台

可旋轉、傾斜的 3D 地形網頁圖台（MapLibre GL JS，免金鑰），兩個主題：

- **古地圖地名與路徑**：古地圖地名（含族群／社群小字）、古地圖路徑（紅色點線）
- **清代番界與請墾地**：紅線（乾隆15年）、藍線（乾隆25年）、紫線（乾隆49年）番界，請墾地、早經報陞地

共用圖層：當代山峰、當代河流、當代水體。

## 檔案結構

```
index.html              圖台本體（設定都在檔案上方「設定區」）
data/
  oldmap_places.geojson  ← 古地圖地名.shp
  oldmap_routes.geojson  ← 古地圖路徑.shp
  fanjie_lines.geojson   ← 紅線.shp、藍線.shp、紫線.shp
  fanjie_places.geojson  ← 紫線圖_請墾地.shp、紫線圖_早經報陞地.shp（以「類別」欄區分）
  peaks.geojson          ← 山峰.shp
  rivers.geojson         ← 台灣河流線段版 融合.shp（只截取圖台範圍並簡化）
```

原始 shapefile 多為 TWD97 TM2（EPSG:3826），已轉成 WGS84 經緯度（EPSG:4326）。

## 部署到 GitHub Pages

1. 把 `index.html`、`README.md` 和整個 `data` 資料夾上傳到 repo 根目錄（網頁上按 **Add file → Upload files**，可整個資料夾拖進去）。
2. **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
3. 等一到兩分鐘，網址會是 `https://willson0505.github.io/Zhuoshui-River/`

## 之後更新資料

- 在 QGIS 對圖層按右鍵 → 匯出 → 另存圖徵為 → 格式 GeoJSON、坐標系 **EPSG:4326**，覆蓋 `data/` 裡同名檔案即可。
- 地名的名稱欄要叫 `name`，第二行小字用 `sub`（選填）。
- 新增主題或圖層：修改 `index.html` 上方的 `THEMES` / `COMMON_LAYERS`。
- 加縣市界：匯出 `data/counties.geojson`，再把 `COMMON_LAYERS` 裡那行註解打開。

## 本機預覽

直接雙擊 index.html 會讀不到 data（瀏覽器限制），請在資料夾內執行：

```
python -m http.server 8000
```

再開 http://localhost:8000

## 資料來源

- 地形：AWS Terrain Tiles（Mapzen，全球 DEM，台灣約 30 m 解析度）
- 水體：OpenFreeMap / OpenStreetMap
