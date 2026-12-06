---
layout: page
icon: fas fa-chess-board
order: 5
title: 每週策略
---

每週日寫下一週的路徑預測（股、債、金、日圓），週末回填實際結果。下表從資料檔產生，用來長期追蹤預測的命中率。

| 週次 | 期間 | 主題 | 路徑機率（一／三／二） | 實際路徑 | ZB 1σ | ZB 週收 | USD/JPY 1σ | USD/JPY 週收 |
|---|---|---|---|---|---|---|---|---|
{%- for w in site.data.weekly_strategy %}
| [{{ w.week }}]({{ w.url | relative_url }}) | {{ w.period }} | {{ w.theme }} | {{ w.paths }} | {{ w.result }} | {{ w.zb_range }} | {{ w.zb_close }} | {{ w.jpy_range }} | {{ w.jpy_close }} |
{%- endfor %}

**路徑定義**：路徑一＝通膨回溫（鷹）、路徑二＝通膨降溫（鴿）、路徑三＝符合預期；尾部＝干預或股債金同跌。

> 本頁是個人研究與追蹤紀錄，不構成任何投資建議。
{: .prompt-warning }
