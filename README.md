# delta-snap

600825 新华传媒 · 九档 Delta 日线快照（公开只读数据，供前端页面读取）

## 目录

- `snap/index.json` — 交易日清单与每日 meta（prev/up/dn/src/last/month），页面先读这个
- `snap/m-YYYY-MM.json` — 该月全部交易日的分桶数据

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
