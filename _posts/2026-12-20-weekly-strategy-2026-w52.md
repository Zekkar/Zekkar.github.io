---
title: "每週策略 2026-W52：聖誕週延續反彈，分岔看 PCE 與長端利率"
date: 2026-12-20 05:28:00 +0800
last_modified_at: 2026-12-26 06:40:06 +0800
categories: [每週策略]
tags: [每週策略, 聖誕週, PCE, 美債, 美股, VIX]
description: "12/21–12/24（四天、週四提早收）：上週標普期貨 4 天漲 5.8% 後，同狀態歷史窗口與聖誕週案例都偏續漲；三劇本 15／68／17，分岔看 12/23 核心 PCE 與 30 年殖利率。落點：ES 劇本二 7,384～7,495、劇本三 7,176～7,338；ZB 劇本一 104.93～106.34、劇本三 106.89～108.34。"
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

<div class="wsx"><div class="status"><div class="st-v"><span class="wk">劇本判定</span><span class="verdict v2">劇本二：聖誕行情延續</span></div><div class="st-m"><span class="wk">判定規則（週收對 上週收）</span><span class="jd">週四 12/24 美東 17:00 對 12/18 美東 17:00：ES 漲（含持平）→ 二；ES 跌且 ZB 跌 → 一；ES 跌且 ZB 漲（含持平）→ 三</span></div><div class="st-t"><span class="wk">報價</span><span class="big">12/25 06:00（週收）</span><span class="wk">本週結束；待補項已於 12/26 補記（東京 12 月核心 CPI 3.1%、日銀 10 月紀要 8–1 維持），FedWatch 等少數仍待補、不影響判定；下週見 W53（12/28–12/31，12/27 05:00 產）</span></div></div><ul class="lines"><li>劇本二（聖誕行情延續）成立：週收對 12/18 收 ES +1.68%、ZB −0.70%；方向對，ES 貼著劇本二帶上緣（中心 +0.94%），落點 5/6 命中。</li><li>初版機率 15／68／17 的分數 0.154（全猜 1/3＝0.667）；每日權重 68 → 91 → 82 → 97 → 99，一路指向劇本二。</li><li>沒預期到的：NQ 落後 ES 1.1 個百分點（晶片出口管制）、VIX 週 −14.8% 遠超疊加後中心 −5.9%；日圓兩項式（W50-4）累計 1/3 否決。</li></ul><div class="lt-w"><table class="lt sc"><thead><tr><th>劇本</th><th>機制</th><th>判定（週收對 上週收）</th><th>機率 起點→最新</th><th>每天看</th></tr></thead><tbody><tr><th class="z1t">① 利率上行壓股</th><td class="mech">核心 PCE 偏熱＋20 年標售疲弱 → 1 月升息定價（約 84%）再往上、30 年殖利率突破 5.40% → 估值壓縮，股債同跌</td><td>ES 跌、ZB 也跌</td><td>15% → <b>1%</b></td><td class="mech">30 年殖利率 5.40%／5.50%、ZB；20 年標售（12/23 02:00）；核心 PCE（12/23 21:30）</td></tr><tr><th class="z2t">② 聖誕行情延續</th><td class="mech">上週 VIX 由 25 降到 17、AI 疑慮反轉＋季度結算後部位歸零 → 假期前避險了結、波動賣方回場 → 股市小漲、VIX 續降</td><td>ES 收在上週收之上（含持平）</td><td>68% → <b>99%</b></td><td class="mech">VIX 守在 17.4 以下、NQ 不落後 ES、HY 利差續收窄、信心指數（12/22 23:00）</td></tr><tr><th class="z3t">③ 反彈回吐、避險回流</th><td class="mech">上週 4 天漲 5.8%（3 天各漲逾 1%）太快＋AI 融資疑慮再起或數據轉弱 → 漲幅回吐、資金回到公債 → 股跌債漲</td><td>ES 跌、ZB 漲</td><td>17% → <b>0%</b></td><td class="mech">ES 跌破 12/17 收 7,253、NQ 落後、ZB 回到 107 以上、VIX 回到 20 以上、黃金與美債一起漲</td></tr></tbody></table></div><p class="lt-n">分岔檢查（中心差 ≥ 0.5 個 4 日 1σ 才算分得開，每對至少 2 項）：一對二 3 項（ES、NQ、USD/JPY）、一對三 2 項（ZB、USD/JPY）、二對三 5 項（ES、NQ、ZB、USD/JPY、VIX）——通過</p><div class="tk-w"><div class="tk-hd"><b>劇本對照（對 上週收）</b><span class="wk">每天美東收盤後記一次，最新在上；漲跌都對 上週收</span></div><div class="tk" style="--lc:var(--p2)"><div class="tk-top"><span class="tk-d">12/24 週四收盤</span><span class="wk">台北 12/25 06:00・已過 100%</span><span class="tk-lean z2t">像 ② 聖誕行情延續</span></div><div class="tk-wt"><div class="tk-bar"><i class="b1" style="width:1%"></i><i class="b2" style="width:99%"></i><i class="b3" style="width:0%"></i></div><span class="tk-wl">權重 <b class="z1t">一 1%</b>／<b class="z2t">二 99%</b>／<b class="z3t">三 0%</b></span></div><div class="tk-mv"><div><span class="wk">ES</span><b>+1.68%</b></div><div><span class="wk">NQ</span><b>+0.57%</b></div><div><span class="wk">ZB</span><b>−0.70%</b></div><div><span class="wk">GC</span><b>−0.77%</b></div><div><span class="wk">USD/JPY</span><b>+0.10%</b></div><div><span class="wk">VIX</span><b>−14.78%</b></div></div><ul class="tk-n"><li><b>週收判劇本二</b>：ES 對起點 +1.68%（週四提早收 +0.54%）、VIX 14.82（週 −14.8%）、HY 利差 28 天 −15bp、標普約九成成分股上漲</li><li><b>機制部分不符</b>：NQ +0.57% 落後 ES 1.1 個百分點（週四跌幅前段多是半導體，報導寫仍擔心對中國的 AI 晶片出口限制），漲勢靠類股輪動</li><li>劇本一的驅動部分出現（30 年 5.43%、週 +6bp，ZB −0.70%）但沒壓股</li><li>劇本三沒出現（ES 收盤最低 7,390 沒跌破 7,370、VIX 收盤最高 17.35）</li></ul></div><div class="tk" style="--lc:var(--p2)"><div class="tk-top"><span class="tk-d">12/23 週三收盤</span><span class="wk">台北 12/24 06:00・已過 77%</span><span class="tk-lean z2t">像 ② 聖誕行情延續</span></div><div class="tk-wt"><div class="tk-bar"><i class="b1" style="width:3%"></i><i class="b2" style="width:97%"></i><i class="b3" style="width:0%"></i></div><span class="tk-wl">權重 <b class="z1t">一 3%</b>／<b class="z2t">二 97%</b>／<b class="z3t">三 0%</b></span></div><div class="tk-mv"><div><span class="wk">ES</span><b>+1.13%</b></div><div><span class="wk">NQ</span><b>+0.29%</b></div><div><span class="wk">ZB</span><b>−0.53%</b></div><div><span class="wk">GC</span><b>−0.98%</b></div><div><span class="wk">USD/JPY</span><b>−0.04%</b></div><div><span class="wk">VIX</span><b>−9.83%</b></div></div><ul class="tk-n"><li><b>支持二</b>：ES 當天 +0.87%（對起點 +1.13%）、VIX 15.68（當天 −9.6%）、NQ 當天 +1.15% 贏過 ES（輝達 +4.4%、AI 股反彈）、標普上漲家數約為下跌的 4 倍</li><li>油價 −3.8%、美中休兵延長是劇本二沒寫到的助力</li><li><b>劇本一的驅動沒出現</b>：核心 PCE 月增 0.2% 符合預期，30 年殖利率只升 1bp</li><li><b>劇本三</b>：成長數據轉弱（耐久財 −1.6%、新屋銷售 56.2 萬、GDPNow 0.8%）但傳導沒出現，ZB 當天持平、VIX 大降（新增 W52-3）</li></ul></div><div class="tk" style="--lc:var(--p2)"><div class="tk-top"><span class="tk-d">12/22 週二收盤</span><span class="wk">台北 12/23 06:00・已過 52%</span><span class="tk-lean z2t">像 ② 聖誕行情延續</span></div><div class="tk-wt"><div class="tk-bar"><i class="b1" style="width:17%"></i><i class="b2" style="width:82%"></i><i class="b3" style="width:1%"></i></div><span class="tk-wl">權重 <b class="z1t">一 17%</b>／<b class="z2t">二 82%</b>／<b class="z3t">三 1%</b></span></div><div class="tk-mv"><div><span class="wk">ES</span><b>+0.26%</b></div><div><span class="wk">NQ</span><b>−0.85%</b></div><div><span class="wk">ZB</span><b>−0.53%</b></div><div><span class="wk">GC</span><b>−1.64%</b></div><div><span class="wk">USD/JPY</span><b>−0.07%</b></div><div><span class="wk">VIX</span><b>−0.23%</b></div></div><ul class="tk-n"><li><b>仍判二但轉弱</b>：ES 對起點 +0.26%（當天 −0.37%，盤中最低 7,350 曾跌破起點 7,370）</li><li>NQ 當天 −1.07%（資訊科技 −2.19%：國會通過晶片出口管制、標普調降輝達評級）跌出劇本二帶</li><li>VIX 17.35 貼著 17.4 線。劇本一價格像、驅動不像：ES、ZB 同跌、30 年守在 5.40% 上、原油 +3.2%（沙烏地能源設施遇襲），但 20 年標售強（交易商 6.3%）</li><li>劇本三只有 AI 疑慮的驅動，買債避險、VIX&gt;20、黃金漲都沒出現。消費者信心 92.2 遠低於預期，公布後 30 分 ES +0.20%、ZB −0.06%，沒當成長恐慌</li></ul></div><div class="tk" style="--lc:var(--p2)"><div class="tk-top"><span class="tk-d">12/21 週一收盤</span><span class="wk">台北 12/22 06:00・已過 27%</span><span class="tk-lean z2t">像 ② 聖誕行情延續</span></div><div class="tk-wt"><div class="tk-bar"><i class="b1" style="width:7%"></i><i class="b2" style="width:91%"></i><i class="b3" style="width:1%"></i></div><span class="tk-wl">權重 <b class="z1t">一 7%</b>／<b class="z2t">二 91%</b>／<b class="z3t">三 1%</b></span></div><div class="tk-mv"><div><span class="wk">ES</span><b>+0.64%</b></div><div><span class="wk">NQ</span><b>+0.22%</b></div><div><span class="wk">ZB</span><b>−0.35%</b></div><div><span class="wk">GC</span><b>−1.08%</b></div><div><span class="wk">USD/JPY</span><b>−0.12%</b></div><div><span class="wk">VIX</span><b>−2.24%</b></div></div><ul class="tk-n"><li><b>支持二</b>：ES +0.64%、VIX 17.00 守在 17.4 下、11 個類股 10 個上漲</li><li><b>機制部分不符</b>：NQ +0.22% 落後 ES（晶片出口管制法案，半導體設備股跌 3～4%），漲勢靠類股輪動、不是 AI 帶頭</li><li>劇本一的驅動出現（30 年 5.41% 過 5.40% 線、10 年回到 5% 上），股市沒跟跌（ES–ZB 20 日相關 −0.63）</li><li>劇本三只有「NQ 落後」一項，其餘反向（ZB 跌、VIX 降、黃金跌）</li></ul></div></div><div class="lt-w"><table class="lt"><thead><tr><th>週收落點預期</th><th class="z1t">① 利率上行壓股 15%</th><th class="z2t">② 聖誕行情延續 68%</th><th class="z3t">③ 反彈回吐、避險回流 17%</th></tr></thead><tbody><tr><th>ES 標普期貨<br><span class="lt-r">上週收 7,370</span></th><td><b>7,320</b> <span class="lt-p">-0.7%</span><br><span class="lt-r">7,259–7,380</span></td><td><b>7,439</b> <span class="lt-p">+0.9%</span><br><span class="lt-r">7,384–7,495</span></td><td><b>7,257</b> <span class="lt-p">-1.5%</span><br><span class="lt-r">7,176–7,338</span></td></tr><tr><th>NQ 那指期貨<br><span class="lt-r">上週收 28,112</span></th><td><b>27,796</b> <span class="lt-p">-1.1%</span><br><span class="lt-r">27,433–28,159</span></td><td><b>28,444</b> <span class="lt-p">+1.2%</span><br><span class="lt-r">28,113–28,775</span></td><td><b>27,778</b> <span class="lt-p">-1.2%</span><br><span class="lt-r">27,324–28,232</span></td></tr><tr><th>ZB 30 年美債<br><span class="lt-r">上週收 106.47</span></th><td><b>105.64</b> <span class="lt-p">-0.8%</span><br><span class="lt-r">104.93–106.34</span></td><td><b>106.11</b> <span class="lt-p">-0.3%</span><br><span class="lt-r">105.04–107.19</span></td><td><b>107.62</b> <span class="lt-p">+1.1%</span><br><span class="lt-r">106.89–108.34</span></td></tr><tr><th>GC 黃金<br><span class="lt-r">上週收 3,675</span></th><td><b>3,689</b> <span class="lt-p">+0.4%</span><br><span class="lt-r">3,603–3,775</span></td><td><b>3,687</b> <span class="lt-p">+0.3%</span><br><span class="lt-r">3,615–3,759</span></td><td><b>3,703</b> <span class="lt-p">+0.8%</span><br><span class="lt-r">3,641–3,765</span></td></tr><tr><th>USD/JPY<br><span class="lt-r">上週收 161.78</span></th><td><b>162.45</b> <span class="lt-p">+0.4%</span><br><span class="lt-r">160.84–164.06</span></td><td><b>161.90</b> <span class="lt-p">+0.1%</span><br><span class="lt-r">159.81–163.98</span></td><td><b>160.52</b> <span class="lt-p">-0.8%</span><br><span class="lt-r">158.60–162.43</span></td></tr><tr><th>VIX<br><span class="lt-r">上週收 17.39</span></th><td><b>17.34</b> <span class="lt-p">-0.3%</span><br><span class="lt-r">15.76–18.91</span></td><td><b>16.36</b> <span class="lt-p">-5.9%</span><br><span class="lt-r">15.07–17.64</span></td><td><b>19.33</b> <span class="lt-p">+11.2%</span><br><span class="lt-r">17.40–21.26</span></td></tr></tbody></table></div><p class="lt-n">12/20 初版：中心＝同狀態的歷史 4 日窗口（2005 起、VIX 14～22、前 5 日標普漲 ≥2／2.5／3%、股債 60 日相關為負，去重疊 n=131／98／64）裡該劇本的中位數再取中位數；VIX 劇本二另加聖誕週疊加 −3.0 個百分點（聖誕週起點 VIX&lt;18 的劇本二 n=8 中位數 −5.9%）。範圍＝中心 ± 該劇本窗口的標準差（約 68%）。PCE 等數據不另疊加（系統公布後 30 分反應 n=5 都在 ±0.3% 內）。依據見細節「落點與案例」。</p><div class="panels"><div class="pc"><div class="pc-h"><span class="pc-name">ES 標普期貨</span><span><span class="pc-px">7,494</span> <span class="pc-chg">+1.68%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="ES 標普期貨本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="64.0" width="216.0" height="41.7"/><rect class="z2 tint" x="6.0" y="24.1" width="216.0" height="38.5"/><rect class="z3 tint" x="6.0" y="78.3" width="216.0" height="56.1"/><line class="prev" x1="6.0" y1="67.3" x2="222.0" y2="67.3"/><text class="lab" x="8.0" y="64.3">上週收</text><line class="ev" x1="79.8" y1="14.0" x2="79.8" y2="140.0"/><text class="lab" x="77.8" y="11.0" text-anchor="end">信心</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">PCE</text><line class="ev" x1="171.6" y1="14.0" x2="171.6" y2="140.0"/><text class="lab" x="173.6" y="11.0" text-anchor="start">提早收</text><path class="pl" pathLength="1" d="M6.0,67.3 L29.4,55.0 L30.3,55.9 L31.2,52.8 L32.1,55.2 L33.0,54.0 L33.9,52.7 L34.8,54.6 L35.7,51.4 L36.6,56.5 L38.4,47.8 L39.3,54.2 L40.2,59.0 L41.1,62.3 L42.0,53.5 L42.9,55.6 L43.8,54.3 L45.6,55.2 L47.4,52.0 L48.3,50.3 L49.2,51.0 L72.6,60.6 L73.5,59.7 L74.4,61.0 L75.3,61.4 L76.2,64.1 L77.1,66.6 L78.0,65.3 L78.9,61.7 L79.8,66.7 L80.7,63.8 L81.6,64.3 L82.5,69.9 L83.4,68.6 L84.3,74.2 L85.2,71.4 L86.1,69.8 L87.0,62.8 L87.9,66.3 L88.8,65.8 L89.7,67.5 L90.6,63.2 L91.5,62.0 L92.4,60.6 L115.8,58.9 L116.7,59.0 L117.6,59.1 L118.5,57.8 L119.4,58.1 L120.3,58.7 L121.2,62.2 L122.1,63.5 L123.0,54.0 L123.9,62.8 L124.8,59.4 L125.7,60.1 L126.6,58.7 L127.5,57.2 L128.4,51.5 L129.3,51.2 L130.2,47.4 L131.1,48.9 L132.0,48.4 L132.9,46.8 L133.8,44.8 L134.7,41.1 L135.6,38.4 L159.0,36.7 L159.9,36.5 L160.8,35.4 L161.7,36.5 L162.6,36.8 L163.5,35.6 L164.4,35.2 L165.3,34.2 L166.2,29.8 L167.1,25.9 L168.0,24.6 L168.9,24.3 L169.8,26.3 L170.7,23.5 L171.6,26.8 L172.5,24.3 L173.4,24.3 L174.3,24.3 L175.2,24.3 L176.1,24.3 L177.0,24.3 L177.9,24.3 L178.8,24.3"/><rect class="zo" x="226.0" y="64.0" width="5.3" height="41.7"/><rect class="zo" x="231.3" y="24.1" width="5.3" height="38.5"/><rect class="zo" x="236.7" y="78.3" width="5.3" height="56.1"/><rect class="z1 zn" x="226.0" y="64.0" width="5.3" height="41.7" style="--dy:0.0px;--sy:1.000"/><rect class="z2 zn" x="231.3" y="24.1" width="5.3" height="38.5" style="--dy:0.0px;--sy:1.000"/><rect class="z3 zn" x="236.7" y="78.3" width="5.3" height="56.1" style="--dy:0.0px;--sy:1.000"/><text class="zl z2t" x="246" y="46.8">②</text><text class="zl z1t" x="246" y="88.3">①</text><text class="zl z3t" x="246" y="109.9">③</text><circle class="ring" cx="178.8" cy="24.3" r="3.5"/><circle class="dot" cx="178.8" cy="24.3" r="3.5"/></svg><p class="pc-cap"><i class="sw z2"></i>週收落在：<b>路徑二</b></p></div><div class="pc"><div class="pc-h"><span class="pc-name">NQ 那指期貨</span><span><span class="pc-px">28,272</span> <span class="pc-chg">+0.57%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="NQ 那指期貨本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="70.6" width="216.0" height="55.5"/><rect class="z2 tint" x="6.0" y="23.5" width="216.0" height="50.6"/><rect class="z3 tint" x="6.0" y="65.0" width="216.0" height="69.4"/><line class="prev" x1="6.0" y1="74.3" x2="222.0" y2="74.3"/><text class="lab" x="8.0" y="71.3">上週收</text><line class="ev" x1="79.8" y1="14.0" x2="79.8" y2="140.0"/><text class="lab" x="77.8" y="11.0" text-anchor="end">信心</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">PCE</text><line class="ev" x1="171.6" y1="14.0" x2="171.6" y2="140.0"/><text class="lab" x="173.6" y="11.0" text-anchor="start">提早收</text><path class="pl" pathLength="1" d="M6.0,74.3 L29.4,60.0 L30.3,62.4 L31.2,59.8 L32.1,66.1 L33.0,65.2 L33.9,65.0 L34.8,67.7 L35.7,62.8 L36.6,77.9 L38.4,72.7 L39.3,79.1 L40.2,80.0 L41.1,81.7 L42.0,72.6 L42.9,75.0 L43.8,73.6 L45.6,75.1 L47.4,74.5 L48.3,68.9 L49.2,69.5 L72.6,93.6 L73.5,92.5 L74.4,95.0 L75.3,96.0 L76.2,99.3 L77.1,102.5 L78.0,99.7 L78.9,93.2 L79.8,103.7 L80.7,98.6 L81.6,99.5 L82.5,108.5 L83.4,105.3 L84.3,112.0 L85.2,109.1 L86.1,107.7 L87.0,99.7 L87.9,101.5 L88.8,101.5 L89.7,105.2 L90.6,100.4 L91.5,95.2 L92.4,92.5 L115.8,94.2 L116.7,96.3 L117.6,97.5 L118.5,95.9 L119.4,96.2 L120.3,96.9 L121.2,101.6 L122.1,101.4 L123.0,85.9 L123.9,93.7 L124.8,89.0 L125.7,88.3 L126.6,88.3 L127.5,88.1 L128.4,81.6 L129.3,81.6 L130.2,79.3 L131.1,80.3 L132.0,79.8 L132.9,76.6 L133.8,75.8 L134.7,70.2 L135.6,68.1 L159.0,66.8 L159.9,65.2 L160.8,63.9 L161.7,66.4 L162.6,67.7 L163.5,65.7 L164.4,65.6 L165.3,63.9 L166.2,58.0 L167.1,57.1 L168.0,56.3 L168.9,54.7 L169.8,57.9 L170.7,57.6 L171.6,61.6 L172.5,62.0 L173.4,62.0 L174.3,62.0 L175.2,62.0 L176.1,62.0 L177.0,62.0 L177.9,62.0 L178.8,62.0"/><rect class="zo" x="226.0" y="70.6" width="5.3" height="55.5"/><rect class="zo" x="231.3" y="23.5" width="5.3" height="50.6"/><rect class="zo" x="236.7" y="65.0" width="5.3" height="69.4"/><rect class="z1 zn" x="226.0" y="70.6" width="5.3" height="55.5" style="--dy:0.0px;--sy:1.000"/><rect class="z2 zn" x="231.3" y="23.5" width="5.3" height="50.6" style="--dy:0.0px;--sy:1.000"/><rect class="z3 zn" x="236.7" y="65.0" width="5.3" height="69.4" style="--dy:0.0px;--sy:1.000"/><text class="zl z2t" x="246" y="52.3">②</text><text class="zl z1t" x="246" y="101.9">①</text><text class="zl z3t" x="246" y="113.9">③</text><circle class="ring" cx="178.8" cy="62.0" r="3.5"/><circle class="dot" cx="178.8" cy="62.0" r="3.5"/></svg><p class="pc-cap"><i class="sw z2"></i>週收落在：<b>路徑二</b></p></div><div class="pc"><div class="pc-h"><span class="pc-name">ZB 30 年美債</span><span><span class="pc-px">105.72</span> <span class="pc-chg">−0.70%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="ZB 30 年美債本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="88.7" width="216.0" height="45.7"/><rect class="z2 tint" x="6.0" y="61.0" width="216.0" height="70.1"/><rect class="z3 tint" x="6.0" y="23.5" width="216.0" height="47.1"/><line class="prev" x1="6.0" y1="84.5" x2="222.0" y2="84.5"/><text class="lab" x="8.0" y="81.5">上週收</text><line class="ev" x1="79.8" y1="14.0" x2="79.8" y2="140.0"/><text class="lab" x="77.8" y="11.0" text-anchor="end">信心</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">PCE</text><line class="ev" x1="171.6" y1="14.0" x2="171.6" y2="140.0"/><text class="lab" x="173.6" y="11.0" text-anchor="start">提早收</text><path class="pl" pathLength="1" d="M6.0,84.5 L29.4,92.6 L30.3,93.6 L31.2,95.6 L32.1,94.6 L33.0,92.6 L33.9,95.6 L34.8,93.6 L35.7,104.8 L36.6,98.7 L37.5,103.8 L38.4,100.7 L39.3,97.7 L40.2,98.7 L41.1,97.7 L42.0,98.7 L42.9,98.7 L43.8,97.7 L44.7,96.7 L45.6,95.6 L46.5,99.7 L47.4,98.7 L48.3,97.7 L49.2,96.7 L72.6,97.7 L73.5,98.7 L74.4,102.8 L75.3,101.7 L76.2,99.7 L77.1,101.7 L78.0,102.8 L78.9,101.7 L79.8,94.6 L80.7,99.7 L81.6,104.8 L82.5,100.7 L83.4,101.7 L84.3,98.7 L85.2,99.7 L86.1,99.7 L87.0,100.7 L87.9,98.7 L88.8,101.7 L89.7,99.7 L90.6,100.7 L91.5,100.7 L92.4,102.8 L115.8,102.8 L116.7,102.8 L117.6,104.8 L118.5,107.8 L119.4,107.8 L120.3,103.8 L121.2,102.8 L122.1,99.7 L123.0,100.7 L123.9,103.8 L124.8,101.7 L125.7,110.9 L126.6,112.9 L127.5,106.8 L128.4,106.8 L129.3,110.9 L130.2,105.8 L131.1,107.8 L132.0,107.8 L132.9,107.8 L133.8,103.8 L134.7,103.8 L135.6,102.8 L159.0,106.8 L159.9,111.9 L160.8,109.9 L161.7,106.8 L162.6,106.8 L163.5,105.8 L164.4,106.8 L165.3,104.8 L166.2,107.8 L167.1,104.8 L168.0,104.8 L168.9,107.8 L169.8,106.8 L170.7,108.9 L171.6,107.8 L172.5,106.8 L173.4,108.9 L174.3,108.9 L175.2,108.9 L176.1,108.9 L177.0,108.9 L177.9,108.9 L178.8,108.9"/><rect class="zo" x="226.0" y="88.7" width="5.3" height="45.7"/><rect class="zo" x="231.3" y="61.0" width="5.3" height="70.1"/><rect class="zo" x="236.7" y="23.5" width="5.3" height="47.1"/><rect class="z1 zn" x="226.0" y="88.7" width="5.3" height="45.7" style="--dy:0.0px;--sy:1.000"/><rect class="z2 zn" x="231.3" y="61.0" width="5.3" height="70.1" style="--dy:0.0px;--sy:1.000"/><rect class="z3 zn" x="236.7" y="23.5" width="5.3" height="47.1" style="--dy:0.0px;--sy:1.000"/><text class="zl z3t" x="246" y="50.6">③</text><text class="zl z2t" x="246" y="99.5">②</text><text class="zl z1t" x="246" y="115.1">①</text><circle class="ring" cx="178.8" cy="108.9" r="3.5"/><circle class="dot" cx="178.8" cy="108.9" r="3.5"/></svg><p class="pc-cap"><i class="sw z1"></i>週收落在：<b>路徑一、路徑二</b></p></div><div class="pc"><div class="pc-h"><span class="pc-name">GC 黃金</span><span><span class="pc-px">3,647</span> <span class="pc-chg">−0.76%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="GC 黃金本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="23.5" width="216.0" height="100.8"/><rect class="z2 tint" x="6.0" y="33.1" width="216.0" height="83.8"/><rect class="z3 tint" x="6.0" y="29.5" width="216.0" height="72.2"/><line class="prev" x1="6.0" y1="82.2" x2="222.0" y2="82.2"/><text class="lab" x="8.0" y="79.2">上週收</text><line class="ev" x1="79.8" y1="14.0" x2="79.8" y2="140.0"/><text class="lab" x="77.8" y="11.0" text-anchor="end">信心</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">PCE</text><line class="ev" x1="171.6" y1="14.0" x2="171.6" y2="140.0"/><text class="lab" x="173.6" y="11.0" text-anchor="start">提早收</text><path class="pl" pathLength="1" d="M6.0,82.2 L29.4,90.8 L30.3,89.2 L31.2,91.8 L32.1,92.3 L33.0,94.1 L33.9,91.6 L34.8,100.1 L35.7,100.4 L36.6,96.2 L37.5,103.1 L38.4,101.5 L39.3,99.4 L40.2,100.3 L41.1,102.5 L42.0,102.4 L42.9,107.4 L43.8,102.6 L44.7,103.8 L45.6,104.6 L46.5,108.0 L47.4,106.7 L48.3,104.7 L49.2,105.4 L72.6,124.2 L73.5,119.8 L74.4,124.5 L75.3,122.1 L76.2,129.3 L77.1,129.0 L78.0,128.3 L78.9,121.7 L79.8,107.7 L80.7,110.2 L81.6,112.6 L82.5,117.8 L83.4,118.9 L84.3,121.7 L85.2,123.8 L86.1,122.5 L87.0,120.9 L87.9,120.9 L88.8,118.9 L89.7,122.0 L90.6,118.5 L91.5,116.6 L92.4,117.5 L115.8,113.6 L116.7,112.3 L117.6,115.8 L118.5,115.8 L119.4,116.6 L120.3,118.7 L121.2,126.6 L122.1,129.6 L123.0,125.3 L123.9,134.5 L124.8,128.9 L125.7,128.8 L126.6,124.7 L127.5,116.4 L128.4,112.5 L129.3,114.5 L130.2,113.2 L131.1,113.5 L132.0,111.9 L132.9,107.4 L133.8,107.0 L134.7,104.5 L135.6,103.3 L159.0,88.5 L159.9,89.9 L160.8,91.1 L161.7,93.8 L162.6,95.4 L163.5,92.3 L164.4,93.5 L165.3,96.0 L166.2,95.8 L167.1,89.5 L168.0,95.3 L168.9,96.4 L169.8,99.1 L170.7,96.9 L171.6,100.3 L172.5,97.6 L173.4,98.6 L174.3,98.6 L175.2,98.6 L176.1,98.6 L177.0,98.6 L177.9,98.6 L178.8,98.6"/><rect class="zo" x="226.0" y="23.5" width="5.3" height="100.8"/><rect class="zo" x="231.3" y="33.1" width="5.3" height="83.8"/><rect class="zo" x="236.7" y="29.5" width="5.3" height="72.2"/><rect class="z1 zn" x="226.0" y="23.5" width="5.3" height="100.8" style="--dy:0.0px;--sy:1.000"/><rect class="z2 zn" x="231.3" y="33.1" width="5.3" height="83.8" style="--dy:0.0px;--sy:1.000"/><rect class="z3 zn" x="236.7" y="29.5" width="5.3" height="72.2" style="--dy:0.0px;--sy:1.000"/><text class="zl z3t" x="246" y="69.1">③</text><text class="zl z1t" x="246" y="81.1">①</text><text class="zl z2t" x="246" y="93.1">②</text><circle class="ring" cx="178.8" cy="98.6" r="3.5"/><circle class="dot" cx="178.8" cy="98.6" r="3.5"/></svg><p class="pc-cap"><i class="sw z1"></i>週收落在：<b>路徑一、路徑二、路徑三</b></p></div><div class="pc"><div class="pc-h"><span class="pc-name">USD/JPY</span><span><span class="pc-px">161.94</span> <span class="pc-chg">+0.10%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="USD/JPY本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="23.5" width="216.0" height="65.4"/><rect class="z2 tint" x="6.0" y="25.2" width="216.0" height="84.6"/><rect class="z3 tint" x="6.0" y="56.6" width="216.0" height="77.8"/><line class="prev" x1="6.0" y1="69.9" x2="222.0" y2="69.9"/><text class="lab" x="8.0" y="66.9">上週收</text><line class="ev" x1="79.8" y1="14.0" x2="79.8" y2="140.0"/><text class="lab" x="77.8" y="11.0" text-anchor="end">信心</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">PCE</text><line class="ev" x1="171.6" y1="14.0" x2="171.6" y2="140.0"/><text class="lab" x="173.6" y="11.0" text-anchor="start">提早收</text><path class="pl" pathLength="1" d="M6.0,69.9 L29.4,75.5 L30.3,75.3 L31.2,74.8 L32.1,75.2 L33.0,73.5 L33.9,71.9 L34.8,71.4 L35.7,70.9 L36.6,71.6 L37.5,70.8 L38.4,71.6 L39.3,72.1 L40.2,72.0 L41.1,72.5 L42.0,73.0 L42.9,72.8 L43.8,72.4 L44.7,71.9 L45.6,72.9 L46.5,72.2 L47.4,71.2 L48.3,71.6 L49.2,73.7 L72.6,74.6 L73.5,72.9 L74.4,73.3 L75.3,73.3 L76.2,72.3 L77.1,73.9 L78.0,72.3 L78.9,72.0 L79.8,73.9 L80.7,74.3 L81.6,73.4 L82.5,73.1 L83.4,72.9 L84.3,72.1 L85.2,72.6 L86.1,72.0 L87.0,71.7 L87.9,71.6 L88.8,72.1 L89.7,71.9 L90.6,72.1 L91.5,72.2 L92.4,72.3 L115.8,71.0 L116.7,70.6 L117.6,70.4 L118.5,70.0 L119.4,70.4 L120.3,70.5 L121.2,68.1 L122.1,68.3 L123.0,67.4 L123.9,68.6 L124.8,67.2 L125.7,67.5 L126.6,67.8 L127.5,69.2 L128.4,72.0 L129.3,70.1 L130.2,69.6 L131.1,68.8 L132.0,68.4 L132.9,68.7 L133.8,68.8 L134.7,69.4 L135.6,71.1 L159.0,66.6 L159.9,66.2 L160.8,66.3 L161.7,66.5 L162.6,66.2 L163.5,66.2 L164.4,66.2 L165.3,68.2 L166.2,68.1 L167.1,66.9 L168.0,65.9 L168.9,65.4 L169.8,68.8 L170.7,68.0 L171.6,68.1 L172.5,68.1 L173.4,67.4 L174.3,67.3 L175.2,66.9 L176.1,67.0 L177.0,67.3 L177.9,66.4 L178.8,66.7"/><rect class="zo" x="226.0" y="23.5" width="5.3" height="65.4"/><rect class="zo" x="231.3" y="25.2" width="5.3" height="84.6"/><rect class="zo" x="236.7" y="56.6" width="5.3" height="77.8"/><rect class="z1 zn" x="226.0" y="23.5" width="5.3" height="65.4" style="--dy:0.0px;--sy:1.000"/><rect class="z2 zn" x="231.3" y="25.2" width="5.3" height="84.6" style="--dy:0.0px;--sy:1.000"/><rect class="z3 zn" x="236.7" y="56.6" width="5.3" height="77.8" style="--dy:0.0px;--sy:1.000"/><text class="zl z1t" x="246" y="59.7">①</text><text class="zl z2t" x="246" y="71.7">②</text><text class="zl z3t" x="246" y="99.0">③</text><circle class="ring" cx="178.8" cy="66.7" r="3.5"/><circle class="dot" cx="178.8" cy="66.7" r="3.5"/></svg><p class="pc-cap"><i class="sw z1"></i>週收落在：<b>路徑一、路徑二、路徑三</b></p></div><div class="pc"><div class="pc-h"><span class="pc-name">VIX</span><span><span class="pc-px">14.82</span> <span class="pc-chg">−14.78%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="VIX本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="63.9" width="216.0" height="54.4"/><rect class="z2 tint" x="6.0" y="85.8" width="216.0" height="44.3"/><rect class="z3 tint" x="6.0" y="23.5" width="216.0" height="66.5"/><line class="prev" x1="6.0" y1="90.2" x2="222.0" y2="90.2"/><text class="lab" x="8.0" y="87.2">上週收</text><line class="ev" x1="79.8" y1="14.0" x2="79.8" y2="140.0"/><text class="lab" x="77.8" y="11.0" text-anchor="end">信心</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">PCE</text><line class="ev" x1="171.6" y1="14.0" x2="171.6" y2="140.0"/><text class="lab" x="173.6" y="11.0" text-anchor="start">提早收</text><path class="pl" pathLength="1" d="M6.0,90.2 L29.4,84.7 L30.3,84.0 L31.2,86.6 L32.1,86.7 L33.0,90.2 L33.9,91.0 L34.8,91.0 L35.7,90.5 L36.6,85.2 L37.5,89.7 L38.4,92.8 L39.3,90.9 L40.2,84.3 L41.1,81.2 L42.0,89.0 L42.9,92.1 L43.8,95.9 L44.7,94.3 L45.6,94.8 L46.5,99.0 L47.4,97.2 L48.3,96.7 L49.2,96.9 L72.6,85.5 L73.5,84.5 L74.4,84.5 L75.3,84.2 L76.2,84.8 L77.1,77.6 L78.0,84.8 L78.9,87.3 L79.8,88.3 L80.7,84.8 L81.6,87.3 L82.5,85.9 L83.4,86.4 L84.3,81.2 L85.2,84.0 L86.1,87.3 L87.0,94.8 L87.9,90.9 L88.8,87.1 L89.7,85.9 L90.6,91.4 L91.5,90.9 L92.4,90.9 L115.8,93.1 L116.7,93.5 L117.6,93.3 L118.5,94.8 L119.4,94.0 L120.3,94.8 L121.2,91.6 L122.1,92.8 L123.0,101.0 L123.9,100.5 L124.8,100.9 L125.7,102.9 L126.6,108.4 L127.5,108.6 L128.4,112.1 L129.3,112.2 L130.2,115.8 L131.1,116.9 L132.0,116.4 L132.9,117.4 L133.8,116.2 L134.7,119.6 L135.6,119.6 L159.0,121.2 L159.9,121.7 L160.8,121.9 L161.7,121.2 L162.6,121.4 L163.5,121.5 L164.4,124.1 L165.3,123.9 L166.2,126.5 L167.1,129.5 L168.0,130.5 L168.9,131.9 L169.8,131.4 L170.7,131.5 L171.6,130.1 L172.5,134.5 L173.4,134.5 L174.3,134.5 L175.2,134.5 L176.1,134.5 L177.0,134.5 L177.9,134.5 L178.8,134.5"/><rect class="zo" x="226.0" y="63.9" width="5.3" height="54.4"/><rect class="zo" x="231.3" y="85.8" width="5.3" height="44.3"/><rect class="zo" x="236.7" y="23.5" width="5.3" height="66.5"/><rect class="z1 zn" x="226.0" y="63.9" width="5.3" height="54.4" style="--dy:0.0px;--sy:1.000"/><rect class="z2 zn" x="231.3" y="85.8" width="5.3" height="44.3" style="--dy:0.0px;--sy:1.000"/><rect class="z3 zn" x="236.7" y="23.5" width="5.3" height="66.5" style="--dy:0.0px;--sy:1.000"/><text class="zl z3t" x="246" y="60.3">③</text><text class="zl z1t" x="246" y="94.6">①</text><text class="zl z2t" x="246" y="111.5">②</text><circle class="ring" cx="178.8" cy="134.5" r="3.5"/><circle class="dot" cx="178.8" cy="134.5" r="3.5"/></svg><p class="pc-cap"><i class="sw out"></i>週收落在：<b>低於路徑二</b></p></div></div><div class="key"><span><i class="kz"></i>最新路徑帶（12/20 初版（起點上週收））</span><span><i class="ko"></i>初版（12/20 初版）</span><span><i class="kd"></i>最新報價</span><span><i class="ke"></i>本週大事件</span><span>右欄 ①②③＝路徑一、二、三各自的週收落點帶（可重疊時並排）；數字是週收落進該帶的機率（12/25 06:00）</span></div></div>

