# 報告日期：2026/12/01（星期二）

- 執行時間：2026-12-01T14:24:45+08:00
- 交易日判定：True
- 最新市場資料日期：2026-11-30
- 是否足以執行全市場掃描：False
- 整體信心等級：medium

## 資料來源健康狀態

| 來源 | 角色 | 可連線 | HTTP | 資料日期 | 明確日期 | 當期 | 排程可用 | 錯誤 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TWSE | 主資料源 | True | 200 | 2026-11-30 | True | True | True |  |
| TPEx | 主資料源 | True | 200 | 2026-11-30 | True | True | True |  |
| data.gov.tw | 主資料源 | True | 200 |  | False | False | False | 未取得明確資料日期；不可判定為當日資料可用 |
| MOPS | 主資料源 | True | 200 |  | False | False | False | MOPSOV realtime material information data date 2026-12-01 did not match target date 2026-11-30; URLError: <urlopen error [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handshake failure (_ssl.c:1011)> |
| Goodinfo | 候補資料源 | False | 403 |  | False | False | False | HTTP 403: Forbidden |
| Yahoo 奇摩股市 | 催化新聞源 | True | 200 |  | False | False | False | 未取得明確資料日期；不可判定為當日資料可用 |
| 鉅亨網 Cnyes | 催化新聞源 | True | 200 |  | False | False | False | 未取得明確資料日期；不可判定為當日資料可用 |
| MoneyDJ | 催化新聞源 | True | 200 |  | False | False | False | 未取得明確資料日期；不可判定為當日資料可用 |
| TradingView | 人工複核源 | True | 200 |  | False | False | False | 未取得明確資料日期；不可判定為當日資料可用 |
| WantGoo | 人工複核源 | False | 403 |  | False | False | False | HTTP 403: Forbidden |
| CMoney | 人工複核源 | True | 200 |  | False | False | False | 未取得明確資料日期；不可判定為當日資料可用 |
| 財報狗 StatementDog | 人工複核源 | True | 200 |  | False | False | False | 未取得明確資料日期；不可判定為當日資料可用 |

## 今日可用主資料源

- TWSE
- TPEx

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
- MOPS：MOPSOV realtime material information data date 2026-12-01 did not match target date 2026-11-30; URLError: <urlopen error [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handshake failure (_ssl.c:1011)>
- Goodinfo：HTTP 403: Forbidden
- Yahoo 奇摩股市：未取得明確資料日期；不可判定為當日資料可用
- 鉅亨網 Cnyes：未取得明確資料日期；不可判定為當日資料可用
- MoneyDJ：未取得明確資料日期；不可判定為當日資料可用
- TradingView：未取得明確資料日期；不可判定為當日資料可用
- WantGoo：HTTP 403: Forbidden
- CMoney：未取得明確資料日期；不可判定為當日資料可用
- 財報狗 StatementDog：未取得明確資料日期；不可判定為當日資料可用

## 掃描模組覆蓋狀況

- market_environment：True（TWSE has explicit current market date）
- listed_ohlcv：True（1395 listed rows parsed）
- otc_ohlcv：True（13700 OTC rows parsed）
- volume_ranking：True（Computed from official OHLCV）
- turnover_ranking：True（Computed from official OHLCV）
- price_change_screening：True（Computed from official OHLCV）
- limit_up_screening：True（Estimated from daily change percent）
- volume_spike_screening：True（20-day volume history available）
- institutional_trading：True（15952 institutional rows parsed from official sources）
- margin_short：True（1991 margin/short rows parsed from official sources）
- material_information：False（MOPS material information unavailable or data date not verified）
- revenue_financials：False（First version does not parse revenue or financial statements yet）
- news_topics：True（At least one catalyst news source reachable）
- technical_review：False（TradingView/WantGoo/CMoney are manual review sources, not automated signals）

## 缺少的資料段落

- material_information

## 限制

- MOPSOV realtime material information data date 2026-12-01 did not match target date 2026-11-30
- URLError: <urlopen error [SSL: SSLV3_ALERT_HANDSHAKE_FAILURE] ssl/tls alert handshake failure (_ssl.c:1011)>
- 核心資料段落缺失：material_information
