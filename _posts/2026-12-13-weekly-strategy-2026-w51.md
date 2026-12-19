---
title: "每週策略 2026-W51：日銀升息已定價，分岔在日圓與干預線"
date: 2026-12-13 05:13:00 +0800
last_modified_at: 2026-12-20 05:21:08 +0800
categories: [每週策略]
tags: [每週策略, 日銀, 日圓, 干預, 黃金, 美股, 美債]
description: "12/14–12/18：上週標普跌 2.9%，過去同條件的下一週標普中位數 +1.1%、VIX 回落；日銀 12/18 升到 1.50% 定價 93%，三條路徑主要分開日圓與黃金。落點：ES 7,155～7,187（三路徑）、USD/JPY 路徑一 158.87／路徑二 163.39／路徑三 163.90（干預線）、黃金 3,785／3,759／3,729。"
toc: true
---

> 每週一篇的策略追蹤：週日寫預測，週間依公布的數據新增修正（附原因），週末回填結果。打開先看三張圖；路徑定義、記分卡、背景分析在最下方「細節」點開。歷週記分在[每週策略](/weekly/)。
> 本文是個人研究紀錄，不構成投資建議。
{: .prompt-info }

<style>
.wsx{--p1:#F08A5D;--p2:#4FC897;--p3:#78AEF0;--on-p:#111418;--wink:var(--text-color,#e6edf3);--wmut:var(--text-muted-color,#98a5b3);
--wline:var(--main-border-color,rgba(128,128,128,.3));--wsurf:var(--card-bg,rgba(128,128,128,.06));--wbg:var(--main-bg,#0a0e17);--wacc:#86A8FF;
display:flex;flex-direction:column;gap:12px;margin:1rem 0 1.6rem;font-variant-numeric:tabular-nums}
html[data-mode=light] .wsx{--p1:#C4501F;--p2:#16875F;--p3:#2F74C8;--on-p:#fff;--wacc:#1F4FBF}
.wsx svg{display:block;width:100%;height:auto;overflow:visible}
.wsx svg text{font-family:inherit}
.wsx .lab{fill:var(--wmut);font-size:10px}
.wsx .z1{fill:var(--p1)}.wsx .z2{fill:var(--p2)}.wsx .z3{fill:var(--p3)}
.wsx .z1t{fill:var(--p1)}.wsx .z2t{fill:var(--p2)}.wsx .z3t{fill:var(--p3)}
.wsx .inbar{fill:var(--on-p);font-size:10.5px;font-weight:700}
.wsx .grid{stroke:var(--wline);stroke-width:1}
.wsx .wk{font-size:.8rem;color:var(--wmut)}
.wsx .status{display:grid;grid-template-columns:auto minmax(0,1fr) auto;gap:10px 20px;align-items:center;padding:10px 12px;border:1px solid var(--wline);border-radius:8px;background:var(--wsurf)}
.wsx .status>div{display:flex;flex-direction:column;gap:2px;min-width:0}
.wsx .verdict{display:inline-block;align-self:flex-start;font-size:1.15rem;font-weight:700;padding:1px 12px;border-radius:4px;color:var(--on-p)}
.wsx .verdict.v1{background:var(--p1)}.wsx .verdict.v2{background:var(--p2)}.wsx .verdict.v3{background:var(--p3)}.wsx .verdict.v0{background:var(--wmut)}
.wsx .meter-svg{max-width:360px}
.wsx .mk{fill:var(--wink)}
.wsx .big{font-size:1.05rem;font-weight:700}
.wsx .lines{margin:0;padding-left:1.1em;font-size:.95rem}
.wsx .lt-w{overflow-x:auto;border:1px solid var(--wline);border-radius:8px;background:var(--wsurf)}
.wsx .lt{width:100%;border-collapse:collapse;margin:0;font-size:.9rem;white-space:nowrap}
.wsx .lt th,.wsx .lt td{padding:6px 10px;border-bottom:1px solid var(--wline);text-align:left;vertical-align:top}
.wsx .lt thead th{font-weight:600}.wsx .lt tbody tr:last-child th,.wsx .lt tbody tr:last-child td{border-bottom:none}
.wsx .lt .z1t{color:var(--p1)}.wsx .lt .z2t{color:var(--p2)}.wsx .lt .z3t{color:var(--p3)}
.wsx .lt-p{color:var(--wmut);font-size:.82rem}.wsx .lt-r{color:var(--wmut);font-size:.78rem}
.wsx .lt-n{margin:0;color:var(--wmut);font-size:.85rem}
.wsx .panels{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:10px}
.wsx .pc{display:flex;flex-direction:column;gap:2px;padding:8px 8px 6px;border:1px solid var(--wline);border-radius:8px;background:var(--wsurf);min-width:0}
.wsx .pc-h{display:flex;justify-content:space-between;align-items:baseline;gap:6px}
.wsx .pc-name{font-size:.85rem;font-weight:700}
.wsx .pc-px{font-size:1.05rem;font-weight:700}
.wsx .pc-chg{font-size:.78rem;color:var(--wmut)}
.wsx .pc-cap{font-size:.8rem;display:flex;align-items:center;gap:6px;flex-wrap:wrap;margin:0}
.wsx .sw{width:10px;height:10px;border-radius:2px;display:inline-block;flex:none}
.wsx .sw.z1{background:var(--p1)}.wsx .sw.z2{background:var(--p2)}.wsx .sw.z3{background:var(--p3)}.wsx .sw.out{border:1.5px solid var(--wmut)}
.wsx .tint{opacity:.12}
.wsx .zo{fill:none;stroke:var(--wmut);stroke-width:1;stroke-dasharray:2 2}
.wsx .zn{opacity:.8;transform-box:fill-box;transform-origin:0 0}
.wsx .zl{font-size:10.5px;font-weight:700}
.wsx .prev{stroke:var(--wmut);stroke-width:1;stroke-dasharray:1 3}
.wsx .ev{stroke:var(--wmut);stroke-width:1;stroke-dasharray:2 3}
.wsx .pl{fill:none;stroke:var(--wink);stroke-width:1.6;stroke-linejoin:round;stroke-linecap:round;stroke-dasharray:1;stroke-dashoffset:0}
.wsx .dot{fill:var(--wacc);stroke:var(--wbg);stroke-width:1.5;transform-box:fill-box;transform-origin:center}
.wsx .ring{fill:none;stroke:var(--wacc);stroke-width:1.5;opacity:0;transform-box:fill-box;transform-origin:center}
.wsx .key{display:flex;flex-wrap:wrap;gap:4px 14px;font-size:.78rem;color:var(--wmut)}
.wsx .key span{display:inline-flex;align-items:center;gap:6px}
.wsx .key i{width:12px;height:12px;border-radius:2px;display:inline-block;flex:none}
.wsx .key i.kz{background:linear-gradient(var(--p1) 0 33%,var(--p2) 33% 66%,var(--p3) 66%)}
.wsx .key i.ko{border:1px dashed var(--wmut)}
.wsx .key i.kd{border-radius:50%;background:var(--wacc)}
.wsx .key i.kd2{border-radius:50%;background:var(--wink)}
.wsx .key i.ke{width:2px;border-left:2px dotted var(--wmut);border-radius:0}
.wsx .key i.kx{width:9px;height:9px;border:1.5px solid var(--wink);transform:rotate(45deg);border-radius:0}
.wsx .g-row{display:grid;grid-template-columns:minmax(0,1fr) auto;grid-template-areas:"meta res" "svg svg";gap:4px 14px;align-items:start;padding:8px 0;border-bottom:1px solid var(--wline)}
.wsx .g-meta{grid-area:meta}.wsx .g-svg{grid-area:svg}.wsx .g-res{grid-area:res;justify-content:flex-end}
.wsx .g-row:last-child{border-bottom:0}
.wsx .g-meta{display:flex;flex-wrap:wrap;align-items:baseline;gap:0 6px;font-size:.88rem;line-height:1.45}
.wsx .g-time{flex-basis:100%;font-size:.75rem;color:var(--wmut)}
.wsx .g-w{font-size:.75rem;color:var(--wmut)}
.wsx .g-pre{flex-basis:100%;font-size:.78rem;color:var(--wmut)}
.wsx .g-svg svg{max-width:540px}
.wsx .g-none{font-size:.8rem;color:var(--wmut)}
.wsx .g-res{display:flex;align-items:center;gap:8px;flex-wrap:wrap;font-size:.85rem}
.wsx .badge{display:inline-block;min-width:2.6em;text-align:center;font-weight:700;font-size:.85rem;padding:0 8px;border-radius:4px}
.wsx .badge.s0{background:var(--wline);color:var(--wink)}
.wsx .badge.s1{background:var(--p1);color:var(--on-p)}
.wsx .badge.s3{background:var(--p3);color:var(--on-p)}
.wsx .badge.sp{border:1px dashed var(--wmut);color:var(--wmut);font-weight:500;font-size:.78rem}
.wsx .exp{fill:var(--wbg);stroke:var(--wink);stroke-width:1.5}
.wsx .act{fill:var(--wink);stroke:var(--wbg);stroke-width:2;transform-box:fill-box;transform-origin:center}
.wsx .mini{width:100%;font-size:.85rem;margin:0}
.wsx .mini td,.wsx .mini th{white-space:nowrap;padding:4px 10px}
.wsx .tl{display:grid;grid-template-columns:repeat(var(--n,6),minmax(0,1fr));gap:10px 8px}
.wsx .tl-col{display:flex;flex-direction:column;gap:2px;min-width:0}
.wsx .tl-d{font-size:.75rem;color:var(--wmut)}
.wsx .tl-l{font-size:.82rem;font-weight:700;line-height:1.35;min-height:2.7em}
.wsx .bar{height:120px;display:flex;flex-direction:column;border-radius:4px;overflow:hidden;background:var(--wsurf)}
.wsx .seg{display:flex;align-items:center;justify-content:center;min-height:0;transform-origin:bottom}
.wsx .seg span{font-size:.72rem;font-weight:700;color:var(--on-p);white-space:nowrap}
.wsx .seg.z1{background:var(--p1)}.wsx .seg.z2{background:var(--p2)}.wsx .seg.z3{background:var(--p3)}
.wsx .seg.out{background:repeating-linear-gradient(135deg,var(--wline) 0 5px,transparent 5px 10px)}
.wsx .seg.out span,.wsx .seg.pend span{color:var(--wmut)}
.wsx .seg.pend{border:1.5px dashed var(--wmut);border-radius:0 0 4px 4px}
.wsx .tl-s{font-size:.75rem;color:var(--wmut)}
.wsx .tl-n{font-size:.75rem;line-height:1.45}
.wsx details.rv{border:1px solid var(--wline);border-left:4px solid var(--wacc);border-radius:6px;margin:0}
.wsx details.rv summary{cursor:pointer;padding:6px 12px;font-size:.9rem;font-weight:700}
.wsx .cr-wrap{display:grid;grid-template-columns:repeat(auto-fit,minmax(118px,1fr));gap:8px;padding:0 12px 12px}
.wsx .cr{display:flex;flex-direction:column;gap:2px;font-size:.82rem;line-height:1.5;padding:6px 10px;border:1px solid var(--wline);border-radius:4px;background:var(--wsurf)}
.wsx .ck{font-size:.72rem;font-weight:700;letter-spacing:.06em;color:var(--wmut)}
.wsx .rvs{display:flex;flex-direction:column;gap:6px}
.wsx .sc td,.wsx .sc th{white-space:normal;min-width:5.5em}.wsx .sc td.mech{min-width:15em}
.wsx .tk-w{display:flex;flex-direction:column;gap:8px}
.wsx .tk-hd,.wsx .tk-top,.wsx .tk-wt{display:flex;flex-wrap:wrap;align-items:baseline;gap:4px 12px}
.wsx .tk{display:flex;flex-direction:column;gap:8px;padding:10px 14px;border:1px solid var(--wline);border-left:4px solid var(--lc);border-radius:8px;background:var(--wsurf)}
.wsx .tk-d{font-weight:700}
.wsx .tk-lean{margin-left:auto;font-weight:700;font-size:.9rem}
.wsx .tk .z1t{color:var(--p1)}.wsx .tk .z2t{color:var(--p2)}.wsx .tk .z3t{color:var(--p3)}
.wsx .tk-wt{align-items:center}
.wsx .tk-bar{display:flex;flex:1 1 140px;max-width:260px;height:8px;border-radius:4px;overflow:hidden;background:var(--wline)}
.wsx .tk-bar i{display:block;height:100%}.wsx .tk-bar .b1{background:var(--p1)}.wsx .tk-bar .b2{background:var(--p2)}.wsx .tk-bar .b3{background:var(--p3)}
.wsx .tk-wl{font-size:.85rem}
.wsx .tk-mv{display:grid;grid-template-columns:repeat(auto-fit,minmax(88px,1fr));gap:6px}
.wsx .tk-mv div{display:flex;flex-direction:column;padding:4px 8px;border-radius:4px;background:rgba(128,128,128,.12)}
.wsx .tk-mv b{font-size:.95rem}
.wsx .tk-n{margin:0;padding-left:1.2em;font-size:.9rem;line-height:1.65}.wsx .tk-n li{margin:2px 0}
.wsx .st-m .jd{font-size:.88rem;line-height:1.45}
.wsx .st-t{max-width:22em}
@keyframes wsx-draw{from{stroke-dashoffset:1}to{stroke-dashoffset:0}}
@keyframes wsx-slide{from{transform:translateY(var(--dy)) scaleY(var(--sy))}}
@keyframes wsx-pop{from{opacity:0;transform:scale(.2)}}
@keyframes wsx-ring{0%{opacity:.9;transform:scale(1)}100%{opacity:0;transform:scale(3.4)}}
@keyframes wsx-gslide{from{transform:translateX(var(--dx))}}
@keyframes wsx-grow{from{transform:scaleY(0)}}

.wsx .pl{animation:wsx-draw 1.6s cubic-bezier(.3,.7,.4,1) .15s both}
.wsx .zn{animation:wsx-slide .9s ease-in-out 1.7s both}
.wsx .dot{animation:wsx-pop .35s ease-out 1.6s both}
.wsx .ring{animation:wsx-ring 1.4s ease-out 2s 3}
.wsx .walk{animation:wsx-walk 2.4s steps(1,end) .3s both}
.wsx .act{animation:wsx-gslide .9s ease-in-out .4s both}
.wsx .seg{animation:wsx-grow .45s ease-out both;animation-delay:calc(var(--i)*.2s + .2s)}
@media (prefers-reduced-motion:reduce){.wsx .pl,.wsx .zn,.wsx .dot,.wsx .walk,.wsx .act,.wsx .seg{animation:none}.wsx .ring{display:none}}
@media (max-width:720px){
.wsx .status{grid-template-columns:auto minmax(0,1fr)}.wsx .status .st-m{grid-column:1/-1;grid-row:2}.wsx .st-t{max-width:none}
.wsx .panels{grid-template-columns:none;grid-auto-flow:column;grid-auto-columns:86%;overflow-x:auto;scroll-snap-type:x mandatory;overscroll-behavior-x:contain;padding-bottom:6px}
.wsx .pc{scroll-snap-align:start}
.wsx .g-row{grid-template-columns:minmax(0,1fr);grid-template-areas:"meta" "res" "svg"}.wsx .g-res{justify-content:flex-start}
.wsx .g-svg .lab,.wsx .g-svg .inbar{font-size:15px}
.wsx .mini .t{display:none}.wsx .mini td,.wsx .mini th{white-space:normal;padding:4px 6px}
.wsx .tl{grid-template-columns:repeat(3,minmax(0,1fr))}
}
</style>

## 報價與修正後的路徑

<div class="wsx"><div class="status"><div class="st-v"><span class="wk">劇本判定</span><span class="verdict v2">劇本二：超跌反彈</span></div><div class="st-m"><span class="wk">判定規則（週收對 12/15 收）</span><span class="jd">週五美東 17:00 對 12/15 美東 17:00：ES 漲（含持平）→ 二；ES 跌且 ZB 跌 → 一；ES 跌且 ZB 漲 → 三</span></div><div class="st-t"><span class="wk">報價</span><span class="big">12/19 06:00（週收）</span><span class="wk">本週結束；下週見 W52（12/21–12/24）</span></div></div><ul class="lines"><li>劇本二（超跌反彈）成立：週收對 12/15 收 ES +5.79%、ZB −1.67%；方向對、幅度錯（ES 中心 +1.88%，實際高出約 3.2 個標準差）。</li><li>初版（日銀兩格）也判路徑二：日銀 7–2 升到 1.50%、不承諾步調，日銀當天 USD/JPY +0.17%；初版機率分數 0.095、劇本版 0.362。</li><li>沒預期到的：觸發是 AI 疑慮反轉（輝達 +12%）＋四巫日，不是單純空方回補；殖利率上行沒有壓股（股債 20 日相關 −0.48）。</li></ul><div class="lt-w"><table class="lt sc"><thead><tr><th>劇本</th><th>機制</th><th>判定（週收對 12/15 收）</th><th>機率 起點→最新</th><th>每天看</th></tr></thead><tbody><tr><th class="z1t">① 利率上行壓股</th><td class="mech">核心 PPI 偏熱＋歐、英、日三家央行同週升息 → 長端利率上行 → 估值壓縮，股債同跌</td><td>ES 跌、ZB 也跌</td><td>15% → <b>2%</b></td><td class="mech">30 年殖利率與 ZB；英國 CPI（12/16）、歐英決議（12/17）、日銀（12/18）後長端怎麼走</td></tr><tr><th class="z2t">② 超跌反彈</th><td class="mech">前 5 日標普跌 5.0%、VIX 25 附近 → 空方回補、季度結算前避險部位了結 → 股市反彈</td><td>ES 收在 12/15 收之上</td><td>52% → <b>98%</b></td><td class="mech">VIX 回到 22 以下、NQ 領漲、零售（12/16 21:30）不弱</td></tr><tr><th class="z3t">③ 成長恐慌</th><td class="mech">AI 投資回報與融資疑慮擴大 → 資金轉進公債避險 → 股跌債漲</td><td>ES 跌、ZB 漲</td><td>33% → <b>0%</b></td><td class="mech">NQ 落後 ES、ZB 漲、高收益利差續擴、日圓走升</td></tr></tbody></table></div><p class="lt-n">分岔檢查（中心差 ≥ 0.5 個 3 日 1σ 才算分得開，每對至少 2 項）：一對二 3 項（ES、NQ、VIX）、一對三 2 項（ZB、USD/JPY）、二對三 5 項（ES、NQ、ZB、USD/JPY、VIX）——通過</p><div class="tk-w"><div class="tk-hd"><b>劇本對照（對 12/15 收）</b><span class="wk">每天美東收盤後記一次，最新在上；漲跌都對 12/15 收</span></div><div class="tk" style="--lc:var(--p2)"><div class="tk-top"><span class="tk-d">12/18 週五收盤</span><span class="wk">台北 12/19 06:00・已過 100%</span><span class="tk-lean z2t">像 ② 超跌反彈</span></div><div class="tk-wt"><div class="tk-bar"><i class="b1" style="width:2%"></i><i class="b2" style="width:98%"></i><i class="b3" style="width:0%"></i></div><span class="tk-wl">權重 <b class="z1t">一 2%</b>／<b class="z2t">二 98%</b>／<b class="z3t">三 0%</b></span></div><div class="tk-mv"><div><span class="wk">ES</span><b>+5.79%</b></div><div><span class="wk">NQ</span><b>+7.83%</b></div><div><span class="wk">ZB</span><b>−1.67%</b></div><div><span class="wk">GC</span><b>−1.40%</b></div><div><span class="wk">USD/JPY</span><b>−0.04%</b></div><div><span class="wk">VIX</span><b>−31.54%</b></div></div><ul class="tk-n"><li><b>支持二</b>：週五四巫日 ES +1.6%、NQ +2.0%，標普三天各漲逾 1%，VIX 17.39（對 12/15 −31.5%）</li><li>日銀照預期升到 1.50%（7–2）、植田不承諾步調，USD/JPY +0.17%</li><li>密大信心終值 56.4 優於預期 55.7</li><li><b>機制部分不符</b>：美光財報後 −6%，記憶體股賣壓沒擋住大盤，主力仍是 AI 龍頭與季度結算</li><li>劇本一的驅動仍在（30 年 5.37%、美元指數 +0.4%）但股市沒跟跌</li><li>劇本三訊號全反向（HY 利差 28 天擴大由 +46 收到 +37bp、風險環境由 Risk-Off 回到防禦）</li></ul></div><div class="tk" style="--lc:var(--p2)"><div class="tk-top"><span class="tk-d">12/17 週四收盤</span><span class="wk">台北 12/18 06:00・已過 67%</span><span class="tk-lean z2t">像 ② 超跌反彈</span></div><div class="tk-wt"><div class="tk-bar"><i class="b1" style="width:6%"></i><i class="b2" style="width:94%"></i><i class="b3" style="width:0%"></i></div><span class="tk-wl">權重 <b class="z1t">一 6%</b>／<b class="z2t">二 94%</b>／<b class="z3t">三 0%</b></span></div><div class="tk-mv"><div><span class="wk">ES</span><b>+4.11%</b></div><div><span class="wk">NQ</span><b>+5.70%</b></div><div><span class="wk">ZB</span><b>−1.76%</b></div><div><span class="wk">GC</span><b>−0.32%</b></div><div><span class="wk">USD/JPY</span><b>−0.20%</b></div><div><span class="wk">VIX</span><b>−19.76%</b></div></div><ul class="tk-n"><li><b>支持二</b>：每天看的三項都到位（VIX 20.4＜22、NQ +3.7% 領漲 ES +3.0%、零售不弱）</li><li><b>機制部分不符</b>：觸發是輝達 +12%（OpenAI 新產品、AI 用量）與費半 +7%，是 AI 疑慮反轉，不是單純超跌回補</li><li>劇本一的驅動再出現（2 年 +10bp、30 年 +8bp 到 5.38%，歐央升息、油 +4%）但股市沒跟跌</li><li>劇本三訊號全反向</li></ul></div><div class="tk" style="--lc:var(--p2)"><div class="tk-top"><span class="tk-d">12/16 週三收盤</span><span class="wk">台北 12/17 06:00・已過 33%</span><span class="tk-lean z2t">像 ② 超跌反彈</span></div><div class="tk-wt"><div class="tk-bar"><i class="b1" style="width:8%"></i><i class="b2" style="width:89%"></i><i class="b3" style="width:2%"></i></div><span class="tk-wl">權重 <b class="z1t">一 8%</b>／<b class="z2t">二 89%</b>／<b class="z3t">三 2%</b></span></div><div class="tk-mv"><div><span class="wk">ES</span><b>+1.08%</b></div><div><span class="wk">NQ</span><b>+1.89%</b></div><div><span class="wk">ZB</span><b>−0.87%</b></div><div><span class="wk">GC</span><b>−1.30%</b></div><div><span class="wk">USD/JPY</span><b>+0.20%</b></div><div><span class="wk">VIX</span><b>−6.42%</b></div></div><ul class="tk-n"><li><b>支持二</b>：ES +1.1%、NQ +1.9% 領漲、零售控制組 +0.7% 優於預期</li><li>觸發是輝達與 AI 晶片消息（反轉 12/15 跌因），VIX 23.8 未回 22 下</li><li>劇本一的驅動出現（30 年 +6bp、ZB −0.87%，油價＋美元）但股市沒跟跌</li><li>劇本三訊號都反向</li></ul></div></div><div class="lt-w"><table class="lt"><thead><tr><th>週收落點預期</th><th class="z1t">① 利率上行壓股 15%</th><th class="z2t">② 超跌反彈 52%</th><th class="z3t">③ 成長恐慌 33%</th></tr></thead><tbody><tr><th>ES 標普期貨<br><span class="lt-r">12/15 收 6,967</span></th><td><b>6,840</b> <span class="lt-p">-1.8%</span><br><span class="lt-r">6,706–6,974</span></td><td><b>7,098</b> <span class="lt-p">+1.9%</span><br><span class="lt-r">7,014–7,182</span></td><td><b>6,880</b> <span class="lt-p">-1.2%</span><br><span class="lt-r">6,772–6,988</span></td></tr><tr><th>NQ 那指期貨<br><span class="lt-r">12/15 收 26,070</span></th><td><b>25,383</b> <span class="lt-p">-2.6%</span><br><span class="lt-r">24,783–25,983</span></td><td><b>26,699</b> <span class="lt-p">+2.4%</span><br><span class="lt-r">26,244–27,153</span></td><td><b>25,582</b> <span class="lt-p">-1.9%</span><br><span class="lt-r">25,079–26,085</span></td></tr><tr><th>ZB 30 年美債<br><span class="lt-r">12/15 收 108.28</span></th><td><b>107.49</b> <span class="lt-p">-0.7%</span><br><span class="lt-r">106.33–108.64</span></td><td><b>107.95</b> <span class="lt-p">-0.3%</span><br><span class="lt-r">106.81–109.09</span></td><td><b>109.11</b> <span class="lt-p">+0.8%</span><br><span class="lt-r">108.22–110.01</span></td></tr><tr><th>GC 黃金<br><span class="lt-r">12/15 收 3,727</span></th><td><b>3,743</b> <span class="lt-p">+0.4%</span><br><span class="lt-r">3,659–3,827</span></td><td><b>3,731</b> <span class="lt-p">+0.1%</span><br><span class="lt-r">3,668–3,794</span></td><td><b>3,737</b> <span class="lt-p">+0.3%</span><br><span class="lt-r">3,675–3,798</span></td></tr><tr><th>USD/JPY<br><span class="lt-r">12/15 收 161.84</span></th><td><b>162.40</b> <span class="lt-p">+0.3%</span><br><span class="lt-r">159.76–165.04</span></td><td><b>162.68</b> <span class="lt-p">+0.5%</span><br><span class="lt-r">160.56–164.81</span></td><td><b>161.66</b> <span class="lt-p">-0.1%</span><br><span class="lt-r">159.25–164.06</span></td></tr><tr><th>VIX<br><span class="lt-r">12/15 收 25.40</span></th><td><b>27.36</b> <span class="lt-p">+7.7%</span><br><span class="lt-r">24.73–29.99</span></td><td><b>22.23</b> <span class="lt-p">-12.5%</span><br><span class="lt-r">19.82–24.63</span></td><td><b>26.84</b> <span class="lt-p">+5.7%</span><br><span class="lt-r">23.52–30.16</span></td></tr></tbody></table></div><p class="lt-n">12/16 劇本版：中心＝同狀態的歷史 3 日窗口（2005 起、VIX 20～30、前 5 日標普跌 ≥2.5／3／3.5%、股債 60 日相關為負，去重疊 n=115／93／68）裡該劇本的中位數再取中位數；USD/JPY 另加日銀疊加（+0.25%、±1.05%）。範圍＝中心 ± 該劇本窗口的標準差（約 68%）。依據見細節「12/16 劇本版」；日銀路徑的初版在圖左欄，06:35 的重新起算見細節「12/16 重新起算」。</p><div class="panels"><div class="pc"><div class="pc-h"><span class="pc-name">ES 標普期貨</span><span><span class="pc-px">7,370</span> <span class="pc-chg">+3.11%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="ES 標普期貨本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="97.1" width="216.0" height="37.3"/><rect class="z2 tint" x="6.0" y="68.1" width="216.0" height="23.4"/><rect class="z3 tint" x="6.0" y="95.2" width="216.0" height="30.1"/><line class="prev" x1="6.0" y1="72.8" x2="222.0" y2="72.8"/><text class="lab" x="8.0" y="69.8">上週收</text><line class="ev" x1="77.1" y1="14.0" x2="77.1" y2="140.0"/><text class="lab" x="75.1" y="11.0" text-anchor="end">PPI</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">零售</text><line class="ev" x1="160.8" y1="14.0" x2="160.8" y2="140.0"/><text class="lab" x="162.8" y="11.0" text-anchor="start">歐英</text><line class="ev" x1="187.8" y1="14.0" x2="187.8" y2="140.0"/><text class="lab" x="189.8" y="11.0" text-anchor="start">日銀</text><path class="pl" pathLength="1" d="M6.0,72.8 L29.4,73.2 L30.3,72.2 L31.2,70.5 L32.1,72.7 L33.0,72.6 L33.9,73.9 L34.8,71.5 L35.7,72.1 L36.6,67.2 L37.5,68.1 L38.4,70.8 L39.3,70.3 L40.2,78.6 L41.1,81.2 L42.0,80.8 L42.9,82.0 L43.8,78.1 L44.7,80.3 L45.6,79.9 L46.5,81.8 L47.4,82.6 L48.3,84.6 L49.2,82.5 L72.6,82.1 L73.5,81.7 L74.4,81.6 L75.3,80.5 L76.2,78.2 L77.1,78.1 L78.0,80.6 L78.9,79.3 L79.8,84.7 L80.7,89.9 L81.6,90.1 L82.5,88.6 L83.4,90.9 L84.3,92.7 L85.2,93.3 L86.1,92.6 L87.0,95.0 L87.9,91.0 L88.8,92.4 L89.7,93.2 L90.6,95.1 L91.5,97.9 L92.4,98.1 L115.8,94.7 L116.7,94.0 L117.6,93.8 L118.5,94.2 L119.4,92.6 L120.3,94.2 L121.2,93.7 L122.1,93.7 L123.0,98.0 L123.9,94.9 L124.8,97.2 L125.7,97.7 L126.6,93.5 L127.5,94.1 L128.4,91.9 L129.3,93.9 L130.2,86.8 L131.1,87.0 L132.0,88.0 L132.9,86.1 L133.8,88.3 L134.7,88.7 L135.6,87.6 L159.0,76.6 L159.9,77.0 L160.8,76.9 L161.7,76.1 L162.6,76.3 L163.5,76.5 L164.4,78.9 L165.3,77.4 L166.2,69.6 L167.1,66.4 L168.0,65.3 L168.9,63.7 L169.8,60.9 L170.7,62.4 L171.6,59.6 L172.5,58.9 L173.4,59.5 L174.3,59.7 L175.2,58.7 L176.1,57.4 L177.0,59.5 L177.9,57.4 L178.8,58.2 L202.2,59.5 L203.1,59.2 L204.0,58.9 L204.9,58.3 L205.8,58.8 L206.7,60.1 L207.6,60.1 L208.5,57.9 L209.4,54.4 L210.3,52.4 L211.2,46.5 L212.1,44.9 L213.0,40.7 L213.9,40.8 L214.8,43.5 L215.7,43.5 L216.6,43.1 L217.5,43.3 L218.4,42.5 L219.3,42.8 L220.2,43.3 L221.1,41.5 L222.0,41.9"/><rect class="zo" x="226.0" y="26.1" width="5.3" height="71.5"/><rect class="zo" x="231.3" y="23.5" width="5.3" height="69.7"/><rect class="zo" x="236.7" y="27.8" width="5.3" height="70.1"/><rect class="z1 zn" x="226.0" y="97.1" width="5.3" height="37.3" style="--dy:-71.0px;--sy:1.915"/><rect class="z2 zn" x="231.3" y="68.1" width="5.3" height="23.4" style="--dy:-44.6px;--sy:2.980"/><rect class="z3 zn" x="236.7" y="95.2" width="5.3" height="30.1" style="--dy:-67.3px;--sy:2.330"/><text class="zl z2t" x="246" y="83.3">②</text><text class="zl z3t" x="246" y="113.7">③</text><text class="zl z1t" x="246" y="125.7">①</text><circle class="ring" cx="222.0" cy="41.9" r="3.5"/><circle class="dot" cx="222.0" cy="41.9" r="3.5"/></svg><p class="pc-cap"><i class="sw out"></i>週收落在：<b>高於路徑二</b></p></div><div class="pc"><div class="pc-h"><span class="pc-name">NQ 那指期貨</span><span><span class="pc-px">28,112</span> <span class="pc-chg">+5.61%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="NQ 那指期貨本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="98.0" width="216.0" height="36.4"/><rect class="z2 tint" x="6.0" y="62.5" width="216.0" height="27.6"/><rect class="z3 tint" x="6.0" y="94.9" width="216.0" height="30.5"/><line class="prev" x1="6.0" y1="78.7" x2="222.0" y2="78.7"/><text class="lab" x="8.0" y="75.7">上週收</text><line class="ev" x1="77.1" y1="14.0" x2="77.1" y2="140.0"/><text class="lab" x="75.1" y="11.0" text-anchor="end">PPI</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">零售</text><line class="ev" x1="160.8" y1="14.0" x2="160.8" y2="140.0"/><text class="lab" x="162.8" y="11.0" text-anchor="start">歐英</text><line class="ev" x1="187.8" y1="14.0" x2="187.8" y2="140.0"/><text class="lab" x="189.8" y="11.0" text-anchor="start">日銀</text><path class="pl" pathLength="1" d="M6.0,78.7 L29.4,79.8 L30.3,79.0 L31.2,77.2 L32.1,78.2 L33.0,78.0 L33.9,79.7 L34.8,77.0 L35.7,77.6 L36.6,68.2 L37.5,69.8 L38.4,72.3 L39.3,72.2 L40.2,81.0 L41.1,84.3 L42.0,83.1 L42.9,84.9 L43.8,80.9 L44.7,83.4 L45.6,82.9 L46.5,85.1 L47.4,84.9 L48.3,88.1 L49.2,86.3 L72.6,86.5 L73.5,86.1 L74.4,85.9 L75.3,84.5 L76.2,81.5 L77.1,81.1 L78.0,83.7 L78.9,81.7 L79.8,85.6 L80.7,90.2 L81.6,89.1 L82.5,86.5 L83.4,88.1 L84.3,89.1 L85.2,89.3 L86.1,89.3 L87.0,92.3 L87.9,88.4 L88.8,90.0 L89.7,91.0 L90.6,92.8 L91.5,95.4 L92.4,95.4 L115.8,90.5 L116.7,89.7 L117.6,88.7 L118.5,88.7 L119.4,86.2 L120.3,86.9 L121.2,86.8 L122.1,85.6 L123.0,90.4 L123.9,86.5 L124.8,89.9 L125.7,92.2 L126.6,88.2 L127.5,89.0 L128.4,87.4 L129.3,89.2 L130.2,80.5 L131.1,80.8 L132.0,81.3 L132.9,79.0 L133.8,80.5 L134.7,81.7 L135.6,80.4 L159.0,66.2 L159.9,66.8 L160.8,66.6 L161.7,65.8 L162.6,66.4 L163.5,66.7 L164.4,69.6 L165.3,67.8 L166.2,59.3 L167.1,56.3 L168.0,55.3 L168.9,53.7 L169.8,50.8 L170.7,51.9 L171.6,49.5 L172.5,49.0 L173.4,48.8 L174.3,50.0 L175.2,49.0 L176.1,47.3 L177.0,48.9 L177.9,49.2 L178.8,50.3 L202.2,51.2 L203.1,50.6 L204.0,50.5 L204.9,49.5 L205.8,50.5 L206.7,51.8 L207.6,52.6 L208.5,49.9 L209.4,45.6 L210.3,46.9 L211.2,40.8 L212.1,38.9 L213.0,35.4 L213.9,35.0 L214.8,36.8 L215.7,35.9 L216.6,35.3 L217.5,35.4 L218.4,34.7 L219.3,34.8 L220.2,35.2 L221.1,33.5 L222.0,33.4"/><rect class="zo" x="226.0" y="25.8" width="5.3" height="88.1"/><rect class="zo" x="231.3" y="23.5" width="5.3" height="82.9"/><rect class="zo" x="236.7" y="30.3" width="5.3" height="82.4"/><rect class="z1 zn" x="226.0" y="98.0" width="5.3" height="36.4" style="--dy:-72.2px;--sy:2.418"/><rect class="z2 zn" x="231.3" y="62.5" width="5.3" height="27.6" style="--dy:-39.0px;--sy:3.005"/><rect class="z3 zn" x="236.7" y="94.9" width="5.3" height="30.5" style="--dy:-64.7px;--sy:2.698"/><text class="zl z2t" x="246" y="79.8">②</text><text class="zl z3t" x="246" y="113.7">③</text><text class="zl z1t" x="246" y="125.7">①</text><circle class="ring" cx="222.0" cy="33.4" r="3.5"/><circle class="dot" cx="222.0" cy="33.4" r="3.5"/></svg><p class="pc-cap"><i class="sw out"></i>週收落在：<b>高於路徑二</b></p></div><div class="pc"><div class="pc-h"><span class="pc-name">ZB 30 年美債</span><span><span class="pc-px">106.47</span> <span class="pc-chg">−1.19%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="ZB 30 年美債本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="61.3" width="216.0" height="64.0"/><rect class="z2 tint" x="6.0" y="49.1" width="216.0" height="63.1"/><rect class="z3 tint" x="6.0" y="23.5" width="216.0" height="49.5"/><line class="prev" x1="6.0" y1="86.1" x2="222.0" y2="86.1"/><text class="lab" x="8.0" y="83.1">上週收</text><line class="ev" x1="77.1" y1="14.0" x2="77.1" y2="140.0"/><text class="lab" x="75.1" y="11.0" text-anchor="end">PPI</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">零售</text><line class="ev" x1="160.8" y1="14.0" x2="160.8" y2="140.0"/><text class="lab" x="162.8" y="11.0" text-anchor="start">歐英</text><line class="ev" x1="187.8" y1="14.0" x2="187.8" y2="140.0"/><text class="lab" x="189.8" y="11.0" text-anchor="start">日銀</text><path class="pl" pathLength="1" d="M6.0,86.1 L29.4,83.5 L30.3,81.8 L31.2,80.9 L32.1,79.2 L33.0,76.6 L33.9,79.2 L34.8,80.0 L35.7,77.4 L36.6,84.4 L37.5,84.4 L38.4,84.4 L39.3,79.2 L40.2,67.9 L41.1,68.8 L42.0,71.4 L42.9,68.8 L43.8,70.5 L44.7,71.4 L45.6,72.2 L46.5,72.2 L47.4,70.5 L48.3,69.6 L49.2,68.8 L72.6,73.1 L73.5,74.0 L74.4,74.0 L75.3,79.2 L76.2,79.2 L77.1,77.4 L78.0,78.3 L78.9,77.4 L79.8,80.0 L80.7,74.0 L81.6,77.4 L82.5,74.9 L83.4,75.7 L84.3,70.5 L85.2,70.5 L86.1,68.8 L87.0,67.0 L87.9,70.5 L88.8,71.4 L89.7,67.0 L90.6,67.9 L91.5,71.4 L92.4,71.4 L115.8,72.2 L116.7,72.2 L117.6,73.1 L118.5,77.4 L119.4,82.6 L120.3,84.4 L121.2,86.1 L122.1,85.2 L123.0,80.0 L123.9,89.6 L124.8,87.8 L125.7,85.2 L126.6,91.3 L127.5,94.8 L128.4,100.0 L129.3,93.0 L130.2,93.9 L131.1,92.2 L132.0,93.0 L132.9,93.9 L133.8,91.3 L134.7,93.9 L135.6,97.4 L159.0,111.2 L159.9,110.3 L160.8,112.9 L161.7,114.7 L162.6,114.7 L163.5,112.9 L164.4,111.2 L165.3,112.1 L166.2,120.7 L167.1,117.3 L168.0,117.3 L168.9,118.1 L169.8,121.6 L170.7,120.7 L171.6,120.7 L172.5,121.6 L173.4,121.6 L174.3,120.7 L175.2,119.9 L176.1,122.4 L177.0,122.4 L177.9,123.3 L178.8,124.2 L202.2,121.6 L203.1,124.2 L204.0,123.3 L204.9,123.3 L205.8,123.3 L206.7,122.5 L207.6,123.3 L208.5,122.5 L209.4,124.2 L210.3,121.6 L211.2,123.3 L212.1,120.7 L213.0,122.5 L213.9,124.2 L214.8,122.5 L215.7,122.5 L216.6,122.5 L217.5,123.3 L218.4,122.5 L219.3,121.6 L220.2,123.3 L221.1,120.7 L222.0,121.6"/><rect class="zo" x="226.0" y="44.0" width="5.3" height="72.2"/><rect class="zo" x="231.3" y="52.7" width="5.3" height="72.8"/><rect class="zo" x="236.7" y="49.7" width="5.3" height="84.8"/><rect class="z1 zn" x="226.0" y="61.3" width="5.3" height="64.0" style="--dy:-17.3px;--sy:1.128"/><rect class="z2 zn" x="231.3" y="49.1" width="5.3" height="63.1" style="--dy:3.6px;--sy:1.154"/><rect class="z3 zn" x="236.7" y="23.5" width="5.3" height="49.5" style="--dy:26.1px;--sy:1.713"/><text class="zl z3t" x="246" y="51.8">③</text><text class="zl z2t" x="246" y="84.1">②</text><text class="zl z1t" x="246" y="96.8">①</text><circle class="ring" cx="222.0" cy="121.6" r="3.5"/><circle class="dot" cx="222.0" cy="121.6" r="3.5"/></svg><p class="pc-cap"><i class="sw z1"></i>週收落在：<b>路徑一</b></p></div><div class="pc"><div class="pc-h"><span class="pc-name">GC 黃金</span><span><span class="pc-px">3,675</span> <span class="pc-chg">−2.09%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="GC 黃金本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="58.2" width="216.0" height="46.5"/><rect class="z2 tint" x="6.0" y="67.1" width="216.0" height="35.0"/><rect class="z3 tint" x="6.0" y="66.1" width="216.0" height="34.2"/><line class="prev" x1="6.0" y1="78.5" x2="222.0" y2="78.5"/><text class="lab" x="8.0" y="75.5">上週收</text><line class="ev" x1="77.1" y1="14.0" x2="77.1" y2="140.0"/><text class="lab" x="75.1" y="11.0" text-anchor="end">PPI</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">零售</text><line class="ev" x1="160.8" y1="14.0" x2="160.8" y2="140.0"/><text class="lab" x="162.8" y="11.0" text-anchor="start">歐英</text><line class="ev" x1="187.8" y1="14.0" x2="187.8" y2="140.0"/><text class="lab" x="189.8" y="11.0" text-anchor="start">日銀</text><path class="pl" pathLength="1" d="M6.0,78.5 L29.4,91.6 L30.3,91.1 L31.2,90.1 L32.1,87.5 L33.0,83.8 L33.9,87.2 L34.8,85.2 L35.7,86.9 L36.6,89.0 L37.5,93.5 L38.4,95.0 L39.3,93.8 L40.2,96.9 L41.1,99.1 L42.0,97.6 L42.9,97.9 L43.8,96.2 L44.7,97.7 L45.6,98.0 L46.5,97.4 L47.4,96.6 L48.3,97.9 L49.2,96.9 L72.6,86.0 L73.5,87.3 L74.4,88.1 L75.3,87.2 L76.2,84.9 L77.1,84.1 L78.0,91.4 L78.9,92.5 L79.8,89.4 L80.7,89.3 L81.6,88.9 L82.5,86.3 L83.4,88.5 L84.3,85.9 L85.2,85.1 L86.1,81.6 L87.0,82.4 L87.9,83.0 L88.8,83.6 L89.7,83.3 L90.6,85.0 L91.5,84.8 L92.4,85.8 L115.8,100.8 L116.7,101.2 L117.6,99.8 L118.5,99.8 L119.4,98.9 L120.3,104.2 L121.2,103.5 L122.1,105.3 L123.0,102.8 L123.9,107.0 L124.8,108.1 L125.7,110.1 L126.6,108.9 L127.5,108.7 L128.4,108.3 L129.3,110.5 L130.2,105.8 L131.1,104.5 L132.0,104.0 L132.9,102.4 L133.8,101.7 L134.7,99.5 L135.6,99.2 L159.0,94.3 L159.9,95.2 L160.8,93.3 L161.7,92.8 L162.6,92.5 L163.5,91.6 L164.4,94.8 L165.3,95.9 L166.2,94.9 L167.1,95.3 L168.0,95.3 L168.9,94.0 L169.8,94.3 L170.7,89.5 L171.6,85.7 L172.5,83.8 L173.4,86.1 L174.3,85.0 L175.2,84.7 L176.1,85.5 L177.0,86.1 L177.9,87.7 L178.8,89.1 L202.2,102.6 L203.1,102.1 L204.0,102.9 L204.9,99.7 L205.8,100.2 L206.7,100.7 L207.6,105.1 L208.5,105.0 L209.4,107.1 L210.3,105.9 L211.2,106.4 L212.1,103.7 L213.0,102.7 L213.9,103.3 L214.8,101.1 L215.7,100.1 L216.6,100.7 L217.5,101.7 L218.4,101.3 L219.3,100.8 L220.2,102.0 L221.1,101.9 L222.0,100.3"/><rect class="zo" x="226.0" y="23.5" width="5.3" height="92.2"/><rect class="zo" x="231.3" y="30.9" width="5.3" height="92.0"/><rect class="zo" x="236.7" y="36.0" width="5.3" height="98.4"/><rect class="z1 zn" x="226.0" y="58.2" width="5.3" height="46.5" style="--dy:-34.6px;--sy:1.981"/><rect class="z2 zn" x="231.3" y="67.1" width="5.3" height="35.0" style="--dy:-36.2px;--sy:2.625"/><rect class="z3 zn" x="236.7" y="66.1" width="5.3" height="34.2" style="--dy:-30.0px;--sy:2.877"/><text class="zl z1t" x="246" y="84.9">①</text><text class="zl z3t" x="246" y="96.9">③</text><text class="zl z2t" x="246" y="108.9">②</text><circle class="ring" cx="222.0" cy="100.3" r="3.5"/><circle class="dot" cx="222.0" cy="100.3" r="3.5"/></svg><p class="pc-cap"><i class="sw z1"></i>週收落在：<b>路徑一、路徑二、路徑三</b></p></div><div class="pc"><div class="pc-h"><span class="pc-name">USD/JPY</span><span><span class="pc-px">161.78</span> <span class="pc-chg">+0.25%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="USD/JPY本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="29.9" width="216.0" height="74.0"/><rect class="z2 tint" x="6.0" y="33.2" width="216.0" height="59.4"/><rect class="z3 tint" x="6.0" y="43.7" width="216.0" height="67.3"/><line class="prev" x1="6.0" y1="81.4" x2="222.0" y2="81.4"/><text class="lab" x="8.0" y="78.4">上週收</text><line class="ev" x1="77.1" y1="14.0" x2="77.1" y2="140.0"/><text class="lab" x="75.1" y="11.0" text-anchor="end">PPI</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">零售</text><line class="ev" x1="160.8" y1="14.0" x2="160.8" y2="140.0"/><text class="lab" x="162.8" y="11.0" text-anchor="start">歐英</text><line class="ev" x1="187.8" y1="14.0" x2="187.8" y2="140.0"/><text class="lab" x="189.8" y="11.0" text-anchor="start">日銀</text><path class="pl" pathLength="1" d="M6.0,81.4 L29.4,73.1 L30.3,73.0 L31.2,73.5 L32.1,74.3 L33.0,74.5 L33.9,74.9 L34.8,74.9 L35.7,75.6 L36.6,75.5 L37.5,74.2 L38.4,73.4 L39.3,75.1 L40.2,75.4 L41.1,76.7 L42.0,76.3 L42.9,75.7 L43.8,75.5 L44.7,75.0 L45.6,75.2 L46.5,75.3 L47.4,76.0 L48.3,75.5 L49.2,75.9 L72.6,74.3 L73.5,73.8 L74.4,73.4 L75.3,72.3 L76.2,72.0 L77.1,72.5 L78.0,72.3 L78.9,71.6 L79.8,73.6 L80.7,73.0 L81.6,72.9 L82.5,73.5 L83.4,73.6 L84.3,75.2 L85.2,76.9 L86.1,76.4 L87.0,75.9 L87.9,75.3 L88.8,75.8 L89.7,75.7 L90.6,75.4 L91.5,75.9 L92.4,74.9 L115.8,71.0 L116.7,71.5 L117.6,73.3 L118.5,72.1 L119.4,72.6 L120.3,71.7 L121.2,71.7 L122.1,73.7 L123.0,74.4 L123.9,71.9 L124.8,70.9 L125.7,70.3 L126.6,70.1 L127.5,69.5 L128.4,69.2 L129.3,69.8 L130.2,69.0 L131.1,69.1 L132.0,69.2 L132.9,69.7 L133.8,69.9 L134.7,69.8 L135.6,70.2 L159.0,73.5 L159.9,73.9 L160.8,73.4 L161.7,74.8 L162.6,85.0 L163.5,82.3 L164.4,83.0 L165.3,80.8 L166.2,80.0 L167.1,79.6 L168.0,78.7 L168.9,79.0 L169.8,77.5 L170.7,79.0 L171.6,79.0 L172.5,79.3 L173.4,79.5 L174.3,80.1 L175.2,80.1 L176.1,79.6 L177.0,79.3 L177.9,79.2 L178.8,79.5 L202.2,80.2 L203.1,80.3 L204.0,79.5 L204.9,79.0 L205.8,79.6 L206.7,79.3 L207.6,77.2 L208.5,77.3 L209.4,76.9 L210.3,75.9 L211.2,77.0 L212.1,77.7 L213.0,77.2 L213.9,77.0 L214.8,78.3 L215.7,78.4 L216.6,78.0 L217.5,77.7 L218.4,77.2 L219.3,76.6 L220.2,74.4 L221.1,75.1 L222.0,75.6"/><rect class="zo" x="226.0" y="98.3" width="5.3" height="36.1"/><rect class="zo" x="231.3" y="33.0" width="5.3" height="40.2"/><rect class="zo" x="236.7" y="23.5" width="5.3" height="44.7"/><rect class="z1 zn" x="226.0" y="29.9" width="5.3" height="74.0" style="--dy:68.4px;--sy:0.488"/><rect class="z2 zn" x="231.3" y="33.2" width="5.3" height="59.4" style="--dy:-0.2px;--sy:0.676"/><rect class="z3 zn" x="236.7" y="43.7" width="5.3" height="67.3" style="--dy:-20.1px;--sy:0.664"/><text class="zl z2t" x="246" y="66.5">②</text><text class="zl z1t" x="246" y="78.5">①</text><text class="zl z3t" x="246" y="90.5">③</text><circle class="ring" cx="222.0" cy="75.6" r="3.5"/><circle class="dot" cx="222.0" cy="75.6" r="3.5"/></svg><p class="pc-cap"><i class="sw z1"></i>週收落在：<b>路徑一、路徑二、路徑三</b></p></div><div class="pc"><div class="pc-h"><span class="pc-name">VIX</span><span><span class="pc-px">17.39</span> <span class="pc-chg">−25.20%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="VIX本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="24.6" width="216.0" height="33.9"/><rect class="z2 tint" x="6.0" y="59.1" width="216.0" height="31.0"/><rect class="z3 tint" x="6.0" y="23.5" width="216.0" height="42.8"/><line class="prev" x1="6.0" y1="68.0" x2="222.0" y2="68.0"/><text class="lab" x="8.0" y="65.0">上週收</text><line class="ev" x1="77.1" y1="14.0" x2="77.1" y2="140.0"/><text class="lab" x="75.1" y="11.0" text-anchor="end">PPI</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">零售</text><line class="ev" x1="160.8" y1="14.0" x2="160.8" y2="140.0"/><text class="lab" x="162.8" y="11.0" text-anchor="start">歐英</text><line class="ev" x1="187.8" y1="14.0" x2="187.8" y2="140.0"/><text class="lab" x="189.8" y="11.0" text-anchor="start">日銀</text><path class="pl" pathLength="1" d="M6.0,68.0 L29.4,64.2 L30.3,65.9 L31.2,68.0 L32.1,65.1 L33.0,65.7 L33.9,65.3 L34.8,66.6 L35.7,67.9 L36.6,71.8 L37.5,71.9 L38.4,74.6 L39.3,75.1 L40.2,69.9 L41.1,64.9 L42.0,63.1 L42.9,63.4 L43.8,67.4 L44.7,65.8 L45.6,66.4 L46.5,62.4 L47.4,61.9 L48.3,59.5 L49.2,59.3 L72.6,62.6 L73.5,63.0 L74.4,63.8 L75.3,64.5 L76.2,66.9 L77.1,68.0 L78.0,66.1 L78.9,65.6 L79.8,65.3 L80.7,54.0 L81.6,56.5 L82.5,57.7 L83.4,57.4 L84.3,56.4 L85.2,54.9 L86.1,58.6 L87.0,55.3 L87.9,58.6 L88.8,60.3 L89.7,61.2 L90.6,59.8 L91.5,54.2 L92.4,54.2 L115.8,59.0 L116.7,59.0 L117.6,59.9 L118.5,60.4 L119.4,61.3 L120.3,60.6 L121.2,60.1 L122.1,60.1 L123.0,59.7 L123.9,58.8 L124.8,56.3 L125.7,55.7 L126.6,59.5 L127.5,61.2 L128.4,63.6 L129.3,63.0 L130.2,64.2 L131.1,66.7 L132.0,65.9 L132.9,67.4 L133.8,66.5 L134.7,64.7 L135.6,64.7 L159.0,76.5 L159.9,75.9 L160.8,75.0 L161.7,76.0 L162.6,76.6 L163.5,76.6 L164.4,74.7 L165.3,75.8 L166.2,78.7 L167.1,81.3 L168.0,81.6 L168.9,82.7 L169.8,83.4 L170.7,83.2 L171.6,85.1 L172.5,85.4 L173.4,85.7 L174.3,86.0 L175.2,87.0 L176.1,87.8 L177.0,87.2 L177.9,86.5 L178.8,86.5 L202.2,83.7 L203.1,83.6 L204.0,83.6 L204.9,84.2 L205.8,84.4 L206.7,83.7 L207.6,84.3 L208.5,86.9 L209.4,90.2 L210.3,94.5 L211.2,97.1 L212.1,100.2 L213.0,101.6 L213.9,102.5 L214.8,100.7 L215.7,100.9 L216.6,101.7 L217.5,103.0 L218.4,104.6 L219.3,105.4 L220.2,105.0 L221.1,105.8 L222.0,105.8"/><rect class="zo" x="226.0" y="34.3" width="5.3" height="92.5"/><rect class="zo" x="231.3" y="43.6" width="5.3" height="90.9"/><rect class="zo" x="236.7" y="34.7" width="5.3" height="92.8"/><rect class="z1 zn" x="226.0" y="24.6" width="5.3" height="33.9" style="--dy:9.7px;--sy:2.724"/><rect class="z2 zn" x="231.3" y="59.1" width="5.3" height="31.0" style="--dy:-15.6px;--sy:2.932"/><rect class="z3 zn" x="236.7" y="23.5" width="5.3" height="42.8" style="--dy:11.1px;--sy:2.170"/><text class="zl z1t" x="246" y="45.1">①</text><text class="zl z3t" x="246" y="57.1">③</text><text class="zl z2t" x="246" y="78.1">②</text><circle class="ring" cx="222.0" cy="105.8" r="3.5"/><circle class="dot" cx="222.0" cy="105.8" r="3.5"/></svg><p class="pc-cap"><i class="sw out"></i>週收落在：<b>低於路徑二</b></p></div></div><div class="key"><span><i class="kz"></i>最新路徑帶（12/16 劇本版（起點 12/15 收））</span><span><i class="ko"></i>初版（12/14 初版（日銀路徑））</span><span><i class="kd"></i>最新報價</span><span><i class="ke"></i>本週大事件</span><span>右欄 ①②③＝路徑一、二、三各自的週收落點帶（可重疊時並排）；數字是週收落進該帶的機率（12/19 06:00）</span></div></div>

## 本週事件：預期與實際

<div class="wsx"><div><div class="g-row"><div class="g-meta"><span class="g-time">12/18（五）約 11:00</span><b>日銀政策利率</b> <span class="g-w">±2</span><span class="g-pre">不升息直接 −2｜前值 1.25%</span></div><div class="g-svg"><svg viewBox="0 0 400 64" role="img" aria-label="日銀政策利率：預期與實際"><rect class="z3" x="11.0" y="22" width="140.5" height="20" rx="3"/><text class="inbar" x="81.2" y="36.5" text-anchor="middle">−2</text><text class="lab" x="81.2" y="58" text-anchor="middle">維持 1.25%</text><rect class="z2" x="153.5" y="22" width="93.0" height="20" rx="3"/><text class="inbar" x="162.5" y="36.5" text-anchor="start">0</text><text class="lab" x="200.0" y="58" text-anchor="middle">升到 1.50%</text><rect class="z1" x="248.5" y="22" width="140.5" height="20" rx="3"/><text class="inbar" x="318.8" y="36.5" text-anchor="middle">+2</text><text class="lab" x="318.8" y="58" text-anchor="middle">≥ 1.75%</text><path class="exp" d="M200.0,6 l5,5 l-5,5 l-5,-5 Z"/><text class="lab" x="208.0" y="15" text-anchor="start">定價 93% 升</text><circle class="act" cx="200.0" cy="32" r="6" style="--dx:0.0px"/></svg></div><div class="g-res"><span class="badge s0">0</span> <span>實際 升到 1.50%（7–2）</span></div></div><div class="g-row"><div class="g-meta"><span class="g-time">12/17 美東收盤 → 12/18 美東收盤</span><b>日銀當天 USD/JPY</b> <span class="g-w">±2</span><span class="g-pre">先例（決議日）：高定價升息 −0.27～+1.22%（n=5）｜鷹派 −2.17%（2024-07）｜干預日 −2.2～−2.7%｜鴿派 +0.33～+2.42%（n=7）</span></div><div class="g-svg"><svg viewBox="0 0 400 64" role="img" aria-label="日銀當天 USD/JPY：預期與實際"><rect class="z3" x="11.0" y="22" width="74.0" height="20" rx="3"/><text class="inbar" x="48.0" y="36.5" text-anchor="middle">−2</text><text class="lab" x="48.0" y="58" text-anchor="middle">≥ +1.5% 日圓急貶</text><rect class="z2" x="87.0" y="22" width="188.0" height="20" rx="3"/><text class="inbar" x="96.0" y="36.5" text-anchor="start">0</text><text class="lab" x="181.0" y="58" text-anchor="middle">−1.0～+1.5%</text><rect class="z1" x="277.0" y="22" width="112.0" height="20" rx="3"/><text class="inbar" x="333.0" y="36.5" text-anchor="middle">+2</text><text class="lab" x="333.0" y="58" text-anchor="middle">≤ −1.0% 日圓急升</text><path class="exp" d="M157.4,6 l5,5 l-5,5 l-5,-5 Z"/><text class="lab" x="165.4" y="15" text-anchor="start">先例平均 +0.6%</text><circle class="act" cx="187.1" cy="32" r="6" style="--dx:-29.6px"/></svg></div><div class="g-res"><span class="badge s0">0</span> <span>實際 +0.17%（161.51 → 161.78）</span></div></div></div><div class="key"><span><i class="kx"></i>預期（共識／市場定價／基準）</span><span><i class="kd2"></i>實際</span><span>色條＝初版日銀兩格的計分（只算初版機率）；劇本版的判定看 ① 的劇本表</span></div><div style="overflow-x:auto"><table class="mini"><thead><tr><th class="t">時間</th><th>不計分的數據</th><th>預期</th><th>前值</th><th>實際</th></tr></thead><tbody><tr><td class="t">12/14 07:50</td><td>日本短觀 大型製造業</td><td>+26</td><td>+24</td><td>+27</td></tr><tr><td class="t">12/15</td><td>中國 11 月工業、零售</td><td>5.0%、0.7%</td><td>4.8%、0.4%</td><td>4.6%、0.5%</td></tr><tr><td class="t">12/15 15:00</td><td>英國失業率</td><td>4.6%</td><td>4.6%</td><td>4.7%</td></tr><tr><td class="t">12/15 21:30</td><td>美 11 月整體 PPI 月增</td><td>−0.2%</td><td>0.3%</td><td>−0.1%</td></tr><tr><td class="t">12/15 21:30</td><td>美 11 月核心 PPI 月增</td><td>0.2%</td><td>0.3%</td><td>0.4%</td></tr><tr><td class="t">12/16 15:00</td><td>英國 11 月 CPI 年增</td><td>3.7%</td><td>3.6%</td><td>3.6%</td></tr><tr><td class="t">12/16 21:30</td><td>美 11 月零售銷售月增</td><td>0.0%</td><td>0.2%</td><td>0.0%</td></tr><tr><td class="t">12/16 21:30</td><td>美 11 月零售扣除汽車</td><td>−0.1%</td><td>0.6%</td><td>0.0%</td></tr><tr><td class="t">12/17 20:00</td><td>英國央行利率</td><td>4.25%</td><td>4.00%</td><td>4.00%</td></tr><tr><td class="t">12/17 21:15</td><td>ECB 主要再融資利率</td><td>2.90%</td><td>2.65%</td><td>2.90%</td></tr><tr><td class="t">12/17 21:30</td><td>美初領失業金</td><td>19.5 萬</td><td>19.3 萬</td><td>18.1 萬</td></tr><tr><td class="t">12/18 07:30</td><td>日本 11 月核心 CPI 年增</td><td>2.6%</td><td>2.2%</td><td>2.6%</td></tr><tr><td class="t">12/18 23:00</td><td>美 12 月密大信心終值</td><td>55.7</td><td>51.5</td><td>56.4</td></tr></tbody></table></div></div>

## 修正時間線

<div class="wsx"><div class="tl" style="--n:7"><div class="tl-col"><span class="tl-d">12/14</span><span class="tl-l">初版</span><div class="bar"><div class="seg z1" style="height:15%;--i:0"><span>路徑一 15%</span></div><div class="seg z2" style="height:75%;--i:0"><span>路徑二 75%</span></div><div class="seg z3" style="height:10%;--i:0"><span></span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">一 15%／二 75%／三 10%，日銀兩格計分</span></div><div class="tl-col"><span class="tl-d">12/15</span><span class="tl-l">換月</span><div class="bar"><div class="seg z1" style="height:15%;--i:1"><span>路徑一 15%</span></div><div class="seg z2" style="height:75%;--i:1"><span>路徑二 75%</span></div><div class="seg z3" style="height:10%;--i:1"><span></span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">機率不變；ES、NQ 落點換算 3 月合約</span></div><div class="tl-col"><span class="tl-d">12/16</span><span class="tl-l">重新起算</span><div class="bar"><div class="seg z1" style="height:15%;--i:2"><span>路徑一 15%</span></div><div class="seg z2" style="height:75%;--i:2"><span>路徑二 75%</span></div><div class="seg z3" style="height:10%;--i:2"><span></span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">機率不變；落點從 12/15 收盤重新起算</span></div><div class="tl-col"><span class="tl-d">12/16</span><span class="tl-l">劇本版</span><div class="bar"><div class="seg z1" style="height:15%;--i:3"><span>路徑一 15%</span></div><div class="seg z2" style="height:52%;--i:3"><span>路徑二 52%</span></div><div class="seg z3" style="height:33%;--i:3"><span>路徑三 33%</span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">一 15%／二 52%／三 33%，改成驅動劇本＋判定規則</span></div><div class="tl-col"><span class="tl-d">12/17</span><span class="tl-l">週三收盤</span><div class="bar"><div class="seg z1" style="height:8%;--i:4"><span></span></div><div class="seg z2" style="height:89%;--i:4"><span>路徑二 89%</span></div><div class="seg z3" style="height:2%;--i:4"><span></span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">權重 8／89／2；ES +1.1%、ZB −0.9%（對 12/15 收）</span></div><div class="tl-col"><span class="tl-d">12/18</span><span class="tl-l">週四收盤</span><div class="bar"><div class="seg z1" style="height:6%;--i:5"><span></span></div><div class="seg z2" style="height:94%;--i:5"><span>路徑二 94%</span></div><div class="seg z3" style="height:0%;--i:5"><span></span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">權重 6／94／0；ES +4.1%、ZB −1.8%（對 12/15 收）</span></div><div class="tl-col"><span class="tl-d">12/19</span><span class="tl-l">週收</span><div class="bar"><div class="seg z1" style="height:2%;--i:6"><span></span></div><div class="seg z2" style="height:98%;--i:6"><span>判定 劇本二</span></div><div class="seg z3" style="height:0%;--i:6"><span></span></div></div><span class="tl-s">計分 <b>0</b></span><span class="tl-n">權重 2／98／0；ES +5.8%、ZB −1.7%（對 12/15 收）→ 劇本二；初版日銀兩格 0 → 路徑二</span></div></div><div class="rvs"><details class="rv" open><summary>12/19　週收（週五收）：權重 6／94／0 → 2／98／0，判定劇本二</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>12/18：日本核心 CPI 2.6%（同預期）、日銀 7–2 升到 1.50%、密大信心 56.4；四巫日美東收盤 ES +1.6%、NQ +2.0%、ZB +0.1%、VIX 17.39</span></div><div class="cr"><span class="ck">改了什麼</span><span>權重 6／94／0 → 2／98／0；判定規則機械判定劇本二；初版日銀兩格 0＋0＝0 → 初版路徑二；機率、落點不改（週收）</span></div><div class="cr"><span class="ck">原因</span><span>對 12/15 收 ES +5.79%（漲）→ 劇本二；日銀照預期升息、植田沒給步調，日圓當天只動 +0.17%，兩格都落在中間</span></div><div class="cr"><span class="ck">套用後</span><span>劇本二成立；ES、NQ 高過劇本二帶上緣、VIX 低過下緣、ZB 落在劇本一的帶（方向對、幅度錯）</span></div><div class="cr"><span class="ck">驗證</span><span>週末記分卡：劇本判定表、兩版機率分數、四項舊調整各記一次，新增兩項沒預期到的機制（W51-3、W51-4），W52 起驗證</span></div></div></details><details class="rv"><summary>12/18　第 2 天（週四收）：權重 8／89／2 → 6／94／0</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>12/17：英央意外維持 4.00%、歐央升 1 碼、初領 18.1 萬；美東收盤 ES +3.0%、NQ +3.7%（輝達 +12%）、ZB −0.89%</span></div><div class="cr"><span class="ck">改了什麼</span><span>劇本權重 8／89／2 → 6／94／0；起點機率、判定規則、落點都沒動</span></div><div class="cr"><span class="ck">原因</span><span>對 12/15 收 ES +4.11%、ZB −1.76%，仍是劇本二；觸發是 AI 疑慮反轉，劇本沒寫到（機制部分不符）；劇本一的驅動到齊（30 年 +8bp），股市沒跟跌</span></div><div class="cr"><span class="ck">套用後</span><span>權重 6／94／0；ES、NQ 高過劇本二落點帶上緣，ZB 低於下緣（ES 週收回到帶內的機率 3%）</span></div><div class="cr"><span class="ck">驗證</span><span>週五 ES 跌破 6,967 才改判；週六記「方向對、幅度錯」，兩項機制列待驗證</span></div></div></details><details class="rv"><summary>12/17　第 1 天（週三收）：權重 15／52／33 → 8／89／2（12/18 補記）</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>12/16：零售控制組 +0.7%（預期 +0.4%）、PMI 初值轉弱；美東收盤 ES +1.08%、NQ +1.89%、ZB −0.87%（對 12/15 收）</span></div><div class="cr"><span class="ck">改了什麼</span><span>劇本權重 15／52／33 → 8／89／2；起點機率、判定規則、落點都沒動</span></div><div class="cr"><span class="ck">原因</span><span>照判定規則 ES 漲＝劇本二，權重依已過 1/3 的走勢更新；觸發是輝達與 AI 晶片消息（機制部分符合）；30 年 +6bp 是劇本一的驅動，但股市沒跌</span></div><div class="cr"><span class="ck">套用後</span><span>權重 8／89／2；黃金 3,679 跌到三個劇本落點帶下緣附近（三個劇本都沒預期到股漲金跌）</span></div><div class="cr"><span class="ck">驗證</span><span>長端續升而 ES 跌回 6,967（12/15 收）以下就轉劇本一；看 12/17 歐英決議與 12/18 日銀</span></div></div></details><details class="rv"><summary>12/16　改成三個驅動劇本＋判定規則</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>檢討：初版三條日銀路徑的落點幾乎重疊，分不出哪條成立</span></div><div class="cr"><span class="ck">改了什麼</span><span>路徑改成利率上行壓股／超跌反彈／成長恐慌；起點 12/15 收、看週三～週五</span></div><div class="cr"><span class="ck">原因</span><span>初版分岔檢查沒過（分得開的只有 USD/JPY；06:35 重新起算只平移起點，差距不變）；日銀只動日圓，改成疊加</span></div><div class="cr"><span class="ck">套用後</span><span>機率 15／52／33；ES 中心 6,840／7,098／6,880</span></div><div class="cr"><span class="ck">驗證</span><span>週六照判定規則機械判定；初版日銀兩格照記分，兩版各算機率分數</span></div></div></details><details class="rv"><summary>12/16　「大跌週後反彈」前兩天反向</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>初版共同走勢 ES +1.1%、VIX −8.3%；實際 ES −2.5%、VIX +9.2%</span></div><div class="cr"><span class="ck">改了什麼</span><span>新增調整 W51-1：HY 利差 28 天 ≥ +50bp 或風險環境 Risk-Off 時，反彈取 0</span></div><div class="cr"><span class="ck">原因</span><span>初版列了打折訊號卻沒折：12/11 HY +56bp、12/15 轉 Risk-Off（判斷）</span></div><div class="cr"><span class="ck">套用後</span><span>剩 3 天改用週二→週五案例：標普 −0.1%、VIX −6.4%（n=17／13／9）</span></div><div class="cr"><span class="ck">驗證</span><span>W51 週收 ES 對上週收離 +1.1% 還是 0 近；之後每次記訊號狀態</span></div></div></details><details class="rv"><summary>12/16　落點從 12/15 收盤重新起算</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>12/15 收 ES 6,967，週 −2.5%，跌出初版三條帶（下緣 6,968～7,002）</span></div><div class="cr"><span class="ck">改了什麼</span><span>六項資產改以 12/15 收為起點：剩 3 天共同走勢＋日銀效果，寬度改剩 3 天波動</span></div><div class="cr"><span class="ck">原因</span><span>日銀 12/18 還沒發生、起點明顯移動；照初版帶只會量到週一～二的落差</span></div><div class="cr"><span class="ck">套用後</span><span>機率 15／75／10 不變；ES 6,960／6,984／6,953、USD/JPY 158.81／163.34／163.90</span></div><div class="cr"><span class="ck">驗證</span><span>週六兩欄都記：最新帶（12/15 起算）與初版帶（左欄）</span></div></div></details><details class="rv"><summary>12/15　ES、NQ 改用 3 月合約計價</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>系統 ES、NQ 報價 12/14 起換成 3 月合約</span></div><div class="cr"><span class="ck">改了什麼</span><span>ES、NQ 的上週收、落點帶、週 1σ 乘上換月價差</span></div><div class="cr"><span class="ck">原因</span><span>12 月合約 12/18 到期；12/11 結算 3 月高 +0.90%／+1.05%，不換算週收會多算這段</span></div><div class="cr"><span class="ck">套用後</span><span>機率 15／75／10、各路徑 % 都不變；ES 上週收 7,148、NQ 26,619</span></div><div class="cr"><span class="ck">驗證</span><span>週六用 3 月合約週收對換算後的帶；除以 1.0090／1.0105 可還原</span></div></div></details></div></div>

## 細節

<details markdown="block">
<summary>12/16 劇本版：三個驅動劇本、判定規則、機率與落點的案例、分岔檢查</summary>

# 12/16 劇本版

> 週中改版（12/16 06:52）：路徑從「日銀的三種結果」改成「三個驅動劇本」。初版的內容、機率與計分格都保留，週六兩版各自記分。

### 為什麼改

初版分岔檢查（中心差 ≥ 0.5 個週 1σ 才算分得開，每對至少 2 項資產）：一對二 1 項（USD/JPY）；一對三 1 項（USD/JPY）；二對三 1 項（USD/JPY）——沒過。除了 USD/JPY，三條路徑的中心幾乎一樣，週收落在哪都說得通。

### 三個劇本

| 劇本 | 因果鏈 | 判定 | 每天看 |
|---|---|---|---|
| 一 利率上行壓股 | 核心 PPI 偏熱＋歐、英、日三家央行同週升息 → 長端利率上行 → 估值壓縮，股債同跌 | ES 跌、ZB 也跌 | 30 年殖利率與 ZB；英國 CPI（12/16）、歐英決議（12/17）、日銀（12/18）後長端怎麼走 |
| 二 超跌反彈 | 前 5 日標普跌 5.0%、VIX 25 附近 → 空方回補、季度結算前避險部位了結 → 股市反彈 | ES 收在 12/15 收之上 | VIX 回到 22 以下、NQ 領漲、零售（12/16 21:30）不弱 |
| 三 成長恐慌 | AI 投資回報與融資疑慮擴大 → 資金轉進公債避險 → 股跌債漲 | ES 跌、ZB 漲 | NQ 落後 ES、ZB 漲、高收益利差續擴、日圓走升 |

- 編號照利率方向：一＝利率往上最多，三＝利率往下最多。
- 判定規則（事先定好，事後不改）：週五美東 17:00 對 12/15 美東 17:00：ES 漲（含持平）→ 二；ES 跌且 ZB 跌 → 一；ES 跌且 ZB 漲 → 三。每一種結果剛好落在一個劇本。
- 日銀 12/18 只明顯影響日圓，做成 USD/JPY 的疊加：日銀三結果的最新機率（12/14 初版：15%／75%／10%）× 決議日反應（−2.2%／+0.6%／+1.3%）＝期望 +0.25%、離散 ±1.05%。
- 尾部（不另立劇本）：日圓干預（USD/JPY 單日 −2% 以上）、去槓桿型壓力日（股、債、金同跌），沿用初版 paths.md 的尾部清單。

### 現在的狀態（12/15 收）

- VIX 25.40；前 5 日標普 −5.01%；股債 60 日相關 −0.24（負）。
- 前 2 日（12/14～12/15）標普 −2.44%、ZB +0.31% → 像劇本三。

### 機率

同狀態基準率（2005 起去重疊的 3 日窗口；全部窗口不分狀態：一 17%、二 58%、三 25%，n=1,819）：

| 門檻（前 5 日標普） | n | 劇本一 | 劇本二 | 劇本三 |
| --- | --- | --- | --- | --- |
| 跌 ≥ 2.5% | 115 | 15（13%） | 61（53%） | 39（34%） |
| 跌 ≥ 3.0% | 93 | 10（11%） | 54（58%） | 29（31%） |
| 跌 ≥ 3.5% | 68 | 9（13%） | 37（54%） | 22（32%） |

再加「前 2 日像劇本三」：

| 門檻 | n | 劇本一 | 劇本二 | 劇本三 |
| --- | --- | --- | --- | --- |
| 跌 ≥ 2.5% | 87 | 9（10%） | 47（54%） | 31（36%） |
| 跌 ≥ 3.0% | 70 | 4（6%） | 42（60%） | 24（34%） |
| 跌 ≥ 3.5% | 47 | 3（6%） | 28（60%） | 16（34%） |

前 2 日像劇本一的窗口，之後 3 日劇本一 25%～31%（n=13～18）；像劇本三時 6%～10%：前 2 日型態對劇本一有資訊，但樣本小、起點那天的小波動就會翻組，所以兩組各取一半（規則在 12/15 收盤前定好）。

|  | 劇本一 | 劇本二 | 劇本三 |
| --- | --- | --- | --- |
| 同狀態基準率（三門檻中位數） | 13.1% | 54.5% | 32.4% |
| 再加前 2 日像劇本三 | 6.4% | 59.4% | 34.2% |
| 兩組各半 | 9.7% | 57.0% | 33.3% |
| 判斷 W51-2：全球同步升息週 | +5 | −5 | 0 |
| 劇本版機率 | **15%** | **52%** | **33%** |

判斷 W51-2（帳本，待驗證）：歐央（預期 2.65%→2.90%）、英央（4.00%→4.25%）、日銀（升到 1.50%）三家都在期間內，加上核心 PPI +0.4%（預期 +0.2%）；歷史窗口多半沒有這種同步升息，劇本一加 5 個百分點、從劇本二扣。驗證：週收判定是不是劇本一；12/17、12/18 決議後 30 年殖利率有沒有上行。

### 落點

中心＝三個門檻該劇本窗口的中位數再取中位數；標準差＝該劇本窗口的標準差（三門檻中位數，已含 3 日波動），落點帶＝中心 ± 標準差。狀態最接近（VIX、前 5 日跌幅）的 2 個窗口只列參考、不進中心：留一法實測（同狀態同劇本的歷史窗口逐一拿掉、用其餘的估它），只用中位數的誤差比「中位數 ½＋最接近 2 窗口 ½」小（標準化平均絕對誤差 0.81 對 0.86，n=115），最接近的窗口常是 2008、2020-02 這類極端週。

#### ES 標普期貨（12/15 收 6,967）

| 劇本 | 門檻 2.5／3／3.5 中位數 | 中心（取中位數） | 標準差 | 落點帶 | 參考：最接近 2 窗口 |
| --- | --- | --- | --- | --- | --- |
| 一 利率上行壓股 | −1.82%／−1.72%／−1.90% | **−1.82%**（6,840） | ±1.92% | 6,706–6,974 | 2008-03 −2.52%、2015-08 −1.54% |
| 二 超跌反彈 | +1.88%／+1.81%／+2.29% | **+1.88%**（7,098） | ±1.21% | 7,014–7,182 | 2014-10 +2.23%、2008-07 +0.96% |
| 三 成長恐慌 | −1.68%／−1.20%／−1.25% | **−1.25%**（6,880） | ±1.55% | 6,772–6,988 | 2010-01 −1.68%、2026-12 −2.17% |

調整：無。

#### NQ 那指期貨（12/15 收 26,070）

| 劇本 | 門檻 2.5／3／3.5 中位數 | 中心（取中位數） | 標準差 | 落點帶 | 參考：最接近 2 窗口 |
| --- | --- | --- | --- | --- | --- |
| 一 利率上行壓股 | −2.52%／−2.64%／−3.20% | **−2.64%**（25,383） | ±2.30% | 24,783–25,983 | 2008-03 −2.08%、2015-08 +0.53% |
| 二 超跌反彈 | +2.35%／+2.41%／+2.68% | **+2.41%**（26,699） | ±1.74% | 26,244–27,153 | 2014-10 +2.22%、2008-07 +3.04% |
| 三 成長恐慌 | −2.12%／−1.88%／−1.79% | **−1.88%**（25,582） | ±1.93% | 25,079–26,085 | 2010-01 −3.48%、2026-12 −0.97% |

調整：無。

#### ZB 30 年美債（12/15 收 108.28）

| 劇本 | 門檻 2.5／3／3.5 中位數 | 中心（取中位數） | 標準差 | 落點帶 | 參考：最接近 2 窗口 |
| --- | --- | --- | --- | --- | --- |
| 一 利率上行壓股 | −1.26%／−0.69%／−0.73% | **−0.73%**（107.49） | ±1.07% | 106.33–108.64 | 2008-03 −0.73%、2015-08 −2.37% |
| 二 超跌反彈 | −0.40%／−0.31%／−0.24% | **−0.31%**（107.95） | ±1.05% | 106.81–109.09 | 2014-10 −1.06%、2008-07 +0.60% |
| 三 成長恐慌 | +0.82%／+0.77%／+0.71% | **+0.77%**（109.11） | ±0.82% | 108.22–110.01 | 2010-01 +0.72%、2026-12 +0.77% |

調整：無。

#### GC 黃金（12/15 收 3,727）

| 劇本 | 門檻 2.5／3／3.5 中位數 | 中心（取中位數） | 標準差 | 落點帶 | 參考：最接近 2 窗口 |
| --- | --- | --- | --- | --- | --- |
| 一 利率上行壓股 | −0.43%／+0.64%／+0.42% | **+0.42%**（3,743） | ±2.25% | 3,659–3,827 | 2008-03 +0.86%、2015-08 −3.02% |
| 二 超跌反彈 | +0.11%／+0.18%／+0.03% | **+0.11%**（3,731） | ±1.70% | 3,668–3,794 | 2014-10 −0.01%、2008-07 −2.42% |
| 三 成長恐慌 | +0.06%／+0.32%／+0.26% | **+0.26%**（3,737） | ±1.66% | 3,675–3,798 | 2010-01 −1.36%、2026-12 −0.56% |

調整：無。

#### USD/JPY（12/15 收 161.84）

| 劇本 | 門檻 2.5／3／3.5 中位數 | 中心（取中位數） | 標準差 | 落點帶 | 參考：最接近 2 窗口 |
| --- | --- | --- | --- | --- | --- |
| 一 利率上行壓股 | +0.10%／+0.03%／+0.10% | **+0.35%**（162.40） | ±1.63% | 159.76–165.04 | 2008-03 −0.65%、2015-08 −2.72% |
| 二 超跌反彈 | +0.28%／+0.21%／+0.29% | **+0.53%**（162.68） | ±1.31% | 160.56–164.81 | 2014-10 +0.88%、2008-07 +0.12% |
| 三 成長恐慌 | −0.36%／−0.19%／−0.55% | **−0.11%**（161.66） | ±1.49% | 159.25–164.06 | 2010-01 +0.71%、2026-12 +0.41% |

調整：日銀疊加 +0.25%（三條都加）、離散 ±1.05% 以平方和併入標準差。

#### VIX（12/15 收 25.40）

| 劇本 | 門檻 2.5／3／3.5 中位數 | 中心（取中位數） | 標準差 | 落點帶 | 參考：最接近 2 窗口 |
| --- | --- | --- | --- | --- | --- |
| 一 利率上行壓股 | +7.61%／+7.95%／+7.72% | **+7.72%**（27.36） | ±10.37% | 24.73–29.99 | 2008-03 +7.72%、2015-08 +8.17% |
| 二 超跌反彈 | −12.49%／−12.40%／−13.98% | **−12.49%**（22.23） | ±9.47% | 19.82–24.63 | 2014-10 −26.51%、2008-07 −10.69% |
| 三 成長恐慌 | +6.97%／+4.98%／+5.66% | **+5.66%**（26.84） | ±13.07% | 23.52–30.16 | 2010-01 +0.28%、2026-12 −3.16% |

調整：無。

#### 參考：狀態最接近的窗口

| 劇本 | 窗口（起→迄） | VIX | 前 5 日標普 | 前 2 日 | ES | NQ | ZB | 黃金 | USD/JPY | VIX |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 一 | 2008-03-04→2008-03-07 | 25.5 | −3.9% | 一 | −2.52% | −2.08% | −0.73% | +0.86% | −0.65% | +7.72% |
| 一 | 2015-08-21→2015-08-26 | 28.0 | −5.8% | 三 | −1.54% | +0.53% | −2.37% | −3.02% | −2.72% | +8.17% |
| 二 | 2014-10-15→2014-10-20 | 25.3 | −5.4% | 三 | +2.23% | +2.22% | −1.06% | −0.01% | +0.88% | −26.51% |
| 二 | 2008-07-02→2008-07-08 | 25.9 | −4.6% | 三 | +0.96% | +3.04% | +0.60% | −2.42% | +0.12% | −10.69% |
| 三 | 2010-01-26→2010-01-29 | 24.6 | −5.0% | 二 | −1.68% | −3.48% | +0.72% | −1.36% | +0.71% | +0.28% |
| 三 | 2026-12-10→2026-12-15 | 26.2 | −4.9% | 三 | −2.17% | −0.97% | +0.77% | −0.56% | +0.41% | −3.16% |

### 分岔檢查

門檻＝中心差 ≥ 0.5 × 日 σ × √3（3 個交易日的 1σ），每一對劇本至少 2 項資產：

| 配對 | 分得開的資產（中心差 ≥ 0.5 個 3 日 1σ） |
| --- | --- |
| 一對二 | ES 3.71% ≥ 1.33%、NQ 5.05% ≥ 1.93%、VIX 20.21% ≥ 11.59% |
| 一對三 | ZB 1.50% ≥ 0.44%、USD/JPY 0.46% ≥ 0.24% |
| 二對三 | ES 3.13% ≥ 1.33%、NQ 4.28% ≥ 1.93%、ZB 1.08% ≥ 0.44%、USD/JPY 0.63% ≥ 0.24%、VIX 18.14% ≥ 11.59% |

結果：通過。

- 劇本一和三只靠 ZB、USD/JPY 分開（判定本身就用 ZB）；ES、NQ、黃金、VIX 在這兩個劇本裡差不到 0.5σ。週收美股跌了，要看 ZB 方向才知道是哪個劇本。
- 黃金三個劇本的中心（+0.42%／+0.11%／+0.26%）最大差 0.31%，不到門檻 1.71%：這個狀態下黃金不是分辨劇本的資產。
- 用「中心差」而不是「方向相反」：中心接近 0 的資產方向會隨門檻、樣本翻轉，差距比較穩。

### 每天怎麼更新

- 每天美東收盤後用判定資產（ES、ZB）的實際走勢更新劇本權重（貝氏：劇本 i 在期間第 g 比例時預期走 中心×g、離散 標準差×√g），記在 ① 的「劇本對照」表，附一句哪些訊號支持哪個劇本。
- 走勢符合判定規則但機制對不上（例：判成劇本三但 NQ 沒有落後、利差沒擴大），標「機制不符」，週六列進沒預期到的機制。

### 限制

- 歷史窗口用現金指數收盤（美東 16:00），頁面用期貨 17:00 快照；ZB 用 30 年殖利率換算（ZB% ≈ −12.83 × 殖利率變動，R²=0.949）。
- 歷史窗口裡也有少數央行週，日銀疊加沒有扣掉這部分（影響小，沒打折）。
- 劇本一樣本少（n=9～15），中心與標準差不穩。
- 歷史窗口沒有用高收益利差或風險環境分組。06:35 新增的調整 W51-1（待驗證）認為利差擴大或 Risk-Off 時大跌週後的反彈不成立；劇本版的劇本二仍是 52%，三個劇本加權後 ES 中心 +0.29%。W51-1 還在待驗證（驗證 ≥ 3 次才採用），這版不套用；週六跟劇本判定一起驗證。

### 資料來源

- 歷史日線：Yahoo Finance（標普 500、那斯達克 100、30 年殖利率、黃金連續近月、USD/JPY、VIX、美元指數），2005 起。
- 起點價位：系統 30 分快照 12/15 22:00 UTC（美東 17:00）。
- 央行預期：初版 background.md（ECB、英國央行預期值與來源）。

</details>

<details markdown="block">
<summary>更新紀錄（週間與週末，最新在上）</summary>

### 12/20 05:20　週末回填：記分卡

**一句話**：劇本二（超跌反彈）成立，方向對、幅度錯：ES 對 12/15 收 +5.79%，劇本二中心 +1.88%（帶 ±1.21%），實際高出約 3.2 個標準差；初版（日銀兩格）也判路徑二。

**路徑與機率分數**（機率分數＝三選一的 Brier，越低越好；全猜 1/3＝0.667）

| 版本 | 一／二／三 | 判定 | 機率分數 |
|---|---|---|---|
| 12/14 初版（日銀兩格計分） | 15／75／10 | 路徑二（0＋0） | 0.095 |
| 12/16 劇本版（ES、ZB 對 12/15 收） | 15／52／33 | 劇本二 | 0.362 |
| 基準（全猜 1/3） | 33／33／33 | — | 0.667 |

- 初版的分數好，是因為日銀照預期升息、日圓沒有大動，三格事件型路徑本來就把 75% 放在中間；它分不開美股、美債、黃金（W51 改版的原因），這個分數不代表初版的推理比較好。
- 劇本版把 33% 給成長恐慌，是這週扣分的主因：12/16 那天的訊號（NQ 落後、HY 利差 28 天 +42bp、風險環境 Risk-Off）在 12/17 輝達 +12% 後全部翻轉。

**資產（週收＝12/18 美東 17:00）**

| 資產 | 週收 | 對上週收 | 週 1σ | 對 12/15 | 劇本二帶 | 劇本版落點 | 初版落點 |
|---|---|---|---|---|---|---|---|
| ES | 7,370 | +3.11% | 內 | +5.79% | 帶上方 | 都不在（高於二） | 一二三 |
| NQ | 28,112 | +5.61% | 外（上） | +7.83% | 帶上方 | 都不在（高於二） | 一二三 |
| ZB | 106.47 | −1.19% | 外（下） | −1.67% | 帶下方 | 一 | 二三 |
| 黃金 | 3,675 | −2.09% | 內 | −1.40% | 內 | 一二三 | 一二三 |
| USD/JPY | 161.78 | +0.25% | 內 | −0.03% | 內 | 一二三 | 都不在（一、二之間） |
| VIX | 17.39 | −25.2% | 內 | −31.5% | 帶下方 | 都不在（低於二） | 一二三 |

- 週 1σ 內 4/6；週收落在判定劇本二的帶 2/6（黃金、USD/JPY）；初版路徑二的帶 5/6。
- 歸因：ES、NQ、VIX 都是**幅度**錯，方向全對；ZB 跌出帶下緣是劇本一的驅動（歐央升息後殖利率全線 +8～10bp）照樣發生、只是沒有壓到股市；黃金三帶重疊，落點分不開（照實記）。

**劇本判定表**

| 劇本 | 判定 | 錯在哪段推理 | 每日紀錄（權重） |
|---|---|---|---|
| 一 利率上行壓股 | 不成立 | 驅動對（30 年升到 5.37%、ZB −1.67%），**傳導方向錯**：股債 20 日相關 −0.48，債跌時股漲 | 15 → 8 → 6 → 2 |
| 二 超跌反彈 | **成立** | 方向對、**幅度錯**（ES +5.79% 對中心 +1.88%）；機制部分不符：觸發是 AI 疑慮反轉（輝達 +12%）與四巫日，不是一般空方回補 | 52 → 89 → 94 → 98 |
| 三 成長恐慌 | 沒出現 | 驅動判斷錯：12/16 的 AI 融資疑慮在 12/17 被輝達消息推翻；NQ 領漲、HY 利差收窄、日圓沒升，訊號全反向 | 33 → 2 → 0 → 0 |

- 每日紀錄從 12/17（第 1 天）起就一路指向劇本二，沒有改判。
- 沒預期到的機制兩項，進帳本待驗證：**W51-3** AI 疑慮型下跌後的反彈改用 AI 反轉案例的幅度（11/23 ES +4.8%、本週 +5.8%）；**W51-4** 股債負相關深（≤ −0.3）時，利率上行不當成壓股的驅動。

**調整驗證（這週各記一次）**

| 調整 | 這週 | 狀態 |
|---|---|---|
| W50-1 落點分兩欄記 | 成立：事件窗口（日銀當天日圓）與週收分得開 | 觀察（2/2） |
| W50-2 去槓桿型壓力日疊加區間 | 沒遇到股債金同跌的壓力日，不計次 | 待驗證 |
| W50-3 黃金另看壓力日 | 同上，不計次 | 待驗證 |
| W50-4 日圓換算加美元指數 | 不成立：兩項式推 +0.57%、只用 ZB 推 +0.32%，實際 +0.25% | 觀察（1/2） |
| W51-1 大跌週後反彈遇打折訊號取 0 | 不成立：打折訊號都在，ES 對 12/15 仍漲 5.8% | 觀察（0/1） |
| W51-2 同步升息週劇本一加 5 個百分點 | 不成立：驅動有出現但判定劇本二 | 觀察（0/1） |

**其他對照**

- 日銀：照定價升息（會前約 9 成），7–2 兩票反對比預期鴿；植田不給步調，日圓當天 +0.17%，干預線 163 沒碰到（週內最高 162.25）。
- 尾部：去槓桿型壓力日、VIX 30、30 年 5.50% 都沒發生。
- 待補：日銀聲明公布鐘點、總務省 CPI 原文、CME FedWatch 原站讀數。

### 12/20 05:20　週五收盤：日銀 7–2 升到 1.50%，四巫日美股續漲，劇本二確定

- **補記說明**：這筆原本是 12/19 06:30 的排程（週收回填），那次排程一啟動就碰到用量上限、沒有執行，12/20 才補做；價格全部用 12/18 美東 17:00 快照，跟當天做的結果一樣。
- **時點**：12/18（週五）美東 17:00 收盤快照（ES、NQ 為 3 月合約，黃金 2 月合約）。換月檢查 ES、NQ、ZB、黃金都沒有換月。
- **日本 11 月 CPI（台北 07:30）**：核心（除生鮮）年增 **2.6%**（預期 2.6%、前值 2.2%，一年來最快）；整體 2.5%（預期 2.5%）；除生鮮與能源 2.2%（investingLive 轉載，12/17 GMT；總務省原文**待補**）。
- **日銀（12/18 上午）**：政策利率 **1.25% → 1.50%**，**7 比 2**；淺田、佐藤兩位反對，主張先觀察過去升息的累積效果。聲明說會繼續升息、時點與步調視經濟物價而定，點名中東、AI 發展、匯率三個風險；植田記者會說沒有預設步調、逐次會議決定，春鬥是重要依據（日銀聲明 12/18；investingLive、tradingnews 12/18）。會後定價 3 月再升約 65%（tradingnews 12/18）。聲明發布的鐘點**待補**。
- **初版兩格（日銀）**：政策利率升到 1.50% → **0**；日銀當天 USD/JPY（12/17 美東收盤 161.51 → 12/18 美東收盤 161.78）**+0.17%**，落在 −1.0%～+1.5% → **0**。合計 0 → 初版路徑二（升息但不承諾）。決議後 USD/JPY 曾到 160.77，植田記者會期間回到 161 以上（tradingnews 12/18）。財務省 12/18 沒有查到口頭干預；最近一次是 12/11 財務大臣的「果斷行動」警告。
- **美國**：密大消費者信心終值 **56.4**（預期 55.7、前值 51.5），1 年通膨預期 3.5%（前值 3.7%）（stocktitan、vistapglobal 12/18）。
- **美東收盤（系統 17:00 快照，對前一天／對 12/15 收／對上週收）**：ES 7,370（+1.61%／+5.79%／+3.11%）、NQ 28,112（+2.01%／+7.83%／+5.61%）、ZB 106.47（+0.09%／−1.67%／−1.19%）、黃金 3,675（−1.08%／−1.40%／−2.09%）、USD/JPY 161.78（+0.17%／−0.03%／+0.25%）、VIX 17.39（−14.7%／−31.5%／−25.2%）；美元指數 106.45（+0.35%，週 +0.90%）、原油 81.07（+0.6%，週 +5.4%）。現貨標普 7,301.33（+1.46%），連三天單日漲逾 1%，2025 年 4 月以來最強的三天（startupfortune 12/19）。
- **原因（有日期的報導）**：當天是四巫日（季度選擇權與期貨結算，報導的名目金額 7.6 兆～10 兆美元各家不一）、標普季度成分調整週一生效、AI 與晶片股領漲；美光財報後 −6.2%，記憶體股賣壓沒有擋住大盤（hyperdash、vistapglobal 12/18）。報導沒有把日銀列為美股的主因。
- **殖利率（財政部 12/18，bondstats 整理）**：2 年 4.81%、10 年 4.98%、30 年 5.37%；對上週收（12/11）2 年 +7bp、10 年 +10bp、30 年 +11bp。10 年當天變動各家寫法不同（−1bp 到 +2bp），以財政部收盤值為準。
- **Fed 1 月**：報導引述 CME FedWatch，1/27–28 再升 1 碼機率約 84%（12/15 約 80%）（Investing.com、tradingnews 12/18）；CME 原站**待補**。

**劇本對照（第 3 天，週收）**

| 劇本 | 每天看 | 12/18 | 方向 |
|---|---|---|---|
| 一 利率上行壓股 | 30 年殖利率、ZB | 30 年 5.37%（持平）、ZB +0.09% | 驅動仍在，股市沒跌 |
| 二 超跌反彈 | VIX < 22、NQ 領漲 | VIX 17.39、NQ +2.0% 對 ES +1.6% | 支持 |
| 三 成長恐慌 | NQ 落後、ZB 漲、HY 擴、日圓升 | NQ 領漲、HY 收窄 | 反對 |

- 判定規則：ES 對 12/15 收 **+5.79%**（漲）→ **劇本二**。權重 15／52／33 → 8／89／2 → 6／94／0 → **2／98／0**，每天的紀錄一路指向劇本二。
- **相關性與系統讀數（12/18）**：ES–ZB 20 日相關 −0.48（12/15 −0.29）；去槓桿前兆層由「防禦中」回到「已降溫」，HY 利差 28 天擴大由 +46bp 收到 +37bp；風險環境 32.6（防禦，12/15～17 是 Risk-Off）；VIX 期限 9 天 14.29＜30 天 17.39＜3 個月 20.29（正斜率），SKEW 147.4（極端）。
- **尾部清單**：去槓桿型壓力日、股債同跌都沒發生；30 年殖利率最高 5.38%（12/17，線 5.50%）；VIX 收盤最高 25.40（12/15，線 30）；USD/JPY 30 分快照最高 162.25（12/16，干預線 163.2 沒到）。

### 12/18 06:46　週四收盤：輝達領漲 ES +3.0%、NQ +3.7%，殖利率全線 +8～10bp；英央意外按兵不動、歐央升 1 碼

- **時點**：12/17（週四）美東 17:00 收盤快照（ES、NQ 為 3 月合約，黃金 2 月合約）。換月檢查 ES、NQ、ZB、黃金都沒有換月；黃金這天一度被誤判成換到 4 月合約（日線收盤用的是 13:30 結算價，12/16 結算後到 17:00 漲了 1.1%，比對時點不同），改用 30 分線確認後排除，價格照舊用 2 月合約計價（30 分線：快照對 2 月合約差 0.08%、對 4 月 0.81%，n=24）。
- **英國央行（台北 20:00）**：**維持 4.00%**，4 票主張升到 4.25%、5 票維持（預期升到 4.25%，市場原先押 5 比 4 升息）；多位委員表示最快 2 月可能再升。英鎊走弱，到 2027 年 6 月的升息定價由約 53bp 降到約 43bp（investingLive 12/17）。對劇本一（全球利率上行）是反向訊號，但英國 10 年債收盤仍 +8.9bp（判斷：跟著歐美長端走）。
- **歐洲央行（台北 21:15）**：**升 1 碼**，存款利率 2.75%、主要再融資 2.90%、邊際借貸 3.15%（前值 2.50／2.65／2.90%，符合預期）。聲明稱通膨風險「更平衡」、逐次會議依數據決定；職員預測整體通膨 2026 年 3.1%、2027 年 3.1%（核心 2.8%）、2028 年 2.3%。決議後到 2027 年 6 月的升息定價約 23bp；德國 10 年 +8.9bp 到 3.196%（investingLive 12/17）。
- **美國數據（台北 21:30）**：初領失業金 **18.1 萬**（預期 19.5 萬、前值修正為 19.5 萬），續領 168.3 萬；11 月新屋開工 **119.1 萬**（預期 126 萬、前值 130.9 萬），營建許可 **119.1 萬**（預期 131 萬）；12 月費城聯準會製造業 **2.3**（預期 12.0、前值 6.3），物價支付 51.3（前值 58.2）（系統日曆；investingLive 12/17）。就業偏強、房市與製造業偏弱。
- **公布後反應（系統 release_reactions，3 月合約，對公布前一根）**：5 分鐘 ES −0.14%、NQ −0.20%、ZB +0.09%、黃金 −0.18%；30 分鐘 ES −0.03%、NQ 0.00%、ZB +0.03%。數據不是當天的主因。
- **美東收盤（系統 17:00 快照，對前一天／對 12/15 收／對上週收）**：ES 7,253（+3.00%／+4.11%／+1.47%）、NQ 27,558（+3.74%／+5.70%／+3.52%）、ZB 106.38（−0.89%／−1.76%／−1.27%）、黃金 3,715（+0.99%／−0.32%／−1.02%）、USD/JPY 161.50（−0.41%／−0.20%／+0.08%）、VIX 20.38（−14.3%／−19.8%／−12.3%）；美元指數 106.07（−0.48%）、原油 80.58（+2.3%）、銅 5.49（+2.8%）。現貨：標普 +3.2%、那斯達克 +4.1%、道瓊 +2.1%、羅素 2000 +2.2%（investingLive 12/17 收盤稿，點位**待補**）。
- **漲在什麼時段（30 分快照）**：ES 漲幅約一半在亞洲時段（12/16 美東收盤→歐洲早盤 +1.13%，NQ +1.76%），一半在美股開盤後（+1.94%）；亞洲時段的單一觸發**待補**。USD/JPY 在台北 20:30～21:00 的 30 分鐘內從 161.84 掉到 161.11（−0.45%），investingLive 稱市場談論干預，之後收回 161.50。
- **原因（有日期的報導）**：輝達 +12.06%，AI 基建相關股佔標普漲幅前十大的 8 檔，費城半導體 +7%（兩天約 +14%）；investingLive 歸因於 OpenAI 新產品展示與 AI 用量跳升、年底追價；商務部長 Lutnick 參議院聽證、財政部長 Bessent 稱不會對中國出售比 H200 更先進的晶片（investingLive 12/17）。Micron 盤後財報優於預期、加碼庫藏股，但股價盤後約 −5%（收盤後，不在本次快照內）。
- **殖利率（財政部 12/17）**：2 年 4.81%（+10bp）、5 年 4.82%（+9bp）、10 年 4.99%（+9bp）、30 年 5.38%（+8bp）；對 12/15（劇本起點）2 年 +14bp、10 年 +15bp、30 年 +14bp；本週累計 2 年 +7bp、10 年 +11bp、30 年 +12bp。報導沒有單一原因：歐央升息與歐洲長端同步上行、油輪 24 小時內至少 8 艘遇襲（原油約 +4%）、克里夫蘭 Hammack 與芝加哥 Goolsbee 都說 2027 年仍需升息、UBS 預期 1 月與 3 月各升一次（investingLive 12/17）。30 分快照顯示殖利率是在美股開盤前後才拉升（10 年 4.89%→4.97%），數據公布當下 ZB 反而小漲（判斷：不是初領失業金造成的）。

**劇本對照（第 2 天，起點 12/15 收、已過 2/3）**

| 劇本 | 每天看 | 12/17 | 方向 |
|---|---|---|---|
| 一 利率上行壓股 | 30 年殖利率、ZB | 30 年 +8bp、ZB −0.89% | 驅動到齊，股市沒跌 |
| 二 超跌反彈 | VIX < 22、NQ 領漲、零售不弱 | VIX 20.4、NQ +3.7% 對 ES +3.0% | 三項都支持 |
| 三 成長恐慌 | NQ 落後、ZB 漲、HY 擴、日圓升 | NQ 領漲、ZB 跌 | 反對 |

- 照判定規則目前是劇本二（ES 對 12/15 收 +4.11%）。劇本權重（依已過 2/3 的走勢更新）：15／52／33 → 8／89／2（12/16）→ **6／94／0**。週五 ES 要跌超過 3.95%（回到 6,967 以下）才會改判。
- **機制部分不符**（判斷）：劇本二寫的觸發是「超跌後空方回補、季度結算前避險了結」，實際是 AI 個股消息（輝達、OpenAI）把上週「AI 疑慮」那個驅動反過來；這個驅動原本只寫在劇本三（成長恐慌）裡，沒有寫成它反轉時的劇本。週六列進沒預期到的機制。
- **劇本一的傳導斷在「估值壓縮」那段**（判斷）：長端利率對 12/15 上行 14bp、ZB −1.76%，驅動比劇本一假設的還強，但股市被 AI 消息撐住。週六記分卡記為「驅動出現、傳導方向錯」的候選。
- **落點**：ES、NQ 已高過劇本二落點帶上緣（ES 帶 7,014～7,182、NQ 26,244～27,153），超出中心 1.85、1.89 個案例標準差；ZB 低於劇本二帶下緣（106.81），差 1.38 個案例標準差。VIX、黃金、USD/JPY 都還在帶內。週收落進劇本二帶的機率（剩 1 個交易日）：ES 3%、NQ 3%、ZB 20%、VIX 42%、黃金 89%、USD/JPY 83%。週六的劇本判定表會把 ES、NQ、ZB 記成「方向對、幅度錯」的候選。

- **跟選擇權比**：12/16 收盤時點的週五到期價平隱含（ES 週選 3 月合約 26.6%、NQ 季選 32.9%、ZB 10.8%）換成日 1σ，12/17 實際是 ES 2.16 倍、NQ 2.17 倍、ZB 1.59 倍，股市這天的波動遠大於選擇權定價。12/17 收盤時點系統掃描的 ES、NQ 履約價停在漲前的價位（ES 7,115 對現價約 7,260），沒有價平報價，到期前幅度**待補**；ZB 價平約 10%，到週五到期約 ±0.52%。VIX 期限正常（9 天 19.48＜30 天 20.38＜3 個月 22.01），SKEW 141.0 偏高（12/16 是 135.6）（系統讀數 12/17 22:40 UTC）。
- **相關性（20 個交易日 11/19–12/17，系統收盤快照）**：ES–ZB −0.54（12/16 −0.45）、USD/JPY–ZB −0.38（−0.57）、黃金–ZB −0.16；股漲債跌，股債負相關加深。系統讀數：風險環境 28.3、Risk-Off（12/17）；HY 利差 28 天 +42bp（12/15 快照；12/14 +46bp）；脆弱度中等，沒有判定去槓桿進行中。
- **W51-1 訊號**：HY 28 天 +42bp（門檻 +50bp），Risk-Off 仍在。ES 本週累計 +1.47%，目前離 +1.1% 比離「取 0」近，偏向「打折訊號下仍反彈」（週六正式記）。
- **W51-2（同步升息週劇本一加 5 個百分點）**：驅動條件成立（歐英決議後 30 年殖利率 +8bp），但判定目前是劇本二（週六正式記）。
- **日銀（12/18 約 11:00）**：investingLive 12/17 亞洲日曆稿稱市場普遍預期升 1 碼到 1.50%（今年第三次）；引述 Reuters，日銀不傾向連續兩次會議升息（判斷：偏向升息後暫停的指引）。日本 11 月核心 CPI（預期 2.6%、前值 2.2%）台北 07:30 公布，實際值**待補**。「日銀當天 USD/JPY」那格的起點＝12/17 美東收盤 161.50（+1.5%＝163.92、−1.0%＝159.89）。FedWatch 無人值守，**待補**。
- **尾部清單**：去槓桿型壓力日沒觸發（ES +3.0%）；股債同跌沒發生（股漲債跌）。VIX 20.38（線 30）、USD/JPY 快照最高 161.94（線 163.2）都沒到；30 年 5.38%（線 5.50%）離線剩 12bp，是三條線裡最近的。油輪連續遇襲仍是通膨與長端利率的來源（判斷）。
- **為什麼不加修正卡片**：12/17 的事件沒有改變判定規則或起點機率（劇本模式的 15／52／33 不改，權重由走勢自動更新）；落點依共通規則在週收記分，週中只記偏離幅度；日銀還沒公布，起點也不需要重新起算。
- **前次待補**：TIC 長期資本流入、12/15 美東 10 點後急跌的單一觸發、銀行股連跌報導內文仍**待補**。

### 12/17 06:40　週三收盤：ES +1.1%、NQ +1.9%、ZB −0.87%，像劇本二（權重 8／89／2）

- **時點**：12/16（週三）美東 17:00 收盤快照（ES、NQ 為 3 月合約）。換月檢查 ES、NQ、ZB、黃金都沒有換月。
- **英國 11 月 CPI（ONS，台北 15:00）**：年增 **3.6%**（預期 3.7%、前值 3.6%），月增 −0.3%；核心 2.8%、服務 3.7%，都跟 10 月持平（ONS 12/16；預期引 investingLive 12/16）。略低於預期，對劇本一（全球利率上行）是小的反向訊號（判斷）。系統快照從台北 19:00 才開始，公布當下反應**待補**。
- **美 11 月零售（Census，台北 21:30）**：整體 **0.0%**（預期 0.0%；10 月由 0.2% 上修為 0.3%）；扣除汽車 **0.0%**（預期 −0.1%、前值 0.6%）；扣除汽車與汽油 +0.7%（10 月 0.4%）；控制組 **+0.7%**（預期 +0.4%）；加油站 −5.3%（Census 快報、investingLive 12/16）。整體被汽油價格拖平，核心消費偏強。
- **同時段其他（不計分）**：工業生產 −0.1%（預期 +0.1%），製造業 −0.2%（預期 +0.2%）；產能利用率 76.7%（預期 76.7%，系統日曆）；S&P Global 12 月 PMI 初值 製造業 52.2（預期 54.0）、服務業 51.7（預期 54.4）（investingLive 12/16）。
- **公布後反應（系統 release_reactions，3 月合約，對公布前一根）**：零售 5 分鐘 ES −0.12%、NQ −0.16%、ZB +0.03%、黃金 −0.28%，30 分鐘 ES 0.00%、NQ −0.01%、ZB −0.06%；工業生產 30 分鐘 ES −0.22%、NQ −0.29%、ZB −0.09%；PMI 5 分鐘 ES −0.25%、ZB +0.26%、ZN +0.21%，30 分鐘回到 ES +0.07%、ZB 0.00%。PMI 走弱只讓美債短暫上漲（劇本三的方向），半小時內收回。
- **美東收盤（系統 17:00 快照，對 12/15 收／對上週收）**：ES 7,042（+1.08%／−1.49%）、NQ 26,564（+1.89%／−0.21%）、ZB 107.34（−0.87%／−0.38%）、黃金 3,679（−1.30%／−1.99%）、USD/JPY 162.17（+0.20%／+0.49%）、VIX 23.77（−6.4%／+2.2%）、美元指數 106.58（+0.73%）、原油 78.76（+3.5%）。現貨：標普 6,973.30（+1.16%）、那指 100 26,252.68（+2.04%）、道瓊 47,918.80（+0.42%）（investingLive 12/16 收盤稿）。
- **原因（有日期的報導）**：科技股回補帶動，資訊科技類股 +2.87%；FT 報導輝達接近一筆約 170 億美元的 AI 晶片交易，輝達 +3.41%；中方稱川習 12/15 晚宴同意在晶片上合作、美方願意對中國出口更多晶片，但沒有產品、數量與時間（investingLive 12/16）。12/15 的跌因（輝達暫停對中國出貨的報導）這天被部分反轉（判斷）。銀行股連跌 12 天、類股進入熊市（CNBC 12/16 標題，內文**待補**）。
- **殖利率（財政部 12/16）**：2 年 4.71%（+4bp）、5 年 4.73%（+7bp）、10 年 4.90%（+6bp）、30 年 5.30%（+6bp）；本週累計 2 年 −3bp、10 年 +2bp、30 年 +4bp。investingLive 歸因於美元走強、油價大漲（油輪遇襲、原油庫存意外減少，WTI 約 +3%）、長端帶動曲線變陡；英國 CPI 低於預期，不是長端上行的原因（判斷）。Fed 理事 Bowman：降通膨的進程過去兩年停滯，點名能源成本與 AI 建設，預期明年核心 PCE 回落，金融狀況已明顯收緊（investingLive 12/16 摘要）。

**劇本對照（第 1 天，起點 12/15 收、已過 1/3）**

| 劇本 | 每天看 | 12/16 | 方向 |
|---|---|---|---|
| 一 利率上行壓股 | 30 年殖利率、ZB | 30 年 +6bp、ZB −0.87% | 驅動出現，股市沒跌 |
| 二 超跌反彈 | VIX < 22、NQ 領漲、零售不弱 | VIX 23.8、NQ +1.9% 對 ES +1.1%、控制組 +0.7% | 支持（VIX 未達） |
| 三 成長恐慌 | NQ 落後、ZB 漲、HY 擴、日圓升 | 四項都反向 | 反對 |

- 照判定規則目前是劇本二（ES 對 12/15 收 +1.08%）。劇本權重（依已過 1/3 的走勢更新）：15／52／33 → **8／89／2**。
- 機制「部分符合」（判斷）：反彈有 NQ 領漲與零售撐腰，但觸發是輝達與 AI 晶片消息，不是單純的超跌回補；VIX 還在 22 之上。
- 劇本一沒有出局：長端利率這天確實上行，只是股市被科技消息撐住。週四英央、歐央決議與週五日銀後，若長端續升而 ES 跌回 6,967（12/15 收）以下，判定就轉向劇本一。
- 黃金跌到三個劇本落點帶的下緣附近（下緣 3,659～3,675，中心 3,731～3,743），investingLive 歸因於美元與殖利率上升。黃金不參與判定，但三個劇本都沒預期到「股漲、金跌 1.3%」，週六列進記分卡（判斷）。

- **跟選擇權比**（週五到期價平，固定時點：ES 台北 05:56、NQ 05:37、ZB 05:23）：ES 週選（3 月合約）26.6%（12/15 收 28.5%）→ 到期前 ±1.9%；NQ 季選（12 月合約）33.0%（34.4%）→ 週五開盤結算前 ±2.2%；ZB 10.9%（10.9%）→ ±0.80%。12/16 實際對前一天隱含的日 1σ：ES 0.72 倍、NQ 1.05 倍、ZB 1.52 倍，這天動最大的是美債。VIX 期限回到正常（9 天 23.25 ＜ 30 天 23.77 ＜ 3 個月 24.51；12/15 是 9 天高於 30 天），SKEW 135.6 仍偏高（系統讀數 12/16 22:11 UTC）。
- **相關性（20 個交易日 11/18–12/16，系統收盤快照）**：ES–ZB −0.45（12/14 −0.40）、USD/JPY–ZB −0.57、黃金–ZB −0.13；股漲債跌，股債仍是負相關，沒有同跌。系統讀數：風險環境 22.9、Risk-Off（12/16）；HY 利差 28 天 +46bp（12/14 快照；12/13 +53bp）；脆弱度中等，沒有判定去槓桿進行中。
- **W51-1 訊號**：HY 28 天降到 +46bp（門檻 +50bp），Risk-Off 仍在，條件仍成立；ES 本週累計 −1.49%，目前離「取 0」比離 +1.1% 近（週六正式記）。
- **日銀**：沒查到 12/16 改變定價的新報導；Reuters 12/1–9 調查 70 位經濟學家全數預期升到 1.50%（investingLive 引述）。FedWatch 無人值守，**待補**。
- **尾部清單**：去槓桿型壓力日沒觸發（ES +1.1%）；股債同跌沒發生（股漲債跌）。VIX 23.77（線 30）、USD/JPY 快照最高 162.25（線 163.2）、30 年 5.30%（線 5.50%）都沒到。原油 +3.5%（油輪遇襲）是新的通膨與長端利率來源，列入觀察（判斷）。
- **為什麼不加修正卡片**：12/16 的數據沒有改變判定規則或起點機率（劇本模式的 15／52／33 不改，權重由走勢自動更新），日銀還沒發生、起點也不需要重新起算，走勢只過 1/3，沒有否定哪個預估。
- **前次待補**：川習晚宴結果已補（上方「原因」）；TIC 長期資本流入、FedWatch、12/15 美東 10 點後急跌的單一觸發仍**待補**。

### 12/16 06:52　12/16 改版：三個驅動劇本（一 15%／二 52%／三 33%）

**為什麼改**：初版三條路徑是日銀決議的三種結果，但除了 USD/JPY，其他資產三條路徑的中心幾乎一樣（初版分岔檢查：一對二 1 項（USD/JPY）；一對三 1 項（USD/JPY）；二對三 1 項（USD/JPY）；門檻＝中心差 ≥ 0.5 個週 1σ，每對至少 2 項）。三條路徑分不開，週收不管落在哪都說得通，等於沒有可以檢驗的預測。

**新做法**：路徑改成三個「驅動劇本」，每個寫因果鏈、判定規則、每天看什麼；判定規則事先定好，週六機械判定。日銀只動日圓，改成 USD/JPY 的疊加，不再佔一條路徑。起點＝12/15 美東 17:00 收盤，看週三～週五 3 個交易日。

| 劇本 | 機制 | 判定 | 每天看 |
|---|---|---|---|
| 一 利率上行壓股 | 核心 PPI 偏熱＋歐、英、日三家央行同週升息 → 長端利率上行 → 估值壓縮，股債同跌 | ES 跌、ZB 也跌 | 30 年殖利率與 ZB；英國 CPI（12/16）、歐英決議（12/17）、日銀（12/18）後長端怎麼走 |
| 二 超跌反彈 | 前 5 日標普跌 5.0%、VIX 25 附近 → 空方回補、季度結算前避險部位了結 → 股市反彈 | ES 收在 12/15 收之上 | VIX 回到 22 以下、NQ 領漲、零售（12/16 21:30）不弱 |
| 三 成長恐慌 | AI 投資回報與融資疑慮擴大 → 資金轉進公債避險 → 股跌債漲 | ES 跌、ZB 漲 | NQ 落後 ES、ZB 漲、高收益利差續擴、日圓走升 |

**機率怎麼來**：歷史上跟現在同狀態的 3 日窗口（2005 起，VIX 20～30、前 5 日標普跌 ≥ 門檻、股債 60 日相關為負，去重疊），照同一條判定規則分類：

| 門檻（前 5 日標普） | n | 劇本一 | 劇本二 | 劇本三 |
| --- | --- | --- | --- | --- |
| 跌 ≥ 2.5% | 115 | 15（13%） | 61（53%） | 39（34%） |
| 跌 ≥ 3.0% | 93 | 10（11%） | 54（58%） | 29（31%） |
| 跌 ≥ 3.5% | 68 | 9（13%） | 37（54%） | 22（32%） |

起點前 2 日（12/14～12/15）標普 −2.44%、ZB +0.31%，像劇本三；再加這個條件：

| 門檻 | n | 劇本一 | 劇本二 | 劇本三 |
| --- | --- | --- | --- | --- |
| 跌 ≥ 2.5% | 87 | 9（10%） | 47（54%） | 31（36%） |
| 跌 ≥ 3.0% | 70 | 4（6%） | 42（60%） | 24（34%） |
| 跌 ≥ 3.5% | 47 | 3（6%） | 28（60%） | 16（34%） |

|  | 劇本一 | 劇本二 | 劇本三 |
| --- | --- | --- | --- |
| 同狀態基準率（三門檻中位數） | 13.1% | 54.5% | 32.4% |
| 再加前 2 日像劇本三 | 6.4% | 59.4% | 34.2% |
| 兩組各半 | 9.7% | 57.0% | 33.3% |
| 判斷 W51-2：全球同步升息週 | +5 | −5 | 0 |
| 劇本版機率 | **15%** | **52%** | **33%** |

判斷的部分記成帳本調整 W51-2（待驗證）：本週歐央（預期 2.65%→2.90%）、英央（4.00%→4.25%）、日銀（升到 1.50%）都在期間內，加上核心 PPI +0.4%（預期 +0.2%），歷史窗口多半沒有這種同步升息。

**落點**（中心＝三門檻該劇本窗口中位數的中位數；括號＝對 12/15 收與該劇本窗口的標準差）：

| 資產（12/15 收） | 一 利率上行壓股 | 二 超跌反彈 | 三 成長恐慌 |
| --- | --- | --- | --- |
| ES 標普期貨 6,967 | 6,840（−1.82%，±1.92%） | 7,098（+1.88%，±1.21%） | 6,880（−1.25%，±1.55%） |
| NQ 那指期貨 26,070 | 25,383（−2.64%，±2.30%） | 26,699（+2.41%，±1.74%） | 25,582（−1.88%，±1.93%） |
| ZB 30 年美債 108.28 | 107.49（−0.73%，±1.07%） | 107.95（−0.31%，±1.05%） | 109.11（+0.77%，±0.82%） |
| GC 黃金 3,727 | 3,743（+0.42%，±2.25%） | 3,731（+0.11%，±1.70%） | 3,737（+0.26%，±1.66%） |
| USD/JPY 161.84 | 162.40（+0.35%，±1.63%） | 162.68（+0.53%，±1.31%） | 161.66（−0.11%，±1.49%） |
| VIX 25.40 | 27.36（+7.72%，±10.37%） | 22.23（−12.49%，±9.47%） | 26.84（+5.66%，±13.07%） |

**分岔檢查**：通過。

| 配對 | 分得開的資產（中心差 ≥ 0.5 個 3 日 1σ） |
| --- | --- |
| 一對二 | ES 3.71% ≥ 1.33%、NQ 5.05% ≥ 1.93%、VIX 20.21% ≥ 11.59% |
| 一對三 | ZB 1.50% ≥ 0.44%、USD/JPY 0.46% ≥ 0.24% |
| 二對三 | ES 3.13% ≥ 1.33%、NQ 4.28% ≥ 1.93%、ZB 1.08% ≥ 0.44%、USD/JPY 0.63% ≥ 0.24%、VIX 18.14% ≥ 11.59% |

照實寫：劇本一和三只靠 ZB、USD/JPY 分開（判定本身就用 ZB）；ES、NQ、黃金、VIX 在這兩個劇本裡差不到 0.5σ，週收美股跌多少分不出是哪一個劇本，要看 ZB 方向。分岔門檻用「中心差」不用「方向相反」：中心接近 0 的資產（黃金、日圓）方向會隨樣本翻，差距比較穩。

**初版怎麼辦**：12/14 初版（一 15／二 75／三 10）的機率和日銀兩格照記（換月與 06:35 重新起算只動起點，機率沒變），週六用日銀計分判定這幾版、用劇本判定規則判定劇本版，各算機率分數；色條仍是日銀計分。

### 12/16 06:35　週二收盤：ES 週 −2.5% 跌出初版落點帶，落點從 12/15 收重新起算

- **時點**：12/15（週二）美東 17:00 收盤快照（ES、NQ 為 3 月合約）。上一筆是盤中，這筆補收盤讀法。
- **收盤（系統 30 分快照，當日／本週累計）**：ES 6,967（−1.58%／−2.54%）、NQ 26,070（−1.14%／−2.06%）、ZB 108.28（−0.09%／+0.49%）、黃金 3,727（+1.09%／−0.70%）、USD/JPY 161.84（+0.04%／+0.29%）、VIX 25.40（+3.2%／+9.2%，盤中高 25.43）、美元指數 105.81（−0.10%／+0.30%）、原油 76.07（−1.8%）。現貨：標普 6,893.46（−1.30%）、那指 23,106.43（−0.87%）、道瓊 47,718.78（−1.62%）、羅素 2000 −1.34%（investingLive 12/15 收盤稿）。
- **原因（有日期的報導）**：開盤走高後一路賣到收在最低，標普 81% 成分股下跌，investingLive 稱為降槓桿；Reuters 報導 Nvidia 暫停對中國客戶出貨數款 AI 晶片，Nvidia −3.5%、創 2025-05 以來新低；銀行股受借貸成本與信用品質疑慮拖累、能源股跟著原油跌。Oracle 財報後 +10.2%（雲端基礎設施營收年增 146%）緩和資料中心資本支出疑慮，所以那指跌得比標普少。美東 10 點後急跌的單一觸發與 Nvidia 報導的時間，報導沒寫明，**待補**。
- **數據與 Fed**：紐約州製造業 12 月 15.9（預期 10.0～10.4、前值 7.8），不計分。紐約 Fed 總裁 Williams：核心服務通膨的進展停滯，2027 年可能還要「再緊縮一些」，預估明年通膨 2.5%、2029 年才到 2%（比 11 月晚一年）；investingLive 引述市場定價 1 月升息 80%、3 月 51.6%（FedWatch 無人值守，**待補**）。系統日曆列 Williams 在台北 02:15：前後 30 分快照 ES 7,001 → 7,006 → 6,989、ZB 108.31 → 108.44，美債沒有往鷹派方向反應。TIC 長期資本流入（台北 05:00）系統沒抓到實際值，**待補**。
- **殖利率（財政部 12/15）**：2 年 4.67%（−5bp）、10 年 4.84%（−2bp）、30 年 5.24%（0）；本週 2 年 −7bp、10 年 −4bp、30 年 −2bp，2 年與 10 年利差 14 → 17bp（多頭陡峭）。PPI 核心偏熱、Williams 偏鷹，短端反而下行，美股跌不是利率推的（判斷）。
- **跟選擇權比**（週五到期價平，固定時點：ES 台北 05:22、NQ 05:03、ZB 04:48）：ES 週選（3 月合約）28.5%（PPI 前 25.6%）→ 到期前 ±2.6%；NQ 季選（12 月合約）34.4%（33.7%）→ 週五開盤結算前 ±3.0%；ZB 10.9%（10.9%）→ ±0.99%。剩 3 天實現波動 ES ±2.67%、NQ ±3.80%、ZB ±0.98%：ES、ZB 隱含跟實現接近，NQ 隱含偏低。VIX 期限：9 天 26.04 高於 30 天 25.40，3 個月 25.83；SKEW 135.6 偏高（系統選擇權情緒讀數 12/15 22:24 UTC）。
- **相關性與系統讀數**：今天股跌、債平、黃金漲、美元小跌，是避險型而不是利率衝擊。ES 與 ZB 20 日相關 −0.28（系統 12/14 讀數，沒有轉正）；風險環境指數 22.95、Risk-Off（12/15，12/11 是 39.9 防禦）；HY 利差 28 天 +53bp（12/13 快照；12/11 +56bp）；脆弱度中等、沒有判定去槓桿進行中。
- **落點重新起算**：日銀還沒發生，但 ES 已跌出初版三條帶，照規則從 12/15 收重新起算（卡片「落點從 12/15 收盤重新起算」）。剩 3 天共同走勢重新找案例：2016 起週二收盤時標普前 7 日跌 ≥3%／4%／5%、VIX 20～32、去連續的週二→週五（n=17／13／9），標普中位數 −0.07／+0.27／−0.35%、上漲 8/17、7/13、4/9，**沒有反彈的優勢**；VIX 中位 −6.4／−9.7／−4.3%；黃金 −0.39／−0.36／−0.36%。取三門檻中位數的中位數。新中心：ES 6,960／6,984／6,953、NQ 26,123／26,279／26,070、黃金 3,758／3,732／3,702、USD/JPY 158.81／163.34／163.90（封頂）、VIX 23.8／22.3／23.7、ZB 108.50／108.17／108.06。細節「12/16 重新起算」有完整案例。
- **初版哪裡錯（判斷）**：初版共同走勢（大跌週後下一週 ES +1.1%）對基準 t 最高 1.44、不顯著，初版自己列了打折訊號（HY 利差續擴、Risk-Off、ES–ZB 相關轉正），發布時 HY 利差 28 天已 +56bp，中心卻沒打折。新增調整 W51-1（待驗證）：這兩個訊號出現時反彈取 0。另外初版寫上週標普 −2.9%，Yahoo 現貨收盤算是 −3.2%（7,297 → 7,066），門檻判定不受影響。
- **機率**：15／75／10 不變。日銀沒有新的官方訊號，也沒查到改變定價的新報導（時事通訊稿仍是普遍預期升到 1.50%）；12/15 的跌勢來自美國科技與銀行股，不改日銀決議的定價（判斷）。週收落在各帶的機率（12/15 收重算）：ES 一 70%／二 68%／三 68%、低於所有帶 13%；USD/JPY 一 11%／二 57%／三 60%；黃金 67／68／71%。
- **尾部清單**：去槓桿型壓力日沒觸發（ES −1.6% 但黃金 +1.1%，不是股金同跌）。VIX 25.40（線 30）、USD/JPY 12/15 快照最高 162.07（線 163.2）都沒到。G20 川習晚宴在美東 12/15 晚上（白宮說不預期有重大宣布），結果**待補**。英國 11 月 CPI 台北 12/16 15:00、美國零售台北 21:30。

### 12/16 00:05　週二盤中：PPI 整體 −0.1%、核心 +0.4%；美東 10 點後美股再跌

- **時點**：這次是盤中更新（台北 12/16 00:00 快照＝美東 12/15 11:00），不是收盤。依規則，事件當天的讀法等美東 17:00 收盤後再定；這筆只記數據與過程，不加修正卡片，12/16 06:30 那次用收盤補判讀。
- **美 11 月 PPI（BLS，台北 21:30）**：整體月增 **−0.1%**（預期 −0.2%；前值 0.3% 下修為 0.1%），年增 5.7%（預期 5.9%；前值下修為 6.3%）；扣食品能源月增 **+0.4%**（預期 +0.2%、前值 0.3%），年增 4.9%（預期 5.1%）；扣食品能源貿易 +0.4%，連兩個月。能源 −6.8%、食品 −0.8% 把整體拉成負值（investingLive 12/15）。BLS 公開 API 季調指數自算：整體 −0.13%、扣食品能源 +0.36%、商品 −1.43%、服務 +0.46%、能源 −6.82%。讀法：月增核心偏熱、年增因前值下修偏低（判斷）。系統日曆的整體預期寫 −0.1%，頁上照原本的 −0.2%（investingLive 同）。不計分。
- **其他數據**：中國 11 月工業年增 4.6%（預期 5.0%、前值 4.8%）、零售 0.5%（預期 0.7%、前值 0.4%）、1–11 月固定資產投資 −8.9%（預期 −8.3%），房地產投資 −22.1%（investingLive 12/15，台北 10:00 公布）。英國 10 月（三個月）失業率 4.7%（預期 4.6%、前值 4.6%），平均週薪 +3.3%（預期 +3.4%）（investingLive 12/15，台北 15:00）。都不計分。
- **PPI 公布後反應（系統 release_reactions，12 月合約，對公布前一根）**：5 分鐘 ES −0.22%、NQ −0.28%、ZB 0、ZN −0.03%、黃金 −0.18%、美元指數 −0.02%；30 分鐘 ES −0.21%、NQ −0.24%、ZB +0.12%、ZN 0。30 分快照：黃金 3,733 → 3,707（−0.70%）。investingLive 描述公布當下美元短暫走高、美債短暫走低，很快回吐。
- **盤中過程（系統 30 分快照，ES、NQ 為 3 月合約）**：亞洲到歐洲時段美股期貨走高，PPI 前 ES 7,110（對週一收 +0.44%）、VIX 23.26；PPI 後 30 分鐘 ES −0.26%。美東 10:00 後急跌：ES 從台北 22:30 的 7,102 到 23:30 的 7,026（1 小時 −1.07%），VIX 23.67 → 25.43，ZB 同時小漲。這段的觸發事件，有日期的報導還沒寫，**待補**。台北 00:00 對週一收：ES −0.77%、NQ −0.35%、ZB −0.29%、黃金 +0.79%、USD/JPY +0.13%、VIX +1.8%（盤中股債同向下跌，收盤再看）。
- **跟選擇權比**：PPI 前後的週五到期價平隱含（固定時點：ES 台北 21:37、NQ 21:18、ZB 21:02）：ES 週選（3 月合約）25.6%、NQ 季選（12 月合約）33.7%、ZB 10.9%，換算到期前 1σ：ES ±2.4%、NQ ±3.1%、ZB ±1.04%；換成一天約 ES ±1.3%、NQ ±1.8%、ZB ±0.57%。PPI 30 分鐘反應 ES −0.21%，約日 1σ 的 0.16 倍：市場沒把 PPI 當大事件。更正上一筆：「12/14 台北 05:30 前後」應為台北 12/15 05:15～05:50（UTC 12/14 21:13～21:51），ES 用週選（3 月合約）、NQ 用季選（12 月合約）；這筆照同口徑比（ES 26.2 → 25.6%、NQ 34.8 → 33.7%、ZB 11.0 → 10.9%）。
- **共同走勢進度（第 2 天盤中）**：預期整週 ES +1.1%、VIX −8.3%、黃金 −0.35%、USD/JPY +0.65%；目前週累計 ES −1.73%、VIX +7.7%、黃金 −1.00%、USD/JPY +0.37%，美股與 VIX 仍跟「大跌週後小幅反彈」相反。
- **落點與機率**：路徑機率 15／75／10 不變：PPI 是美國數據，不改日銀決議的定價（判斷）。ES 7,024 靠近路徑二落點帶下緣 7,002（路徑一、三下緣 6,970／6,968），仍在三條帶內；是否算「起點明顯移動」要用收盤判斷，盤中不重新起算。週收機率已用台北 00:00 報價重算：ES 週收低於所有落點帶的機率 22%、黃金 10%、VIX 高於所有帶 14%。
- **尾部清單（盤中）**：去槓桿壓力日沒觸發（ES −0.77%、黃金 +0.79%）。VIX 25.05（線 30）、USD/JPY 30 分快照最高 162.07（線 163.2）都沒到。ES–ZB 20 日相關與 30 年殖利率要收盤資料，12/16 06:30 補。G20 川習晚宴在美東 12/15 晚上，**待補**。

### 12/15 06:43　週一：短觀 +27、美股跌約 1%、黃金 −1.8%；ES、NQ 改 3 月合約

- **數據**：日本短觀（台北 12/14 07:50）大型製造業 **+27**（預期 +26、前值 +24），1991 年以來最高；大型非製造業 +36（預期 +35）；大型製造業預估 3 月降到 +23（CNBC 12/14 報導轉述）。不計分，只記錄。系統快照從台北 19:00 才開始，公布當下的 USD/JPY 反應**待補**；整天 USD/JPY +0.24%，日圓沒有因短觀走強（判斷：升息已定價 93%，短觀只是確認）。美國週一沒有一、二級數據（系統日曆只有 Musalem 談話，內容**待補**）。
- **換月**：系統的 ES、NQ 報價 12/14 起換成 3 月合約。12/11 結算 3 月比 12 月高 63.75 點（+0.90%）、276.5 點（+1.05%）；12/14 結算價差 62.5 點、271.5 點，幾乎不變。頁上 ES、NQ 的上週收、落點帶、週 1σ 已乘上這個比例（見修正卡片），各路徑的 % 與機率不變；換算前的值留在帳本。不換算的話，頁上 ES 週一會顯示 −0.08%，實際是 −0.97%。
- **美東收盤反應（系統 17:00 快照，對 12/11 收；ES、NQ 已扣換月）**：ES −0.97%（3 月合約 7,079）、NQ −0.93%（26,371）、ZB +0.58%（108.38）、黃金 −1.77%（3,687）、USD/JPY +0.24%（161.76）、VIX +5.8%（24.61）、美元指數 +0.40%（105.92）。對照：12 月合約結算 ES −0.77%、NQ −0.86%；現貨標普 −1.15%（6,984.58）、那指 100 −1.37%（investingLive、CNBC 12/14）。財政部收盤殖利率：2 年 4.72%（−2bp）、10 年 4.86%（−2bp）、30 年 5.24%（−2bp）。
- **盤中過程**：美股盤初上漲（現貨標普盤中高點 7,126.60，約 +0.85%），之後晶片與金融股走弱（輝達 −3.1%、摩根大通約 −3%），收在當天低點附近；報導提到的背景是全球金融系統遭網路攻擊的擔憂、AI 資料中心融資疑慮、通膨偏黏（CNBC 12/14）。台北 01:00（美東中午）ES 30 分鐘內跌約 0.8%、ZB 同時漲 0.4 點，這個時點的觸發事件有日期的報導沒寫，**待補**。甲骨文盤後財報優於預期、盤後漲約 3%，美東 16:30 後期貨小幅回升。
- **跟選擇權比**：12/11 台北 05:00 前後的週一到期價平隱含，換算到期前 1σ：ES ±1.44%、NQ ±2.10%、ZB ±0.56%。實際 ES −0.97%（0.67 倍）、NQ −0.93%（0.44 倍）、ZB +0.58%（1.04 倍，略超 1σ）。12/14 台北 05:30 前後，週五到期價平隱含 ES 26.2%、NQ 34.8%、ZB 11.0%（12/11 同到期 21.2%、30.1%、9.4%），換算到期前 1σ：ES ±2.7%、NQ ±3.5%、ZB ±1.15%；ES 12/11 是 12 月季選、12/14 是週選（標的 3 月合約），不完全同一檔。
- **相關性（20 個交易日 11/17–12/14，系統收盤快照，ES 已扣換月）**：ES–ZB −0.40（12/11 −0.37），美債仍替股票避險；USD/JPY–ZB −0.50（12/11 −0.52）。
- **共同走勢進度（第 1 天）**：預期整週 ES +1.1%、VIX −8.3%、黃金 −0.35%、USD/JPY +0.65%；週一 −0.97%、+5.8%、−1.77%、+0.24%。只過一天，大跌週後案例是整週中位數，不改。
- **為什麼落點不重算**：起點移動都在約 1 個日 σ 內（ES 0.63 倍、黃金 0.90 倍、ZB 1.14 倍、VIX 0.44 倍），也都還在三條路徑的落點帶內，不算「明顯移動」（判斷）。週收機率已用新報價重算。
- **尾部清單**：去槓桿壓力日（ES 一天跌 > 1.2% 且黃金也跌）沒觸發：黃金 −1.77% 有過，ES −0.97%（現貨 −1.15%）沒過線，壓力日疊加區間不記驗證。股債同跌沒發生（股跌債漲）；30 年 5.24%（線 5.50%）、VIX 24.61（線 30）、USD/JPY 最高 161.97（線 163.2）都沒到；ES–ZB 相關仍負。G20 川習晚宴在美東 12/15 晚上（台北 12/16 上午），**待補**；HY 利差最新值**待補**。
- **上週待補**：臨時撥款參議院 12/11 通過，經費延到 2027-03-19（NPR 等 12/11 報導），沒有停擺。週五反彈與盤後回落的原因、Fed 官員談話內容、FedWatch 1 月機率仍**待補**。

</details>

<details markdown="block">
<summary>三條路徑、機率怎麼來、計分格與尾部</summary>

### 三條路徑

本週的主軸是日銀 12/18 決議。升到 1.50% 已經定價 93%，結果不同時，會讓資產往不同方向走的是升息後的指引與日圓干預線。方向照日本利率：一＝日圓急升（日銀更鷹或干預）、二＝符合（升到 1.50%、不承諾下一步）、三＝偏鴿（不升，或升了但日圓急貶）。

| 路徑 | 機率 | 計分 | 會看到 |
|---|---|---|---|
| 一 日圓急升 | 15% | ≥ +2 | USD/JPY 158.9、黃金 3,785、ES 7,162、VIX 21.3 |
| 二 升息不承諾 | 75% | −1～+1 | USD/JPY 163.4、黃金 3,759、ES 7,187、VIX 20.0 |
| 三 不升或更鴿 | 10% | ≤ −2 | USD/JPY 163.9（干預線）、黃金 3,729、ES 7,155、VIX 21.2 |

- 六項資產完整的落點（中心與範圍）在頁首「週收落點預期」表與細節「各路徑 × 各資產落點」。三條路徑共同的是美股小幅反彈（上週大跌之後的下一週，三個門檻取中位數：標普 +1.1%，強度有限）；日銀主要分開日圓與黃金。

#### 機率怎麼來

| 情境 | 機率 | 依據 |
|---|---|---|
| 不升息 | 5% | 隔夜利率交換 12/1 定價升息 93%（共同社）→ 7%；路透 12/1–9 調查 70 人全數預期升息；日銀 12/6 已向政府通報（共同社）→ 再降到 5% |
| 升 2 碼 | 1% | 路透 12/7 消息：除非日圓大貶，不考慮 1 月再升或一次 2 碼 |
| 升 1 碼 | 94% | 其餘 |

升 1 碼時，決議當天 USD/JPY 的分布（收盤到收盤）：

- 同型 5 次（2024-03、2025-01、2025-12、2026-06、2026-09）平均 +0.56%、標準差 0.59；n 小、收盤到收盤還包含美國盤，標準差放寬到 0.8（判斷）。
- 日銀被讀成鷹派、當天 ≤ −1.0% 的機率 2.6%；當天 ≥ +1.5% 的機率 12%。
- 干預或查價剛好落在計分窗口：2026 年共 7 個干預或查價交易日，除以約 235 天＝每天 3%。現在 USD/JPY 161 在 160 干預線之上，財務大臣 12/10–11 說會「果斷、毫不猶豫」行動 → 乘 2～3 倍，取 7%（判斷）。
- 日圓貶到 +1.5%（約 163.9，就是 7/30 出手的位置）時，一半會在當天被干預打回（判斷）。干預後一般跌 2.8～3.4%（4/30、7/30），所以會落到路徑一。

| 路徑 | 算式 | 結果 |
|---|---|---|
| 一 | 1%（2 碼）＋ 94% ×（2.6% ＋ 7% ＋ 12% × ½） | 15.7% → **15%** |
| 三 | 5% × 0.85（不升息但同天干預的抵掉）＋ 94% × 12% × ½ | 9.9% → **10%** |
| 二 | 其餘 | **75%** |

- 路徑一裡面，約 3/4 是干預、1/4 是日銀鷹派，所以路徑一的資產走法用干預日的樣子：美元指數跌、黃金漲，美股當天不一定跌。

#### 計分格（週一開盤前定好，事後不改）

| 時間（台北） | 檢查點 | 權重 | 往路徑一 | 0 | 往路徑三 |
|---|---|---|---|---|---|
| 12/18 約 11:00 | 日銀政策利率 | ±2 | ≥ 1.75% | 1.50% | 維持 1.25% |
| 12/18 06:00 → 12/19 06:00 | 日銀當天 USD/JPY | ±2 | ≤ −1.0% | −1.0～+1.5% | ≥ +1.5% |

- 判定：累計 ≥ +2 路徑一、≤ −2 路徑三，其餘路徑二。
- 「日銀當天 USD/JPY」＝12/17 美東收盤到 12/18 美東收盤（系統 30 分快照），包含日銀決議、植田記者會（台北約 14:30）、美國盤；干預如果落在這段時間也算。
- 門檻依決議日先例：升息不承諾 −0.27～+1.22%（n=5）；鷹派 −2.17%（2024-07）；日圓急升日 −2.2～−2.7%；鴿派 +0.33～+2.42%（n=7）。
- 美國 PPI、零售、初領只記錄、不計分：系統經濟日曆判本週是「政策確認型數據週」；這兩項公布後 30 分的反應約 CPI 的 1/4～1/3（2026 年 7–11 月，n=9），影響週間漂移，不決定路徑。
- 極端組合：不升息但同一天干預＝−2＋2＝0，判路徑二，資產走法看尾部第 1 條。

#### 尾部

| 尾部 | 觸發線 | 先例走法 |
|---|---|---|
| 干預但不是因為日銀 | USD/JPY 163.2～163.9 | 7/30：日圓 +2.7%、美元指數 −1.0%、NQ +3.4%、VIX −17%（同日 FOMC 反彈＋財報） |
| 套利平倉連鎖（落在 W52） | USD/JPY 一週內跌破 155、ES 與 ZB 20 日相關轉正 | 2024-08：日銀後 3 個交易日，日經 −12.4%、VIX 收 38.6；四個條件要同時存在 |
| 股債同跌 | ES–ZB 20 日相關轉正（12/11 −0.37） | 美債不再替股票避險 |
| 長債賣壓 | 30 年殖利率 > 5.50%（12/11 5.26%） | 期限溢價往上 |
| 恐慌 | VIX 收盤 > 30（12/11 23.25） | 壓力日型態 |
| 去槓桿壓力日 | ES 一天跌 > 1.2% 且黃金也跌 | 12/10 型，套用壓力日區間（待驗證） |
| 中美休兵破局 | 12/14–15 G20 沒有延長 | 關稅風險回到桌面 |
| AI 信用 | HY 利差續擴（28 天 +56bp，12/11） | NQ 單獨走弱，跟日銀無關 |

</details>

<details markdown="block">
<summary>各路徑 × 各資產落點與依據（日銀決議日案例 23 次＋干預日 10 天）</summary>

### 各路徑 × 各資產落點（週收）

每一格＝**本週共同走勢**＋**日銀該路徑的決議日效果**。日銀在週五（12/18），週一到週四的走勢三條路徑都一樣，用「上週大跌之後的下一週」案例；週五的分岔用日銀決議日案例（2024-01～2026-10 共 23 次決議、10 個干預或查價日）。

**週收落點（中心；範圍）**

| 資產 | 上週收 | 一 日圓急升 15% | 二 升息不承諾 75% | 三 不升或更鴿 10% |
|---|---|---|---|---|
| ES | 7,084 | 7,162（+1.1%） | 7,187（+1.45%） | 7,155（+1.0%） |
| NQ | 26,343 | 26,633（+1.1%） | 26,791（+1.7%） | 26,580（+0.9%） |
| ZB | 107.75 | 107.97（+0.2%） | 107.64（−0.1%） | 107.53（−0.2%） |
| 黃金 | 3,753 | 3,785（+0.85%） | 3,759（+0.15%） | 3,729（−0.65%） |
| USD/JPY | 161.37 | 158.87（−1.55%） | 163.39（+1.25%） | 163.90（+1.57%） |
| VIX | 23.25 | 21.3（−8.3%） | 20.0（−14.0%） | 21.2（−8.7%） |

| 資產 | 路徑一範圍 | 路徑二範圍 | 路徑三範圍 |
|---|---|---|---|
| ES | 6,908–7,417 | 6,939–7,435 | 6,906–7,404 |
| NQ | 25,197–28,068 | 25,439–28,142 | 25,236–27,923 |
| ZB | 106.66–109.27 | 106.33–108.96 | 106.00–109.06 |
| 黃金 | 3,619–3,952 | 3,593–3,925 | 3,551–3,907 |
| USD/JPY | 157.58–160.16 | 161.95–164.82 | 162.31–165.50 |
| VIX | 14.2–28.5 | 12.9–27.1 | 14.0–28.4 |

**每格怎麼組成（%）**

| 資產 | 共同走勢 | 日銀：一 | 日銀：二 | 日銀：三 |
|---|---|---|---|---|
| ES | +1.1 | 0 | +0.35 | −0.1 |
| NQ | +1.1 | 0 | +0.6 | −0.2 |
| ZB | 0 | +0.2 | −0.1 | −0.2 |
| 黃金 | −0.35 | +1.2 | +0.5 | −0.3 |
| USD/JPY | +0.65 | −2.2 | +0.6 | +1.3（合計封頂 163.9） |
| VIX | −8.3 | 0 | −5.7 | −0.4 |

- **本週美股的預期是小幅反彈**：上週標普跌 2.9%（前一週 +1.5%，是這段的第一個大跌週），週末 VIX 23.25。案例＝2017 年以來標普單週跌到門檻以下、只取每段大跌的第一週、週末 VIX 18～30 的下一週：

  | 門檻 | n | 標普中位數 | 標普平均 | 那指中位數 | VIX 中位數 |
  |---|---|---|---|---|---|
  | −2% | 33 | +0.81% | +0.58% | +1.12% | −8.3% |
  | −2.5% | 24 | +1.65% | +1.03% | +1.84% | −10.4% |
  | −3% | 16 | +1.10% | +0.71% | +0.62% | −6.9% |

  三個門檻的中位數再取中位數：標普 +1.1%、那指 +1.1%、VIX −8.3%，用作共同走勢。只用 −2.5% 會拿到 +1.65%～+1.9%，剛好是門檻掃描的最高點，所以不單用一個門檻。
- **強度有限**：所有週的下一週基準是平均 +0.26%、勝率 58%。只取每段第一週後，對基準的差：−2% 門檻 t 1.44、−2.5% t 1.21、−3% t 0.49，都沒達到一般顯著門檻；跌 1.5～2% 的週之後沒有反彈（勝率 48%），反彈主要出現在跌 2～4% 的週；2022–23 年空頭段在 −2%、−3% 門檻都是負的，2024–26 年每個門檻都偏多。大跌週後的下一週標準差約 4%（基準 2.4%）、最差 −15.0%（2020-03）。這是落點的中心，不是確定會漲。
- **黃金與日圓的共同走勢**（同一組週：只取每段大跌的第一週、週末 VIX 18～30；黃金用 2017 起的期貨連續近月日線，USD/JPY 用紐約中午匯率）：

  | 門檻 | n | 黃金中位數 | 黃金上漲 | USD/JPY 中位數 | USD/JPY 上漲 |
  |---|---|---|---|---|---|
  | −2% | 33 | −0.13% | 13/33 | +0.67% | 21/33 |
  | −2.5% | 24 | −0.35% | 10/24 | +0.54% | 15/24 |
  | −3% | 16 | −0.35% | 6/16 | +0.65% | 12/16 |

  三個門檻中位數的中位數：黃金 −0.35%、USD/JPY +0.65%。所有週的基準是黃金中位數 +0.33%（上漲 57%）、USD/JPY +0.15%（55%），所以大跌週後黃金比平常弱約 0.7 個百分點、日圓比平常弱約 0.5 個百分點（美元兌日圓偏升），但對基準的 t 值都在 ±1.3 以內，不顯著。日圓三個門檻很一致（+0.54～+0.67%），黃金的平均接近 0（−0.03～+0.30%），弱勢主要在中位數。美債殖利率正負各半，取 0。
- **日銀只分開日圓與黃金**：USD/JPY 三條路徑相差 4.5 圓（週 1σ ±0.63%），黃金相差 1.5 個百分點。美股三條路徑相差不到 0.8 個百分點（ES 週 1σ ±3.45%），因為 23 次決議日裡 18 次標普當天在 ±1% 內；超過的 5 次（2024-04-26、2024-07-31、2024-10-31、2025-03-19、2026-10-30）都有同日美國事件（PCE、FOMC、大型科技財報）。
- **USD/JPY 封頂 163.9**：7/30 財務省在 163.96 出手（¥7.98 兆）。路徑二的 163.39 已經貼近這條線，所以本週走到 163 以上時，干預（路徑一）的機率會升高。
- **範圍**＝中心 ±√（週 1σ² ＋ 同型案例的標準差²），各路徑各自一條，可以重疊；路徑發生時週收約 68% 落在範圍內。
- **會讓美股反彈打折的訊號**（判斷，沒有驗證過的打折幅度）：HY 利差續擴（12/11 前 28 天 +56bp）、風險環境 Risk-Off、ES 與 ZB 20 日相關轉正。

#### 日銀效果怎麼來（每格的依據）

**規則**：同型案例的中位數與「最相似 2 次」的平均各佔一半，再寫明調整。本週最相似的 2 次是 2025-12-19 與 2026-09-18：週五決議、季度結算日、會前定價 ≥ 80%。決議前一週沒有固定的預先布局（6 次升息有 5 次，前一週 USD/JPY 變動不到 0.2%），所以週一到週四的漂移中心取 0。

**路徑二：升息但不承諾**（同型 5 次：2024-03、2025-01、2025-12、2026-06、2026-09）

| 資產 | 同型中位數 | 最相似 2 次 | 取值 | 調整 |
|---|---|---|---|---|
| USD/JPY | +0.65 | +1.22、+0.65 | +0.6 | 加權後 +0.8。打折原因：唯一在 160 以上升息的 2026-06 只 +0.12；財務大臣 12/10–11 說會「果斷」行動 |
| ES（標普） | +0.17 | +0.88、+0.17 | +0.35 | 無 |
| NQ（那指） | +0.26 | +1.31、+0.67 | +0.6 | 無 |
| VIX | −3.6 | −11.6、−4.1 | −5.7 | 無 |
| 黃金 | +0.52（n=3） | +0.52、+0.57 | +0.5 | 無 |
| ZB | +0.26（30 年殖利率 −2bp 換算，n=5） | −0.35、−0.49 | −0.1 | 無 |

**路徑一：日圓急升**（日圓單日升 ≥ 1.9% 的 5 天：2024-07-11 干預、2024-07-31 日銀鷹派、2026-01-26 查價隔日、2026-04-30 干預、2026-07-30 干預）

| 資產 | 5 天中位數 | 取值 | 調整 |
|---|---|---|---|
| USD/JPY | −2.23 | −2.2 | 約 157.8，7/30 從 163.96 一天打到 158.34 |
| 黃金 | +1.49（n=3） | +1.2 | 打折：先例都伴隨美元全面走弱；日銀鷹派那一部分只會讓美元指數跌約 0.3%（日圓權重 13.6%） |
| ES（標普） | +1.02 | 0 | 5 天裡 4 天有同日利多（FOMC、財報、GDP 與 PCE），最乾淨的 2026-01-26 是 +0.50。不把干擾當效果，取 0 |
| NQ（那指） | +0.98 | 0 | 同上；2024-07-11 那天 −2.24 是 CPI 引發的大型科技股輪動 |
| VIX | −7.5 | 0 | 同上，同日利多造成 |
| ZB | +0.14（直接）／+0.26（殖利率換算） | +0.2 | 兩種算法的中間 |

- 路徑一的組成（判斷，見路徑細節）：干預約 3/4、日銀鷹派約 1/4。干預日美元指數跌 0.56～1.0%，黃金漲 1.35～2.06%。
- 2024-08 那種套利平倉連鎖（日經 −12.4%、VIX 盤前 65）需要四個條件同時存在：市場預期美日利差收斂、美國端負面衝擊、日圓空單擁擠、量薄。從日銀到 8/5 用了 3 個交易日。現在 Fed 在升息、利差 3.00 沒收斂；槓桿日圓空單約 2.4 萬口，2024 年 7 月初約 18.4 萬口；美國 11 月非農 −6,000、年底量薄則部分存在。**日銀在週五，連鎖就算發生也會落在下週（W52）**，所以不放進本週週收的中心，列在尾部。

**路徑三：不升息或更鴿**（鴿派 7 次：2024-04、2024-06、2024-09、2024-12、2025-05、2025-06、2025-10）

| 資產 | 同型中位數 | 取值 | 調整 |
|---|---|---|---|
| USD/JPY | +1.35（+0.33～+2.42） | +1.3 | 沒有「定價 ≥ 90% 卻不升」的先例，應該比中位數大；但 163.96 是 7/30 出手的位置，約 163.5 封頂 |
| ES（標普） | −0.09 | −0.1 | 無 |
| NQ（那指） | −0.24 | −0.2 | 無 |
| VIX | −0.4 | −0.4 | 無 |
| 黃金 | −0.25（n=3） | −0.3 | 無 |
| ZB | −0.13（30 年殖利率 +1bp 換算）／−0.53（直接，n=1） | −0.2 | 直接值只有 1 次，權重低 |

#### 案例表（決議日，%；殖利率 bp）

| 決議日 | 類型 | USD/JPY | 標普 | 那指 | VIX | 黃金 | ZB | 10 年 |
|---|---|---|---|---|---|---|---|---|
| 2024-03-19 | 升息不承諾 | +1.07 | +0.56 | +0.26 | −3.6 | — | — | −4 |
| 2024-07-31 | 鷹派升息 | −2.17 | +1.58 | +3.01 | −7.5 | — | — | −6 |
| 2024-12-19 | 鴿派 | +2.42 | −0.09 | −0.47 | −12.8 | — | — | +7 |
| 2025-01-24 | 升息不承諾 | −0.27 | −0.29 | −0.58 | −1.1 | — | — | −2 |
| 2025-05-01 | 鴿派 | +2.00 | +0.63 | +1.10 | −0.4 | −2.86 | — | +8 |
| 2025-10-30 | 鴿派 | +1.49 | −0.99 | −1.47 | −0.1 | +0.38 | −0.53 | +3 |
| 2025-12-19 | 升息不承諾 | +1.22 | +0.88 | +1.31 | −11.6 | +0.52 | −0.35 | +4 |
| 2026-06-16 | 升息不承諾 | +0.12 | −0.57 | −1.89 | +1.3 | +0.06 | +0.56 | −4 |
| 2026-09-18 | 升息不承諾 | +0.65 | +0.17 | +0.67 | −4.1 | +0.57 | −0.49 | +7 |
| 2026-10-30 | 預期維持 | −0.23 | −1.82 | −3.46 | +12.9 | −3.29 | +0.35 | −4 |

- USD/JPY 用紐約中午（隔開美東下午的 FOMC）；標普、那指、VIX、殖利率是 FRED 日線；黃金、ZB 是期貨日線（2025-03 起，跨換月的不計）。
- 23 次的完整表、干預日表、每次的會前定價與同日干擾，收在知識庫「日銀決議日跨資產反應判讀框架」。

</details>

<details markdown="block">
<summary>背景：現況、用到的系統知識、各資產、相關性</summary>

### 現況（12/11 美東收盤）

**上週（W50）結果**：最終路徑二（計分 0）。Fed 12/9 升息 1 碼到 4.00–4.25%（全體一致），點陣圖 2027 年中位數 4.625%；11 月核心 CPI 0.2%（未四捨五入 0.245%）；30 年標售尾差 +1.1bp。

| 資產 | 12/11 收 | 週漲跌 | 本週 1σ |
|---|---|---|---|
| ES | 7,084 | −2.89% | 6,840–7,329 |
| NQ | 26,343 | −2.02% | 25,030–27,656 |
| ZB | 107.75 | +1.41% | 106.52–108.98 |
| 黃金 | 3,753 | −1.64% | 3,588–3,919 |
| USD/JPY | 161.37 | +0.41% | 160.36–162.38 |
| VIX | 23.25 | +7.3% | 16.29–30.21 |

- 財政部收盤殖利率（12/11）：2 年 4.74%、10 年 4.88%、30 年 5.26%。
- 股市的跌幅幾乎都在 12/10（AI 融資疑慮＋美元走強的壓力日，ES −3.19%）；12/11 股、金反彈，美債小漲。
- 市場定價：Fed 1 月再升 1 碼約 70%（Newsquawk 12/11 撰稿時）～80%（12/12 部落格轉載）；CME FedWatch 本次無人值守沒有開瀏覽器，**待補**。
- W50 待補四項（12/11 股市回落原因、Fed 官員談話、臨時撥款是否延長、FedWatch 週收值）仍待補，週間更新補上。部落格轉載（12/12）說週後段 AI 類股大跌、油價下跌緩和通膨疑慮；一手報導待補。

### 主軸：日銀升息後的指引與日圓干預線

- **日銀（12/17–18，決議 12/18）**：路透 12/1–9 調查 70 位經濟學家全部預期升 1 碼到 1.50%，65 人中 47 人預期 2027 年 3 月底前再升一次；隔夜利率交換定價 93%（12/1）；日銀 12/6 已向政府通報要升息（共同社）。路透 12/7 消息：日銀不願連續升息，除非日圓大貶才考慮 1 月或一次 2 碼。10/30 會議 8–1 維持（高田主張升息）。
- **2026 年日銀與 Fed**：日銀 6/16 升到 1.00%、9/18 升到 1.25%；Fed 9/16、12/9 各升 1 碼到 4.00–4.25%。美日利差（Fed 上緣－日銀）年初 3.00、12/9 後又是 3.00，**沒有收斂**；日銀升到 1.50% 後是 2.75。
- **干預線**：2026 年財務省買日圓合計 ¥27.13 兆。4/30 在 160 以上出手（¥6.28 兆），7/30 在 163.96 出手（¥7.98 兆），7/31 美日聯合；1/23 紐約聯準會約 158.5 查價。12/10–11 財務大臣說會「果斷、毫不猶豫」行動。
- **ECB（12/17 台北 21:15）**：主要再融資利率預期 2.65% → 2.90%（存款利率 2.50% → 2.75%）。
- **英國央行（12/17 台北 20:00）**：Bank Rate 預期 4.00% → 4.25%；Newsquawk 寫委員意見接近對半，前一天的英國 CPI（預期 3.7%、前值 3.6%）是關鍵。
- **美國**：PPI（12/15）、零售（12/16）、初領（12/17），都是二級數據；公布後 30 分的反應約 CPI 的 1/4–1/3（見路徑細節）。Fed 主席 Warsh 上週說初領是勞動市場強弱最好的指標。
- **日本 CPI（12/18 台北 07:30）**：核心年增預期 2.6%、前值 2.2%，比日銀決議早約 3.5 小時。
- **12/18 同時是 ES、NQ 季度結算日**（四巫日），日銀決議比美股開盤早 10 小時以上。
- **G20（邁阿密，12/14–15）**：川習會，焦點是 2027/1/10 到期的貿易休兵能不能延長。
- **公債供給**：本週只有短期國庫券標售；下一場中長期是 12/22 的 20 年期（財政部）。

### 用到的系統知識

| 來源 | 重點 | 用在 |
|---|---|---|
| 知識庫：日銀決議日跨資產反應（12/14 建） | 23 次決議＋10 個干預日；決議日效果與決議週差很多 | 各路徑落點中心 |
| 知識庫：日圓干預與套利平倉 | 2024-08 連鎖要四個條件、3 個交易日 | 路徑一不放美股大跌；W52 尾部 |
| 知識庫：買預期賣事實 | 驗證 23 次、否證 1 次 | 路徑二日圓小貶 |
| 日銀 12/18 研究（11/28） | 槓桿日圓空單 2.4 萬口；12 月沒有展望報告 | 連鎖條件、路徑一機率 |
| 系統日線＋FRED | 決議日、干預日反應（2024-01 起） | 落點與門檻 |
| 系統經濟日曆 | 本週判「政策確認型數據週」 | 美國數據不計分 |
| 去槓桿監控（12/11） | 脆弱度中、未進入去槓桿；ES–ZB 20 日相關 −0.27 | 尾部觸發線 |
| 選擇權（12/11 收盤） | 到 12/18：ES ±2.9%、NQ ±4.0%、ZB ±1.3% | 對照落點寬度（實現波動 ES ±3.45% 較寬） |

### 各資產

- **美債**：ZB 107.75，1σ 106.52–108.98。本週沒有中長期標售，利率方向看 PPI、零售與海外央行；30 年殖利率 5.50% 是尾部線。
- **日圓**：USD/JPY 161.37，上週高點 161.73（12/10，30 分快照）；162 是多篇預告稿點名的阻力，1σ 上緣 162.38。日銀升息已定價，日銀以外的日子日圓方向看美債與美元：USD/JPY ≈ −0.18×ZB＋0.40×美元指數（日報酬 %，W50 調整，觀察中）。干預是路徑一的主要來源（見路徑細節）。
- **股**：ES 7,084、NQ 26,343。本週數據對股市的 30 分反應很小（ES 平均 0.10%、NQ 0.17%，n=9），週收主要看 AI 相關消息與 12/18 四巫日。
- **黃金**：3,753。PPI、零售公布後黃金的反應最大（平均 0.32%，n=9），但方向跟「偏冷＝漲」一致的只有 3/6。
- **VIX**：23.25，1σ 16.29–30.21；30 是尾部線。

### 相關性（20 個交易日，至 12/11，系統收盤快照）

| 組合 | 12/11 | 讀法 |
|---|---|---|
| ES–ZB | −0.37 | 負相關：美債仍替股票避險；轉正是尾部訊號 |
| USD/JPY–ZB | −0.52 | 日圓跟著美債方向（ZB 跌、日圓弱） |

### 壓力日

- W50 的 12/10 是去槓桿型壓力日（股、金、日圓同跌，美債漲）。W50 回饋整理的疊加區間（n=3）：ES −1.2～−3.2%、NQ −2.1～−4.1%、ZB +0.4～+0.9%、黃金 −1.5～−4.1%、VIX +10～+27%。
- 本週如果再出現同型壓力日（ES 一天跌 > 1.2% 且黃金也跌），用這組區間對答案，記一次驗證。

</details>

<details markdown="block">
<summary>執行計畫：檢查點、盯盤價位、本週要驗證的調整</summary>

### 檢查點（台北時間）

| 時間 | 事件 | 看什麼 | 動作 |
|---|---|---|---|
| 12/14 07:50 | 日本短觀 | 大型製造業 +26（前值 +24） | 只記錄 |
| 12/14–15 | G20 川習會 | 貿易休兵是否延長 | 破局 → 尾部 |
| 12/15 06:30 | 週間更新 | 週一收盤、短觀、G20 | 更新報價 |
| 12/15 21:30 | 核心 PPI | 共識 0.2%（前值 0.3%） | 只記錄 |
| 12/16 15:00 | 英國 CPI | 3.7%（前值 3.6%） | 只記錄 |
| 12/16 21:30 | 零售扣除汽車 | 共識 −0.1%（前值 0.6%） | 只記錄 |
| 12/17 20:00 | 英國央行 | 升到 4.25%？票數 | 只記錄 |
| 12/17 21:15 | ECB | 升到 2.90%？ | 只記錄 |
| 12/17 21:30 | 初領失業金 | 前值 19.3 萬 | 只記錄 |
| 12/18 07:30 | 日本 CPI | 核心 2.6%（前值 2.2%） | 只記錄 |
| 12/18 約 11:00 | 日銀 | 1.50%？下一步怎麼說 | 計分 ±2 |
| 12/18 06:00→12/19 06:00 | 日銀當天 USD/JPY | ≤ −1.0% 或 ≥ +1.5% | 計分 ±2 |
| 12/18 美股 | 四巫日 | 收盤前的波動 | 只記錄 |
| 12/19 06:30 | 週收回填 | 兩欄落點、1σ、調整驗證 | 回填 |

- 事件當天的讀法等美東 17:00 收盤後再定；盤中只記過程。
- 事件窗口＝日銀：12/17 美東收盤到 12/18 美東收盤（同計分格）；美國數據只記公布前後 1 小時的變動，不計分。

### 盯盤價位

| 資產 | 12/11 收 | 價位 | 意義 |
|---|---|---|---|
| USD/JPY | 161.37 | 163.5～164.0 | 7/30 干預位置；路徑三上緣 |
| USD/JPY | 161.37 | 163.39 | 路徑二中心 |
| USD/JPY | 161.37 | 158.87 | 路徑一中心 |
| USD/JPY | 161.37 | 155 | 一週內跌破＝套利平倉連鎖訊號 |
| USD/JPY | 161.37 | 162.38 | 週 1σ 上緣 |
| ZB | 107.75 | 106.52／108.98 | 週 1σ |
| 30 年殖利率 | 5.26% | 5.50% | 尾部線 |
| ES | 7,084 | 7,155～7,187 | 三條路徑中心（小幅反彈） |
| ES | 7,084 | 6,840／7,329 | 週 1σ |
| 黃金 | 3,753 | 3,785／3,759／3,729 | 路徑一／二／三中心 |
| 黃金 | 3,753 | 3,588／3,919 | 週 1σ |
| VIX | 23.25 | 30 | 尾部線 |

### 本週要驗證的調整

| 調整 | 目前 | 本週怎麼驗 |
|---|---|---|
| 落點分兩欄記 | 觀察 1/1 | 事件窗口與週收各記一次 |
| 壓力日疊加區間 | 待驗證 0 次 | 遇到同型壓力日才記 |
| 黃金另看壓力日 | 待驗證 0 次 | 同上 |
| 日圓換算加美元指數 | 觀察 1/1 | 週收比兩項式與只用 ZB 的誤差 |

- 採用門檻：同一項驗證 ≥ 3 次且成立 ≥ 2/3 採用；≥ 3 次且成立 ≤ 1/3 否決；其餘繼續觀察。

</details>

<details markdown="block">
<summary>資料來源與方法</summary>

### 資料來源與方法

- **價格**：個人交易系統的行情快照（美東 17:00 收盤；盤中每 30 分）。上週收＝12/11 美東 17:00。
- **1σ**：近 20 個交易日日對數報酬的標準差 × √5（一週）。
- **相關性**：系統每日美東 17:00 快照的日報酬，20 個交易日，至 12/11（W50 週末回填）。
- **公布反應**：系統 1 分 K，公布前一根到公布後 30 分；PPI、零售 2026 年 7–11 月共 9 次，CPI 6 次當對照。USD/JPY、VIX 用 30 分快照（公布前後 1 小時，10/15、11/13、11/17，n=3）。
- **偏差與 σ**：系統經濟日曆的預期與實際（核心 PPI 12 次、零售扣除汽車 11 次、初領 26 週），均方根當 σ。
- **日程（官方）**：[BLS PPI 發布日程](https://www.bls.gov/schedule/news_release/ppi.htm)（11 月 PPI 12/15 08:30 美東）、[Census 零售發布日程](https://www.census.gov/retail/release_schedule.html)（11 月 12/16 08:30 美東）、[TreasuryDirect 即將標售](https://www.treasurydirect.gov/auctions/upcoming/)（12/14–12/18 只有國庫券；20 年期 12/22）。
- **預期值與央行**：investingLive〈[下週焦點：零售與三家央行](https://investinglive.com/news/what-s-on-tap-next-week-us-retail-sales-and-three-big-central-bank-decisions/)〉（12/11）、[Newsquawk 本週焦點 12/14–18](https://www.newsquawk.com/headlines/week-in-focus---14-18th-dec-2026-highlights-include-ecb-boe-boj-us-ppi-us-retail-sales-china-activity-data-and-japanese-inflation)（12/11）、[FXBrokerTrust 預告](https://www.fxbrokertrust.com/insights/market-preview-dec-1418-us-retail-sales-and-three-central-bank-decisions)（12/12）、[MQL5 週報](https://www.mql5.com/en/blogs/post/784351)（12/12，第三方轉載，只用來補短觀、日本 CPI 時間與 USD/JPY 價位）、[investingLive：70 位經濟學家全數預期日銀升息](https://investinglive.com/central-banks/all-70-economists-expect-a-boj-hike-this-month-but-dovish-board-picks-could-slow-2027)、[FXStreet：路透日銀調查](https://www.fxstreet.com/news/boj-to-raise-rates-by-a-quarter-point-in-december-reuters-poll-202612092334)。
- **公開日曆**：週日早上執行時，公開經濟日曆還是上一週的檔，系統日曆本週只有一筆（已移除的 20 年標售），所以日程以官方與上面幾篇有日期的預告稿為準。
- **待補**：CME FedWatch（無人值守不開瀏覽器）、初領失業金共識、零售控制組共識、中國 11 月數據預期、日銀決議的確切時間、美國工業生產／費城聯準會／PMI 初值的預期。週間更新補。
- **日銀決議日案例**：2024-01～2026-10 共 23 次決議（日銀官方聲明，含投票與公布時間）＋10 個干預或查價日（財務省月報、季報；紐約聯準會查價見 Reuters 2026-01-23）。反應＝前一交易日收→決議日收：USD/JPY 用 FRED 紐約中午匯率，標普、那指、VIX、10 年與 30 年殖利率用 FRED 日線，黃金、ZB、美元指數用期貨日線（2025-03 起，區間內換月的不計）。類型依會前定價、決議與市場事後讀法分四類；會前定價與語氣多為有日期的二手報導（路透、彭博、CNBC、FXStreet、NRI）。
- **落點規則**：中心＝同型案例中位數與最相似 2 次各半，再寫明調整；寬度＝√（週 1σ² ＋ 同型案例標準差²），每條路徑一條帶、可重疊。
- **共同走勢（週一到週四）**：FRED 標普、那指、VIX 日線（2017-01～2026-12-03；上週 W50 用系統 ES 與 VIX 快照）。條件＝標普單週跌 ≥ 2%／2.5%／3%，只取每段大跌的第一週、週末 VIX 18～30，下一週報酬取中位數，三個門檻再取中位數；同時算所有週的基準（n=516）與對基準的 t 值。黃金用 Yahoo Finance 的 COMEX 期貨連續近月日線（2017 起；換月日有幾天的價差，所以同時跟所有週的基準比）、USD/JPY 用 FRED DEXJPUS 紐約中午匯率（2017 起），條件與標普相同；ZB 只有系統期貨日線（2025 起，n≤4），取 0。
- **2026 年 Fed 與日銀利率**：聯準會各次聲明（1/28、3/18、4/29、6/17、7/29、9/16、10/28、12/9）；日銀 2026 年會議日程（8 次，12/17–18）。
- **限制**：PPI、零售的反應樣本 9 次、方向一致的只有一部分；日銀決議日案例多半有同日美國事件干擾（FOMC、PCE、財報），每類 n=3～7；30 分快照從 2026-09-29 才有，決議日只能用日線；「定價 ≥ 90% 卻不升」沒有先例。

</details>

<details markdown="block">
<summary>12/16 重新起算：剩 3 天共同走勢案例、新落點、初版哪裡錯</summary>

### 12/16 落點從 12/15 收盤重新起算

**為什麼重新起算**：日銀在 12/18，事件還沒發生，但起點明顯移動。12/15 美東收盤 ES 6,967，對上週收（3 月合約換算）−2.5%，約週 1σ 的 0.74 倍，已經低於初版三條落點帶的下緣（6,968／7,002／6,970）。初版的「大跌週後小幅反彈」前兩天反向（ES +1.1% 預期 → 實際 −2.5%），照初版帶記週收只會量到前兩天的落差，量不到日銀的判讀。所以照規則平移：日銀幅度沿用初版，週一～二已發生的部分換成實際，剩下 3 天的共同走勢重新找案例。初版落點帶留在圖的左欄，週六兩欄都記分。

**新落點（中心；範圍；% 對 12/15 收）**

| 資產 | 12/15 收 | 一 日圓急升 15% | 二 升息不承諾 75% | 三 不升或更鴿 10% |
|---|---|---|---|---|
| ES | 6,967 | 6,960（−0.1%）<br>6,761–7,158 | 6,984（+0.25%）<br>6,794–7,175 | 6,953（−0.2%）<br>6,761–7,145 |
| NQ | 26,070 | 26,123（+0.2%）<br>24,978–27,268 | 26,279（+0.8%）<br>25,240–27,318 | 26,070（0）<br>25,039–27,102 |
| ZB | 108.28 | 108.50（+0.2%）<br>107.35–109.65 | 108.17（−0.1%）<br>107.00–109.34 | 108.06（−0.2%）<br>106.66–109.47 |
| 黃金 | 3,727 | 3,758（+0.84%）<br>3,629–3,888 | 3,732（+0.14%）<br>3,603–3,862 | 3,702（−0.66%）<br>3,559–3,846 |
| USD/JPY | 161.84 | 158.81（−1.87%）<br>157.69–159.93 | 163.34（+0.93%）<br>162.06–164.62 | 163.90（封頂）<br>162.43–165.37 |
| VIX | 25.40 | 23.77（−6.4%）<br>17.9–29.7 | 22.33（−12.1%）<br>16.6–28.1 | 23.67（−6.8%）<br>17.7–29.6 |

- 中心＝剩 3 天共同走勢＋日銀該路徑的決議日效果（幅度沿用初版，見「各路徑 × 各資產落點」）。USD/JPY 路徑三照初版封頂 163.9（7/30 干預價位）。
- 範圍＝中心 ±√（剩 3 天實現波動² ＋ 日銀案例離散²）。剩 3 天實現波動＝20 日日報酬 σ × √3：ES 2.67%、NQ 3.80%、ZB 0.98%、黃金 3.46%、USD/JPY 0.48%、VIX 22.0%。
- 對照選擇權（12/15 美東收盤前後的週五到期價平）：ES 週選 28.5% → 到期前 ±2.6%；NQ 12 月季選 34.4% → 週五開盤結算前 ±3.0%；ZB 10.9% → ±0.99%。ES、ZB 跟實現波動接近，NQ 隱含低於實現。

**剩 3 天的共同走勢怎麼來**

案例＝2016-06 以來每個週二收盤，標普「前 7 個交易日」（上上週五收 → 週二收）跌幅到門檻以下、週二 VIX 20～32，去連續（前一週的週二也符合就跳過），看週二收 → 週五收（Yahoo 日線；黃金、美債用連續近月）。本週的狀態（Yahoo 標普現貨收盤）：12/4 收 7,297 → 12/11 收 7,066（上週 −3.2%）→ 12/15 收 6,893（週一～二再跌 2.4%），前 7 日合計 −5.5%，三個門檻都符合；12/15 VIX 25.40。初版寫上週標普 −2.9%，用同一組現貨收盤算是 −3.2%，初版案例的門檻判定不受影響（−2%、−2.5% 都成立，−3% 也成立）。

| 門檻 | n | 標普中位（平均） | 那指中位 | VIX 中位 | 黃金中位 | USD/JPY 中位 | 美債中位 |
|---|---|---|---|---|---|---|---|
| ≤ −3% | 17 | −0.07%（−0.19） | +0.17% | −6.4% | −0.39% | +0.17% | −0.02% |
| ≤ −4% | 13 | +0.27%（−0.54） | +0.17% | −9.7% | −0.36% | +0.33% | −0.02% |
| ≤ −5% | 9 | −0.35%（−1.13） | +0.01% | −4.3% | −0.36% | +0.48% | +0.19% |
| 所有週二 | 544 | +0.32%（+0.10） | +0.37% | −3.0% | +0.08% | +0.07% | −0.04% |

- 三個門檻中位數的中位數：標普 −0.07%（取 −0.1%）、那指 +0.17%（取 +0.2%）、VIX −6.4%、黃金 −0.36%、USD/JPY +0.33%、美債 −0.02%（取 0）。
- 強度：對所有週二的基準，t 值大多在 ±1.4 內；只有 −5% 門檻的標普平均（t −2.1）與黃金平均（t −2.2）偏弱，但中位數接近 0、n=9。標普上漲 8/17、7/13、4/9，**沒有反彈的優勢**；VIX 下跌比較一致（上漲只有 4/17、2/13、2/9）。標準差：標普約 2.3%、黃金約 1.9%，跟剩 3 天實現波動同一級，所以範圍不另外加寬。
- ≤ −3% 門檻的案例日期（週二→週五標普）：2018-02-06（−2.8）、2018-03-27（+1.1）、2018-10-30（+1.5）、2018-11-20（−0.4）、2018-12-11（−1.4）、2019-08-06（+1.3）、2020-02-25（−5.6）、2020-09-08（+0.3）、2022-01-25（+1.7）、2022-04-12（−0.1）、2022-06-21（+3.9）、2022-08-23（−1.7）、2022-09-20（−4.2）、2023-03-14（−0.1）、2024-08-06（+2.0）、2025-03-04（−0.1）、2026-11-24（+1.3）。同週干擾沒有逐筆標註（2020-02-25 是疫情擴散、2022-09-20 那週有 FOMC），所以只用中位數。
- 參考（不進中心）：初版案例組（上週跌 ≥ 2%／2.5%／3%、每段第一週、週末 VIX 18～30）裡「週一～二再跌 ≥ 1%」的週只有 4／4／3 次（2022-04、2022-06、2022-08、2024-08、2025-03），週二→週五標普中位 −0.18／−1.29／−1.55%、黃金 +1.4／+1.2／+1.2%，樣本太小，只列不用。

**初版哪裡錯（判斷）**

- 初版的共同走勢用「大跌週後的下一週」案例（標普 +1.1%），案例本身對基準 t 最高 1.44、不顯著，而且初版自己列了三個打折訊號：HY 利差續擴、風險環境 Risk-Off、ES 與 ZB 20 日相關轉正。發布時 HY 利差 28 天已擴大 +56bp（12/11），12/15 風險環境轉 Risk-Off（指數 22.95），ES–ZB 20 日相關仍是 −0.28。兩個訊號已出現，中心卻沒有打折。
- 調整 W51-1（待驗證）：發布時 HY 利差 28 天擴大 ≥ 50bp 或風險環境 Risk-Off，大跌週後的反彈不套用（共同走勢取 0）。驗證：W51 週收看 ES 對上週收的漲跌離 +1.1% 還是 0 近；之後每次用到大跌週後案例都記下兩個訊號的狀態與實際下一週走勢，照帳本門檻採用或否決。

</details>

> 本文是個人研究與追蹤紀錄，不構成任何投資建議。
{: .prompt-warning }

<script>
(function(){function o(){var h=decodeURIComponent(location.hash.slice(1));if(!h)return;var t=document.getElementById(h);if(!t)return;
var d=t.closest('details');while(d){d.open=true;d=d.parentElement?d.parentElement.closest('details'):null;}t.scrollIntoView();}
window.addEventListener('hashchange',o);document.addEventListener('DOMContentLoaded',o);})();
</script>