## 本週事件：預期與實際

<div class="wsx"><div><div class="g-row"><div class="g-meta"><span class="g-time">12/23（三）21:30</span><b>11 月核心 PCE 月增</b> <span class="g-w">±1</span><span class="g-pre">前值 0.3%｜年增 3.3%（前 3.3%）｜系統公布後 30 分反應 n=5：ES −0.26～+0.14%、ZB −0.28～+0.23%</span></div><div class="g-svg"><svg viewBox="0 0 400 64" role="img" aria-label="11 月核心 PCE 月增：預期與實際"><rect class="z3" x="11.0" y="22" width="140.5" height="20" rx="3"/><text class="inbar" x="81.2" y="36.5" text-anchor="middle">−1</text><text class="lab" x="81.2" y="58" text-anchor="middle">≤ 0.1% 偏冷</text><rect class="z2" x="153.5" y="22" width="93.0" height="20" rx="3"/><text class="inbar" x="162.5" y="36.5" text-anchor="start">0</text><text class="lab" x="200.0" y="58" text-anchor="middle">0.2%</text><rect class="z1" x="248.5" y="22" width="140.5" height="20" rx="3"/><text class="inbar" x="318.8" y="36.5" text-anchor="middle">+1</text><text class="lab" x="318.8" y="58" text-anchor="middle">≥ 0.3% 偏熱</text><path class="exp" d="M200.0,6 l5,5 l-5,5 l-5,-5 Z"/><text class="lab" x="208.0" y="15" text-anchor="start">共識 0.2%</text><circle class="act" cx="200.0" cy="32" r="6" style="--dx:0.0px"/></svg></div><div class="g-res"><span class="badge s0">0</span> <span>實際 0.2%（年增 3.4%，三年高）</span></div></div></div><div class="key"><span><i class="kx"></i>預期（共識／市場定價／基準）</span><span><i class="kd2"></i>實際</span><span>色條＝核心 PCE 落在哪格：+1 支持劇本一（偏熱）、−1 支持劇本三（偏冷）；不加總，判定看 ① 的劇本表</span></div><div style="overflow-x:auto"><table class="mini"><thead><tr><th class="t">時間</th><th>不計分的數據</th><th>預期</th><th>前值</th><th>實際</th></tr></thead><tbody><tr><td class="t">12/21 09:00</td><td>中國 LPR 1 年／5 年</td><td>3.0%／3.5%</td><td>3.0%／3.5%</td><td>3.0%／3.5%（不變）</td></tr><tr><td class="t">12/21 21:30</td><td>芝加哥 Fed 全國活動指數</td><td>待補</td><td>0.00（修正後）</td><td>−0.15</td></tr><tr><td class="t">12/22 23:00</td><td>諮商會消費者信心</td><td>102.0</td><td>103.3</td><td>92.2（前值修正 102.4）</td></tr><tr><td class="t">12/22 23:00</td><td>里奇蒙 Fed 製造業</td><td>+4</td><td>+3</td><td>+4</td></tr><tr><td class="t">12/23 02:00</td><td>20 年期公債增額標售 130 億</td><td>待補</td><td>—</td><td>5.440%、2.80 倍、交易商 6.3%</td></tr><tr><td class="t">12/23 21:30</td><td>GDP Q3 第三次估計（年化）</td><td>4.3%</td><td>4.3%</td><td>4.3%（GDI 4.6%）</td></tr><tr><td class="t">12/23 21:30</td><td>11 月 PCE 月增／年增</td><td>0.0%／3.7%</td><td>0.3%／3.8%</td><td>0.1%／3.8%</td></tr><tr><td class="t">12/23 21:30</td><td>11 月個人所得／支出</td><td>+0.3%／+0.3%</td><td>+0.8%／+0.2%（修正後）</td><td>+0.3%／+0.4%</td></tr><tr><td class="t">12/23 21:30</td><td>11 月耐久財訂單</td><td>−0.5%</td><td>+0.2%</td><td>−1.6%（前值修正 +0.1%）</td></tr><tr><td class="t">12/23 23:00</td><td>11 月新屋銷售</td><td>64.9 萬</td><td>70.1 萬</td><td>56.2 萬</td></tr><tr><td class="t">12/23</td><td>日銀 10 月會議紀要</td><td>—</td><td>—</td><td>維持 1.25%（8–1）；多數要再觀察</td></tr><tr><td class="t">12/24 07:50</td><td>日本 11 月服務業生產者物價（年增）</td><td>4.0%</td><td>4.2%</td><td>3.7%（月減 0.1%）</td></tr><tr><td class="t">12/24 東京午後</td><td>植田對經團連演講</td><td>—</td><td>—</td><td>AI 列為升息時點與步調的因素；沒給新時點</td></tr><tr><td class="t">12/24 21:30</td><td>初領失業金</td><td>19.0 萬</td><td>18.1 萬</td><td>18.1 萬（12/23 提前公布）</td></tr><tr><td class="t">12/25 02:00</td><td>美股 13:00（美東）提早收；12/25 休市</td><td>—</td><td>—</td><td>—</td></tr><tr><td class="t">12/25 07:30</td><td>東京 12 月核心 CPI（週收後）</td><td>3.2%</td><td>2.9%</td><td>3.1%（官方前月 2.8%）</td></tr></tbody></table></div></div>

