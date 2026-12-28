- 为什么我高德地图导入到那个软件叫什么？QGIS里面是不是它的坐标被改了，我怎么还原为原来的火星的那个坐标系啊

**==**高德地图导入 QGIS 时，它的原始火星坐标（GCJ-02）并没有被修改，而是被 QGIS 默认当成了国际标准的 WGS-84 坐标（EPSG:3857）来渲染显示，因此才会在视觉上产生约几百米的偏移。**==**

因为国际通用的 GIS 软件（包括 QGIS）没有内置中国特有的火星坐标系（GCJ-02）参数，在加载高德 XYZ 瓦片时，只能套用网络墨卡托投影（`EPSG:3857`），这就造成了以下两种常见现象：

- **高德瓦片本身仍然是火星坐标**：只要你直接在高德底图上描边画社区边界，最终导出的 GeoJSON 坐标**天然就是原汁原味的火星坐标（GCJ-02）**，不需要任何额外“还原”。
- **为什么会看到偏移**：如果你的乡镇 GeoJSON 原本是标准 `WGS-84` 坐标（或者你在 QGIS 里同时叠了天地图），它和高德底图摆在一起时，位置就会错开几百米。

如果你想让**高德底图**和**你现有的武鸣区乡镇 GeoJSON** 在 QGIS 里严丝合缝地重合（或者确认/还原成纯火星坐标），可以根据你的实际需要按以下两种情况处理：

#### 情况一：你希望最终所有数据都统一为“高德火星坐标（GCJ-02）”

如果你后续打算把做好的社区边界放进高德地图、微信小程序或国内前端地图（直接使用高德底图不纠偏）中展示，只需要把你手头那份原本是 `WGS-84` 的**武鸣乡镇 GeoJSON** 转换成火星坐标，再导入 QGIS 即可：

1. **用 Python 批量将乡镇 GeoJSON 转为火星坐标（GCJ-02）**：  
    如果你电脑上有 Python，运行下面这段脚本（将 `wuming_wgs84.geojson` 转为 `wuming_gcj02.geojson`）：
    
    python
    
    ```
    import json
    import math
    
    def out_of_china(lng, lat):
        return not (73.66 < lng < 135.05 and 3.86 < lat < 53.55)
    
    def transform_lat(lng, lat):
        ret = -100.0 + 2.0 * lng + 3.0 * lat + 0.2 * lat * lat + 0.1 * lng * lat + 0.2 * math.sqrt(abs(lng))
        ret += (20.0 * math.sin(6.0 * lng * math.pi) + 20.0 * math.sin(2.0 * lng * math.pi)) * 2.0 / 3.0
        ret += (20.0 * math.sin(lat * math.pi) + 40.0 * math.sin(lat / 3.0 * math.pi)) * 2.0 / 3.0
        ret += (160.0 * math.sin(lat / 12.0 * math.pi) + 320 * math.sin(lat * math.pi / 30.0)) * 2.0 / 3.0
        return ret
    
    def transform_lng(lng, lat):
        ret = 300.0 + lng + 2.0 * lat + 0.1 * lng * lng + 0.1 * lng * lat + 0.1 * math.sqrt(abs(lng))
        ret += (20.0 * math.sin(6.0 * lng * math.pi) + 20.0 * math.sin(2.0 * lng * math.pi)) * 2.0 / 3.0
        ret += (20.0 * math.sin(lng * math.pi) + 40.0 * math.sin(lng / 3.0 * math.pi)) * 2.0 / 3.0
        ret += (150.0 * math.sin(lng / 12.0 * math.pi) + 300.0 * math.sin(lng / 30.0 * math.pi)) * 2.0 / 3.0
        return ret
    
    def wgs84_to_gcj02(lng, lat):
        if out_of_china(lng, lat):
            return [lng, lat]
        a = 6378245.0
        ee = 0.00669342162296594323
        dlat = transform_lat(lng - 105.0, lat - 35.0)
        dlng = transform_lng(lng - 105.0, lat - 35.0)
        radlat = lat / 180.0 * math.pi
        magic = math.sin(radlat)
        magic = 1 - ee * magic * magic
        sqrtmagic = math.sqrt(magic)
        dlat = (dlat * 180.0) / ((a * (1 - ee)) / (magic * sqrtmagic) * math.pi)
        dlng = (dlng * 180.0) / (a / sqrtmagic * math.cos(radlat) * math.pi)
        return [lng + dlng, lat + dlat]
    
    def convert_coords(coords):
        if isinstance(coords[0], (int, float)):
            return wgs84_to_gcj02(coords[0], coords[1])
        return [convert_coords(c) for c in coords]
    
    with open("wuming_wgs84.geojson", "r", encoding="utf-8") as f:
        data = json.load(f)
    
    for feature in data["features"]:
        feature["geometry"]["coordinates"] = convert_coords(feature["geometry"]["coordinates"])
    
    with open("wuming_gcj02.geojson", "w", encoding="utf-8") as f:
        json.dump(data, f, ensure_ascii=False, indent=2)
    
    print("转换完成：已生成火星坐标文件 wuming_gcj02.geojson")
    ```
    
1. **重新拖入 QGIS**：把生成的 `wuming_gcj02.geojson` 拖进 QGIS，你会发现乡镇边界立刻和**高德底图**的道路、河流严丝合缝地对齐了！
2. **直接描边导出**：此时你在这个高德底图上切分或描边画出来的社区边界，**导出时选择 `EPSG:4326` 保存即可**（虽然标签写着 `EPSG:4326`，但里面的经纬度数值实际就是标准的火星坐标 `GCJ-02`），直接放进高德地图里用完全不会偏。

#### 情况二：在 QGIS 里用免费插件临时对齐高德底图（不改文件数据）

如果你只是想在 QGIS 画面里临时让高德底图对齐标准 `WGS-84` 数据，不想改任何文件：

1. 点击 QGIS 顶部菜单 **插件 (Plugins) -> 管理和安装插件 (Manage and Install Plugins)**。
2. 搜索 **`GeoHey Toolbox`**（极海工具箱）并点击安装。
3. 安装后打开右侧/菜单里的 GeoHey Toolbox，使用其中的 **底图纠偏（Rectify）** 功能，即可让高德 XYZ 瓦片在 QGIS 画布上实时对齐 `WGS-84` 坐标。
    

你最终画好的武鸣区社区边界，打算用在**高德/腾讯地图（需要火星坐标 GCJ-02）**还是**天地图/标准 GIS 系统（需要 WGS-84）**？告诉我你的使用场景，我可以帮你确认最终导出的坐标是否需要做反向纠偏。
