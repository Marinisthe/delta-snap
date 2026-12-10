# delta-snap

600825 新华传媒 · 九档 Delta 日线快照（公开只读数据，供前端页面读取）

## 目录

- `snap/index.json` — 交易日清单与每日 meta（prev/up/dn/src/last/month），页面先读这个
- `snap/m-YYYY-MM.json` — 该月全部交易日的分桶数据

## 三秒合单归档（s3/）

- `s3/index.json` — 已有 3 秒源的日子清单（天数/成交手数/收盘/均价/文件大小）
- `s3/YYYY-MM-DD.json` — 当日 4802 槽的 3 秒 OHLCV

```
{"date":"2026-12-10","N":4802,"o":[],"h":[],"l":[],"c":[],"v":[],"w":[]}
```

- 槽 0 = 09:25 集合竞价；槽 1–2400 = 09:30:01–11:30:00；槽 2400 = 午休；槽 2401 起 = 13:00:00 起
- 价格与均价 ×100 存整数；`w` = 累计 VWAP×100；`v` = 0 表示该槽无成交，价格沿用前值
- 读取地址：`https://raw.githubusercontent.com/Marinisthe/delta-snap/main/s3/index.json`

只包含确实有 3 秒合单源（或当日实时 3 秒合成）的交易日；没有源的日子不出文件。

## 读取地址

```
https://cdn.jsdelivr.net/gh/Marinisthe/delta-snap@main/snap/index.json
https://raw.githubusercontent.com/Marinisthe/delta-snap/main/snap/index.json
```

## 桶字段（紧凑数组）

```
[o, h, l, c, v, a, f, [tn x9], [tz x9], [zc x4]]
```

- `o/h/l/c` 价格，`v` 成交量（手），`a` 成交额（万元），`f` 封板标记（1 涨停 / -1 跌停 / 2 触板 / -2 触跌 / 0 无）
- `tn` 九档净额（万元），档位边界 `[0,1,20,50,100,200,300,500,2000]`
- `tz` 平盘 M 九档成交额，`zc` 平盘 M 四类行为特征

每交易日 241 桶：桶 0 = 09:25 集合竞价（标 09:30），桶 1–120 = 09:31–11:30，桶 121–240 = 13:01–15:00。

数据每交易日收盘后由脚本追加，只增不改。