## 修正時間線

<div class="wsx"><div class="tl" style="--n:5"><div class="tl-col"><span class="tl-d">12/20</span><span class="tl-l">初版</span><div class="bar"><div class="seg z1" style="height:15%;--i:0"><span>路徑一 15%</span></div><div class="seg z2" style="height:68%;--i:0"><span>路徑二 68%</span></div><div class="seg z3" style="height:17%;--i:0"><span>路徑三 17%</span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">一 15%／二 68%／三 17%：同狀態基準率兩組各半＋聖誕週季節性</span></div><div class="tl-col"><span class="tl-d">12/22</span><span class="tl-l">週一收盤</span><div class="bar"><div class="seg z1" style="height:7%;--i:1"><span></span></div><div class="seg z2" style="height:91%;--i:1"><span>路徑二 91%</span></div><div class="seg z3" style="height:1%;--i:1"><span></span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">權重 7／91／1；ES +0.6%、ZB −0.35%（對 12/18 收）</span></div><div class="tl-col"><span class="tl-d">12/23</span><span class="tl-l">週二收盤</span><div class="bar"><div class="seg z1" style="height:17%;--i:2"><span>路徑一 17%</span></div><div class="seg z2" style="height:82%;--i:2"><span>路徑二 82%</span></div><div class="seg z3" style="height:1%;--i:2"><span></span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">權重 17／82／1；ES +0.26%、ZB −0.53%（對 12/18 收）</span></div><div class="tl-col"><span class="tl-d">12/24</span><span class="tl-l">週三收盤</span><div class="bar"><div class="seg z1" style="height:3%;--i:3"><span></span></div><div class="seg z2" style="height:97%;--i:3"><span>路徑二 97%</span></div><div class="seg z3" style="height:0%;--i:3"><span></span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">權重 3／97／0；ES +1.13%、ZB −0.53%（對 12/18 收）</span></div><div class="tl-col"><span class="tl-d">12/25</span><span class="tl-l">週收</span><div class="bar"><div class="seg z1" style="height:1%;--i:4"><span></span></div><div class="seg z2" style="height:99%;--i:4"><span>判定 劇本二</span></div><div class="seg z3" style="height:0%;--i:4"><span></span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">權重 1／99／0；ES +1.7%、ZB −0.70%（對 12/18 收）→ 劇本二</span></div></div><div class="rvs"><details class="rv" open><summary>12/25　週收（週四提早收）：權重 3／97／0 → 1／99／0，判定劇本二</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>12/24：日本 11 月服務業生產者物價年增 3.7%（預期 4.0%）、植田經團連演講把 AI 列為升息時點與步調的因素、沒給新時點；美股美東 13:00 提早收，ES +0.54%、NQ +0.28%、ZB −0.18%、VIX 14.82（當天 −5.5%）</span></div><div class="cr"><span class="ck">改了什麼</span><span>權重 3／97／0 → 1／99／0；判定規則機械判定劇本二；起點機率、判定規則、落點不改（週收）；W50-4 累計 1/3 → 否決；新增 W52-4、W52-5（待驗證）</span></div><div class="cr"><span class="ck">原因</span><span>對 12/18 收 ES +1.68%（漲）→ 劇本二；VIX 整週收盤守在 17.4 以下、HY 利差收窄，符合劇本二；NQ 落後 ES 1.1 個百分點（半導體）、VIX 跌幅超出劇本二帶，是機制與幅度不符的兩處</span></div><div class="cr"><span class="ck">套用後</span><span>劇本二成立；ES 7,494 貼著劇本二帶上緣（7,495），NQ、ZB、黃金、USD/JPY 在帶內，VIX 14.82 低於帶下緣 15.07；落點命中 5/6、週 1σ 內 6/6</span></div><div class="cr"><span class="ck">驗證</span><span>週末記分卡：劇本判定表、初版機率分數 0.154（全猜 1/3＝0.667）、各項調整記一次；W53 驗 W52-4（元旦休市前的 VIX）與 W52-5（晶片出口管制法案 1/1 前決定）</span></div></div></details><details class="rv"><summary>12/24　第 3 天（週三收）：權重 17／82／1 → 3／97／0</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>12/23：核心 PCE 月增 0.2%（共識 0.2%）、年增 3.4%；耐久財 −1.6%、新屋銷售 56.2 萬、初領 18.1 萬、GDPNow Q4 降到 0.8%；油價 −3.8%、美中休兵延長；美東收盤 ES +1.13%、NQ +0.29%、ZB −0.53%、VIX 15.68（對 12/18 收）</span></div><div class="cr"><span class="ck">改了什麼</span><span>劇本權重 17／82／1 → 3／97／0；核心 PCE 計分格填 0（中間格）；起點機率、判定規則、落點都沒動；新增調整 W52-3（待驗證）</span></div><div class="cr"><span class="ck">原因</span><span>照判定規則是劇本二（ES 對起點 +1.13%）；機制大致符合：AI 股反彈、上漲家數廣、VIX 單日 −9.6%，油價回吐與美中休兵延長是劇本二沒寫到的助力；劇本一的驅動（PCE 偏熱）沒出現；劇本三的成長數據轉弱出現了，但買債避險沒出現（ZB 當天持平）</span></div><div class="cr"><span class="ck">套用後</span><span>權重 3／97／0；ES 7,454、NQ 28,193、VIX 15.68 在劇本二帶內（NQ 回到帶內，也在劇本三帶）；ZB 105.91 在一、二帶；黃金 3,639 回到一、二帶，仍低於三帶下緣 3,641</span></div><div class="cr"><span class="ck">驗證</span><span>ES 週收跌回 7,370 以下才改判（再跌 1.12%＝約 2.2 個剩餘隱含 1σ，純波動約 1%）；看 12/24 植田演講、美股 13:00（美東）提早收；週收記 W52-1（VIX 對起點 −9.8%）、W52-2（NQ 回到帶內，帶的條件目前不成立）、W52-3</span></div></div></details><details class="rv"><summary>12/23　第 2 天（週二收）：權重 7／91／1 → 17／82／1</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>12/22：消費者信心 92.2（預期 102.0）；20 年標售 5.440%、倍數 2.80、交易商 6.3%；原油 +3.2%（沙烏地能源設施遇襲）；國會通過晶片出口管制、標普調降輝達評級；美東收盤 ES +0.26%、NQ −0.85%、ZB −0.53%、VIX 17.35（對 12/18 收）</span></div><div class="cr"><span class="ck">改了什麼</span><span>劇本權重 7／91／1 → 17／82／1；起點機率、判定規則、落點都沒動；新增調整 W52-2（待驗證）</span></div><div class="cr"><span class="ck">原因</span><span>照判定規則仍是劇本二（ES 只高於起點 0.26%，盤中曾跌到 7,350）；ZB 已 −0.53%，ES 跌回起點下就判劇本一，所以劇本一權重升。但當天壓股的是 AI 類股專屬利空與油價，20 年標售需求反而強——若判一會是價格符合、驅動不符；劇本三的驅動（AI 疑慮）出現，傳導（買債避險、VIX&gt;20、黃金漲）沒出現；NQ 跌出劇本二帶而 ES 還在帶內，劇本二的 NQ 落點沒涵蓋 AI 專屬利空</span></div><div class="cr"><span class="ck">套用後</span><span>權重 17／82／1；ES 7,390 在劇本二帶下緣 7,384 上；NQ 27,872 在劇本二帶（下緣 28,113）外、在一、三帶內；ZB 105.91 在一、二帶；VIX 17.35 在一、二帶；黃金 3,614 低於二、三帶下緣</span></div><div class="cr"><span class="ck">驗證</span><span>ES 週收 7,370 以下就改判（剩餘隱含 ±0.90%，純波動約 39%）；12/23 核心 PCE ≥ 0.3% 且 ZB 續跌 → 偏劇本一；週收 NQ 仍在劇本二帶外、ES 在帶內 → W52-2 記成立一次</span></div></div></details><details class="rv"><summary>12/22　第 1 天（週一收）：權重 15／68／17 → 7／91／1</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>12/21：芝加哥 Fed 全國活動指數 −0.15；參眾兩院通過晶片出口管制法案，半導體設備股跌 3～4%；美東收盤 ES +0.64%、NQ +0.22%、ZB −0.35%、VIX 17.00（對 12/18 收）</span></div><div class="cr"><span class="ck">改了什麼</span><span>劇本權重 15／68／17 → 7／91／1；起點機率、判定規則、落點都沒動</span></div><div class="cr"><span class="ck">原因</span><span>照判定規則 ES 漲＝劇本二；VIX 守在 17.4 下，但 NQ 落後 ES，漲勢靠類股輪動、不是 AI 帶頭（機制部分不符）；30 年 5.41% 過 5.40% 線，劇本一的驅動出現、股市沒跌</span></div><div class="cr"><span class="ck">套用後</span><span>權重 7／91／1；ES、NQ、VIX 在劇本二帶內（NQ 近下緣）；ZB 106.09 在劇本一、二帶重疊處；黃金 3,635 低於劇本三帶下緣</span></div><div class="cr"><span class="ck">驗證</span><span>ES 週收跌回 7,370 以下才改判（選擇權隱含剩餘 ±1.1%）；看 12/23 20 年標售、核心 PCE、30 年 5.50%；NQ 若續落後再記劇本三的觸發</span></div></div></details><details class="rv"><summary>12/20　初版：15／68／17</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>W51 週收：ES 7,370（4 天 +5.8%、對 12/11 +3.1%）、VIX 17.39；本週 4 個交易日、週四提早收、沒有央行決議</span></div><div class="cr"><span class="ck">改了什麼</span><span>定三劇本、判定規則（ES、ZB 對 12/18 收）、機率與落點</span></div><div class="cr"><span class="ck">原因</span><span>同狀態 4 日窗口一 16%／二 62%／三 21%（n=131／98／64），前 2 日像劇本二的第二組 16／61／23，兩組各半；聖誕週案例 3／15／3（n=21）取一半差距 −1／+6／−5</span></div><div class="cr"><span class="ck">套用後</span><span>ES 二 7,384–7,495、三 7,176–7,338；ZB 一 104.93–106.34、三 106.89–108.34；VIX 二 15.07–17.64、三 17.40–21.26</span></div><div class="cr"><span class="ck">驗證</span><span>每天收盤跑劇本對照；12/23 核心 PCE 落在哪格；週四 12/24 美東 17:00 機械判定</span></div></div></details></div></div>

