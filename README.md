# drink-numberbook-data

「饮品号码本」（Vela 手表/手环快应用 `com.drink.numberbook`）的品牌饮品菜单数据仓库。
手机端 AstroBox 插件从这里拉最新菜单，再推给手表覆盖内置菜单；不用重新发 rpk。

## 文件

| 文件 | 说明 |
|---|---|
| `index.json` | 品牌索引：每个品牌的 `id / name / digits / total / file / version` |
| `menus/lk.json` | 瑞幸（3 位杯号 000-999） |
| `menus/hx.json` | 喜茶（4 位杯号 0000-9999） |

Raw 地址（插件读这些）：
- `https://raw.githubusercontent.com/llllfish/drink-numberbook-data/main/index.json`
- `https://raw.githubusercontent.com/llllfish/drink-numberbook-data/main/menus/lk.json`
- `https://raw.githubusercontent.com/llllfish/drink-numberbook-data/main/menus/hx.json`

## 单个品牌文件格式

```json
{
  "brand": "lk",
  "name": "瑞幸",
  "title": "瑞幸咖啡",
  "updated": "2026-12-31",
  "version": 1,
  "shortcuts": ["小黄油拿铁", "生椰拿铁"],
  "categories": [
    { "id": "latte", "name": "拿铁", "items": ["小黄油拿铁", "生椰拿铁"] }
  ]
}
```

- `brand`：与手表端 `brands` 配置里的 `id` 一致（`lk` / `hx`）
- `shortcuts`：添加页第一个「常用」分类的饮品（4 个左右）
- `categories`：`name` 是添加页分类 pill 上的文字，`items` 是饮品名（字符串数组，顺序即显示顺序）
- 每个品牌都要保留 `other` 分类里的 `"其他（手动）"` 项
- **每次改内容把 `version` +1，并同步改 `index.json` 里对应品牌的 `version`**（插件靠它判断要不要更新）

## 加新品牌（3 步）

1. 在 `menus/` 下新建 `<id>.json`，照上面的格式填
2. 在 `index.json` 的 `brands` 里加一行：`{ "id": "xxx", "name": "品牌", "digits": 3或4, "total": 1000或10000, "file": "menus/xxx.json", "version": 1 }`
3. 改 `updated` 日期

（手表端还需要在 `app.ux` 的 `brands` 里加同一个 `id`，那是新品牌上线时才要发新 rpk 的事。）

## 数据来源
目前由脚本/人工整理自各品牌公开菜单，后续直接在本仓库改 JSON 即可。
