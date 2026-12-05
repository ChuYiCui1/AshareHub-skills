# 沪深港通资金

## 背景说明 — 中国跨境互联互通

**沪深港通（HSGT）**是外资交易 A 股、内地资金交易港股的主要渠道。2014 年开通沪港通、2016 年开通深港通。

### 两个方向
- **北向**：经香港交易沪深 A 股。
- **南向**：经内地交易港股。

### 关键字段解读
- **`north_money`**：北向合计原值（百万元人民币）；2024-08-19 起是当日买卖成交总额，不是净买入，不与此前净额直接比较。
- **`south_money`**：南向合计原值；近期样本是累计净成交额（亿港元），不是当日净买入。历史口径按日期核对。
- **`hgt_ss`**：沪股通北向（外资 → 沪市）。
- **`hgt_sz`**：深股通北向（外资 → 深市）。
- **`ggt_ss`**：港股通南向（内地 → 港股，沪市渠道）。
- **`ggt_sz`**：港股通南向（内地 → 港股，深市渠道）。

### 注意事项
- 这是**汇总**数据；个股持仓在 `northbound_holdings` / `southbound_holdings`。
- 成交额不表示买卖方向，原值缺失不补零。
- 互联互通有每日额度上限，但近年很少触及。
- 中国法定假日期间互联互通会部分暂停，即使港股开市。

## SDK 方法

```python
client.moneyflow_hsgt(start_date=None, end_date=None, trade_date=None)
```

## 返回类型

`pd.DataFrame` — 数值列为 `float64`。无数据时返回空 DataFrame。

## 示例

```python
df = client.moneyflow_hsgt()
if df.empty:
    print('没有符合条件的数据，请检查查询日期。')
else:
    print(df[["trade_date", "north_money", "south_money"]])
```

## 参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `start_date` | str | None | 起始日期，YYYYMMDD |
| `end_date` | str | None | 结束日期，YYYYMMDD |
| `trade_date` | str | None | 交易日期，YYYYMMDD（查单日） |

## 返回字段

| 字段 | 说明 |
|------|------|
| `trade_date` | 交易日期 |
| `hgt_ss`, `hgt_sz` | 沪股通/深股通北向，可能缺失 |
| `ggt_ss`, `ggt_sz` | 港股通（沪）/港股通（深）南向，近期样本为亿港元 |
| `north_money` | 北向合计（百万元人民币）；2024-08-19 起为成交额 |
| `south_money` | 南向合计，近期样本为累计净成交额（亿港元） |

## 数据范围

- 起始日期：20141117
- 每个交易日一条记录
- API 路径：`GET /v2/flows/moneyflow-hsgt`