## 細節

<details markdown="block">
<summary>三個劇本：因果鏈、判定規則、機率算式、尾部</summary>

### 三個劇本

本週是聖誕週：4 個交易日（12/21～12/24），週四美股 13:00（美東）提早收、週五休市，沒有央行決議。上週（W51）劇本二「超跌反彈」成立，標普期貨 4 天漲 5.8%、VIX 從 25.4 降到 17.4。這週的問題是：反彈延續，還是回吐。編號照利率方向（一＝利率往上最多、三＝利率往下最多）。

| 劇本 | 因果鏈 | 判定 | 每天看 |
|---|---|---|---|
| 一 利率上行壓股 | 核心 PCE 偏熱＋20 年標售疲弱 → 1 月升息定價（約 84%）再往上、30 年殖利率突破 5.40% → 估值壓縮，股債同跌 | ES 跌、ZB 也跌 | 30 年殖利率 5.40%／5.50%、ZB、20 年標售、核心 PCE |
| 二 聖誕行情延續 | VIX 降到 17、AI 疑慮反轉＋季度結算後部位歸零 → 假期前避險了結、波動賣方回場 → 股小漲、VIX 續降 | ES 收在上週收之上（含持平） | VIX 守在 17.4 以下、NQ 不落後、HY 利差續收窄、信心指數 |
| 三 反彈回吐、避險回流 | 4 天漲 5.8% 太快＋AI 融資疑慮再起或數據轉弱 → 漲幅回吐、資金回到公債 → 股跌債漲 | ES 跌、ZB 漲（含持平） | ES 跌破 12/17 收 7,253、NQ 落後、ZB 回到 107 以上、VIX 回到 20 以上 |

**判定規則**（週一前定好，事後不改）：週四 12/24 美東 17:00 對 12/18 美東 17:00——ES 漲（含持平）→ 二；ES 跌且 ZB 跌 → 一；其餘 → 三。週四提早收盤，美東 17:00 的快照就是當天收盤價。

**為什麼是這三個驅動**（判斷）：
- 劇本一：利率是上週唯一「驅動到齊、但沒有傳導到股市」的機制（W51 劇本一不成立，30 年殖利率仍升到 5.37%）。本週的利率事件是 12/23 PCE 與 12/22 20 年期標售。股債 20 日相關 −0.48（債跌時股漲），所以照待驗證調整 W51-4，這個劇本不因利率事件加碼。
- 劇本二：上週的反彈符合「危機解除後回補」的確認條件（VIX 期限回到正斜率、3 天漲幅沒有吐回），聖誕週的歷史案例也偏多。
- 劇本三：研究頁〈AI 融資壓力時間表〉把 12/8～2/5 列為高壓測試段；上週的 AI 疑慮是被輝達消息反轉，不是消失。SKEW 147（極端）表示尾部避險需求仍高。

### 機率怎麼來

| | 劇本一 | 劇本二 | 劇本三 |
|---|---|---|---|
| ① 同狀態基準率（4 日窗口，VIX 14～22、前 5 日標普漲 ≥2／2.5／3%、股債 60 日相關為負，n=131／98／64，三門檻中位數） | 16.3% | 62.2% | 21.4% |
| ② 再加「前 2 日像劇本二」（n=123／92／59） | 16.3% | 60.9% | 22.8% |
| ③ ① ② 各半 | 16.3% | 61.6% | 22.1% |
| 判斷 W52-1：聖誕週季節性（聖誕週 3／15／3 對全年窗口 17／59／25，差距取一半） | −1 | +6 | −5 |
| 判斷：危機解除後回補框架的確認條件已滿足（n=1，觀察中） | 0 | 0 | 0 |
| 判斷 W51-4（待驗證）：股債相關 −0.48，利率事件不加碼劇本一 | 0 | 0 | 0 |
| 判斷：1 月升息約 84%、核心 PCE 共識 0.2% 已在價內 | 0 | 0 | 0 |
| 判斷：SKEW 147、20 日實現波動 29%（92 百分位）、AI 融資高壓段 | 0 | 0 | 0 |
| **初版機率** | **15%** | **68%** | **17%** |

- 第二組（前 2 日像哪個劇本）幾乎全落在「像劇本二」（12/17、12/18 標普都漲），樣本跟第一組重疊很高，資訊量小，兩組結果幾乎一樣。
- 不是 0 的加減只有 W52-1 一條，進帳本待驗證；其他幾條列出來是說明考慮過、為什麼不加：危機解除框架只有 1 次案例；風險指標偏高但上週已經反映在 VIX 的回落路徑；寧可少加也不要疊加同一件事。
- 聖誕週的季節性扣掉窗口內有央行衝擊的 5 年後更偏劇本二（13/16），所以 +6 偏保守（判斷：n 小，不全加）。

### 本週計分格（不加總）

- 12/23 21:30 核心 PCE 月增：≤ 0.1% 偏冷 −1（支持劇本三）、0.2% 為 0、≥ 0.3% 偏熱 +1（支持劇本一）。共識 0.2%、前值 0.3%。
- 色條只代表這個數據支持哪個劇本，判定一律看週四收盤的 ES、ZB。
- 系統過去 5 次 PCE／GDP 合併公布（2026-07～11），公布後 30 分 ES 變動 −0.26%～+0.14%、ZB −0.28%～+0.23%，幅度都在一天的正常波動內，所以落點不另疊加數據效果。

### 分岔檢查

期間 4 個交易日，門檻＝0.5 個期間 1σ（ES 1.56%、NQ 2.14%、ZB 0.56%、USD/JPY 0.23%、VIX 11.7%）：

| 對 | 分得開的資產 | 結果 |
|---|---|---|
| 一對二 | ES（差 1.62%）、NQ（2.31%）、USD/JPY（0.34%） | 3 項，過 |
| 一對三 | ZB（差 1.86%）、USD/JPY（1.20%） | 2 項，過 |
| 二對三 | ES（2.47%）、NQ（2.37%）、ZB（1.41%）、USD/JPY（0.85%）、VIX（17.1%） | 5 項，過 |

**照實寫分不開的地方**：
- 劇本一對三的美股中心只差 0.84%（ES −0.69% 對 −1.53%），分不開；兩者靠 ZB 方向分（判定規則本身），USD/JPY 的中心差雖過門檻，但兩條帶的標準差都在 1% 以上，重疊很大。週收若 ES 跌，判一或三幾乎只看 ZB 收在 106.47 之上或之下。
- 黃金三條帶完全重疊（中心 +0.33%～+0.77%、標準差 1.7%～2.3%），這週不用黃金判斷劇本。
- VIX 劇本一對二的中心差 5.6 個百分點，小於門檻，靠美股分。

### 尾部清單（不在三個劇本的帶內）

| 尾部 | 線 | 先例 | 會怎麼走 |
|---|---|---|---|
| 去槓桿型壓力日（股、債、金同跌） | 單日 ES ≤ −1.2% 且 ZB、黃金同跌 | W50 疊加區間（n=3） | ES −1.2～−3.2%、NQ −2.1～−4.1%、黃金 −1.5～−4.1%、VIX +10～+27% |
| 30 年殖利率 5.50% | 上週最高 5.38%（12/17） | — | 劇本一放大，ZB 跌出劇本一帶下緣 |
| VIX 30 | 上週收 17.39 | 2018 聖誕週 +41%（聯準會升息＋關門） | 本週沒有央行會議、政府撥款到 3/19，觸發條件不在（判斷） |
| USD/JPY 163 以上 | 干預線 163.5～164.0（2026-07-30 干預位置） | 12/11 財務大臣「果斷行動」警告 | 干預日 USD/JPY −2.2～−2.7%（日銀案例庫） |
| 假期週流動性 | 週四提早收 | — | 價格跳動放大，落點帶可能低估（判斷） |

</details>

<details markdown="block">
<summary>更新紀錄（週間與週末，最新在上）</summary>

### 12/26 06:40　12/26 補記：東京 12 月核心 CPI 3.1%、日銀 10 月紀要 8–1 維持；週收判定不變

- **性質**：W52 已在 12/25 週收回填（劇本二成立）。12/25 美國休市、快照沒有新的收盤，這次只補待補項：權重、判定、落點、記分都不動，時間線不加欄。
- **東京 12 月 CPI（12/25 東京 08:30，週收後、不計分）**：生鮮食品除外年增 **3.1%**（前月 2.8%；低於初版寫的預期 3.2%；初版的前值 2.9% 以官方表的 2.8% 為準），季調月增 0.2%；總合 3.1%（前月 2.8%）；生鮮食品與能源除外 2.6%（前月 2.5%）。推升：能源年增 12.9%（前月 9.5%，對總合貢獻 +0.58 個百分點、比上月多 0.15），電費 11.6%、都市瓦斯 18.5%，外食 4.5%；拉低：米類 −33.4%、托兒費 −100%（總務省東京都區部 12 月中旬速報，2025 年基準，12/25）。判斷：連續第 2 個月加速，但主要是能源（中東情勢）；扣掉能源的 2.6% 跟日銀「基調通膨大致在 2%」一致，對 1 月會議沒有新的方向。
- **USD/JPY 反應**：公布時點在美東 12/24 18:30，系統快照沒有這段；12/25 聖誕假期快照整天停在 161.80（比週收 161.94 低 0.09%），報價沒有更新，分不出 CPI 的反應。判斷：假期流動性低，12/28 開盤再看。
- **日銀 10 月 29–30 日會議紀要（12/23 東京 08:50）**：政策利率維持 1.25%，8 比 1（高田委員提議升到 1.5%，被否決）。多數委員認為 9 月剛升息、要再多看經濟物價風險與金融環境，其中部分委員說目前「沒有連兩次會議升息的必要」；全體同意基調通膨大致在 2%、金融環境寬鬆，會繼續升息、調整寬鬆程度；部分委員主張盡快把利率帶到中性水準，其中一位說每次升息後要看幾個月的金融環境、慢慢來。12/18 已升到 1.5%（日銀紀要原稿，12/23）。判斷：12 月升息前的討論、結果市場已知，不改判定。
- **植田對經團連演講（12/24，日銀原稿核對）**：基本立場仍是「依經濟、物價與金融環境繼續升息、調整寬鬆程度」，AI 是判斷調整「時點與步調」的重要因素之一；短期 AI 需求推升出口與設備投資，半導體漲價推升耐久消費財價格；中長期 AI 若提高生產力，會壓低通膨，影響中性利率與基調通膨的評估。沒有給新的升息時點，跟 12/25 更新的讀法一致。開始鐘點：日銀官方頁只列日期，仍**待補**。
- **日本 11 月服務業生產者物價（12/24 東京 08:50，日銀原稿核對）**：年增 **3.7%**（10 月 4.2%）、月減 0.1%；扣除國際運輸 3.2%（10 月 3.2%）；年增縮小主要來自海運（對年增貢獻變化 −0.31 個百分點）。跟 12/25 更新寫的數字一致，扣除國際運輸後沒有降溫。
- **仍待補**：CME FedWatch 原站讀數（無人值守不開瀏覽器）、芝加哥 Fed 全國活動指數的共識、20 年標售對發行前殖利率的尾差、植田演講鐘點；都不影響本週判定。
- **留給 W53（12/28–12/31）**：12/28（週一）東京 08:50 日銀 12 月會議意見摘要；下次日銀會議 2027/1/21–22，12 月會議紀要 1/27（日銀會議日程頁）。東京 CPI 的能源推升會不會傳到全國 CPI（1 月下旬公布）也留到下週以後看。

### 12/25 06:43　週末回填：記分卡

**一句話**：劇本二（聖誕行情延續）成立，方向對、幅度大致對：ES 對 12/18 收 +1.68%，劇本二中心 +0.94%（帶 ±0.75%），實際高約 1.0 個標準差、貼著帶上緣；機制有兩處不符（NQ 落後 ES、VIX 跌超預期）。

**路徑與機率分數**（機率分數＝三選一的 Brier，越低越好；全猜 1/3＝0.667）

| 版本 | 一／二／三 | 判定 | 機率分數 |
|---|---|---|---|
| 12/20 初版（ES、ZB 對 12/18 收） | 15／68／17 | 劇本二 | 0.154 |
| 對照：沒加聖誕週季節性 | 16／62／22 | 劇本二 | 0.218 |
| 基準（全猜 1/3） | 33／33／33 | — | 0.667 |

- 本週只有一個版本（週中沒改版）；每日權重 68 → 91 → 82 → 97 → 99。

**資產（週收＝12/24 美東 17:00；提早收，最後報價美東 13:14）**

| 資產 | 週收 | 對上週收 | 週 1σ | 劇本二中心 | 劇本二帶 | 落點 |
|---|---|---|---|---|---|---|
| ES | 7,494 | +1.68% | 內 | +0.94% | 內（上緣 7,495） | 二 |
| NQ | 28,272 | +0.57% | 內 | +1.18% | 內 | 二 |
| ZB | 105.72 | −0.70% | 內 | −0.33% | 內 | 一二 |
| 黃金 | 3,647 | −0.76% | 內 | +0.34% | 內 | 一二三 |
| USD/JPY | 161.94 | +0.10% | 內 | +0.07% | 內 | 一二三 |
| VIX | 14.82 | −14.8% | 內 | −5.9% | 帶下方 | 都不在（低於二） |

- 週 1σ 內 6/6；週收落在判定劇本二的帶 5/6（W51：2/6）。
- 偏離中心（以劇本二的標準差計）：ES +1.0（類股輪動、地緣與貿易緩和的助力）、NQ −0.5（半導體受出口管制拖累）、ZB −0.4（殖利率續升、股債負相關）、黃金 −0.6（三帶重疊、不判劇本）、USD/JPY 0.0、VIX −1.2（假期前降幅超出聖誕週案例）。

**劇本判定表**

| 劇本 | 判定 | 錯在哪段推理 | 每日紀錄（權重） |
|---|---|---|---|
| 一 利率上行壓股 | 不成立 | 驅動部分出現（30 年 12/21 起站上 5.40%、週收 5.43%，ZB −0.70%），但核心 PCE 沒偏熱、20 年標售強；**傳導方向錯**（同 W51）：股債 20 日相關 −0.60，債跌時股漲 | 15 → 7 → 17 → 3 → 1 |
| 二 聖誕行情延續 | **成立** | 方向對，ES 幅度略低估；機制「NQ 不落後 ES」沒成立（落後 1.1 個百分點）；VIX 降幅低估；油價回吐、美中休兵延長是沒寫到的助力 | 68 → 91 → 82 → 97 → 99 |
| 三 反彈回吐、避險回流 | 沒出現 | 驅動出現一半（信心 92.2、耐久財 −1.6%、新屋銷售 56.2 萬、GDPNow 0.8%；AI 晶片出口管制），**傳導沒出現**：ZB 沒有買盤、VIX 一路降、ES 收盤沒跌破 7,370 | 17 → 1 → 1 → 0 → 0 |

