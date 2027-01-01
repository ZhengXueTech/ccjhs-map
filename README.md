# 中正國中 3D 校園導覽

新北市立中正國民中學的 3D 校園地圖：找教室、看路線、用走的逛校園。

| 資料夾 | 用途 | 網址 |
|---|---|---|
| `map/` | 正式版 | https://zhengxuetech.github.io/ccjhs-map/map/ |
| `beta/` | 測試版，新功能先放這裡 | https://zhengxuetech.github.io/ccjhs-map/beta/ |

## 資料來源與授權

### 校園內（校舍、教室、路線）
由新北市立中正國民中學科技中心自行製作，不是 OpenStreetMap 的資料。校名與校徽屬於學校。

### 校園外的立體街區
`osm-city.json` 的房子、道路、綠地與水道，衍生自 OpenStreetMap。

- 來源：© [OpenStreetMap](https://www.openstreetmap.org/copyright) 貢獻者
- 授權：[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/)
- 修改內容：只擷取學校周邊；座標換算成本地圖的公尺座標，並簡化到 0.5 公尺；移除學校本身的校舍與地下車站；少數建物的樓層數、以及依道路等級推估的路寬，是自行補上的。
- `osm-city.json` 同樣依 ODbL 1.0 提供，可以自由取用；再散布時請保留來源標示，並沿用相同授權。

街區高度為示意，不是測量結果。

### 航照圖（在設定中切換時才載入）
影像來源：內政部國土測繪中心。由瀏覽器直接向該中心的圖磚服務讀取，本專案沒有存放影像。使用請依該中心的規定。

### 程式與字型
| 項目 | 授權 |
|---|---|
| [Three.js](https://threejs.org/) r128 | MIT |
| [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4 | MIT |
| Orbitron、Share Tech Mono（Google Fonts） | SIL Open Font License 1.1 |

## 截圖、印刷或影片
畫面中有校園外的街區時，請一併標示：

> © OpenStreetMap 貢獻者，openstreetmap.org/copyright
