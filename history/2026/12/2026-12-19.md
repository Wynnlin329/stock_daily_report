# 報告日期：2026/12/19（星期六）

- 執行時間：2026-12-19T04:20:01+08:00
- 交易日判定：False
- 最新市場資料日期：2026-12-18
- 是否足以執行全市場掃描：True
- 整體信心等級：high

## 資料來源健康狀態

| 來源 | 角色 | 可連線 | HTTP | 資料日期 | 明確日期 | 當期 | 排程可用 | 錯誤 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TWSE | 主資料源 | True | 200 | 2026-12-18 | True | True | True |  |
| TPEx | 主資料源 | True | 200 | 2026-12-18 | True | True | True |  |
| data.gov.tw | 主資料源 | True | 200 |  | False | False | False | 未取得明確資料日期；不可判定為當日資料可用 |
| MOPS | 主資料源 | True | 200 | 2026-12-18 | True | True | True |  |
| Goodinfo | 候補資料源 | False | 403 |  | False | False | False | HTTP 403: Forbidden |
| Yahoo 奇摩股市 | 催化新聞源 | True | 200 |  | False | False | False | 未取得明確資料日期；不可判定為當日資料可用 |
| 鉅亨網 Cnyes | 催化新聞源 | True | 200 |  | False | False | False | 未取得明確資料日期；不可判定為當日資料可用 |
| MoneyDJ | 催化新聞源 | False |  |  | False | False | False | TimeoutError: The read operation timed out |
| TradingView | 人工複核源 | True | 200 |  | False | False | False | 未取得明確資料日期；不可判定為當日資料可用 |
| WantGoo | 人工複核源 | False | 403 |  | False | False | False | HTTP 403: Forbidden |
| CMoney | 人工複核源 | True | 200 |  | False | False | False | 未取得明確資料日期；不可判定為當日資料可用 |
| 財報狗 StatementDog | 人工複核源 | True | 200 |  | False | False | False | 未取得明確資料日期；不可判定為當日資料可用 |

## 今日可用主資料源

- TWSE
- TPEx
- MOPS

## 今日候補資料源

- 無

## 催化新聞源

- 無

## 人工複核來源

- 無

## 不建議自動化來源

- 無

## 失敗來源與錯誤

- data.gov.tw：未取得明確資料日期；不可判定為當日資料可用
- Goodinfo：HTTP 403: Forbidden
- Yahoo 奇摩股市：未取得明確資料日期；不可判定為當日資料可用
- 鉅亨網 Cnyes：未取得明確資料日期；不可判定為當日資料可用
- MoneyDJ：TimeoutError: The read operation timed out
- TradingView：未取得明確資料日期；不可判定為當日資料可用
- WantGoo：HTTP 403: Forbidden
- CMoney：未取得明確資料日期；不可判定為當日資料可用
- 財報狗 StatementDog：未取得明確資料日期；不可判定為當日資料可用

## 掃描模組覆蓋狀況

- market_environment：True（TWSE has explicit current market date）
- listed_ohlcv：True（1405 listed rows parsed）
- otc_ohlcv：True（13675 OTC rows parsed）
- volume_ranking：True（Computed from official OHLCV）
- turnover_ranking：True（Computed from official OHLCV）
- price_change_screening：True（Computed from official OHLCV）
- limit_up_screening：True（Estimated from daily change percent）
- volume_spike_screening：True（20-day volume history available）
- institutional_trading：True（16398 institutional rows parsed from official sources）
- margin_short：True（1999 margin/short rows parsed from official sources）
- material_information：True（MOPS material information query verified with 334 events）
- revenue_financials：False（First version does not parse revenue or financial statements yet）
- news_topics：True（At least one catalyst news source reachable）
- technical_review：False（TradingView/WantGoo/CMoney are manual review sources, not automated signals）

## 缺少的資料段落

- 無

## 限制

- 週末非交易日；未使用官方交易日曆判定國定假日或特殊休市日