- 每日紀錄從第 1 天起一路指向劇本二；12/22 是唯一轉弱的一天（ES 盤中 7,350 跌破起點、權重降到 82%）。
- 週中已加兩項沒預期到的機制（W52-2 AI 專屬利空時 NQ 的中心、W52-3 升息循環中弱成長數據不觸發買債）；週收另新增兩項，下週起驗證：
  - **W52-4** 長假前最後兩個交易日的 VIX 降幅另看假期前案例（本週 12/23–12/24 VIX −14.6%）；W53 元旦前驗證。
  - **W52-5** 週中政策／地緣消息寫進劇本的每天看（12/22 沙烏地設施遇襲＋出口管制法案、12/23 美中休兵延長）；晶片出口管制法案 1/1 前決定是第一個觀察點。

**調整驗證（這週各記一次）**

| 調整 | 這週 | 狀態 |
|---|---|---|
| W50-1 落點分兩欄記 | 沒有計分的事件窗口，不計次 | 觀察（2/2） |
| W50-2 去槓桿型壓力日疊加區間 | 12/22 股債金小幅同跌，但監控已降溫、不是去槓桿型，不計次 | 待驗證 |
| W50-3 黃金另看壓力日 | 同上，不計次 | 待驗證 |
| W50-4 日圓換算加美元指數 | 不成立：兩項式推 −0.02%、只用 ZB +0.13%，實際 +0.10% | **否決（1/3）** |
| W51-1 大跌週後反彈遇打折訊號取 0 | 不是大跌週後，不計次 | 觀察（0/1） |
| W51-2 同步升息週劇本一加 5 個百分點 | 沒有央行決議，不計次 | 觀察（0/1） |
| W51-3 AI 疑慮型反彈的幅度 | 不是下跌後的反彈劇本，不計次 | 待驗證 |
| W51-4 負相關深時利率不壓股 | 成立：30 年 +6bp、ES +1.68%，判劇本二 | 待驗證（1/1） |
| W52-1 聖誕週季節性 | 判定對、分數 0.154 對沒調整 0.218；VIX 在帶外（−14.8% 對中心 −5.9%），條件沒全過 → 不成立 | 待驗證（0/1） |
| W52-2 AI 專屬利空時 NQ 的中心 | 條件不成立（NQ 在原帶內）；但 W52-2 中心較近（差 0.48 對 0.61 個百分點） | 待驗證（0/1） |
| W52-3 升息循環中弱成長數據不觸發買債 | 成立：12/23 ZB 0.00%、ES +0.87% | 待驗證（1/1） |

- W50-4 照採用門檻（≥ 3 次且成立 ≤ 1/3）否決：日圓週變化改回只用 ZB 換算（W51、W52 都比兩項式準）。

**其他對照**

- 選擇權：實際對 12/18 隱含幅度 ES 1.14 倍、NQ 0.27 倍、ZB 0.65 倍。
- 尾部：去槓桿型壓力日、VIX 30、30 年 5.50%、USD/JPY 干預線都沒發生。
- 待補：日本服務業物價原稿、植田演講鐘點、日銀 10 月會議紀要、CME FedWatch 原站讀數；東京 12 月 CPI（12/25 07:30，週收後、不計分）。

### 12/25 06:43　週四收盤（提早收）：日本服務業物價低於預期、植田沒給新時點；美股約九成成分股上漲，ES 週 +1.7%，劇本二確定

- **時點**：12/24（週四）美東 13:00 提早收（期貨 13:15），用 12/24 美東 17:00 快照（ES、NQ、ZB 最後一筆報價在美東 13:14；ES、NQ、ZB 為 3 月合約，黃金 2 月合約）。換月檢查 ES、NQ、ZB、黃金都沒有新的換月（黃金 4 月合約的候選被排除：30 分線仍貼近 2 月合約）。
- **日本 11 月服務業生產者物價（台北 07:50）**：年增 **3.7%**（預期 4.0%、前值 4.2%），月減 0.1%；海運運費月跌約 15% 拉低整體，日銀看重的勞力密集型服務 2.8%（前值 2.7%）（investingLive、mlq.ai；日銀原稿**待補**）。
- **植田對經團連演講（東京，12/24）**：題目「AI 與日本經濟」；說 AI 相關發展是日銀判斷調整時點與步調的重要因素之一，沒有給新的升息時點；政策利率 1.50%（political.org 12/23 美東；investingLive 亞洲行事曆 12/23）。演講開始的鐘點**待補**。USD/JPY 當天 +0.14%（161.94），30 分快照最高 162.00，沒有明顯反應。
- **美國**：12/24 沒有排定的一、二級數據（初領失業金已在 12/23 提前公布 18.1 萬）。
- **美東收盤（系統 17:00 快照，對前一天／對上週收 12/18）**：ES 7,494（+0.54%／+1.68%）、NQ 28,272（+0.28%／+0.57%）、ZB 105.72（−0.18%／−0.70%）、黃金 3,647（+0.22%／−0.76%）、USD/JPY 161.94（+0.14%／+0.10%）、VIX 14.82（−5.5%／−14.8%）；美元指數 106.06（−0.26%／−0.36%）、原油 80.93（−0.4%／−0.2%）、銅 5.51（+0.2%／+0.9%）。
- **現貨（investingLive 12/24 收盤稿）**：標普 7,431.10（+0.71%，週 +1.8%）、那斯達克綜合 25,187.15（+0.63%，週 +1.2%）、道瓊 50,538.62（+0.86%，週 +2.0%）、羅素 2000 2,701.40（+0.47%）。標普 11 個類股全漲、約九成成分股上漲；漲幅前段 Generac +6.4%、Tapestry +5.8%、Axon +4.5%；跌幅前段多是半導體與資料中心：Marvell −3.0%、Teradyne −2.9%、應用材料 −1.5%；大型股微軟 +1.4%、輝達 +0.4%、博通 −0.3%。報導寫市場仍擔心對中國的 AI 晶片出口限制；標普回到距歷史高點 5% 以內。
- **盤中（30 分快照）**：ES 由美東 08:00 的 7,458 一路走高，12:30 到 7,497、收 7,494；NQ 11:30 到 28,368 後回落到 28,272（半導體尾盤轉弱）；VIX 由 15.6 一路降到 14.82。
- **殖利率（財政部 12/24）**：2 年 4.85%（−1bp）、10 年 5.04%（+1bp）、20 年 5.46%（+1bp）、30 年 **5.43%**（+1bp）；對上週收 12/18：2 年 +4bp、10 年 +6bp、30 年 +6bp。30 年 12/21 起每天收在 5.40% 上，離 5.50% 尾部線 7bp。
- **Fed 1 月**：CME FedWatch **待補**（無人值守，不開瀏覽器）。

**劇本對照（第 4 天，週收）**

| 劇本 | 每天看 | 12/24 | 方向 |
|---|---|---|---|
| 一 利率上行壓股 | 30 年 5.40%、ZB | 5.43%、ZB −0.18% | 驅動在，股市沒跌 |
| 二 聖誕行情延續 | VIX < 17.4、NQ 不落後 | VIX 14.82、NQ 落後 ES | 支持（NQ 不符） |
| 三 反彈回吐 | ES < 7,253、ZB 漲、VIX > 20 | 都沒出現 | 反對 |

- 判定規則：ES 對 12/18 收 **+1.68%**（漲）→ **劇本二**。權重 68 → 91 → 82 → 97 → **99**。
- **機制**（判斷）：大致符合劇本二的「避險了結、波動賣方回場 → 小漲、VIX 續降」：VIX 兩天 −14.6%、標普約九成成分股上漲。不符的是「NQ 不落後 ES」：週四 NQ +0.28% 對 ES +0.54%，整週落後 1.1 個百分點，跌幅前段集中在半導體（W52-2 寫的 AI 專屬利空）。
- **相關性（20 個交易日日報酬，到 12/24，系統收盤快照）**：ES–ZB −0.60、NQ–ES 0.95、USD/JPY–ZB −0.13、黃金–ZB −0.07。
- **系統讀數**：VIX 期限 9 天 11.71＜30 天 14.82＜3 個月 18.71（正斜率），SKEW 152.4（極端）（12/24 22:22 UTC）；風險環境 41.2、防禦；去槓桿監控 12/23 已降溫、HY 利差 28 天 −15bp，亮燈只剩「NQ 與黃金 10 日內同跌 2 天」；系統波動環境每小時評估 C（12/25–12/30 沒有月度重要數據），MOVE 82.7。
- **跟選擇權比**：12/18 的 12/24 到期價平隱含幅度 ES ±1.48%、NQ ±2.13%、ZB ±1.08%；實際 ES +1.68%（1.14 倍）、NQ +0.57%（0.27 倍）、ZB −0.70%（0.65 倍）。ES 超過 1 倍隱含、NQ 遠低於，指數內部分化（判斷：晶片消息只壓 NQ）。
- **尾部清單**：去槓桿型壓力日、股債同跌型壓力日都沒發生；30 年最高 5.43%（線 5.50%）；VIX 收盤最高 17.35（12/22；30 分快照最高 18.12，在 12/22 美東 08:30），線 30 沒到；USD/JPY 最高 162.00（干預位置 163.5～164.0 沒到）；晶片出口管制法案 1/1 前要決定（簽署 → 中國表示會反制），在週收之後。

### 12/24 06:44　週三收盤：核心 PCE 月增 0.2% 符合預期、年增 3.4%；AI 股反彈、油價 −3.8%，ES +0.9%；仍像劇本二（權重 3／97／0）

- **時點**：12/23（週三）美東 17:00 收盤快照（ES、NQ、ZB 為 3 月合約，黃金 2 月合約）。換月檢查 ES、NQ、ZB、黃金都沒有新的換月。
- **核心 PCE（台北 21:30，本週計分格）**：11 月月增 **0.2%**（共識 0.2%、前值 0.3%），落在中間格（0）；年增 **3.4%**（前值 3.3%；初版寫的共識 3.3%，當天報導寫 3.4%），約三年來最高。整體 PCE 月增 0.1%（共識 0.0%）、年增 3.8%（共識 3.7%、前值 3.8%），汽油下跌壓低整體（BEA 12/23；investingLive 12/23）。色條＝0：不支持劇本一（偏熱），也不支持劇本三（偏冷）。
- **個人所得／支出（同時）**：所得 +0.3%（共識 +0.3%）、支出 +0.4%（共識 +0.3%）、實質支出 +0.3%；10 月修正為所得 +0.8%、支出 +0.2%、實質支出 −0.1%；儲蓄率 4.2%（BEA 12/23）。
- **GDP Q3 第三次估計（同時）**：年化 4.3%（同第二次估計、共識 4.3%）；GDI 4.6%（上修 0.2 個百分點）；Q3 核心 PCE 年化 2.6%（上修 0.1）（BEA 12/23）。
- **耐久財訂單（同時）**：11 月 **−1.6%**（初版寫的共識 −0.5%，報導寫 −0.6%；前值修正為 +0.1%），扣除運輸 −0.2%（系統日曆共識 +0.4%），非國防資本財 −5.9%；連 5 個月增加後首次下降（investingLive 12/23；系統日曆）。
- **初領失業金（同時；因聖誕假期由 12/24 提前到 12/23）**：週至 12/19 為 **18.1 萬**（共識 19.0 萬、前值 18.1 萬），4 週平均 18.45 萬，續領 165.2 萬（前值修正為 167.1 萬）（investingLive 12/23）；勞工部原稿這次下載被擋，核對**待補**。
- **新屋銷售（台北 23:00）**：11 月 **56.2 萬**（初版寫的共識 64.9 萬，報導寫 65.0 萬；前值 70.1 萬）（investingLive 12/23；系統日曆）。
- **亞特蘭大 Fed GDPNow**：Q4 由 1.5% 降到 0.8%（實質消費 2.5% → 1.8%），反映 12/23 的數據（investingLive 12/23）。
- **系統公布後反應（台北 21:30 那批）**：5 分 ES −0.09%、NQ −0.17%、ZB −0.06%、黃金 −0.18%；30 分 ES −0.21%、NQ −0.32%、ZB +0.03%、ZN 0.00%，都在初版寫的範圍內（n=5：ES −0.26～+0.14%、ZB −0.28～+0.23%）。新屋銷售後 ZB 也沒有買盤（30 分快照 105.97 → 105.94）。
- **補前兩天的待補**：中國 LPR 1 年 3.0%、5 年 3.5% 不變，連續 19 個月（China Daily 12/21）；ADP 每週就業（12/22）+4,750（前值 +1,300；系統日曆，原稿未核對）。日銀 10 月會議紀要仍**待補**。
- **美東收盤（系統 17:00 快照，對上週收 12/18）**：ES 7,454（+1.13%；當天 +0.87%）、NQ 28,193（+0.29%；當天 +1.15%）、ZB 105.91（−0.53%；當天 0.00%）、黃金 3,639（−0.99%；當天 +0.67%）、USD/JPY 161.72（−0.04%；當天 +0.03%）、VIX 15.68（−9.8%；當天 −9.6%）；美元指數 106.34（−0.10%；當天 +0.19%）、原油 81.26（+0.2%；當天 −3.8%）、銅 5.50（+0.7%）。現貨：標普 7,378.45（+0.83%）、那指 100 27,865.04（+1.22%）、道瓊 50,111.00（+0.65%）、羅素 2000 2,688.78（+0.45%）（investingLive 12/23 收盤稿）。
- **盤中（30 分快照）**：數據公布後半小時 ES 跌到 7,381～7,385（沒有跌破起點 7,370），之後一路走高、收在當天最高；NQ 低點 27,754（對起點 −1.27%）後也收在最高；VIX 由 17.31 一路降到 15.68；ZB 在 105.59～106.00，美東中午最低，收盤回到 105.91。
- **原因（有日期的報導）**：AI 與半導體股反彈，輝達 +4.36%（前一天才被標普調降評級）、ANT +10.9%、Coherent +5.3%；標普 500 上漲家數約為下跌的 4 倍、道瓊 30 檔有 26 檔上漲（investingLive 12/23）。亞洲時段川普表示對伊朗「沒有立即計畫」，對晶片出口管制法案仍在考慮、不承諾簽署（investingLive 12/23 亞洲稿）；原油 WTI 2 月結算 81.29（−3.62%），回吐前一天漲幅。美方晚間宣布美中貿易休兵延長 6 個月到 2027-07-10，美股收盤前再走高；出口管制法案總統要在 1/1 前決定，中國已表示會反制（investingLive 12/23）。
- **殖利率（財政部 12/23）**：2 年 4.86%（+1bp）、10 年 5.03%（+1bp）、20 年 5.45%（+1bp）、30 年 **5.42%**（+1bp）；30 年守在 5.40% 上，離 5.50% 尾部線 8bp。5 年期 TIPS 標售 240 億，實質殖利率 2.712%（2008 年以來最高），低於發行前 1.3bp（需求強）（investingLive 12/23）。
- **Fed 1 月**：CME FedWatch **待補**（無人值守，不開瀏覽器）；報導寫市場定價 1 月升 1 碼約 85%，各大行對 2027 年底利率的預測相差 125bp（investingLive 12/23）。

**劇本對照（第 3 天，起點 12/18 收、已過 77%）**

| 劇本 | 每天看 | 12/23 | 方向 |
|---|---|---|---|
| 一 利率上行壓股 | 核心 PCE、30 年 5.40%、ZB | 0.2%、5.42%、ZB 持平 | 驅動沒出現 |
| 二 聖誕行情延續 | VIX < 17.4、NQ 不落後 | VIX 15.68、NQ 當天贏 ES | 支持 |
| 三 反彈回吐 | ES < 7,253、ZB 漲、VIX > 20 | 都沒出現 | 數據轉弱、沒傳導 |

- 照判定規則目前是劇本二（ES 對 12/18 收 +1.13%）。劇本權重（依已過 77% 的走勢更新）：17／82／1 → **3／97／0**。
- **機制**（判斷）：大致符合劇本二寫的「AI 疑慮反轉 → 避險了結、波動賣方回場 → 小漲、VIX 續降」：AI 股反彈、上漲家數廣、VIX 單日 −9.6%。另外兩個助力劇本二沒寫到：油價回吐（中東風險緩和）、美中休兵延長。
- **劇本一的驅動沒出現**：核心 PCE 月增 0.2% 沒有偏熱（年增升到 3.4% 是前幾個月累積），殖利率只升 1bp；ES–ZB 20 日相關 −0.62，利率小升、股市照漲（W51-4 的條件仍成立）。
- **劇本三：成長數據轉弱，傳導沒出現**：耐久財 −1.6%、新屋銷售 56.2 萬（低於共識約 14%）、GDPNow 從 1.5% 降到 0.8%，但 ZB 當天持平、黃金只回升 0.7%、VIX 大降。判斷：通膨年增創三年高、1 月升息定價約 85%，債市沒有把弱成長數據當成降息理由。**新增調整 W52-3（待驗證）**：升息循環中（最近一次動作是升息、下次會議升息定價 ≥ 70%），同日 ≥ 2 項成長數據大幅低於預期，不當成劇本三的觸發；要另有通膨降溫或升息定價下降才算傳導。驗證：之後每遇這種日子記 ZB、ES 與升息定價，ZB ≤ +0.2% 且 ES 不跌＝成立（12/23 是第一個觀察點）。
- **落點**：ES 7,454 在劇本二帶（7,384～7,495）上半，比中心 7,439 高 15 點；NQ 28,193 回到劇本二帶（下緣 28,113），也在劇本三帶（上緣 28,232）內；ZB 105.91 在劇本一、二帶；VIX 15.68 在劇本二帶（15.07～17.64），低於劇本一帶下緣 15.76；黃金 3,639 回到劇本一、二帶，仍低於劇本三帶下緣 3,641；USD/JPY 161.72 三條帶都在。
- **W52-1（聖誕週 VIX 疊加 −3 個百分點）**：VIX 對起點 −9.8%，比疊加後的劇本二中心（−5.9%，16.36）低，離沒疊加的中心（−2.9%，16.88）更遠；週收再判。
- **W52-2（AI 專屬利空時 NQ 的中心）**：NQ 回到原劇本二帶內（高過下緣 0.28%），帶的條件目前不成立；但用 W52-2 的中心（ES 中心＋本週 NQ−ES 差 −0.84 個百分點＝+0.09%，28,138）比原中心（+1.18%，28,444）離收盤近（差 0.20 對 0.90 個百分點）。週收兩項都記。

- **跟選擇權比**（12/24 到期價平，固定時點：ES 台北 06:00、NQ 05:39、ZB 05:24）：ES 10.4%（12/22 12.8%）→ 到期前（約 0.8 個日曆日）±0.50%；NQ 14.7%（19.6%）→ ±0.71%；ZB 8.0%（8.3%）→ ±0.39%。週五到週三（5 個日曆日）的實際漲跌對 12/18 隱含 1σ：ES 0.83 倍、NQ 0.15 倍、ZB 0.53 倍。PCE 過關、假期前，三項隱含波動都下降（判斷）。
- **改判的距離**：ES 週收要跌回 7,370 以下＝再跌 1.12%，約 2.2 個剩餘隱含 1σ，純波動算約 1%；劇本權重給一＋三合計 3%。ES 若跌破起點，ZB 目前 −0.53% → 判劇本一；ZB 要再漲 0.53%（約 1.4 個剩餘 1σ）才會判劇本三。
- **VIX 期限與 SKEW**：9 天 12.75＜30 天 15.68＜3 個月 19.16（正斜率），SKEW 154.8（極端，12/22 150.7）（系統讀數 12/23 22:32 UTC）。判斷：指數波動再降，尾部避險需求反而升。
- **相關性（20 個交易日 11/25–12/23，系統收盤快照）**：ES–ZB −0.62、NQ–ES 0.96、USD/JPY–ZB −0.13、黃金–ZB −0.08。系統讀數：風險環境 38.5、防禦（12/23）；去槓桿監控 12/22 已降溫、HY 利差 28 天 −6bp、亮燈「NQ 與黃金 10 日內同跌 2 天」；系統波動環境本週 A（核心 PCE），每小時評估已轉 C（12/24–12/29 沒有月度重要數據），MOVE 85.1。
- **尾部清單**：去槓桿型壓力日、股債同跌都沒發生；30 年 5.42%（尾部線 5.50%）；VIX 最高 17.31（線 30）；USD/JPY 最高 161.91（干預位置 163.5～164.0 沒到）；原油 81.26（亞洲時段巴斯拉油港附近有油輪遭不明飛行物擊中、無傷亡）；新增觀察：晶片出口管制法案 1/1 前要決定（簽署 → 中國反制），在週收之後。
- **週四（12/24）剩下的**：日本 11 月服務業生產者物價（台北 07:50）、植田對經團連演講（東京午後、時間未定）；美股美東 13:00 提早收、期貨 13:15；12/25 休市。

### 12/23 06:41　週二收盤：NQ −1.1%（晶片出口管制、輝達評級），信心指數 92.2 遠低於預期；仍像劇本二但轉弱（權重 17／82／1）

- **時點**：12/22（週二）美東 17:00 收盤快照（ES、NQ、ZB 為 3 月合約，黃金 2 月合約）。換月檢查 ES、NQ、ZB、黃金都沒有新的換月。
- **諮商會消費者信心（台北 23:00）**：12 月 **92.2**，預期 102.0，11 月修正為 102.4（原 103.3）；現況指數 119.9（前 131.3）、預期指數 73.8（前 83.0，跌破常被視為衰退門檻的 80）（investingLive 12/22）。系統公布後 30 分反應：ES 7,370.25 → 7,384.75（+0.20%）、NQ +0.25%、ZB −0.06%、ZN +0.02%。大幅低於預期，股債都沒有成長恐慌式的反應（判斷：假期前流動性薄，焦點在 1 月升息定價與 AI 股）。
- **里奇蒙 Fed 製造業（台北 23:00）**：12 月 +4，預期 +4、前值 +3；新訂單 −3（前 +2）、就業 +10（前 +6）（investingLive 12/22）。
- **20 年期公債增額標售 130 億（台北 12/23 02:00）**：得標殖利率 5.440%（11 月新發 5.459%）、投標倍數 2.80（11 月 2.63，前六次平均 2.64）；競標得標中間接 61.6%、直接 32.2%、交易商 6.3%（TreasuryDirect 12/22 標售結果；investingLive 同）。交易商承接很少＝需求強；尾差（對發行前殖利率）**待補**。判斷：劇本一寫的「20 年標售疲弱」沒有出現。
- **中國 LPR（12/21）、ADP 每週就業（12/22）**：實際值**待補**（這次仍沒查到有日期的稿）。
- **美東收盤（系統 17:00 快照，對上週收 12/18）**：ES 7,390（+0.26%；當天 −0.37%）、NQ 27,872（−0.85%；當天 −1.07%）、ZB 105.91（−0.53%；當天 −0.18%）、黃金 3,614（−1.64%）、USD/JPY 161.66（−0.07%）、VIX 17.35（−0.2%；當天 +2.1%）；美元指數 106.13（−0.30%）、原油 84.49（+4.2%；當天 +3.2%）、銅 5.48（+0.2%）。現貨：標普 7,318.07（−0.42%）、那指 100 27,528.26（−1.33%）、道瓊 49,785.97（−0.04%）、羅素 2000 2,676.87（−0.70%）（investingLive 12/22 收盤稿）。
- **盤中（30 分快照）**：ES 美東 12:30 最低 7,350（低於起點 7,370），收盤前收回；NQ 同時最低 27,617（對起點 −1.76%）；VIX 美東 08:30 最高 18.12，沒碰 20；ZB 在 105.84～106.16 窄幅，標售（美東 13:00）前後 106.00～106.03，沒有明顯反應。
- **原因（有日期的報導）**：11 個類股 9 個上漲，能源 +1.74% 領漲，資訊科技 −2.19% 是主要拖累。國會通過收緊對中國 AI 晶片出口的法案（報導沒寫總統是否已簽署），標普全球把輝達評級從 AA 調降到 AA−、展望負向；作者追蹤的 27 檔 AI 股在歐洲收盤時全部下跌（光學／網通盤中平均 −9.1%、半導體設備 −6.0%）。原油：沙烏地能源設施遇襲、伊朗相關航運中斷，盤中最高 85.08，為 12/3 以來最高（investingLive 12/22）。
- **殖利率（財政部 12/22）**：2 年 4.85%（−1bp）、10 年 5.02%（持平）、20 年 5.44%（持平）、30 年 **5.41%**（持平）；investingLive 收盤稿 30 年 5.417%（+1.7bp）。30 年守在 5.40% 上，離 5.50% 尾部線約 9bp。
- **Fed 1 月**：CME FedWatch **待補**（無人值守，不開瀏覽器）。

**劇本對照（第 2 天，起點 12/18 收、已過 52%）**

| 劇本 | 每天看 | 12/22 | 方向 |
|---|---|---|---|
| 一 利率上行壓股 | 30 年 5.40%、20 年標售、ZB | 30 年 5.41%、標售強、ZB −0.18% | 價格像、驅動不像 |
| 二 聖誕行情延續 | VIX < 17.4、NQ 不落後 | VIX 17.35、NQ −1.07% | 仍判二、轉弱 |
| 三 反彈回吐 | ES < 7,253、NQ 落後、ZB 漲、VIX > 20 | 只有 NQ 落後 | 驅動出現、傳導沒有 |

- 照判定規則目前仍是劇本二（ES 對 12/18 收 +0.26%）。劇本權重（依已過 52% 的走勢更新）：7／91／1 → **17／82／1**；劇本一升是因為 ZB 已 −0.53%：ES 只要跌回起點下，判定就落在劇本一。
- **機制**（判斷）：當天 ES、ZB 同跌，價格上像劇本一，但壓股的是 AI 類股專屬利空（出口管制＋評級）與油價，20 年標售需求反而強；週收若判成劇本一，會是「價格符合、驅動不符」，週六列進沒預期到的機制。劇本三的驅動（AI 疑慮再起）出現了，但它寫的傳導（資金回到公債、VIX 回 20、黃金與美債一起漲）都沒出現：債市被油價與 1 月升息定價壓住，沒有避險買盤。
- **W52-1 的前提鬆動**（判斷）：聖誕週季節性的條件是「窗口內沒有央行決議與財政／地緣觸發」，12/22 出現地緣觸發（沙烏地能源設施遇襲、原油 +3.2%）。週六檢驗 W52-1 時一併記下這一點。
- **落點**：ES 7,390 在劇本二帶下緣（7,384）上方 6 點；NQ 27,872 跌出劇本二帶（下緣 28,113），落在劇本一（27,433～28,159）與劇本三（27,324～28,232）帶內；ZB 105.91 在劇本一、二帶；VIX 17.35 在劇本一、二帶（劇本三下緣 17.40）；黃金 3,614 低於劇本二、三帶下緣（3,615／3,641）。
- **新增調整 W52-2（待驗證）**：判定照 ES 是劇本二，NQ 卻已在劇本二帶外——劇本二的 NQ 中心（+1.18%）來自同狀態窗口的一般漲勢，沒有涵蓋 AI 類股專屬利空。本週兩天的 NQ−ES 差合計 −1.11 個百分點（12/21 −0.42、12/22 −0.69）。規則：週中出現只打 AI／半導體的消息時，劇本二的 NQ 中心改成「ES 中心＋當週已實現的 NQ−ES 差」；驗證：W52 週收 NQ 在原劇本二帶外、ES 在帶內＝成立一次，之後遇同類週再記。

- **跟選擇權比**（12/24 到期價平，固定時點：ES 台北 06:00、NQ 05:51、ZB 05:37）：ES 12.8%（12/21 12.6%）→ 到期前（約 1.8 個日曆日）±0.90%；NQ 19.6%（17.9%）→ ±1.38%；ZB 8.3%（9.5%）→ ±0.58%。週五到週二（4 個日曆日）的實際漲跌對 12/18 隱含 1σ：ES 0.21 倍、NQ 0.49 倍、ZB 0.59 倍。NQ 隱含波動升最多（AI 股），ZB 隱含在標售後回落（判斷：標售過關，剩 PCE）。
- **改判的距離**：ES 週收要跌回 7,370 以下＝再跌 0.26%，約 0.29 個剩餘隱含 1σ，純波動算約 39%；劇本權重給一＋三合計 18%。權重看的是「目前走勢比較像哪個劇本」，選擇權看的是「純波動下週收跌回起點的機率」；週收以判定規則為準。
- **VIX 期限與 SKEW**：9 天 15.00＜30 天 17.35＜3 個月 20.13（正斜率），SKEW 150.7（極端，持平）（系統讀數 12/22 22:14 UTC）。判斷：指數波動低、尾部避險需求仍高。
- **相關性（20 個交易日至 12/22，系統收盤快照）**：ES–ZB −0.63、NQ–ES 0.95、USD/JPY–ZB −0.14、黃金–ZB −0.07。系統讀數：風險環境 37.0、防禦（12/22）；去槓桿監控 12/21 已降溫、HY 利差 28 天 −11bp（12/18 +37bp），12/22 **待補**；系統波動環境 A（12/23 核心 PCE），MOVE 86.9。
- **尾部清單**：去槓桿型壓力日沒發生（當天股債同跌但幅度小：ES −0.37%、ZB −0.18%）；30 年 5.41%（尾部線 5.50%）；VIX 最高 18.12（線 30）；USD/JPY 最高 161.69（干預位置 163.5～164.0 沒到）；原油 84.49（新增觀察：中東供給風險，推升通膨預期就站在劇本一那邊）。

### 12/22 06:41　週一收盤：ES +0.6%、NQ 落後（晶片出口管制），30 年過 5.40%；像劇本二（權重 7／91／1）

- **時點**：12/21（週一）美東 17:00 收盤快照（ES、NQ、ZB 為 3 月合約，黃金 2 月合約）。換月檢查 ES、NQ、ZB、黃金都沒有新的換月。
- **中國 LPR（台北 09:00）**：預期 1 年 3.0%、5 年 3.5% 不變；實際**待補**（官方公告這次沒有抓到）。
- **芝加哥 Fed 全國活動指數（台北 21:30）**：11 月 **−0.15**（10 月修正為 0.00），3 個月平均 −0.05（FRED 12/21）；共識**待補**。略低於零＝成長略低於趨勢。公布前後 30 分快照 ES +0.05%、ZB −0.09%，報導沒有把它列為當天的走勢原因（判斷：影響小）。
- **美東收盤（系統 17:00 快照，對上週收 12/18）**：ES 7,417（+0.64%）、NQ 28,173（+0.22%）、ZB 106.09（−0.35%）、黃金 3,635（−1.08%）、USD/JPY 161.59（−0.12%）、VIX 17.00（−2.2%）；美元指數 106.18（−0.25%）、原油 81.86（+1.0%）、銅 5.50（+0.5%）。現貨：標普 7,349.16（+0.66%）、那指 100 27,897.92（+0.26%）、道瓊 49,804.99（+0.45%）、羅素 2000 2,695.66（+0.32%）（investingLive 12/21 收盤稿）。
- **盤中（30 分快照）**：NQ 在歐洲時段最高 28,301，美東中午前後跌到 28,014（低於起點 28,112），收盤前收回；ES 最低 7,385，沒有跌破起點；VIX 盤中最高 17.91。
- **原因（有日期的報導）**：11 個類股有 10 個上漲，通訊服務、能源領漲，只有必需消費下跌；AI 與半導體股走弱：參議院週末一致通過《出口管制現代化法案》，眾議院週一收盤後以 331–0 通過、送總統簽署（尚未表態）。法案禁止最先進晶片（含 Blackwell）對中國發照、要求晶片追蹤、收緊半導體設備對中國的銷售與維修；盤中 KLA −3.8%、應用材料 −3.2%、Lam −3.1%、Astera Labs −6.7%，輝達幾乎持平；通用汽車 +7.4%、福特 +5.3%（investingLive 12/21）。投票在收盤後，亞洲晶片股先反應。
- **殖利率（財政部 12/21）**：2 年 4.86%（+5bp）、5 年 4.86%（+4bp）、10 年 5.02%（+4bp）、30 年 **5.41%**（+4bp）；30 年越過 5.40%（劇本一的第一道線），10 年回到 5% 以上，短端升得多、2–10 年利差略收窄。報導沒有單一原因：原油續漲（WTI 結算 81.67，+1.2%）、週三還有通膨數據；美元對 7 個主要貨幣跌了 6 個（investingLive 12/21）。高盛資管同日表示 2027 年有空間升息兩次（investingLive 12/21）。判斷：利率上行是「通膨＋升息定價」型，不是避險賣債。
- **Fed 1 月**：CME FedWatch **待補**（無人值守，不開瀏覽器）。

**劇本對照（第 1 天，起點 12/18 收、已過 27%）**

| 劇本 | 每天看 | 12/21 | 方向 |
|---|---|---|---|
| 一 利率上行壓股 | 30 年 5.40%、ZB | 30 年 5.41%、ZB −0.35% | 驅動出現，股市沒跌 |
| 二 聖誕行情延續 | VIX < 17.4、NQ 不落後 | VIX 17.00、NQ 落後 ES | 支持（NQ 落後） |
| 三 反彈回吐 | ES < 7,253、NQ 落後、ZB 漲、VIX > 20 | 只有 NQ 落後 | 反對 |

- 照判定規則目前是劇本二（ES 對 12/18 收 +0.64%）。劇本權重（依已過 27% 的走勢更新）：15／68／17 → **7／91／1**。
- **機制部分不符**（判斷）：劇本二寫的是「AI 疑慮反轉＋季度結算後部位歸零 → 避險了結 → 小漲」，實際是 AI 與半導體股被出口管制拖累、資金輪動到其他類股，大盤照漲。NQ 落後本來是劇本三的訊號，但這天沒有帶動避險（ZB、黃金都跌，VIX 降）。週二起 NQ 若續落後、半導體跌勢擴大，劇本三的觸發（AI 疑慮再起）才算成形。
- **劇本一**：30 年越過 5.40%，驅動出現；股市沒跟跌，ES–ZB 20 日相關 −0.63（12/18 系統讀數 −0.48），W51-4（負相關深時利率不壓股）的條件更強。12/23 的 20 年標售與核心 PCE 是劇本一的關卡。
- **落點**：ES 7,417、NQ 28,173、VIX 17.00 都在劇本二帶內（ES 7,384～7,495；NQ 28,113～28,775，接近下緣；VIX 15.07～17.64）；ZB 106.09 在劇本一（104.93～106.34）與劇本二（105.04～107.19）的重疊處；黃金 3,635 低於劇本三帶下緣（3,641）。三個劇本都沒預期到「美元走弱、黃金續跌」（判斷）。

- **跟選擇權比**（12/24 到期價平，固定時點：ES 台北 06:00、NQ 05:54、ZB 05:38）：ES 12.6%（12/18 11.6%）→ 到期前（約 2.8 個日曆日）±1.11%；NQ 17.9%（16.7%）→ ±1.58%；ZB 9.5%（8.5%）→ ±0.84%。週五到週一（3 個日曆日）的實際漲跌對 12/18 隱含 1σ：ES 0.61 倍、NQ 0.15 倍、ZB 0.46 倍。三項隱含波動都比週五高（判斷：核心 PCE 落在到期前）。
- **改判的距離**：ES 週收要跌回 7,370 以下＝再跌 0.63%，約 0.57 個剩餘隱含 1σ，純波動算約 28%；劇本權重給一＋三合計 8%。兩者看的東西不同：權重是「目前走勢比較像哪個劇本」，選擇權是「純波動下週收跌回起點的機率」；週收以判定規則為準。
- **VIX 期限與 SKEW**：9 天 14.83＜30 天 17.00＜3 個月 19.89（正斜率），SKEW 150.7（極端，12/18 147.4）（系統讀數 12/21 22:16 UTC）。判斷：指數波動低、尾部避險需求仍高。
- **相關性（20 個交易日 11/24–12/21，系統收盤快照）**：ES–ZB −0.63、NQ–ES 0.95、USD/JPY–ZB −0.14、黃金–ZB −0.06。系統讀數：風險環境 33.7、防禦（12/21）；去槓桿監控最新一筆是 12/18（已降溫、HY 利差 28 天 +37bp），12/21 **待補**。系統波動環境 A（12/23 有核心 PCE 這類政策定義型數據），MOVE 86.9。
- **尾部清單**：去槓桿型壓力日、股債同跌都沒發生；30 年殖利率 5.41%（尾部線 5.50%）；VIX 收 17.00（線 30）；USD/JPY 30 分快照最高 161.73（干預位置 163.5～164.0 沒到）。

</details>

<details markdown="block">
<summary>各劇本 × 各資產落點與案例（同狀態窗口 n=131／98／64＋聖誕週 21 年）</summary>

### 方法

- **劇本的案例**＝同狀態、同特徵的歷史 4 日窗口：2005 起，起點 VIX 14～22（現在 17.39）、前 5 日標普漲 ≥ 2.0／2.5／3.0%（現在 +3.3%，三個相鄰門檻）、股債 60 日相關為負（現在 −0.32），去重疊。每個窗口用判定規則分給一個劇本。
- **中心**＝三個門檻裡該劇本窗口中位數，再取中位數；**標準差**＝該劇本窗口的標準差，取三門檻中位數；**落點帶**＝中心 ± 標準差（約 68%），不再疊加週 1σ（標準差已含期間波動）。
- 狀態最接近的 2 個窗口只列參考，不進中心（12/16 留一法實測：只用中位數的誤差較小）。
- **事件疊加**：聖誕週只疊加在 VIX 劇本二（−3.0 個百分點，見下）；PCE／GDP 不疊加（系統 30 分反應 n=5 在 ±0.3% 內）。其餘各格調整「無」。
- 資料：Yahoo Finance 日線（標普代表 ES、那指 100 代表 NQ、30 年殖利率換算 ZB〔ZB% ≈ −12.83 × 殖利率變動百分點〕、黃金期貨連續近月、USD/JPY、VIX）。

### 各資產落點（上週收＝12/18 美東 17:00）

#### ES 標普期貨（7,370）

| 劇本 | 門檻 2／2.5／3 中位數 | 中心 | 標準差 | 落點帶 | 調整 |
|---|---|---|---|---|---|
| 一 利率上行壓股 | −0.69%／−0.86%／−0.65% | **−0.69%**（7,320） | ±0.82% | 7,259–7,380 | 無 |
| 二 聖誕行情延續 | +0.94%／+0.98%／+0.93% | **+0.94%**（7,439） | ±0.75% | 7,384–7,495 | 無 |
| 三 反彈回吐、避險回流 | −1.53%／−1.59%／−1.51% | **−1.53%**（7,257） | ±1.10% | 7,176–7,338 | 無 |

#### NQ 那指期貨（28,112）

| 劇本 | 門檻 2／2.5／3 中位數 | 中心 | 標準差 | 落點帶 | 調整 |
|---|---|---|---|---|---|
| 一 | −1.12%／−1.35%／−0.94% | **−1.12%**（27,796） | ±1.29% | 27,433–28,159 | 無 |
| 二 | +1.18%／+1.18%／+1.18% | **+1.18%**（28,444） | ±1.18% | 28,113–28,775 | 無 |
| 三 | −1.19%／−1.10%／−1.40% | **−1.19%**（27,778） | ±1.62% | 27,324–28,232 | 無 |

#### ZB 30 年美債（106.47）

| 劇本 | 門檻 2／2.5／3 中位數 | 中心 | 標準差 | 落點帶 | 調整 |
|---|---|---|---|---|---|
| 一 | −0.65%／−0.78%／−1.21% | **−0.78%**（105.64） | ±0.66% | 104.93–106.34 | 無 |
| 二 | −0.33%／−0.33%／−0.22% | **−0.33%**（106.11） | ±1.01% | 105.04–107.19 | 無 |
| 三 | +1.01%／+1.08%／+1.17% | **+1.08%**（107.62） | ±0.68% | 106.89–108.34 | 無 |

#### 黃金（3,675）

| 劇本 | 門檻 2／2.5／3 中位數 | 中心 | 標準差 | 落點帶 | 調整 |
|---|---|---|---|---|---|
| 一 | +0.38%／+0.32%／+1.09% | **+0.38%**（3,689） | ±2.34% | 3,603–3,775 | 無 |
| 二 | +0.41%／+0.33%／+0.26% | **+0.33%**（3,687） | ±1.95% | 3,616–3,759 | 無 |
| 三 | +0.85%／+0.76%／+0.77% | **+0.77%**（3,703） | ±1.68% | 3,641–3,765 | 無 |

#### USD/JPY（161.78）

| 劇本 | 門檻 2／2.5／3 中位數 | 中心 | 標準差 | 落點帶 | 調整 |
|---|---|---|---|---|---|
| 一 | +0.40%／+0.42%／+0.63% | **+0.42%**（162.45） | ±0.99% | 160.84–164.06 | 無（163.5 以上有干預風險，見尾部） |
| 二 | +0.07%／+0.08%／−0.01% | **+0.07%**（161.90） | ±1.29% | 159.81–163.98 | 無 |
| 三 | −0.45%／−0.81%／−0.78% | **−0.78%**（160.51） | ±1.18% | 158.60–162.43 | 無 |

#### VIX（17.39）

| 劇本 | 門檻 2／2.5／3 中位數 | 中心 | 標準差 | 落點帶 | 調整 |
|---|---|---|---|---|---|
| 一 | +3.02%／−0.31%／−0.35% | **−0.31%**（17.34） | ±9.07% | 15.76–18.91 | 無 |
| 二 | −2.94%／−4.22%／−2.94% | **−5.94%**（16.36） | ±7.39% | 15.07–17.64 | 聖誕週疊加 −3.0 |
| 三 | +11.15%／+11.35%／+11.08% | **+11.15%**（19.33） | ±11.09% | 17.40–21.26 | 無 |

- VIX 劇本二的疊加：聖誕週案例裡起點 VIX < 18 且判劇本二的 8 次（2005、2010、2013、2014、2016、2019、2023、2025），VIX 中位數 −5.94%（−20.15、−14.52、−9.75、−9.57、−2.31、+0.72、+2.23、+3.74）；同狀態全年窗口的劇本二中心 −2.94%，差 −3.0 個百分點。這 8 次的窗口內沒有央行意外或財政僵局（2013 縮減購債、2024 鷹派降息都發生在起點日收盤前，不算窗口內）。

### 機率的基準率

| 門檻（前 5 日標普） | n | 劇本一 | 劇本二 | 劇本三 |
|---|---|---|---|---|
| 漲 ≥ 2.0% | 131 | 22（17%） | 77（59%） | 32（24%） |
| 漲 ≥ 2.5% | 98 | 16（16%） | 61（62%） | 21（21%） |
| 漲 ≥ 3.0% | 64 | 9（14%） | 43（67%） | 12（19%） |
| 全部 4 日窗口（不分狀態） | 1,378 | 229（17%） | 811（59%） | 338（25%） |

第二組（起點前 2 日像哪個劇本）：三個門檻裡前 2 日像劇本二的窗口分別有 123、92、59 個，劇本一／二／三是 21／71／31、15／56／21、9／38／12；前 2 日像劇本一或三的窗口每個門檻只有 2～6 個，所以第二組跟第一組幾乎一樣。

### 參考：狀態最接近的窗口（門檻 2.5%，不進中心）

| 劇本 | 窗口 | VIX | 前 5 日標普 | ES | NQ | ZB | 黃金 | USD/JPY | VIX |
|---|---|---|---|---|---|---|---|---|---|
| 一 | 2021-12-27→12-31 | 17.7 | +3.7% | −0.52% | −1.49% | −0.24% | +1.09% | +0.24% | −2.60% |
| 一 | 2010-11-04→11-10 | 18.5 | +3.1% | −0.19% | 0.00% | −2.48% | +0.13% | +1.77% | −0.27% |
| 二 | 2015-10-09→10-15 | 17.1 | +3.3% | +0.45% | +1.10% | +0.69% | +2.36% | −0.73% | −6.03% |
| 二 | 2010-03-05→03-11 | 17.4 | +3.1% | +1.01% | +1.87% | −0.26% | −2.36% | +0.35% | +3.67% |
| 三 | 2007-12-24→12-31 | 18.6 | +3.5% | −1.88% | −2.05% | +2.04% | +2.72% | −2.08% | +20.97% |
| 三 | 2025-03-25→03-31 | 17.1 | +2.9% | −2.85% | −4.98% | +0.55% | +4.09% | −0.02% | +29.91% |

### 聖誕週案例庫（聖誕節前最後 4 個交易日，2005–2025）

知識庫〈聖誕週跨資產反應判讀框架〉（12/20 新建）。干擾由官方會議頁與有日期的報導查證。

| 年 | 起點 VIX | 前 5 日 | 劇本 | ES | NQ | ZB | 黃金 | USD/JPY | VIX | 窗口內干擾 |
|---|---|---|---|---|---|---|---|---|---|---|
| 2005 | 11.4 | −0.0% | 二 | +0.69 | +1.12 | +1.15 | −0.12 | −0.75 | −9.75 | 紐約地鐵罷工 |
| 2006 | 10.6 | +0.7% | 一 | −0.82 | −2.37 | −0.67 | +0.83 | +0.83 | +7.17 | 日銀維持 |
| 2007 | 22.6 | −1.5% | 二 | +2.85 | +4.88 | −0.96 | +1.22 | +0.80 | −17.84 | 大摩次貸減記、TAF 標售 |
| 2008 | 47.3 | +1.3% | 一 | −1.93 | −1.69 | −1.13 | −1.45 | +1.39 | −6.61 | 日銀降息、車廠紓困 |
| 2009 | 21.7 | −0.4% | 二 | +2.18 | +3.46 | −2.94 | −0.60 | +0.74 | −10.19 | 醫改、二房援助 |
| 2010 | 16.1 | +0.3% | 二 | +1.03 | +0.54 | −0.85 | +0.10 | −1.23 | +2.23 | 起點日愛爾蘭降評 |
| 2011 | 24.9 | −2.5% | 二 | +4.98 | +3.26 | −3.37 | +0.65 | +0.19 | −16.81 | 金正日死訊、歐央 LTRO |
| 2012 | 15.6 | +1.3% | 三 | −1.39 | −1.75 | +0.91 | −0.65 | +0.57 | +14.58 | 財政懸崖 B 計畫撤回、日銀寬鬆 |
| 2013 | 13.8 | +1.6% | 二 | +1.25 | +1.80 | +0.15 | −2.51 | +0.08 | −9.57 | 起點日縮減購債 |
| 2014 | 16.8 | +1.3% | 二 | +1.00 | +0.36 | −0.28 | −1.77 | +1.28 | −14.52 | GDP 5.0% |
| 2015 | 20.7 | −0.3% | 二 | +2.76 | +2.39 | −0.69 | +1.03 | −1.86 | −23.96 | 無明顯 |
| 2016 | 11.7 | +0.2% | 二 | +0.06 | +0.10 | +0.06 | −0.75 | +0.43 | −2.31 | 柏林攻擊、日銀維持 |
| 2017 | 9.5 | +1.1% | 一 | −0.25 | −0.74 | −1.14 | +1.05 | +0.67 | +3.88 | 稅改通過 |
| 2018 | 25.6 | −3.4% | 三 | −7.66 | −9.12 | +0.98 | +1.46 | −1.97 | +41.01 | 聯準會升息、關門 |
| 2019 | 12.6 | +1.6% | 二 | +1.01 | +1.39 | +0.15 | +1.80 | −0.15 | +0.72 | 彈劾、英央日銀維持 |
| 2020 | 21.6 | +1.2% | 三 | −0.17 | −0.21 | +0.46 | −0.30 | +0.51 | −0.19 | 英國變種病毒 |
| 2021 | 21.6 | −1.9% | 二 | +2.28 | +3.21 | −1.12 | +0.38 | +0.70 | −16.74 | Omicron、Manchin |
| 2022 | 22.4 | −4.3% | 二 | +0.71 | −0.89 | −2.62 | +0.36 | −3.39 | −6.91 | 日銀放寬殖利率區間 |
| 2023 | 12.6 | +2.6% | 二 | +0.30 | +0.28 | +0.19 | +1.40 | −0.46 | +3.74 | PCE 偏冷 |
| 2024 | 27.6 | −3.5% | 二 | +2.86 | +2.77 | −1.36 | −0.67 | +1.57 | −48.33 | 起點日鷹派降息、PCE 偏冷 |
| 2025 | 16.9 | −1.8% | 二 | +2.32 | +2.55 | +0.01 | +3.17 | +0.38 | −20.15 | 日銀升息、GDP 4.3% |

- 劇本次數 一 3、二 15、三 3（n=21）；扣掉窗口內有央行政策衝擊的 5 年（2008、2011、2012、2018、2022）後 一 2、二 13、三 1（n=16）。干擾沒有把劇本二灌水，反而是干擾年才出現劇本三。
- 中位數：ES +1.00%、NQ +0.54%、ZB −0.67%、黃金 +0.36%、USD/JPY +0.43%、VIX −6.91%（全年 4 日窗口：ES +0.30%、VIX −0.97%）。
- 用法：季節性只用在機率（W52-1）與 VIX 劇本二；其他資產的中心用同狀態窗口，不再疊加聖誕週（兩者的 ES 劇本二中心 +0.94% 與聖誕週全體 +1.00% 已經接近，判斷：再疊會重複算）。
- 起點 VIX 15～18、前 5 日漲的年份：2010（ES +1.03%）、2012（−1.39%，財政懸崖談判破局）、2014（+1.00%）。沒有財政或央行意外的兩次都是劇本二、ES 約 +1.0%；有觸發的那次是劇本三。

</details>

<details markdown="block">
<summary>背景：W51 結果、系統讀數、選擇權隱含、知識庫、相關性</summary>

### 現況（12/18 美東收盤）

**上週（W51）結果**：劇本二「超跌反彈」成立，方向對、幅度錯（ES 對 12/15 收 +5.79%，劇本二中心 +1.88%）。觸發是 12/17 輝達 +12% 帶動的 AI 疑慮反轉，加上 12/18 四巫日；長端殖利率照樣上行，但沒有壓到股市。日銀 12/18 以 7 比 2 升到 1.50%（12/21 生效），植田不給步調，日圓當天只動 +0.17%。

| 資產 | 12/18 收 | 週漲跌（對 12/11） | 本週 1σ（4 天） |
|---|---|---|---|
| ES | 7,370 | +3.11% | 7,140–7,600 |
| NQ | 28,112 | +5.61% | 26,908–29,315 |
| ZB | 106.47 | −1.19% | 105.28–107.66 |
| 黃金 | 3,675 | −2.09% | 3,550–3,800 |
| USD/JPY | 161.78 | +0.25% | 161.02–162.54 |
| VIX | 17.39 | −25.2% | 13.31–21.47 |

- 財政部收盤殖利率（12/18）：2 年 4.81%、10 年 4.98%、30 年 5.37%；對 12/11 分別 +7、+10、+11bp。
- 美元指數 106.45（週 +0.90%，連八週漲）；原油 81.07（週 +5.4%，油輪遇襲）。
- 現貨標普 7,301.33，12/16～18 連三天單日漲逾 1%，2025 年 4 月以來最強的三天。
- 1σ＝近 20 個交易日日報酬標準差 × √4（本週 4 個交易日）。ES 的 20 日實現波動 29.3%（系統，12/18），是一年的 92.6 百分位，所以 1σ 比平常寬。

### 主軸：反彈之後的聖誕週

- **沒有央行決議**：聯準會 12/9 已升到 4.00–4.25%，下一次 1/27–28；FedWatch 1 月再升 1 碼約 84%（12/18 二手引述，12/15 約 80%；CME 原站待補）。歐央 12/17 升到存款利率 2.75%，英央 12/17 以 5 比 4 維持 4.00%，日銀 1.50% 自 12/21 生效（會後定價 3 月再升約 65%）。
- **數據集中在 12/23（台北 21:30）**：GDP 第三季第三次估計（共識 4.3%）、11 月 PCE（整體月增 0.0%、年增 3.7%；核心月增 0.2%、年增 3.3%）、所得與支出、耐久財；23:00 新屋銷售。12/22 23:00 諮商會信心（共識 102.0、前值 103.3）。系統經濟日曆本週只有 20 年標售一筆，日程以官方（BEA、Census、Conference Board、TreasuryDirect）為準。
- **公債供給**：20 年期增額 130 億（12/22，台北 12/23 02:00）、2 年浮動利率 280 億與 5 年 TIPS 240 億（12/23）；2／5／7 年期在 12/28～29，不在本週（12/24 公告金額）。
- **休市**：美股 12/24 13:00（美東）提早收、12/25 休市；SIFMA 建議美債 12/24 14:00 提早收；CME 股價指數期貨 12/24 12:15（芝加哥）提早收。
- **財政**：政府撥款已延到 2027-03-19，本週沒有關門期限（2018 聖誕週的觸發之一不在）。
- **財報**：只有 Paychex、KB Home。

### 用到的系統知識

| 來源 | 重點 | 用在 |
|---|---|---|
| 知識庫：聖誕週跨資產反應判讀框架（12/20 建，n=21） | 劇本二 15/21（扣掉央行衝擊年 13/16）；劇本三的 3 次都有明確觸發；起點 VIX<18 的劇本二 VIX 中位數 −5.9% | 機率 W52-1、VIX 劇本二疊加 |
| 知識庫：危機解除後回補與 Risk-On 判讀框架（觀察中，n=1） | 確認＝VIX 期限回到正斜率、3 天漲幅不吐回、根本原因事件後撐住；失效＝跌破上週五低點、VIX 回到上週五收以上、黃金與美債一起漲 | 劇本二確認、劇本三的每天看 |
| 知識庫：買預期賣事實（驗證 23、否證 1） | 預期中的事件公布後走勢常反向 | PCE 符合共識時的讀法（判斷） |
| 知識庫：數據前的部位布局（引用 262 次、信心 0.8） | 重要數據前先布局 | 12/22～23 的走勢只記不判 |
| 研究頁〈AI 融資壓力時間表〉（11/27） | 12/8～2/5 是高壓測試段（價格與利差波動）；融資真正卡住最可能 2027-10～2028-01 | 劇本三的驅動 |
| 去槓桿監控（12/18） | 脆弱度低、「已降溫」（12/15～17 防禦中）；HY 利差 28 天 +37bp（12/15 +46bp）；市場溫度 43.6 | 劇本二確認中、尾部 |
| 風險環境指數（12/18） | 32.6 防禦（12/15～17 Risk-Off 22.7～24.5） | 劇本二確認中 |
| 市場狀態（12/18） | B（MOVE 87） | — |
| 選擇權情緒（12/18） | VIX9D 14.29＜VIX 17.39＜VIX3M 20.29（正斜率）；SKEW 147.4（極端） | 劇本二確認；劇本三尾部 |
| 評分矩陣（最後一筆 12/17） | ES −4.41、NQ −5.44、ZB +1.34、黃金 −1.25、VIX +3.39、流動性 −7.25 | 只當背景：反映 12/15 前的跌勢（判斷） |
| PCE／GDP 公布反應（系統，2026-07～11，n=5） | 30 分 ES −0.26～+0.14%、ZB −0.28～+0.23% | 落點不疊加數據效果 |

- W51 每日紀錄也是系統知識：權重 15／52／33 → 8／89／2 → 6／94／0 → 2／98／0；兩項新的待驗證調整（W51-3 AI 疑慮型反彈的幅度、W51-4 負相關時利率不壓股）本週都會遇到。

### 選擇權隱含（12/24 到期價平，12/18 美東收盤前快照）

| 資產 | 價平 IV | 到期前幅度（約 5.9 個日曆日） | 劇本加權的週收分布 |
|---|---|---|---|
| ES | 11.6% | ±1.48% | 中心 +0.28%、標準差約 1.30% |
| NQ | 16.7% | ±2.13% | — |
| ZB | 8.5% | ±1.08% | 中心 −0.16%、標準差約 1.09% |

- ES 的隱含幅度比劇本加權的分布略寬（判斷：假期週的隱含波動通常帶風險溢酬）；ZB 兩者幾乎一樣。落點帶沒有因為選擇權調整。

### 各資產

- **美股**：ES 7,370、NQ 28,112。上週的漲幅一半以上在 12/17（輝達、AI 用量消息），12/18 四巫日續漲；美光財報後 −6% 沒有擋住大盤。本週劇本二的帶（ES 7,384～7,495）比上週收高，劇本三的帶（7,176～7,338）在 12/17 收（7,253）附近。
- **美債**：ZB 106.47、30 年 5.37%。上週最高 5.38%（12/17），5.40% 是本週的第一道線、5.50% 是尾部線。股債 20 日相關 −0.48：債跌時股漲，利率上行目前是風險偏好的結果（W51-4 待驗證）。
- **黃金**：3,675，上週 −2.1%（美元連八週漲、避險需求退潮）。三個劇本的黃金帶完全重疊，本週不靠黃金判斷。
- **日圓**：USD/JPY 161.78。日銀升息後日圓沒有升，靠的是美債殖利率與美元；163.5～164.0 是 7/30 干預位置，12/11 財務大臣曾警告「果斷行動」。12/23 日銀 10 月會議紀要、12/25 東京 CPI（週收後）。
- **VIX**：17.39，一週從 25.4 降到 17.4。劇本三的帶從 17.40 起，VIX 回到上週收以上就是劇本三的方向（危機解除框架的失效條件之一）。

### 相關性

| 組合 | 數值 | 讀法 |
|---|---|---|
| ES–ZB 20 日（系統，12/18） | −0.48 | 負相關加深（12/11 −0.37、12/15 −0.29）：債跌股漲，股債同跌（劇本一）的基準條件不利 |
| 標普–ZB 60 日（Yahoo 日線換算，12/18） | −0.32 | 機率的狀態條件（取股債負相關的窗口） |

### 壓力日

- W51 五天沒有股、債、金同跌的去槓桿型壓力日；W50 的疊加區間（n=3）仍待驗證。系統訊號「NQ 與黃金 10 日內同跌 2 天」有亮，但都不是三者同跌（判斷：不算壓力日）。

</details>

<details markdown="block">
<summary>執行計畫：日曆、檢查點、盯盤價位、本週要驗證的調整</summary>

### 檢查點（台北時間）

| 時間 | 事件 | 看什麼 | 動作 |
|---|---|---|---|
| 12/21 09:00 | 中國 LPR | 1 年 3.0%、5 年 3.5%（預期不變） | 只記錄 |
| 12/21 21:30 | 芝加哥 Fed 全國活動指數 | 共識待補 | 只記錄 |
| 12/22 06:30 | 週間更新 | 週一收盤、劇本對照第 1 天 | 更新報價、加一欄 |
| 12/22 23:00 | 諮商會消費者信心 | 102.0（前值 103.3） | 只記錄 |
| 12/23 02:00 | 20 年期增額標售 130 億 | 得標利率對發行前、投標倍數 | 只記錄（劇本一的訊號） |
| 12/23 06:30 | 週間更新 | 週二收盤、劇本對照第 2 天 | 更新 |
| 12/23 21:30 | GDP、PCE、所得支出、耐久財 | 核心 PCE 月增 0.2%（前值 0.3%） | PCE 色條 |
| 12/23 23:00 | 新屋銷售 | 64.9 萬（前值 70.1 萬） | 只記錄 |
| 12/24 06:30 | 週間更新 | 週三收盤、PCE 當天的讀法 | 更新 |
| 12/24 21:30 | 初領失業金 | 前值 18.1 萬（共識待補） | 只記錄 |
| 12/25 02:00 | 美股提早收（13:00 美東） | 週收＝12/24 美東 17:00 快照 | — |
| 12/25 06:30 | 週收回填 | 機械判定劇本、記分卡 | 回填 |

- 排程照舊是台北週二～週六 06:30；12/26（週六）那次沒有新收盤（12/25 休市），只補待補項。
- 事件當天的讀法等美東 17:00 收盤後再定；盤中只記過程。PCE 只記公布前後 30 分與當天收盤，不計分、不加總。

### 盯盤價位

| 資產 | 上週收 | 價位 | 意義 |
|---|---|---|---|
| ES | 7,370 | 7,384～7,495 | 劇本二落點帶（中心 7,439） |
| ES | 7,370 | 7,253 | 12/17 收；跌破＝劇本三的訊號 |
| ES | 7,370 | 7,176～7,338 | 劇本三落點帶（中心 7,257） |
| ES | 7,370 | 7,140／7,600 | 週 1σ |
| NQ | 28,112 | 28,113～28,775／27,324～28,232 | 劇本二／三落點帶 |
| ZB | 106.47 | 106.47 | 上週收：ES 跌時判一或三的分界 |
| ZB | 106.47 | 107.0 | 劇本三的每天看 |
| ZB | 106.47 | 104.93～106.34／106.89～108.34 | 劇本一／三落點帶 |
| 30 年殖利率 | 5.37% | 5.40%／5.50% | 劇本一的線／尾部線 |
| VIX | 17.39 | 17.40 | 劇本三落點帶下緣＝上週收 |
| VIX | 17.39 | 20／30 | 劇本三的每天看／尾部線 |
| USD/JPY | 161.78 | 163.5～164.0 | 7/30 干預位置 |
| USD/JPY | 161.78 | 161.02／162.54 | 週 1σ |
| 黃金 | 3,675 | 3,550／3,800 | 週 1σ（三個劇本的帶重疊，不判劇本） |

### 本週要驗證的調整

| 調整 | 目前 | 本週怎麼驗 |
|---|---|---|
| W50-1 落點分兩欄記 | 觀察 2/2 | 本週沒有單一事件窗口（PCE 不計分），只記週收；不計次 |
| W50-2 壓力日疊加區間 | 待驗證 0 次 | 遇到股、債、金同跌的壓力日才記 |
| W50-3 黃金另看壓力日 | 待驗證 0 次 | 同上 |
| W50-4 日圓換算加美元指數 | 觀察 1/2 | 週收比兩項式與只用 ZB 的誤差 |
| W51-1 大跌週後反彈遇打折訊號取 0 | 觀察 0/1 | 本週不是大跌週後；不計次 |
| W51-2 同步升息週加碼劇本一 | 觀察 0/1 | 本週沒有央行決議；不計次 |
| W51-3 AI 疑慮型下跌後的反彈幅度 | 待驗證 | 本週不是下跌後的反彈劇本；若週中 AI 消息主導再記 |
| W51-4 負相關深時利率不壓股 | 待驗證 | ES–ZB 20 日相關 −0.48；記週收判定是否為劇本一 |
| W52-1 聖誕週季節性 | 待驗證 | 週收是否判劇本二；VIX 是否落在劇本二帶（15.07～17.64） |

- 採用門檻：同一項驗證 ≥ 3 次且成立 ≥ 2/3 採用；≥ 3 次且成立 ≤ 1/3 否決；其餘繼續觀察。

</details>

<details markdown="block">
<summary>資料來源與方法</summary>

### 資料來源與方法

- **價格**：個人交易系統的行情快照（美東 17:00 收盤；盤中每 30 分）。上週收＝12/18 美東 17:00；週收＝12/24 美東 17:00（提早收盤日，該快照＝收盤價）。ES、NQ 為 3 月合約，黃金 2 月合約。
- **1σ**：近 20 個交易日日報酬的標準差 × √4（本週 4 個交易日）。
- **劇本案例**：Yahoo Finance 日線 2004-06～2026-12-18（標普 ^GSPC、那指 100 ^NDX、30 年殖利率 ^TYX、黃金期貨 GC=F、USD/JPY、VIX）。ZB＝−12.83 × 30 年殖利率變動（百分點），係數來自 W51 系統快照實測（R²=0.949）。窗口＝4 個交易日，去重疊；狀態＝起點 VIX 14～22、前 5 日標普漲 ≥ 2.0／2.5／3.0%、標普與 ZB 的 60 日相關為負。中心＝三門檻該劇本中位數的中位數，寬度＝標準差。
- **聖誕週案例**：同一份日線，每年聖誕節前最後 4 個交易日（2005–2025，n=21）；同週干擾由研究代理查證聯準會（federalreserve.gov 歷年 FOMC 頁）、日銀（boj.or.jp 歷年決議頁）、英國央行 12 月決議頁、日本財務省外匯干預紀錄，以及有日期的報導（CBS、NPR、PBS、CNBC、Bloomberg、Reuters 轉載等）。已寫成知識庫〈聖誕週跨資產反應判讀框架〉（12/20）。
- **公布反應**：系統 PCE／GDP 合併公布 2026-07～11 共 5 次，公布前一根到公布後 30 分。
- **選擇權隱含**：系統隱含波動曲面，12/24 到期的價平 IV（12/18 美東收盤前的固定時點），幅度＝IV × √(5.9／365)。
- **系統讀數**：去槓桿監控、風險環境、市場狀態、選擇權情緒（12/18）；評分矩陣最後一筆 12/17。
- **日程（官方）**：[BEA 發布日程](https://www.bea.gov/news/schedule)（GDP、所得支出 12/23 08:30 美東）、[Census 經濟指標日程](https://www.census.gov/economic-indicators/calendar-listview-2026.html)（耐久財、新屋銷售 12/23）、[Conference Board 消費者信心](https://www.conference-board.org/topics/consumer-confidence/)（12/22 10:00 美東）、[TreasuryDirect 標售查詢](https://www.treasurydirect.gov/TA_WS/securities/search?startDate=2026-12-18&endDate=2026-12-31&format=json)、[財政部 Q4 暫定標售日程](https://home.treasury.gov/system/files/221/TentativeAuctionScheduleQ42026.pdf)、[SIFMA 聖誕假期債市建議](https://www.sifma.org/news/press-releases/sifma-fixed-income-market-close-recommendations-in-the-u-s-the-u-k-and-japan-for-the-christmas-day-and-u-k-boxing-day-holidays-2026)（12/11）、[日銀會議日程](https://www.boj.or.jp/en/mopo/mpmsche_minu/index.htm)、[總務省 CPI 日程](https://www.stat.go.jp/english/data/cpi/1582.html)、[勞工部初領新聞稿](https://www.dol.gov/ui/data.pdf?release=20261210)（12/17 版）。
- **預期值**：[Global-View 聖誕週預告](https://global-view.com/gv-radar-christmas-week-pce/)（12/19）、[Trading Economics 週曆](https://tradingeconomics.com/articles/12182026183700.htm)（12/18）、[Schaeffer's 下週預告](https://www.schaeffersresearch.com/content/news/2026/12/17/the-week-ahead-inflation-gdp-data-close-out-christmas-week)（12/17）。
- **上週事實**：[日銀 12/18 聲明](https://www.boj.or.jp/en/mopo/mpmdeci/mpr_2026/k261218a.pdf)、[investingLive：日銀 7–2 升息後的訊號](https://investinglive.com/central-banks/bank-of-japan-signals-more-rate-hikes-after-7-2-vote-how-soon-is-the-next-one-alt-headlines/)（12/18）、[tradingnews：日銀升到 1.5% 後的 USD/JPY](https://www.tradingnews.com/news/usd-jpy-holds-161-40-after-boj-1-5-hike-ueda-silence-puts-162-25-usd-target-in-play)（12/18）、[bondstats 12/18 殖利率](https://www.bondstats.org/daily/2026-12-18/)、[vistapglobal 週收摘要](https://vistapglobal.com/wall-street-weekly-market-summary-december-18-2026-stocks-rally-into-record-options-expiry-as-anthropic-tops-2-trillion-and-the-fed-rethinks-its-dot-plot-amzn-ant-crwd-eprx-googl-nvda-p/)（12/18）、[Investing.com：四家央行與 2027 利率展望](https://investing.com/news/stock-market-news/fed-ecb-boe-and-boj-decisions-shape-global-rate-outlook-for-2027-93CH-5095579)（12/18，FedWatch 二手引述）、[NPR：撥款延到 3/19](https://www.npr.org/2026/12/11/nx-s1-6071977/government-funding-shutdown-deadline-senate-vote)（12/11）。
- **公開日曆**：週日早上執行時，公開經濟日曆還是上一週的檔，系統日曆本週只有 20 年標售一筆，所以日程以官方與上面幾篇有日期的預告稿為準。
- **待補**：CME FedWatch 原站讀數（無人值守不開瀏覽器）、芝加哥 Fed 指數與里奇蒙 Fed 的共識與前值、個人所得支出前值、20 年標售的發行前利率、初領失業金共識、CME 公債期貨 12/24 的收盤鐘點、日銀紀要公布鐘點。週間更新補。
- **限制**：同狀態窗口 n=64～131、聖誕週只有 21 次；劇本三的聖誕週案例 3 次都有特殊觸發，樣本外不一定適用；黃金連續近月有換月價差；ZB 用殖利率換算，不是期貨實價；假期週流動性薄，落點帶可能低估波動。

</details>

> 本文是個人研究與追蹤紀錄，不構成任何投資建議。
{: .prompt-warning }

<script>
(function(){function o(){var h=decodeURIComponent(location.hash.slice(1));if(!h)return;var t=document.getElementById(h);if(!t)return;
var d=t.closest('details');while(d){d.open=true;d=d.parentElement?d.parentElement.closest('details'):null;}t.scrollIntoView();}
window.addEventListener('hashchange',o);document.addEventListener('DOMContentLoaded',o);})();
</script>
