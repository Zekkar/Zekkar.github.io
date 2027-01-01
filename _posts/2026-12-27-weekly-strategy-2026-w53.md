---
title: "每週策略 2026-W53：元旦週，年末行情或回吐，分岔看 FOMC 紀要與長端利率"
date: 2026-12-27 05:32:00 +0800
last_modified_at: 2027-01-02 06:40:23 +0800
categories: [每週策略]
tags: [每週策略, 元旦週, 年末, FOMC 紀要, 美債, 美股, VIX]
description: "12/28–12/31（四天、1/1 休市）：同狀態窗口偏續漲（二約 60%），但每年最後 4 個交易日 2005–2025 只有 8/21 年標普上漲、VIX 中位數 +9.9%；三劇本 22／50／28，分岔看 12/30 FOMC 紀要與 30 年殖利率。落點：ES 劇本二 7,512～7,620、劇本三 7,346～7,500；ZB 劇本一 103.81～105.30、劇本三 106.04～107.38。"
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

<div class="wsx"><div class="status"><div class="st-v"><span class="wk">劇本判定</span><span class="verdict v1">劇本一：紀要偏鷹、利率壓股</span></div><div class="st-m"><span class="wk">判定規則（週收對 上週收）</span><span class="jd">週四 12/31 美東 17:00 對 12/24 美東 17:00：ES 漲（含持平）→ 二；ES 跌且 ZB 跌 → 一；ES 跌且 ZB 漲（含持平）→ 三</span></div><div class="st-t"><span class="wk">報價</span><span class="big">01/01 06:00（週收）</span><span class="wk">本週結束；待補（1 月升息定價 12/31 的值、伊朗報導鐘點、年底再平衡金額）不影響判定；下週見 W01（1/4–1/8，1/3 05:00 產）</span></div></div><ul class="lines"><li>劇本一（紀要偏鷹、利率壓股）成立：週收對 12/24 收 ES −2.41%、ZB −2.22%；方向對、幅度低估（ES 約 −1.9 個標準差），落點 2/6 命中。</li><li>初版 22／50／28 的機率分數 0.937（全猜 1/3＝0.667）；年末週季節性讓分數比沒調整的 1.113 好；每日權重 22 → 22 → 63 → 84 → 100。</li><li>驅動錯一半：紀要當天 30 年只 +1bp，殖利率急升在 12/31（精煉銅 15% 關稅、伊朗打擊報導，原油 +4.6%）；新增 W53-4、W53-5 待驗證。</li></ul><div class="lt-w"><table class="lt sc"><thead><tr><th>劇本</th><th>機制</th><th>判定（週收對 上週收）</th><th>機率 起點→最新</th><th>每天看</th></tr></thead><tbody><tr><th class="z1t">① 紀要偏鷹、利率壓股</th><td class="mech">12/30 FOMC 紀要顯示多數支持再升息（1 月升息定價約 85%）＋2／5／7 年期共 1,830 億標售 → 30 年殖利率突破 5.50%（12/24 5.43%）→ 估值壓縮，股債同跌</td><td>ES 跌、ZB 也跌</td><td>22% → <b>100%</b></td><td class="mech">30 年殖利率 5.50%、ZB；2／5／7 年標售尾差（台北 12/29 00:30、02:00，12/30 02:00）；紀要（12/31 03:00）；原油</td></tr><tr><th class="z2t">② 年末行情延續</th><td class="mech">VIX 14.8、美中休兵延長、AI 股回穩＋假期部位輕、聖誕行情窗口（12/24～1/5）→ 年末作帳、波動賣方續留 → 股市小漲</td><td>ES 收在上週收之上（含持平）</td><td>50% → <b>0%</b></td><td class="mech">ES 守住 7,494、NQ 不落後 ES、VIX 守在 16 以下、HY 利差續收窄、晶片法案的決定沒有打到 NQ</td></tr><tr><th class="z3t">③ 年底回吐、資金回債</th><td class="mech">5 天漲 3.3% 把聖誕行情提前用掉＋今年股債差約 16 個百分點（標普 +8.6%、ZB 約 −7.6%）的年底再平衡＋晶片出口管制法案決定 → 股市回吐、資金回到公債 → 股跌債漲、VIX 回到 17 以上</td><td>ES 跌、ZB 漲（含持平）</td><td>28% → <b>0%</b></td><td class="mech">ES 跌破 7,390（12/22 收）、NQ 落後、ZB 回到 106.5 以上、VIX 17 以上、黃金與美債同漲、總統對晶片法案的決定</td></tr></tbody></table></div><p class="lt-n">分岔檢查（中心差 ≥ 0.5 個 4 日 1σ 才算分得開，每對至少 2 項）：一對二 3 項（ES、NQ、ZB）、一對三 2 項（ZB、USD/JPY）、二對三 5 項（ES、NQ、ZB、USD/JPY、VIX）——通過</p><div class="tk-w"><div class="tk-hd"><b>劇本對照（對 上週收）</b><span class="wk">每天美東收盤後記一次，最新在上；漲跌都對 上週收</span></div><div class="tk" style="--lc:var(--p1)"><div class="tk-top"><span class="tk-d">12/31 週四收盤</span><span class="wk">台北 01/01 06:00・已過 100%</span><span class="tk-lean z1t">像 ① 紀要偏鷹、利率壓股</span></div><div class="tk-wt"><div class="tk-bar"><i class="b1" style="width:100%"></i><i class="b2" style="width:0%"></i><i class="b3" style="width:0%"></i></div><span class="tk-wl">權重 <b class="z1t">一 100%</b>／<b class="z2t">二 0%</b>／<b class="z3t">三 0%</b></span></div><div class="tk-mv"><div><span class="wk">ES</span><b>−2.41%</b></div><div><span class="wk">NQ</span><b>−2.73%</b></div><div><span class="wk">ZB</span><b>−2.22%</b></div><div><span class="wk">GC</span><b>−1.70%</b></div><div><span class="wk">USD/JPY</span><b>+0.61%</b></div><div><span class="wk">VIX</span><b>+19.37%</b></div></div><ul class="tk-n"><li>週收判劇本一（ES −2.41%、ZB −2.22%，對 12/24 收）</li><li>12/31 單日 ES −1.01%、ZB −1.72%，30 年 5.59%（+12bp）站上 5.50%。機制部分不符：劇本一寫的傳導（30 年突破 → 股債同跌）出現了，但觸發是精煉銅 15% 關稅（1/1 生效）與伊朗打擊報導（原油 +4.6%、銅 +9.8%），不是紀要</li><li>黃金 +1.5% 是跟著金屬漲，不是避險買債</li><li>劇本三的債市訊號整週沒出現</li></ul></div><div class="tk" style="--lc:var(--p1)"><div class="tk-top"><span class="tk-d">12/30 週三收盤</span><span class="wk">台北 12/31 06:00・已過 77%</span><span class="tk-lean z1t">像 ① 紀要偏鷹、利率壓股</span></div><div class="tk-wt"><div class="tk-bar"><i class="b1" style="width:84%"></i><i class="b2" style="width:1%"></i><i class="b3" style="width:15%"></i></div><span class="tk-wl">權重 <b class="z1t">一 84%</b>／<b class="z2t">二 1%</b>／<b class="z3t">三 15%</b></span></div><div class="tk-mv"><div><span class="wk">ES</span><b>−1.41%</b></div><div><span class="wk">NQ</span><b>−1.70%</b></div><div><span class="wk">ZB</span><b>−0.50%</b></div><div><span class="wk">GC</span><b>−3.13%</b></div><div><span class="wk">USD/JPY</span><b>+0.30%</b></div><div><span class="wk">VIX</span><b>+13.49%</b></div></div><ul class="tk-n"><li>照規則仍判一（ES −1.41%、ZB −0.50%，對 12/24 收）</li><li><b>驅動符合</b>：紀要寫「幾乎所有與會者」認為還要再升息、兩位認為可能要升超過一碼，7 年標售尾差 1.5bp</li><li>股市從 AI 個股擴散成全面下跌（道瓊 −0.98%、羅素 −1.53%）。機制部分不符：殖利率沒跟著升（30 年 +1bp 收 5.47%、2 年 −2bp），1 月升息機率約 85% 沒變，股市跌幅大多在紀要前，紀要後 30 分是股跌債漲（ES −0.18%、ZB +0.09%）</li><li>劇本三的股市訊號出現（ES 7,388 跌破 7,390、VIX 盤中 17.43），債市訊號沒有（ZB 105.19、黃金 −0.6%）</li></ul></div><div class="tk" style="--lc:var(--p1)"><div class="tk-top"><span class="tk-d">12/29 週二收盤</span><span class="wk">台北 12/30 06:00・已過 52%</span><span class="tk-lean z1t">像 ① 紀要偏鷹、利率壓股</span></div><div class="tk-wt"><div class="tk-bar"><i class="b1" style="width:63%"></i><i class="b2" style="width:18%"></i><i class="b3" style="width:18%"></i></div><span class="tk-wl">權重 <b class="z1t">一 63%</b>／<b class="z2t">二 18%</b>／<b class="z3t">三 18%</b></span></div><div class="tk-mv"><div><span class="wk">ES</span><b>−0.56%</b></div><div><span class="wk">NQ</span><b>−0.94%</b></div><div><span class="wk">ZB</span><b>−0.33%</b></div><div><span class="wk">GC</span><b>−2.52%</b></div><div><span class="wk">USD/JPY</span><b>+0.46%</b></div><div><span class="wk">VIX</span><b>+4.93%</b></div></div><ul class="tk-n"><li>照規則由三改判一（ES −0.56%、ZB −0.33%，對 12/24 收）</li><li><b>驅動符合</b>：7 年標售倍數 2.30 是 2021-12 以來最低、間接 50.5%（前 6 次平均 60.3%），10 年 +3bp 到 5.07%，ZB 美東開盤前一度 −1.0%（原因待補）</li><li><b>機制部分不符</b>：股市跌幅集中在 AI／記憶體（美光 −4.5%、Alphabet −1.6%），道瓊 −0.05%、羅素 −0.22%，不像利率壓估值的全面下跌，30 年收 5.46% 沒站上 5.50%</li><li>劇本三的訊號都沒出現（ZB 跌、VIX 15.55、黃金 −1.4%）</li></ul></div><div class="tk" style="--lc:var(--p3)"><div class="tk-top"><span class="tk-d">12/28 週一收盤</span><span class="wk">台北 12/29 06:00・已過 27%</span><span class="tk-lean z3t">像 ③ 年底回吐、資金回債</span></div><div class="tk-wt"><div class="tk-bar"><i class="b1" style="width:22%"></i><i class="b2" style="width:39%"></i><i class="b3" style="width:39%"></i></div><span class="tk-wl">權重 <b class="z1t">一 22%</b>／<b class="z2t">二 39%</b>／<b class="z3t">三 39%</b></span></div><div class="tk-mv"><div><span class="wk">ES</span><b>−0.15%</b></div><div><span class="wk">NQ</span><b>−0.26%</b></div><div><span class="wk">ZB</span><b>+0.09%</b></div><div><span class="wk">GC</span><b>−1.10%</b></div><div><span class="wk">USD/JPY</span><b>+0.43%</b></div><div><span class="wk">VIX</span><b>+4.12%</b></div></div><ul class="tk-n"><li>照規則暫判三（ES −0.15%、ZB +0.09%，離零都不到 0.15%）</li><li><b>機制不符</b>：下跌來自週末美國空襲古巴與大型科技股（Alphabet、Meta −1%、Tesla −2%），VIX 盤前 17.27 收回 15.43、黃金 −1.1%、ZB 沒到 106.5，不是年底再平衡回債</li><li>晶片法案總統不簽但讓它生效，費半反而收漲 0.8%。劇本一的驅動部分出現（2／5 年標售都有尾差、11 月商品逆差 1,627 億創紀錄），傳導沒出現（30 年只升 1bp、ZB 小漲）</li><li><b>劇本二差一點</b>：ES 只低於起點 0.15%，VIX 守在 16 下</li></ul></div></div><div class="lt-w"><table class="lt"><thead><tr><th>週收落點預期</th><th class="z1t">① 紀要偏鷹、利率壓股 22%</th><th class="z2t">② 年末行情延續 50%</th><th class="z3t">③ 年底回吐、資金回債 28%</th></tr></thead><tbody><tr><th>ES 標普期貨<br><span class="lt-r">上週收 7,494</span></th><td><b>7,440</b> <span class="lt-p">-0.7%</span><br><span class="lt-r">7,375–7,505</span></td><td><b>7,566</b> <span class="lt-p">+1.0%</span><br><span class="lt-r">7,512–7,620</span></td><td><b>7,423</b> <span class="lt-p">-1.0%</span><br><span class="lt-r">7,346–7,500</span></td></tr><tr><th>NQ 那指期貨<br><span class="lt-r">上週收 28,272</span></th><td><b>27,987</b> <span class="lt-p">-1.0%</span><br><span class="lt-r">27,659–28,315</span></td><td><b>28,580</b> <span class="lt-p">+1.1%</span><br><span class="lt-r">28,255–28,906</span></td><td><b>27,899</b> <span class="lt-p">-1.3%</span><br><span class="lt-r">27,450–28,348</span></td></tr><tr><th>ZB 30 年美債<br><span class="lt-r">上週收 105.72</span></th><td><b>104.55</b> <span class="lt-p">-1.1%</span><br><span class="lt-r">103.81–105.30</span></td><td><b>105.33</b> <span class="lt-p">-0.4%</span><br><span class="lt-r">104.33–106.34</span></td><td><b>106.71</b> <span class="lt-p">+0.9%</span><br><span class="lt-r">106.04–107.38</span></td></tr><tr><th>GC 黃金<br><span class="lt-r">上週收 3,647</span></th><td><b>3,681</b> <span class="lt-p">+0.9%</span><br><span class="lt-r">3,594–3,767</span></td><td><b>3,678</b> <span class="lt-p">+0.9%</span><br><span class="lt-r">3,604–3,753</span></td><td><b>3,706</b> <span class="lt-p">+1.6%</span><br><span class="lt-r">3,638–3,773</span></td></tr><tr><th>USD/JPY<br><span class="lt-r">上週收 161.94</span></th><td><b>162.87</b> <span class="lt-p">+0.6%</span><br><span class="lt-r">161.23–164.51</span></td><td><b>162.63</b> <span class="lt-p">+0.4%</span><br><span class="lt-r">160.79–164.48</span></td><td><b>161.36</b> <span class="lt-p">-0.4%</span><br><span class="lt-r">159.91–162.80</span></td></tr><tr><th>VIX<br><span class="lt-r">上週收 14.82</span></th><td><b>16.50</b> <span class="lt-p">+11.3%</span><br><span class="lt-r">15.11–17.89</span></td><td><b>15.08</b> <span class="lt-p">+1.8%</span><br><span class="lt-r">14.10–16.06</span></td><td><b>16.78</b> <span class="lt-p">+13.2%</span><br><span class="lt-r">15.16–18.40</span></td></tr></tbody></table></div><p class="lt-n">12/27 初版：中心＝同狀態的歷史 4 日窗口（2005 起、VIX 12～19、前 5 日標普漲 ≥2／2.5／3%、股債 60 日相關為負，去重疊 n=138／96／59）裡該劇本的中位數再取中位數；VIX 三個劇本另加年末週疊加 +4.7 個百分點、黃金 +0.8（每年最後 4 個交易日，n=21）。範圍＝中心 ± 該劇本窗口的標準差（約 68%）。FOMC 紀要不另疊加（紀要日 n=47，標普單日變動幅度中位數 0.41%，低於平常日 0.56%）。依據見細節「落點與案例」。</p><div class="panels"><div class="pc"><div class="pc-h"><span class="pc-name">ES 標普期貨</span><span><span class="pc-px">7,314</span> <span class="pc-chg">−2.41%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="ES 標普期貨本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="61.6" width="216.0" height="43.2"/><rect class="z2 tint" x="6.0" y="23.5" width="216.0" height="35.6"/><rect class="z3 tint" x="6.0" y="63.4" width="216.0" height="51.0"/><line class="prev" x1="6.0" y1="65.1" x2="222.0" y2="65.1"/><text class="lab" x="8.0" y="62.1">上週收</text><line class="ev" x1="42.0" y1="14.0" x2="42.0" y2="140.0"/><text class="lab" x="40.0" y="11.0" text-anchor="end">2/5年</text><line class="ev" x1="85.2" y1="14.0" x2="85.2" y2="140.0"/><text class="lab" x="87.2" y="11.0" text-anchor="start">7年</text><line class="ev" x1="130.2" y1="14.0" x2="130.2" y2="140.0"/><text class="lab" x="128.2" y="11.0" text-anchor="end">紀要</text><line class="ev" x1="163.5" y1="14.0" x2="163.5" y2="140.0"/><text class="lab" x="165.5" y="11.0" text-anchor="start">初領</text><path class="pl" pathLength="1" d="M6.0,65.1 L29.4,77.9 L30.3,78.4 L31.2,79.1 L32.1,80.7 L33.0,80.5 L33.9,79.5 L34.8,78.1 L35.7,75.7 L36.6,79.7 L37.5,74.2 L38.4,76.8 L39.3,77.6 L40.2,74.2 L41.1,73.6 L42.0,73.9 L42.9,74.2 L43.8,70.4 L44.7,70.2 L45.6,69.9 L46.5,68.8 L47.4,71.5 L48.3,68.6 L49.2,68.9 L72.6,71.8 L73.5,73.7 L74.4,73.7 L75.3,73.3 L76.2,71.0 L77.1,70.7 L78.0,71.0 L78.9,70.7 L79.8,72.4 L80.7,75.5 L81.6,75.2 L82.5,77.1 L83.4,76.6 L84.3,78.3 L85.2,79.0 L86.1,79.9 L87.0,82.8 L87.9,80.8 L88.8,80.0 L89.7,78.3 L90.6,78.6 L91.5,79.0 L92.4,79.0 L115.8,78.0 L116.7,77.4 L117.6,77.0 L118.5,74.9 L119.4,73.2 L120.3,73.9 L121.2,76.0 L122.1,75.0 L123.0,77.5 L123.9,78.5 L124.8,80.1 L125.7,91.5 L126.6,88.1 L127.5,94.4 L128.4,94.4 L129.3,98.9 L130.2,98.9 L131.1,103.6 L132.0,103.6 L132.9,106.9 L133.8,106.9 L134.7,100.2 L135.6,100.2 L159.0,107.2 L159.9,108.2 L160.8,108.2 L161.7,110.4 L162.6,110.4 L163.5,113.2 L164.4,113.2 L165.3,108.0 L166.2,108.0 L167.1,112.8 L168.0,112.8 L168.9,125.3 L169.8,125.3 L170.7,129.4 L171.6,129.4 L172.5,134.5 L173.4,134.5 L174.3,131.0 L175.2,131.0 L176.1,126.8 L177.0,126.8 L177.9,124.9 L178.8,124.9"/><rect class="zo" x="226.0" y="61.6" width="5.3" height="43.2"/><rect class="zo" x="231.3" y="23.5" width="5.3" height="35.6"/><rect class="zo" x="236.7" y="63.4" width="5.3" height="51.0"/><rect class="z1 zn" x="226.0" y="61.6" width="5.3" height="43.2" style="--dy:0.0px;--sy:1.000"/><rect class="z2 zn" x="231.3" y="23.5" width="5.3" height="35.6" style="--dy:0.0px;--sy:1.000"/><rect class="z3 zn" x="236.7" y="63.4" width="5.3" height="51.0" style="--dy:0.0px;--sy:1.000"/><text class="zl z2t" x="246" y="44.8">②</text><text class="zl z1t" x="246" y="86.7">①</text><text class="zl z3t" x="246" y="98.7">③</text><circle class="ring" cx="178.8" cy="124.9" r="3.5"/><circle class="dot" cx="178.8" cy="124.9" r="3.5"/></svg><p class="pc-cap"><i class="sw out"></i>週收落在：<b>低於路徑三</b></p></div><div class="pc"><div class="pc-h"><span class="pc-name">NQ 那指期貨</span><span><span class="pc-px">27,501</span> <span class="pc-chg">−2.73%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="NQ 那指期貨本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="65.1" width="216.0" height="46.2"/><rect class="z2 tint" x="6.0" y="23.5" width="216.0" height="45.8"/><rect class="z3 tint" x="6.0" y="62.8" width="216.0" height="63.2"/><line class="prev" x1="6.0" y1="68.1" x2="222.0" y2="68.1"/><text class="lab" x="8.0" y="65.1">上週收</text><line class="ev" x1="42.0" y1="14.0" x2="42.0" y2="140.0"/><text class="lab" x="40.0" y="11.0" text-anchor="end">2/5年</text><line class="ev" x1="85.2" y1="14.0" x2="85.2" y2="140.0"/><text class="lab" x="87.2" y="11.0" text-anchor="start">7年</text><line class="ev" x1="130.2" y1="14.0" x2="130.2" y2="140.0"/><text class="lab" x="128.2" y="11.0" text-anchor="end">紀要</text><line class="ev" x1="163.5" y1="14.0" x2="163.5" y2="140.0"/><text class="lab" x="165.5" y="11.0" text-anchor="start">初領</text><path class="pl" pathLength="1" d="M6.0,68.1 L29.4,88.2 L30.3,87.3 L31.2,89.0 L32.1,90.9 L33.0,89.0 L33.9,86.6 L34.8,85.0 L35.7,80.9 L36.6,88.6 L37.5,80.1 L38.4,84.3 L39.3,86.1 L40.2,81.7 L41.1,81.3 L42.0,82.6 L42.9,81.6 L43.8,76.8 L44.7,76.3 L45.6,76.4 L46.5,75.5 L47.4,77.1 L48.3,73.0 L49.2,73.3 L72.6,78.1 L73.5,81.1 L74.4,81.1 L75.3,81.5 L76.2,79.0 L77.1,77.7 L78.0,79.1 L78.9,77.9 L79.8,76.7 L80.7,75.4 L81.6,74.4 L82.5,78.2 L83.4,77.2 L84.3,80.2 L85.2,80.8 L86.1,83.6 L87.0,86.6 L87.9,86.7 L88.8,88.0 L89.7,86.2 L90.6,86.6 L91.5,87.6 L92.4,86.9 L115.8,80.4 L116.7,79.7 L117.6,79.4 L118.5,76.4 L119.4,73.9 L120.3,74.6 L121.2,77.3 L122.1,76.0 L123.0,78.4 L123.9,82.3 L124.8,90.9 L125.7,92.1 L126.6,92.1 L127.5,96.8 L128.4,96.8 L129.3,101.9 L130.2,101.9 L131.1,106.3 L132.0,106.3 L132.9,108.5 L133.8,108.5 L134.7,101.8 L135.6,101.8 L159.0,105.5 L159.9,107.6 L160.8,107.6 L161.7,111.0 L162.6,111.0 L163.5,115.3 L164.4,115.3 L165.3,108.3 L166.2,108.3 L167.1,112.7 L168.0,112.7 L168.9,127.1 L169.8,127.1 L170.7,129.9 L171.6,129.9 L172.5,134.5 L173.4,134.5 L174.3,130.6 L175.2,130.6 L176.1,125.9 L177.0,125.9 L177.9,122.4 L178.8,122.4"/><rect class="zo" x="226.0" y="65.1" width="5.3" height="46.2"/><rect class="zo" x="231.3" y="23.5" width="5.3" height="45.8"/><rect class="zo" x="236.7" y="62.8" width="5.3" height="63.2"/><rect class="z1 zn" x="226.0" y="65.1" width="5.3" height="46.2" style="--dy:0.0px;--sy:1.000"/><rect class="z2 zn" x="231.3" y="23.5" width="5.3" height="45.8" style="--dy:0.0px;--sy:1.000"/><rect class="z3 zn" x="236.7" y="62.8" width="5.3" height="63.2" style="--dy:0.0px;--sy:1.000"/><text class="zl z2t" x="246" y="49.9">②</text><text class="zl z1t" x="246" y="91.7">①</text><text class="zl z3t" x="246" y="103.7">③</text><circle class="ring" cx="178.8" cy="122.4" r="3.5"/><circle class="dot" cx="178.8" cy="122.4" r="3.5"/></svg><p class="pc-cap"><i class="sw z3"></i>週收落在：<b>路徑三</b></p></div><div class="pc"><div class="pc-h"><span class="pc-name">ZB 30 年美債</span><span><span class="pc-px">103.38</span> <span class="pc-chg">−2.22%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="ZB 30 年美債本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="81.2" width="216.0" height="41.3"/><rect class="z2 tint" x="6.0" y="52.5" width="216.0" height="55.6"/><rect class="z3 tint" x="6.0" y="23.5" width="216.0" height="37.3"/><line class="prev" x1="6.0" y1="69.6" x2="222.0" y2="69.6"/><text class="lab" x="8.0" y="66.6">上週收</text><line class="ev" x1="42.0" y1="14.0" x2="42.0" y2="140.0"/><text class="lab" x="40.0" y="11.0" text-anchor="end">2/5年</text><line class="ev" x1="85.2" y1="14.0" x2="85.2" y2="140.0"/><text class="lab" x="87.2" y="11.0" text-anchor="start">7年</text><line class="ev" x1="130.2" y1="14.0" x2="130.2" y2="140.0"/><text class="lab" x="128.2" y="11.0" text-anchor="end">紀要</text><line class="ev" x1="163.5" y1="14.0" x2="163.5" y2="140.0"/><text class="lab" x="165.5" y="11.0" text-anchor="start">初領</text><path class="pl" pathLength="1" d="M6.0,69.6 L29.4,74.8 L30.3,72.2 L31.2,72.2 L32.1,69.6 L33.0,67.0 L33.9,67.9 L34.8,67.9 L35.7,66.2 L36.6,67.9 L37.5,68.8 L38.4,65.3 L39.3,66.2 L40.2,68.8 L41.1,69.6 L42.0,71.3 L42.9,73.1 L43.8,72.2 L44.7,68.8 L45.6,69.6 L46.5,69.6 L47.4,69.6 L48.3,67.0 L49.2,67.0 L72.6,96.4 L73.5,95.5 L74.4,97.3 L75.3,94.7 L76.2,86.0 L77.1,81.7 L78.0,80.0 L78.9,81.7 L79.8,81.7 L80.7,78.3 L81.6,81.7 L82.5,79.1 L83.4,81.7 L84.3,78.3 L85.2,80.0 L86.1,82.6 L87.0,80.0 L87.9,80.0 L88.8,80.9 L89.7,80.0 L90.6,81.7 L91.5,80.0 L92.4,79.1 L115.8,86.9 L116.7,87.8 L117.6,83.4 L118.5,84.3 L119.4,86.0 L120.3,88.6 L121.2,87.8 L122.1,89.5 L123.0,83.4 L123.9,84.3 L124.8,84.3 L125.7,82.6 L126.6,82.6 L127.5,79.1 L128.4,79.1 L129.3,82.6 L130.2,82.6 L131.1,82.6 L132.0,82.6 L132.9,82.6 L133.8,82.6 L134.7,84.3 L135.6,84.3 L159.0,112.8 L159.9,113.7 L160.8,113.7 L161.7,110.2 L162.6,110.2 L163.5,106.8 L164.4,106.8 L165.3,111.1 L166.2,111.1 L167.1,115.4 L168.0,115.4 L168.9,124.9 L169.8,124.9 L170.7,123.2 L171.6,123.2 L172.5,125.8 L173.4,125.8 L174.3,132.7 L175.2,132.7 L176.1,132.7 L177.0,132.7 L177.9,134.5 L178.8,134.5"/><rect class="zo" x="226.0" y="81.2" width="5.3" height="41.3"/><rect class="zo" x="231.3" y="52.5" width="5.3" height="55.6"/><rect class="zo" x="236.7" y="23.5" width="5.3" height="37.3"/><rect class="z1 zn" x="226.0" y="81.2" width="5.3" height="41.3" style="--dy:0.0px;--sy:1.000"/><rect class="z2 zn" x="231.3" y="52.5" width="5.3" height="55.6" style="--dy:0.0px;--sy:1.000"/><rect class="z3 zn" x="236.7" y="23.5" width="5.3" height="37.3" style="--dy:0.0px;--sy:1.000"/><text class="zl z3t" x="246" y="45.7">③</text><text class="zl z2t" x="246" y="83.8">②</text><text class="zl z1t" x="246" y="105.4">①</text><circle class="ring" cx="178.8" cy="134.5" r="3.5"/><circle class="dot" cx="178.8" cy="134.5" r="3.5"/></svg><p class="pc-cap"><i class="sw out"></i>週收落在：<b>低於路徑一</b></p></div><div class="pc"><div class="pc-h"><span class="pc-name">GC 黃金</span><span><span class="pc-px">3,585</span> <span class="pc-chg">−1.70%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="GC 黃金本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="26.0" width="216.0" height="78.9"/><rect class="z2 tint" x="6.0" y="32.6" width="216.0" height="67.8"/><rect class="z3 tint" x="6.0" y="23.5" width="216.0" height="61.0"/><line class="prev" x1="6.0" y1="80.9" x2="222.0" y2="80.9"/><text class="lab" x="8.0" y="77.9">上週收</text><line class="ev" x1="42.0" y1="14.0" x2="42.0" y2="140.0"/><text class="lab" x="40.0" y="11.0" text-anchor="end">2/5年</text><line class="ev" x1="85.2" y1="14.0" x2="85.2" y2="140.0"/><text class="lab" x="87.2" y="11.0" text-anchor="start">7年</text><line class="ev" x1="130.2" y1="14.0" x2="130.2" y2="140.0"/><text class="lab" x="128.2" y="11.0" text-anchor="end">紀要</text><line class="ev" x1="163.5" y1="14.0" x2="163.5" y2="140.0"/><text class="lab" x="165.5" y="11.0" text-anchor="start">初領</text><path class="pl" pathLength="1" d="M6.0,80.9 L29.4,97.4 L30.3,96.6 L31.2,97.1 L32.1,99.3 L33.0,99.8 L33.9,101.6 L34.8,101.9 L35.7,96.9 L36.6,103.4 L37.5,99.1 L38.4,101.3 L39.3,99.2 L40.2,99.8 L41.1,101.3 L42.0,101.0 L42.9,100.6 L43.8,103.6 L44.7,99.3 L45.6,101.3 L46.5,100.4 L47.4,99.2 L48.3,98.4 L49.2,99.1 L72.6,98.8 L73.5,100.4 L74.4,99.8 L75.3,100.6 L76.2,100.6 L77.1,100.3 L78.0,100.0 L78.9,101.8 L79.8,107.3 L80.7,107.7 L81.6,113.5 L82.5,113.3 L83.4,116.8 L84.3,114.6 L85.2,119.2 L86.1,118.7 L87.0,121.0 L87.9,122.1 L88.8,122.7 L89.7,122.3 L90.6,122.0 L91.5,123.6 L92.4,122.5 L115.8,121.7 L116.7,122.8 L117.6,125.0 L118.5,127.5 L119.4,130.0 L120.3,130.2 L121.2,128.0 L122.1,121.2 L123.0,120.8 L123.9,120.4 L124.8,124.4 L125.7,131.1 L126.6,127.6 L127.5,134.0 L128.4,134.0 L129.3,134.5 L130.2,134.5 L131.1,129.4 L132.0,129.4 L132.9,132.7 L133.8,132.7 L134.7,132.7 L135.6,132.7 L159.0,113.4 L159.9,118.6 L160.8,118.6 L161.7,117.0 L162.6,117.0 L163.5,118.4 L164.4,118.4 L165.3,109.5 L166.2,109.5 L167.1,100.6 L168.0,100.6 L168.9,110.3 L169.8,110.3 L170.7,104.9 L171.6,104.9 L172.5,106.2 L173.4,106.2 L174.3,106.5 L175.2,106.5 L176.1,107.6 L177.0,107.6 L177.9,108.9 L178.8,108.9"/><rect class="zo" x="226.0" y="26.0" width="5.3" height="78.9"/><rect class="zo" x="231.3" y="32.6" width="5.3" height="67.8"/><rect class="zo" x="236.7" y="23.5" width="5.3" height="61.0"/><rect class="z1 zn" x="226.0" y="26.0" width="5.3" height="78.9" style="--dy:0.0px;--sy:1.000"/><rect class="z2 zn" x="231.3" y="32.6" width="5.3" height="67.8" style="--dy:0.0px;--sy:1.000"/><rect class="z3 zn" x="236.7" y="23.5" width="5.3" height="61.0" style="--dy:0.0px;--sy:1.000"/><text class="zl z3t" x="246" y="57.6">③</text><text class="zl z1t" x="246" y="69.6">①</text><text class="zl z2t" x="246" y="81.6">②</text><circle class="ring" cx="178.8" cy="108.9" r="3.5"/><circle class="dot" cx="178.8" cy="108.9" r="3.5"/></svg><p class="pc-cap"><i class="sw out"></i>週收落在：<b>低於路徑一</b></p></div><div class="pc"><div class="pc-h"><span class="pc-name">USD/JPY</span><span><span class="pc-px">162.93</span> <span class="pc-chg">+0.62%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="USD/JPY本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="23.5" width="216.0" height="79.1"/><rect class="z2 tint" x="6.0" y="24.3" width="216.0" height="89.0"/><rect class="z3 tint" x="6.0" y="64.7" width="216.0" height="69.8"/><line class="prev" x1="6.0" y1="85.6" x2="222.0" y2="85.6"/><text class="lab" x="8.0" y="82.6">上週收</text><line class="ev" x1="42.0" y1="14.0" x2="42.0" y2="140.0"/><text class="lab" x="40.0" y="11.0" text-anchor="end">2/5年</text><line class="ev" x1="85.2" y1="14.0" x2="85.2" y2="140.0"/><text class="lab" x="87.2" y="11.0" text-anchor="start">7年</text><line class="ev" x1="130.2" y1="14.0" x2="130.2" y2="140.0"/><text class="lab" x="128.2" y="11.0" text-anchor="end">紀要</text><line class="ev" x1="163.5" y1="14.0" x2="163.5" y2="140.0"/><text class="lab" x="165.5" y="11.0" text-anchor="start">初領</text><path class="pl" pathLength="1" d="M6.0,85.6 L29.4,67.1 L30.3,66.5 L31.2,67.4 L32.1,66.5 L33.0,69.1 L33.9,68.1 L34.8,68.0 L35.7,69.1 L36.6,69.2 L37.5,70.5 L38.4,71.0 L39.3,70.1 L40.2,69.6 L41.1,67.7 L42.0,68.2 L42.9,67.4 L43.8,68.4 L44.7,68.9 L45.6,69.2 L46.5,67.3 L47.4,66.9 L48.3,66.5 L49.2,68.8 L72.6,65.8 L73.5,67.4 L74.4,65.8 L75.3,65.8 L76.2,66.4 L77.1,66.3 L78.0,66.3 L78.9,67.4 L79.8,67.3 L80.7,67.7 L81.6,68.4 L82.5,67.8 L83.4,66.5 L84.3,67.3 L85.2,67.5 L86.1,67.1 L87.0,66.7 L87.9,66.9 L88.8,66.3 L89.7,66.1 L90.6,66.8 L91.5,66.2 L92.4,67.7 L115.8,72.5 L116.7,72.9 L117.6,72.9 L118.5,72.1 L119.4,72.1 L120.3,71.6 L121.2,72.8 L122.1,74.3 L123.0,77.3 L123.9,77.9 L124.8,77.5 L125.7,75.2 L126.6,73.8 L127.5,73.8 L128.4,74.6 L129.3,75.8 L130.2,75.5 L131.1,78.0 L132.0,74.4 L132.9,76.2 L133.8,74.8 L134.7,75.1 L135.6,74.0 L159.0,72.4 L159.9,71.9 L160.8,71.7 L161.7,70.9 L162.6,70.7 L163.5,69.3 L164.4,67.1 L165.3,66.4 L166.2,65.1 L167.1,66.8 L168.0,64.8 L168.9,63.9 L169.8,63.2 L170.7,62.9 L171.6,64.4 L172.5,62.2 L173.4,62.7 L174.3,61.5 L175.2,61.5 L176.1,61.5 L177.0,60.5 L177.9,60.7 L178.8,61.6"/><rect class="zo" x="226.0" y="23.5" width="5.3" height="79.1"/><rect class="zo" x="231.3" y="24.3" width="5.3" height="89.0"/><rect class="zo" x="236.7" y="64.7" width="5.3" height="69.8"/><rect class="z1 zn" x="226.0" y="23.5" width="5.3" height="79.1" style="--dy:0.0px;--sy:1.000"/><rect class="z2 zn" x="231.3" y="24.3" width="5.3" height="89.0" style="--dy:0.0px;--sy:1.000"/><rect class="z3 zn" x="236.7" y="64.7" width="5.3" height="69.8" style="--dy:0.0px;--sy:1.000"/><text class="zl z1t" x="246" y="66.6">①</text><text class="zl z2t" x="246" y="78.6">②</text><text class="zl z3t" x="246" y="103.1">③</text><circle class="ring" cx="178.8" cy="61.6" r="3.5"/><circle class="dot" cx="178.8" cy="61.6" r="3.5"/></svg><p class="pc-cap"><i class="sw z1"></i>週收落在：<b>路徑一、路徑二</b></p></div><div class="pc"><div class="pc-h"><span class="pc-name">VIX</span><span><span class="pc-px">17.69</span> <span class="pc-chg">+19.37%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="VIX本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="54.1" width="216.0" height="59.0"/><rect class="z2 tint" x="6.0" y="93.0" width="216.0" height="41.5"/><rect class="z3 tint" x="6.0" y="43.2" width="216.0" height="68.7"/><line class="prev" x1="6.0" y1="119.2" x2="222.0" y2="119.2"/><text class="lab" x="8.0" y="116.2">上週收</text><line class="ev" x1="42.0" y1="14.0" x2="42.0" y2="140.0"/><text class="lab" x="40.0" y="11.0" text-anchor="end">2/5年</text><line class="ev" x1="85.2" y1="14.0" x2="85.2" y2="140.0"/><text class="lab" x="87.2" y="11.0" text-anchor="start">7年</text><line class="ev" x1="130.2" y1="14.0" x2="130.2" y2="140.0"/><text class="lab" x="128.2" y="11.0" text-anchor="end">紀要</text><line class="ev" x1="163.5" y1="14.0" x2="163.5" y2="140.0"/><text class="lab" x="165.5" y="11.0" text-anchor="start">初領</text><path class="pl" pathLength="1" d="M6.0,119.2 L29.4,70.0 L30.3,69.8 L31.2,68.7 L32.1,67.7 L33.0,67.2 L33.9,71.7 L34.8,73.2 L35.7,75.9 L36.6,71.9 L37.5,91.2 L38.4,88.3 L39.3,89.1 L40.2,91.2 L41.1,95.0 L42.0,96.1 L42.9,97.8 L43.8,101.8 L44.7,98.9 L45.6,102.0 L46.5,103.5 L47.4,102.3 L48.3,106.3 L49.2,106.3 L72.6,95.7 L73.5,94.6 L74.4,94.6 L75.3,94.4 L76.2,97.2 L77.1,98.2 L78.0,98.4 L78.9,100.8 L79.8,105.2 L80.7,98.6 L81.6,103.5 L82.5,101.0 L83.4,102.3 L84.3,98.0 L85.2,98.0 L86.1,98.6 L87.0,93.1 L87.9,98.0 L88.8,101.0 L89.7,102.9 L90.6,103.5 L91.5,103.7 L92.4,103.7 L115.8,100.6 L116.7,99.9 L117.6,101.2 L118.5,102.9 L119.4,103.5 L120.3,104.2 L121.2,102.9 L122.1,102.9 L123.0,104.0 L123.9,106.5 L124.8,89.7 L125.7,88.5 L126.6,87.0 L127.5,84.9 L128.4,82.3 L129.3,73.8 L130.2,78.7 L131.1,71.5 L132.0,68.3 L132.9,63.9 L133.8,75.3 L134.7,77.0 L135.6,76.8 L159.0,59.4 L159.9,60.9 L160.8,56.2 L161.7,56.4 L162.6,54.3 L163.5,53.5 L164.4,54.1 L165.3,60.9 L166.2,48.2 L167.1,63.4 L168.0,45.0 L168.9,39.9 L169.8,36.3 L170.7,35.6 L171.6,23.5 L172.5,26.5 L173.4,38.4 L174.3,39.9 L175.2,42.4 L176.1,49.6 L177.0,53.0 L177.9,58.3 L178.8,58.3"/><rect class="zo" x="226.0" y="54.1" width="5.3" height="59.0"/><rect class="zo" x="231.3" y="93.0" width="5.3" height="41.5"/><rect class="zo" x="236.7" y="43.2" width="5.3" height="68.7"/><rect class="z1 zn" x="226.0" y="54.1" width="5.3" height="59.0" style="--dy:0.0px;--sy:1.000"/><rect class="z2 zn" x="231.3" y="93.0" width="5.3" height="41.5" style="--dy:0.0px;--sy:1.000"/><rect class="z3 zn" x="236.7" y="43.2" width="5.3" height="68.7" style="--dy:0.0px;--sy:1.000"/><text class="zl z3t" x="246" y="81.1">③</text><text class="zl z1t" x="246" y="93.1">①</text><text class="zl z2t" x="246" y="117.2">②</text><circle class="ring" cx="178.8" cy="58.3" r="3.5"/><circle class="dot" cx="178.8" cy="58.3" r="3.5"/></svg><p class="pc-cap"><i class="sw z1"></i>週收落在：<b>路徑一、路徑三</b></p></div></div><div class="key"><span><i class="kz"></i>最新路徑帶（12/27 初版（起點上週收））</span><span><i class="ko"></i>初版（12/27 初版）</span><span><i class="kd"></i>最新報價</span><span><i class="ke"></i>本週大事件</span><span>右欄 ①②③＝路徑一、二、三各自的週收落點帶（可重疊時並排）；數字是週收落進該帶的機率（01/01 06:00）</span></div></div>

## 本週事件：預期與實際

<div class="wsx"><div><div class="g-row"><div class="g-meta"><span class="g-time">12/31（四）03:00</span><b>FOMC 12 月紀要：當天 30 年殖利率</b> <span class="g-w">±1</span><span class="g-pre">12/30 收對 12/29 收（財政部 30 年）｜紀要日 n=47：ZB 單日變動幅度中位數 0.41%（約 3bp），升息循環中 n=22 中位數 -0.01%</span></div><div class="g-svg"><svg viewBox="0 0 400 64" role="img" aria-label="FOMC 12 月紀要：當天 30 年殖利率：預期與實際"><rect class="z3" x="11.0" y="22" width="124.7" height="20" rx="3"/><text class="inbar" x="73.3" y="36.5" text-anchor="middle">−1</text><text class="lab" x="73.3" y="58" text-anchor="middle">≤ −4bp 偏鴿</text><rect class="z2" x="137.7" y="22" width="124.7" height="20" rx="3"/><text class="inbar" x="146.7" y="36.5" text-anchor="start">0</text><text class="lab" x="200.0" y="58" text-anchor="middle">−4～+4bp</text><rect class="z1" x="264.3" y="22" width="124.7" height="20" rx="3"/><text class="inbar" x="326.7" y="36.5" text-anchor="middle">+1</text><text class="lab" x="326.7" y="58" text-anchor="middle">≥ +4bp 偏鷹</text><path class="exp" d="M200.0,6 l5,5 l-5,5 l-5,-5 Z"/><text class="lab" x="208.0" y="15" text-anchor="start">升息循環紀要日中位數≈0</text><circle class="act" cx="215.8" cy="32" r="6" style="--dx:-15.8px"/></svg></div><div class="g-res"><span class="badge s0">0</span> <span>實際 +1bp（5.46% → 5.47%）</span></div></div></div><div class="key"><span><i class="kx"></i>預期（共識／市場定價／基準）</span><span><i class="kd2"></i>實際</span><span>色條＝紀要當天 30 年殖利率落在哪格：+1 支持劇本一（偏鷹）、−1 支持劇本三（偏鴿）；不加總，判定看 ① 的劇本表</span></div><div style="overflow-x:auto"><table class="mini"><thead><tr><th class="t">時間</th><th>不計分的數據</th><th>預期</th><th>前值</th><th>實際</th></tr></thead><tbody><tr><td class="t">12/28 07:50</td><td>日銀 12 月會議意見摘要</td><td>—</td><td>—</td><td>多數支持續升息；點名日圓貶值推升物價</td></tr><tr><td class="t">12/28</td><td>美國空襲古巴無人機與飛彈設施（週末）</td><td>—</td><td>—</td><td>川普稱不預期再攻擊，除非古巴報復</td></tr><tr><td class="t">12/28</td><td>晶片出口管制法案：總統決定</td><td>—</td><td>—</td><td>不簽、不否決，未經簽署成為法律</td></tr><tr><td class="t">12/28 21:30</td><td>美國 11 月商品貿易逆差（初值）</td><td>1,457 億</td><td>1,503 億</td><td>1,627 億（10 月修正 1,497 億）</td></tr><tr><td class="t">12/28 21:30</td><td>11 月批發庫存（初值）</td><td>+0.5%</td><td>+1.0%</td><td>+0.2%（前值修正 +1.1%）</td></tr><tr><td class="t">12/28 23:30</td><td>達拉斯 Fed 製造業（12 月）</td><td>7.5</td><td>6.8</td><td>−1.9（生產 20.2）</td></tr><tr><td class="t">12/29 00:30</td><td>2 年期公債標售 690 億</td><td>4.860%（發行前）</td><td>—</td><td>4.864%、尾差 0.4bp、2.47 倍</td></tr><tr><td class="t">12/29 02:00</td><td>5 年期公債標售 700 億</td><td>4.880%（發行前）</td><td>—</td><td>4.888%、尾差 0.8bp、2.26 倍</td></tr><tr><td class="t">12/29 07:50</td><td>日本 11 月工業生產初值（月增）</td><td>+1.3%</td><td>−1.4%</td><td>+0.2%（年增 4.8%）</td></tr><tr><td class="t">12/29 07:50</td><td>日本 11 月零售（年增）</td><td>2.7%</td><td>3.6%</td><td>2.2%（前值修正 3.7%）</td></tr><tr><td class="t">12/29 22:00</td><td>Case-Shiller 20 城房價（10 月）</td><td>2.4%</td><td>2.6%</td><td>2.4%（全國 1.9%）</td></tr><tr><td class="t">12/29 22:00</td><td>FHFA 房價（10 月，月增）</td><td>+0.1%</td><td>0.0%</td><td>−0.6%（前值修正 +0.1%）</td></tr><tr><td class="t">12/30 02:00</td><td>7 年期公債標售 440 億</td><td>4.970%（發行前）</td><td>—</td><td>4.985%、2.30 倍、尾差 1.5bp</td></tr><tr><td class="t">12/30 22:45</td><td>芝加哥 PMI（12 月）</td><td>56.1</td><td>57.4</td><td>53.9（8 月以來最低）</td></tr><tr><td class="t">12/31（台北清晨）</td><td>精煉銅進口關稅（白宮命令）</td><td>—</td><td>—</td><td>15%、1/1 生效，2028 起 30%</td></tr><tr><td class="t">12/31 09:30</td><td>中國 12 月官方製造業／非製造業 PMI</td><td>49.3／49.7</td><td>49.4／49.7</td><td>49.5／50.0（新訂單 49.3）</td></tr><tr><td class="t">12/31 21:30</td><td>初領失業金</td><td>18.9 萬</td><td>18.1 萬</td><td>18.8 萬</td></tr><tr><td class="t">12/31（美東）</td><td>伊朗打擊報導（紐約時報）</td><td>—</td><td>—</td><td>考慮恢復大規模打擊、未定</td></tr><tr><td class="t">12/31 美東收盤後</td><td>加拿大汽車與零組件關稅</td><td>—</td><td>—</td><td>35%（白宮收盤後公布）</td></tr><tr><td class="t">1/1</td><td>元旦休市（美、日、中）</td><td>—</td><td>—</td><td>休市</td></tr></tbody></table></div></div>

## 修正時間線

<div class="wsx"><div class="tl" style="--n:5"><div class="tl-col"><span class="tl-d">12/27</span><span class="tl-l">初版</span><div class="bar"><div class="seg z1" style="height:22%;--i:0"><span>路徑一 22%</span></div><div class="seg z2" style="height:50%;--i:0"><span>路徑二 50%</span></div><div class="seg z3" style="height:28%;--i:0"><span>路徑三 28%</span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">一 22%／二 50%／三 28%：同狀態基準率兩組各半＋年末週季節性</span></div><div class="tl-col"><span class="tl-d">12/29</span><span class="tl-l">週一收盤</span><div class="bar"><div class="seg z1" style="height:22%;--i:1"><span>路徑一 22%</span></div><div class="seg z2" style="height:39%;--i:1"><span>路徑二 39%</span></div><div class="seg z3" style="height:39%;--i:1"><span>路徑三 39%</span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">權重 22／39／39；ES −0.15%、ZB +0.09%（對 12/24 收）</span></div><div class="tl-col"><span class="tl-d">12/30</span><span class="tl-l">週二收盤</span><div class="bar"><div class="seg z1" style="height:63%;--i:2"><span>路徑一 63%</span></div><div class="seg z2" style="height:18%;--i:2"><span>路徑二 18%</span></div><div class="seg z3" style="height:18%;--i:2"><span>路徑三 18%</span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">權重 63／18／18；ES −0.56%、ZB −0.33%（對 12/24 收）</span></div><div class="tl-col"><span class="tl-d">12/31</span><span class="tl-l">週三收盤</span><div class="bar"><div class="seg z1" style="height:84%;--i:3"><span>路徑一 84%</span></div><div class="seg z2" style="height:1%;--i:3"><span></span></div><div class="seg z3" style="height:15%;--i:3"><span>路徑三 15%</span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">權重 84／1／15；ES −1.41%、ZB −0.50%（對 12/24 收）</span></div><div class="tl-col"><span class="tl-d">01/01</span><span class="tl-l">週收</span><div class="bar"><div class="seg z1" style="height:100%;--i:4"><span>判定 劇本一</span></div><div class="seg z2" style="height:0%;--i:4"><span></span></div><div class="seg z3" style="height:0%;--i:4"><span></span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">權重 100／0／0；ES −2.41%、ZB −2.22%（對 12/24 收）→ 劇本一</span></div></div><div class="rvs"><details class="rv" open><summary>01/01　週收（週四收）：權重 84／1／15 → 100／0／0，判定劇本一</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>12/30 深夜白宮公布精煉銅進口 15% 關稅（1/1 生效）；12/31 紐約時報報導川普考慮恢復對伊朗的大規模打擊，布蘭特 +7.1%；初領失業金 18.8 萬符合預期、中國製造業 PMI 49.5；財政部 30 年 5.59%（+12bp）、2 年 4.98%（+15bp）；美東收盤單日 ES −1.01%、ZB −1.72%，對 12/24 收 ES −2.41%、ZB −2.22%</span></div><div class="cr"><span class="ck">改了什麼</span><span>權重 84／1／15 → 100／0／0；判定規則機械判定劇本一；起點機率、判定規則、落點不改（週收）；W53-1、W53-2 成立 1 次，W53-3、W52-4、W51-4 不成立 1 次，W52-5 記兩次（累計 1/2）；新增 W53-4、W53-5（待驗證）</span></div><div class="cr"><span class="ck">原因</span><span>ES 跌、ZB 跌＝劇本一。劇本一寫的傳導（30 年突破 5.50% → 股債同跌）在 12/31 出現，但觸發是油價與關稅推升的通膨預期，不是紀要（12/30 紀要當天 30 年 +1bp）；12/30 收時 ES、ZB 都還在劇本一帶內，週收跌出帶外的部分幾乎都在 12/31 這一天</span></div><div class="cr"><span class="ck">套用後</span><span>劇本一成立；ES 7,314、ZB 103.38、黃金 3,585 低於劇本一帶下緣，NQ 27,501 在劇本三帶內，USD/JPY 162.93、VIX 17.69 在劇本一帶內；落點命中 2/6、週 1σ 內 4/6（ZB、USD/JPY 在外）</span></div><div class="cr"><span class="ck">驗證</span><span>週末記分卡：劇本判定表、初版機率分數 0.937（全猜 1/3＝0.667，沒加季節性 1.113）；W01 起驗 W53-4（已定價的央行事件不當驅動）與 W53-5（能源／關稅衝擊日股債同跌）；1 月升息定價的變化待補</span></div></div></details><details class="rv"><summary>12/31　第 3 天（週三收）：權重 63／18／18 → 84／1／15</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>12/30：FOMC 紀要（12/8–9 會議）寫「幾乎所有與會者」認為還要再升息、兩位認為可能要升超過一碼；芝加哥 PMI 53.9（預期 56.1、前值 57.4，8 月以來最低）；7 年標售尾差 1.5bp（2023-12 以來最大）；美東收盤單日 ES −0.86%、NQ −0.76%、ZB −0.18%，對 12/24 收 ES −1.41%、ZB −0.50%</span></div><div class="cr"><span class="ck">改了什麼</span><span>劇本權重 63／18／18 → 84／1／15；仍判劇本一；紀要計分格填 0（30 年 +1bp）；起點機率、判定規則、落點都沒動</span></div><div class="cr"><span class="ck">原因</span><span>ES 跌、ZB 跌＝劇本一。驅動符合：紀要偏鷹。傳導只對一半：股市從 12/29 的 AI 個股下跌擴散成全面下跌（道瓊 −0.98%、羅素 −1.53%、約 86% 成分股收跌），像利率壓股；但殖利率沒有跟著升（2 年 −2bp、10 年 −1bp、30 年 +1bp 收 5.47%），1 月升息機率約 85% 沒變（二手引述），股市跌幅大多在紀要前（美東 13:59 SPY −1.03%），紀要後 30 分反而是股跌債漲（ES −0.18%、ZB +0.09%）。判斷：這兩天股跌的主因不是利率上行</span></div><div class="cr"><span class="ck">套用後</span><span>權重 84／1／15；ES 7,388、NQ 27,793 在一、三帶內，ES 比劇本一中心 7,440 低 0.7%；ZB 105.19 回到一帶內（上緣 105.30），也在二帶；黃金 3,532 低於三條帶下緣（最低 3,594）；VIX 16.82 高過二帶上緣 16.06，在一、三帶內</span></div><div class="cr"><span class="ck">驗證</span><span>週收（12/31 美東 17:00）ES 收回 7,494 以上改判二（再漲 1.43%＝1.73σ）；ES 收跌時 ZB 回到 105.72 以上改判三（再漲 0.51%＝0.77σ）；純波動（剩餘隱含、ES–ZB 相關 −0.59）一 74／二 4／三 22；看初領失業金、美債 14:00 提早收盤前後有沒有年底買債；週六記分卡記「劇本一的利率傳導有沒有出現」</span></div></div></details><details class="rv"><summary>12/30　第 2 天（週二收）：權重 22／39／39 → 63／18／18</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>12/29：7 年期 440 億得標 4.985%、倍數 2.30（2021-12 以來最低）；Case-Shiller 20 城 2.4%（符合預期）、FHFA 10 月 −0.6%（預期 +0.1%）；美光 −4.5%、Alphabet −1.6% 領跌；美東收盤單日 ES −0.40%、NQ −0.68%、ZB −0.41%，對 12/24 收 ES −0.56%、ZB −0.33%</span></div><div class="cr"><span class="ck">改了什麼</span><span>劇本權重 22／39／39 → 63／18／18；照判定規則由三改判一；起點機率、判定規則、落點都沒動</span></div><div class="cr"><span class="ck">原因</span><span>ES 跌、ZB 跌＝劇本一。驅動符合：2／5／7 年三檔標售都偏弱，7 年間接 50.5%（前 6 次平均 60.3%）、交易商 15.5%（11.4%），10 年 +3bp 到 5.07%。機制部分不符：股市跌幅集中在 AI／記憶體（Google 模型程式碼遭竊、中國記憶體競爭的報導），道瓊 −0.05%、羅素 −0.22%，不是利率壓估值的全面下跌；30 年收 5.46%，沒站上 5.50%</span></div><div class="cr"><span class="ck">套用後</span><span>權重 63／18／18；ES 7,452、NQ 28,006 在一、三帶內，低於二帶下緣；ZB 105.38 只在二帶，略高於一帶上緣 105.30；黃金 3,555 低於三條帶下緣；USD/JPY、VIX 在三帶重疊處</span></div><div class="cr"><span class="ck">驗證</span><span>ES 週收回到 7,494 以上改判二（剩餘隱含 ±0.89%，差 0.63σ）；ES 收跌時 ZB 回到 105.72 以上改判三（差 0.46σ）；純波動（ES–ZB 相關 −0.62）一 44／二 26／三 30；紀要當天 30 年 ±4bp 計分格；股市下跌有沒有擴散到道瓊、羅素</span></div></div></details><details class="rv"><summary>12/29　第 1 天（週一收）：權重 22／50／28 → 22／39／39</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>12/28：11 月商品貿易逆差 1,627 億（預期 1,457 億、紀錄）；達拉斯 Fed −1.9（預期 7.5）；2／5 年標售尾差 0.4／0.8bp；週末美國空襲古巴、晶片法案總統不簽但生效；美東收盤 ES −0.15%、NQ −0.26%、ZB +0.09%、VIX 15.43（對 12/24 收）</span></div><div class="cr"><span class="ck">改了什麼</span><span>劇本權重 22／50／28 → 22／39／39；起點機率、判定規則、落點都沒動</span></div><div class="cr"><span class="ck">原因</span><span>照判定規則 ES 跌、ZB 漲＝劇本三，但兩者離零都不到 0.15%；機制不符：下跌來自古巴空襲與大型科技股，VIX 沒到 17、黃金 −1.1%、ZB 沒到 106.5，不是再平衡回債。劇本一的驅動（標售偏弱）部分出現，傳導（ZB 跌）沒出現；劇本二的訊號大多還在（VIX 守 16 下、費半收漲），只差 ES 收回起點</span></div><div class="cr"><span class="ck">套用後</span><span>權重 22／39／39；ES 7,483、NQ 28,199 在一、三帶內，略低於二帶下緣；ZB 105.81 只在二帶；黃金 3,607 低於三帶下緣；VIX、日圓在三帶重疊處</span></div><div class="cr"><span class="ck">驗證</span><span>ES 週收回到 7,494 以上就改判二（剩餘隱含 ±1.09%，純波動約 44%）；ES 收跌時 ZB 轉跌就改判一；看 12/30 7 年標售、12/31 紀要（30 年 ±4bp 計分格）、VIX 能否站上 17</span></div></div></details><details class="rv"><summary>12/27　初版：22／50／28</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>W52 週收：ES 7,494（4 天 +1.7%、前 5 日標普 +3.3%）、VIX 14.82、30 年 5.43%；本週 4 個交易日、1/1 休市；12/30 FOMC 紀要、12/28～29 公債 2／5／7 年期標售</span></div><div class="cr"><span class="ck">改了什麼</span><span>定三劇本、判定規則（ES、ZB 對 12/24 收）、機率與落點；新增計分格（紀要當天 30 年殖利率）</span></div><div class="cr"><span class="ck">原因</span><span>同狀態 4 日窗口 一 17%／二 60%／三 23%（n=138／96／59），前 2 日像劇本二的第二組 16／60／24，兩組各半；年末週案例 6／8／7（n=21）取一半差距 +6／-10／+4</span></div><div class="cr"><span class="ck">套用後</span><span>ES 二 7,512～7,620、三 7,346～7,500；ZB 一 103.81～105.30、三 106.04～107.38；VIX 二 14.10～16.06、三 15.16～18.40</span></div><div class="cr"><span class="ck">驗證</span><span>每天收盤跑劇本對照；12/30 紀要當天 30 年殖利率落在哪格；12/31 美東 17:00 機械判定（W52-4 長假前 VIX、W53-1～3 年末週疊加同時驗證）</span></div></div></details></div></div>

## 細節

<details markdown="block">
<summary>三個劇本：因果鏈、判定規則、機率算式、尾部</summary>

### 三個劇本

本週是元旦週：4 個交易日（12/28～12/31），1/1（五）休市。上週（W52）劇本二「聖誕行情延續」成立，ES 對 12/18 +1.68%、VIX 降到 14.82；起點前 5 個交易日標普漲 3.26%（12/17 收 7,196.60 → 12/24 收 7,430.93）。這週的問題是：漲勢延續到年底，還是被年底的回吐、利率與再平衡打斷。編號照利率方向（一＝利率往上最多、三＝利率往下最多）。

| 劇本 | 因果鏈 | 判定 | 每天看 |
|---|---|---|---|
| 一 紀要偏鷹、利率壓股 | 12/30 FOMC 紀要顯示多數支持再升息（1 月升息定價約 85%）＋2／5／7 年期共 1,830 億標售 → 30 年殖利率突破 5.50% → 估值壓縮，股債同跌 | ES 跌、ZB 也跌 | 30 年 5.50%、ZB、標售尾差、紀要、原油 |
| 二 年末行情延續 | VIX 14.8、美中休兵延長、AI 股回穩＋假期部位輕、聖誕行情窗口（12/24～1/5）→ 年末作帳、波動賣方續留 → 股市小漲 | ES 收在上週收之上（含持平） | ES 守住 7,494、NQ 不落後、VIX 守 16 以下、HY 利差、晶片法案 |
| 三 年底回吐、資金回債 | 5 天漲 3.3% 把聖誕行情提前用掉＋今年股債差約 16 個百分點的年底再平衡＋晶片出口管制法案決定 → 股市回吐、資金回到公債 → 股跌債漲 | ES 跌、ZB 漲（含持平） | ES 跌破 7,390、NQ 落後、ZB 106.5 以上、VIX 17 以上、黃金與美債同漲 |

**判定規則**（週一前定好，事後不改）：週四 12/31 美東 17:00 對 12/24 美東 17:00——ES 漲（含持平）→ 二；ES 跌且 ZB 跌 → 一；其餘 → 三。12/31 美股正常交易到 16:00（美東，NYSE 2026～2028 休市表沒列提早收盤）；美債現貨 SIFMA 建議 14:00（美東）提早收市，CME 股指與利率期貨 12/31 照常到 16:00（芝加哥）＝美東 17:00 收盤，所以判定用的 ES、ZB 快照就是期貨收盤價。1/1 全部休市。

**為什麼是這三個驅動**（判斷）：
- 劇本一：本週唯一排定的政策事件是 12/30 的 FOMC 紀要（12/8～9 會議，當次升到 4.00～4.25%）；市場已定價 1 月再升（FedWatch 約 85%、3 月前累計 2 碼約 64%，二手引述）。紀要若顯示「多數支持連續升息」，長端殖利率有理由再上一段；同一週還有 2／5／7 年期 1,830 億的月底供給。但股債 20 日相關 −0.53（債跌時股漲），照待驗證調整 W51-4，這個劇本不因利率事件加碼。
- 劇本二：同狀態窗口的基準率最高（約 60%），上週的漲勢有 VIX 期限正斜率（VIX9D 11.71＜VIX 14.82＜VIX3M 18.71）、HY 利差 28 天 −14bp、去槓桿監控「已降溫」支撐。
- 劇本三：年末最後 4 個交易日的季節性跟聖誕週相反（見下）；今年標普 +8.6%、30 年殖利率 +59bp（ZB 約 −7.6%），股債表現差約 16 個百分點，年底再平衡的方向是賣股買債（判斷：金額待補，沒有找到有日期的 12 月估計）。晶片出口管制法案（S. 6088）12/21 送交總統，總統 12/24 表示會簽；憲法規定收到後 10 天內（不含週日）決定，推算最後一天是 1/1（判斷：官方沒有列日期），是 NQ 落後的觸發。

### 機率怎麼來

| | 劇本一 | 劇本二 | 劇本三 |
|---|---|---|---|
| ① 同狀態基準率（4 日窗口，VIX 12～19、前 5 日標普漲 ≥2／2.5／3%、股債 60 日相關為負，n=138／96／59，三門檻中位數） | 16.7% | 60.4% | 22.9% |
| ② 再加「前 2 日像劇本二」（n=132／92／56） | 16.3% | 59.8% | 23.9% |
| ③ ① ② 各半 | 16.5% | 60.1% | 23.4% |
| 判斷 W53-1：年末週季節性（年末週 6／8／7 對全年窗口 17／59／25，差距取一半） | +6.0 | −10.4 | +4.4 |
| 判斷 W51-4（待驗證）：股債 20 日相關 −0.53，紀要與公債供給不加碼劇本一 | 0 | 0 | 0 |
| 判斷：1 月升息約 85% 已在價內；紀要日標普變動幅度中位數 0.41%，比平常日 0.56% 小 | 0 | 0 | 0 |
| 判斷：SKEW 152（極端）、20 日實現波動 20.3%（86 百分位）、AI 融資高壓段（12/8～2/5） | 0 | 0 | 0 |
| **初版機率** | **22%** | **50%** | **28%** |

- 第二組（前 2 日像哪個劇本）：12/23、12/24 標普都漲，起點前 2 日像劇本二；三個門檻裡像劇本二的窗口占 94～96%，第二組跟第一組幾乎一樣，資訊量小。
- 不是 0 的加減只有 W53-1 一條，進帳本待驗證。其他列出來是說明考慮過、為什麼不加：紀要的定價與反應幅度都小；風險指標偏高但已反映在 VIX 期限結構；寧可少加也不要疊加同一件事。
- **年末週的子樣本更偏空，但沒有再加**：年末週裡起點前 5 日標普漲 ≥2% 的 7 年（2007、2009、2011、2013、2014、2021、2025）只有 2013 年收漲，劇本 一 2／二 1／三 4，標普中位數 −1.01%。n=7 太小、且跟全部 21 年是同一份樣本（判斷：不再加碼，週六回填時記這個子樣本有沒有說中）。
- **跟上週相反**：聖誕週（最後一個交易日在聖誕節前的 4 天）21 年裡劇本二 15 次；年末週（每年最後 4 個交易日）只有 8 次。所以兩週的狀態條件很像（VIX 偏低、前 5 日漲 3%），機率卻從 68% 降到 50%。

### 本週計分格（不加總）

- 12/30（三）紀要日，30 年殖利率（財政部收盤）對 12/29：≤ −4bp 偏鴿 −1（支持劇本三）、−4～+4bp 為 0、≥ +4bp 偏鷹 +1（支持劇本一）。4bp ≈ ZB 0.5%（ZB% ≈ −12.83 × 殖利率變動百分點）。
- 門檻依據：2021-02～2026-11 共 47 次紀要日，ZB 單日變動幅度中位數 0.41%、第 75 百分位 0.83%，≥ 0.5% 的有 40%；升息循環中的 22 次中位數 −0.01%（偏鷹偏鴿各半）。
- 同一天 22:45（台北）還有芝加哥 PMI，色條只代表當天的利率方向支持哪個劇本，判定一律看週四收盤的 ES、ZB。

### 分岔檢查

期間 4 個交易日，門檻＝0.5 個期間 1σ（ES 1.30%、NQ 1.75%、ZB 0.55%、黃金 1.54%、USD/JPY 0.23%、VIX 10.0%）：

| 對 | 分得開的資產 | 結果 |
|---|---|---|
| 一對二 | ES（差 1.69%）、NQ（2.10%）、ZB（0.74%） | 3 項，過 |
| 一對三 | ZB（差 2.04%）、USD/JPY（0.94%） | 2 項，過 |
| 二對三 | ES（1.92%）、NQ（2.41%）、ZB（1.30%）、USD/JPY（0.79%）、VIX（11.5%） | 5 項，過 |

**照實寫分不開的地方**：
- 劇本一對三的美股中心只差 0.23%（ES −0.73% 對 −0.96%），完全分不開；兩者靠 ZB 方向分（判定規則本身）。USD/JPY 中心差 0.94% 過門檻，但兩條帶的標準差都約 1%，重疊大。週收若 ES 跌，判一或三幾乎只看 ZB 收在 105.72 之上或之下。
- 黃金三條帶完全重疊（中心 +0.87%～+1.62%、標準差 1.8%～2.4%），這週不用黃金判斷劇本。
- VIX 劇本一對三的中心只差 1.9 個百分點，都是「回升」；一對二差 9.6 個百分點，略低於門檻，靠美股分。

### 尾部清單（不在三個劇本的帶內）

| 尾部 | 線 | 先例 | 會怎麼走 |
|---|---|---|---|
| 去槓桿型壓力日（股、債、金同跌） | 單日 ES ≤ −1.2% 且 ZB、黃金同跌 | W50 疊加區間（n=3） | ES −1.2～−3.2%、NQ −2.1～−4.1%、黃金 −1.5～−4.1%、VIX +10～+27% |
| 30 年殖利率 5.50% | 12/24 收 5.43%（今年最高） | 2024 年末週（聯準會鷹派降息後，標普 −2.6%） | 劇本一放大，ZB 跌出劇本一帶下緣 103.81 |
| 年末 VIX 跳升 | VIX 18 以上 | 2014 年末週 +33.6%（希臘提前大選）、2024 年 +21.6% | 劇本三的帶上緣 18.40 被突破；判斷：起點 VIX 越低，年末的百分比跳升越大 |
| 晶片出口管制法案簽署 | 總統決定（推算期限 1/1） | W52 12/22（NQ −1.07%、ES −0.37%） | NQ 落後 ES；機制屬劇本三，但只打 AI／半導體時 ES 不一定跌（W52-2） |
| USD/JPY 163 以上 | 干預線 163.5～164.0（2026-07-30 干預位置） | 12/11 財務大臣「果斷行動」警告 | 干預日 USD/JPY −2.2～−2.7%（日銀案例庫）；東京 12/31～1/3 休市，流動性更薄 |
| 假期週流動性 | 1/1 休市、亞洲年末休市 | — | 價格跳動放大，落點帶可能低估（判斷） |

</details>

<details markdown="block">
<summary>更新紀錄（週間與週末，最新在上）</summary>

### 01/02 06:40　週六補記：12/31 現貨四大指數同跌約 0.9%、小型股整週跌最多；去槓桿監控仍已降溫，1 月升息定價整週 86～88%

**一句話**：補 1/1 回填時列的待補項，判定與記分都不變：12/31 現貨四大指數同跌約 0.9%（不是 12/29 那種只跌 AI 股），整週羅素 2000 跌最多（−2.96%）；去槓桿監控 12/31 仍「已降溫」；1 月升息定價整週 86～88%，紀要當天只多 2 個百分點。

**現貨指數（12/31 收盤，Yahoo 日線）**

| 指數 | 12/31 收 | 當日 | 對 12/24 | 2026 全年 |
|---|---|---|---|---|
| 標普 500 | 7,265.61 | −0.90% | −2.22% | +6.14% |
| 道瓊 | 49,520.78 | −0.88% | −2.02% | +3.03% |
| 羅素 2000 | 2,621.44 | −0.90% | −2.96% | +5.62% |
| 那斯達克綜合 | 24,493.17 | −0.96% | −2.76% | +5.38% |
| 費城半導體 | 9,339.92 | −1.60% | −4.14% | +31.86% |

- 12/31 四個大盤指數跌幅都在 0.88～0.96%；12/29 道瓊 −0.05%、跌幅集中在 AI／記憶體。判斷：12/31 是整體折現率上升式的下跌，跟劇本一寫的傳導一致。
- 整週羅素 2000（−2.96%）比道瓊（−2.02%）多跌約 0.9 個百分點。判斷：利率敏感的小型股跌最多，也符合「利率壓股」；但 30 年殖利率的急升仍在 12/31，驅動是能源與關稅（見週末回填的劇本判定表），不改「驅動錯一半」的歸因。
- ES 週收（美東 17:00）對 12/24 −2.41%，比標普現貨多跌約 0.2 個百分點；現貨收盤後到 17:00，ES 只 +0.08%（7,308.25 → 7,313.75，30 分快照），白宮收盤後公布的加拿大汽車關稅沒有在這一小時反映出來。判斷：差距來自期現貨基差與 12/24 提早收盤的時點，不是收盤後的消息。

**去槓桿監控（系統讀數，12/31 那筆）**

| 項目 | 12/30 | 12/31 |
|---|---|---|
| 脆弱度 | 低 | 低 |
| 綜合 | 已降溫 | 已降溫 |
| 觸發燈／其他燈 | 0／0 | 0／0 |
| HY 利差 28 天變化 | +1bp | +3bp |
| ES–ZB 20 日相關 | −0.56 | −0.25 |
| ES 20 日已實現波動 | 19.8%（86 百分位） | 20.2%（86 百分位） |
| 風險偏好指數 | 38.9 | 33.1 |

- 12/31 股債同跌，但信用利差沒擴大、觸發燈 0：回填時「不是去槓桿型壓力日」（W50-2、W50-3 不計次）的判斷維持；12/31 那筆的 HY 利差用的是 12/30 的快照，12/31 當天的利差下一筆（1/4）才會進來。
- ES–ZB 20 日相關一天從 −0.56 變淺到 −0.25（12/31 單日股債同跌）。W51-4 的條件是相關 ≤ −0.3：如果 W01 發布時還在 −0.3 以上，W51-4 不適用、不計次。

**1 月升息定價**

- Kalshi 預測市場（FRED 轉載，序列 KXFEDDECISION27JANH25）1/27 會議升一碼：12/24 88%、12/29 86%、12/30（紀要當天）88%；12/31 的值 FRED 還沒更新，待補。
- 整週都在 86～88%、紀要當天 +2 個百分點：符合回填寫的「紀要已在價內」（W53-4 的前提：下次會議定價 ≥ 80%）。CME FedWatch 原站 12/31 的值仍待補（無人值守不能開瀏覽器）。

**仍待補**

- 1 月升息定價 12/31 的值（Kalshi、CME FedWatch）。
- 伊朗打擊報導的鐘點：查不到有日期的原稿。
- 年底再平衡的估計金額：查到「年底約 1,400 億美元買股賣債」的券商估計報導，但沒有日期、無法確認是哪一年，不採用。
- 12/29 ZB 美東開盤前一度 −1.0% 的原因。

**這次沒動的**：1/1 元旦休市、沒有新收盤（快照整天停在同一價），所以沒跑週收回填、劇本權重、記分卡、修正時間線都不變；W01（1/4–1/8）明天（1/3）05:00 產，同時發第 1 篇四週檢討。

不構成投資建議。

### 01/01 06:55　週末回填：記分卡

**一句話**：劇本一（紀要偏鷹、利率壓股）成立，方向對、驅動錯一半、幅度低估：ES 對 12/24 收 −2.41%（劇本一中心 −0.73%，約 −1.9 個標準差）、ZB −2.22%（中心 −1.10%，約 −1.6 個標準差）；殖利率的急升發生在 12/31，觸發是精煉銅關稅與伊朗打擊報導推升的油價，不是紀要。

**路徑與機率分數**（機率分數＝三選一的 Brier，越低越好；全猜 1/3＝0.667）

| 版本 | 一／二／三 | 判定 | 機率分數 |
|---|---|---|---|
| 12/27 初版（ES、ZB 對 12/24 收） | 22／50／28 | 劇本一 | 0.937 |
| 對照：沒加年末週季節性 | 17／60／23 | 劇本一 | 1.113 |
| 基準（全猜 1/3） | 33／33／33 | — | 0.667 |

- 本週只有一個版本（週中沒改版）；每日權重（劇本一）22 → 22 → 63 → 84 → 100。
- 初版比全猜 1/3 差：劇本二拿了一半機率（同狀態基準率約 60%）。年末週季節性（W53-1）把分數從 1.113 拉到 0.937，方向對、幅度不夠。

**資產（週收＝12/31 美東 17:00）**

| 資產 | 週收 | 對上週收 | 週 1σ | 劇本一中心 | 劇本一帶 | 落點 |
|---|---|---|---|---|---|---|
| ES | 7,314 | −2.41% | 內（下緣 7,299） | −0.73% | 帶下方 | 都不在（低於一、三） |
| NQ | 27,501 | −2.73% | 內 | −1.01% | 帶下方 | 三 |
| ZB | 103.38 | −2.22% | 外（下緣 104.56） | −1.10% | 帶下方 | 都不在（低於一） |
| 黃金 | 3,585 | −1.70% | 內（下緣 3,535） | +0.93% | 帶下方 | 都不在（低於三條） |
| USD/JPY | 162.93 | +0.62% | 外（上緣 162.69） | +0.58% | 內 | 一二 |
| VIX | 17.69 | +19.4% | 內 | +11.3% | 內 | 一三 |

- 週 1σ 內 4/6；週收落在判定劇本一的帶 2/6（W52 5/6、W51 2/6）。
- 偏離中心（以劇本一的標準差計）：ES −1.9、NQ −1.5、ZB −1.6、黃金 −1.1、USD/JPY 0.0、VIX +0.9。
- 12/30 收時 ES −1.41%、ZB −0.50%，都還在劇本一帶內；12/31 單日 ES −1.01%、ZB −1.72%（判斷：幅度的誤差幾乎都來自 12/31 的能源與關稅衝擊，落點帶只用同狀態窗口的標準差，沒有放進這類尾部）。
- 黃金三條帶的中心都是正的（年末週疊加 +0.8），實際 12/28～12/30 連跌 3.1%、12/31 跟著銅反彈 1.5%，週收仍在三條帶下方。

**劇本判定表**

| 劇本 | 判定 | 錯在哪段推理 | 每日紀錄（權重） |
|---|---|---|---|
| 一 紀要偏鷹、利率壓股 | **成立** | 方向對；**驅動錯一半**：紀要偏鷹、三檔標售偏弱都出現，但紀要當天 30 年只 +1bp（1 月升息約 85% 已在價內）；30 年週 +16bp 是 12/31 油價與銅關稅推的；**幅度低估**（ES −1.9σ、ZB −1.6σ） | 22 → 22 → 63 → 84 → 100 |
| 二 年末行情延續 | 不成立 | ES 收盤沒有一天回到起點之上（12/28 −0.15% 最近）；支撐它的「AI 股回穩、VIX<16」被 12/29 的 AI／記憶體個股、12/30 的網路安全疑慮打斷；年末週季節性（劇本二減 10）方向對 | 50 → 39 → 18 → 1 → 0 |
| 三 年底回吐、資金回債 | 沒出現 | 股市這半邊出現（ES 跌破 7,390、VIX 17 以上）；**傳導方向錯**：年底再平衡買債沒出現，ZB 一路跌，黃金與美債沒有同漲；升息循環中的通膨衝擊壓過再平衡 | 28 → 39 → 18 → 15 → 0 |

- 每日紀錄：第 1 天照規則暫判三（ES −0.15%，離零不到 0.15%），第 2 天起一路指向劇本一。
- 週中標「機制不符」的三天：12/28（週末空襲古巴與大型科技股，不是再平衡）、12/29（跌幅集中在 AI／記憶體，道瓊持平）、12/30（紀要偏鷹但殖利率沒升、紀要後股跌債漲）；12/31 的傳導跟劇本一寫的一致，觸發卻不在因果鏈裡。
- 週收新增兩項，W01 起驗證：
  - **W53-4** 已定價的央行事件不寫成劇本的驅動：下次會議定價 ≥ 80% 時，紀要與官員談話不當觸發，驅動改找沒定價的節點（標售、能源、關稅、地緣）。
  - **W53-5** 升息循環中的能源／關稅衝擊日＝股債同跌：原油單日 ≥ +4% 或宣布大宗商品新關稅那天，股債負相關（W51-4）不適用；劇本一的每天看加原油與關稅、產油國衝突節點。

**調整驗證（這週各記一次）**

| 調整 | 這週 | 狀態 |
|---|---|---|
| W50-1 落點分兩欄記 | 紀要只當色條，沒有事件窗口，不計次 | 觀察（2/2） |
| W50-2 去槓桿型壓力日疊加區間 | 12/31 股債同跌但黃金 +1.5%、HY 利差沒擴大，不是去槓桿型，不計次 | 待驗證 |
| W50-3 黃金另看壓力日 | 同上，不計次 | 待驗證 |
| W51-1 大跌週後反彈遇打折訊號取 0 | 不是大跌週後，不計次 | 觀察（0/1） |
| W51-2 同步升息週劇本一加 5 個百分點 | 沒有央行決議，不計次 | 觀察（0/1） |
| W51-3 AI 疑慮型反彈的幅度 | 沒有反彈劇本，不計次 | 待驗證 |
| W51-4 負相關深時利率不壓股 | 不成立：發布時相關 −0.53，判定劇本一（股債同跌在 12/31） | 待驗證（1/2） |
| W52-1 聖誕週季節性 | 不是聖誕週，不計次 | 待驗證（0/1） |
| W52-2 AI 專屬利空時 NQ 的中心 | 規則只管劇本二，判定是劇本一，不計次 | 待驗證（0/1） |
| W52-3 升息循環中弱成長數據不觸發買債 | 沒有同日 ≥ 2 項二級數據大幅低於預期，不計次 | 待驗證（1/1） |
| W52-4 長假前 VIX 降幅 | 不成立：元旦前兩天 VIX +13.8%（元旦前子樣本本來就是升） | 待驗證（0/1） |
| W52-5 政策／地緣消息寫進每天看 | 12/28 晶片法案 NQ −0.26%（不成立）；12/31 銅關稅＋伊朗 ES −1.01%、支持劇本一（成立） | 待驗證（1/2） |
| W53-1 年末週季節性 | 成立：分數 0.937 對沒調整 1.113 | 待驗證（1/1） |
| W53-2 年末週 VIX 中心 +4.7 | 成立：VIX +19.4%，離疊加後中心較近 | 待驗證（1/1） |
| W53-3 年末週黃金中心 +0.8 | 不成立：黃金 −1.7%，離疊加前中心較近 | 待驗證（0/1） |

- 沒有調整達到 3 次驗證，本週沒有採用或否決。

**其他對照**

- 選擇權：整週實際對 12/24 隱含幅度 ES 1.87 倍、NQ 1.48 倍、ZB 2.27 倍（W52：1.14／0.27／0.65 倍）。
- 尾部：30 年 5.50% 觸及（週收 5.59%）；去槓桿型壓力日、VIX 30、USD/JPY 干預線都沒發生。
- 年末週案例庫加上 2026 年：判劇本一，ES −2.41%、ZB −2.22%、VIX +19.4%、黃金 −1.7%，劇本一 7／二 8／三 7（n=22）。
- 待補：1 月升息定價在 12/31 的變化（CME FedWatch 原站）、標普收盤點位與道瓊、羅素、伊朗報導的鐘點、去槓桿監控 12/31 那筆、2026 年底退休基金再平衡的估計金額。

不構成投資建議。

### 01/01 06:55　週四收盤（週收）：精煉銅 15% 關稅＋伊朗打擊報導，油價與殖利率急升、股債同跌；ES −2.41%、ZB −2.22%，劇本一確定

- **時點**：12/31（週四）美東 17:00 收盤快照＝週收（ES、NQ、ZB 為 3 月合約，黃金 2 月合約）。換月檢查 ES、NQ、ZB、黃金都沒有新的換月。美債現貨美東 14:00 提早收，CME 期貨正常到 17:00；1/1 休市。
- **12/31 的消息（有日期的報導）**：
  - **精煉銅進口關稅**：白宮 12/30 深夜（美東）在網站貼出總統命令，精煉銅進口課 15%、1/1 生效，2028-01-01 起升到 30%。銅期貨收漲約 10%（2025 年 7 月以來最大單日漲幅，隔夜一度約 +18%）；Freeport 漲逾 12%（NBC 12/31）。系統快照銅 5.48 → 6.02（+9.8%）。
  - **伊朗**：紐約時報引述美國與以色列官員，川普考慮恢復對伊朗的大規模軍事打擊、還沒做最後決定；CNN、華爾街日報有類似報導（NBC 轉述，未獨立證實）。布蘭特收漲 7.1% 回到 90 美元以上、美國原油 +5.9%（NBC）；系統快照原油 77.07 → 80.63（+4.6%，美東 17:00）。報導的鐘點**待補**。
  - **收盤後**：川普宣布對加拿大汽車與零組件課 35% 關稅（白宮收盤後公布，NBC）。
- **數據**：初領失業金（12/26 當週）**18.8 萬**（預期 18.8 萬、前值 18.1 萬；系統經濟日曆），符合預期；30 分快照看不出明顯反應（美東 08:00 → 09:00 ES −0.11%、ZB +0.12%），系統公布反應表沒有這筆。中國 12 月官方 PMI：製造業 **49.5**（預期 49.3、前值 49.4；新訂單 49.3）、非製造業 **50.0**（預期 49.7、前值 49.7）（國家統計局 12/31 原稿）。
- **債市跌在亞洲與歐洲時段**：美東 07:00 的快照已是 ZB −1.01%、ES −0.32%、原油 +5.2%、銅 +9.5%（對 12/30 收）；美東盤中 ZB 再一路走低，現貨 14:00 收盤後期貨又跌 0.3%（103.69 → 103.38）。ES 最低 7,285（美東 13:30）、VIX 最高 19.33（美東 13:00），最後兩小時收回一些。
- **殖利率（財政部 12/31，提早收盤，對 12/30）**：2 年 4.98%（+15bp）、5 年 5.04%（+17bp）、7 年 5.12%（+17bp）、10 年 5.21%（+15bp）、20 年 5.62%（+12bp）、30 年 **5.59%（+12bp）**。對 12/24 起點：2 年 +13bp、10 年 +17bp、30 年 +16bp。30 年站上 5.50%（劇本一寫的突破線）。報導寫 10 年 5.2% 是 10 月中以來最高，也是有紀錄（1999 年起）以來年底最後一個交易日的最高（NBC）。
- **美東收盤（系統 17:00 快照，單日／對上週收 12/24）**：ES 7,314（−1.01%／**−2.41%**）、NQ 27,501（−1.05%／−2.73%）、ZB 103.38（−1.72%／**−2.22%**）、黃金 3,585（+1.48%／−1.70%）、USD/JPY 162.93（+0.32%／+0.62%）、VIX 17.69（+5.2%／+19.4%）；美元指數 107.46（+0.45%／+1.32%）、原油 80.63（+4.6%／−0.4%）、銅 6.02（+9.8%／+9.2%）。現貨：標普 −0.9%（全年 +6.1%；9～12 月連 4 個月收跌，1941 年以來第一次）、那指綜合 −0.96%（全年 +5.3%）（NBC）；收盤點位、道瓊、羅素**待補**。

**劇本對照（第 4 天＝週收，起點 12/24 收、已過 100%）**

| 劇本 | 每天看 | 12/31 | 方向 |
|---|---|---|---|
| 一 紀要偏鷹、利率壓股 | 30 年 5.50%、原油 | 30 年 5.59%、原油 +4.6% | 符合（觸發是油價與關稅） |
| 二 年末行情延續 | ES 守 7,494、VIX<16 | ES 7,314、VIX 17.69 | 出局 |
| 三 年底回吐、資金回債 | ZB≥106.5、金債同漲 | ZB 103.38、黃金 +1.5% | 債市反向 |

- 照判定規則判**劇本一**（ES −2.41%、ZB −2.22%）；權重 84／1／15 → **100／0／0**。
- **機制**（判斷）：劇本一寫的傳導（30 年突破 5.50% → 估值壓縮、股債同跌）在 12/31 出現了，但觸發不是紀要（12/30 紀要當天 30 年只 +1bp），而是精煉銅關稅與伊朗打擊報導推升的油價與通膨預期。這天 2 年 +15bp 比 30 年 +12bp 多，像是升息預期往上；1 月升息定價在 12/31 的變化**待補**。原油在劇本一的每天看裡，伊朗與銅關稅兩個節點事先沒列。
- **黃金**：12/31 +1.5% 是跟著銅與其他金屬一起漲（NBC 寫黃金、白銀、白金、鈀同漲），不是劇本三寫的「黃金與美債同漲」：同一天 ZB −1.72%。
- **落點**：ES 7,314、ZB 103.38、黃金 3,585 都低於劇本一帶下緣（7,375、103.81、3,594）；NQ 27,501 低於劇本一帶、在劇本三帶內；USD/JPY 162.93、VIX 17.69 在劇本一帶內。12/30 收時 ES、ZB 都還在劇本一帶內，跌出帶外的部分幾乎都在 12/31 這一天。

- **跟選擇權比**：12/31 單日對前一天收盤前的 1 日隱含幅度（ES ±0.83%、NQ ±1.11%、ZB ±0.65%）：ES 1.22 倍、NQ 0.95 倍、ZB **2.65 倍**。整週對 12/24 的到期前隱含（ES ±1.29%、NQ ±1.84%、ZB ±0.98%）：ES 1.87 倍、NQ 1.48 倍、ZB 2.27 倍。債市的實際波動遠超過隱含；系統市場狀態由 B 轉 C，MOVE 88.6 → 100.3（12/31）。
- **VIX 期限與 SKEW**（系統讀數 12/31 22:31 UTC）：9 天 15.28＜30 天 17.69＜3 個月 19.80（正斜率），SKEW 148.2（極端）。
- **相關性（20 個交易日，系統收盤快照，12/3～12/31）**：ES–ZB −0.35（12/30 為 −0.59，被 12/31 的股債同跌拉高）、NQ–ES 0.96、原油–ZB −0.57、黃金–美元指數 −0.68、VIX–ES −0.93。去槓桿監控最新一筆 12/30：脆弱度低、已降溫、觸發燈 0、HY 利差 28 天 +1bp（12/29 資料）；風險環境 35.95 防禦；12/31 那筆**待補**。
- **尾部清單**：30 年 5.50% **觸及**（收 5.59%）；去槓桿型壓力日沒發生（股債同跌，但黃金 +1.5%、HY 利差沒擴大）；VIX 17.69（線 30）；USD/JPY 162.93（干預位置 163.5～164 沒碰到）。
- **待補**：1 月升息定價的變化（CME FedWatch 原站，無人值守不開瀏覽器）、標普收盤點位與道瓊、羅素、伊朗報導的鐘點、去槓桿監控 12/31 那筆。

不構成投資建議。

### 12/31 06:44　週三收盤：紀要偏鷹但殖利率沒跟著升，股市全面下跌；ES −1.41%、ZB −0.50%（對起點），仍判劇本一（權重 84／1／15）

- **時點**：12/30（週三）美東 17:00 收盤快照（ES、NQ、ZB 為 3 月合約，黃金 2 月合約）。換月檢查 ES、NQ、ZB、黃金都沒有新的換月。
- **FOMC 12 月紀要（12/8–9 會議，台北 12/31 03:00，聯準會原稿）**：當次 12 票全數贊成升一碼到 4.00～4.25%。對之後的政策：「幾乎所有與會者」認為照基準展望，再升息可能是適當的；「部分」與會者說自己的利率路徑比 9 月經濟預測時調高；「兩位」認為若通膨沒有明顯回落，升幅可能要大於一碼。通膨面：多數與會者認為壓低通膨的進展已停滯、通膨是全面的；資料中心建置推升相關商品與服務價格、能源價格高、關稅轉嫁。下行風險列了科技類股重新評價、金融市場波動、地緣政治與網路安全事件。紀要也寫到金融情勢收緊，但表示意見的與會者中沒有人認為整體已具限制性。
- **紀要前後（30 分快照與系統公布反應表）**：美東 14:00 前 ES 已比前一天收盤低 1.0%（7,377；報導寫美東 13:59 SPY −1.03%）。公布後 5 分 ES +0.01%、ZB 0；30 分 ES −0.18%、NQ −0.29%、ZB +0.09%、10 年期期貨 +0.09%（公布反應表）。30 分快照最低 ES 7,368、VIX 最高 17.43（美東 15:30），最後一小時收斂。**判斷**：紀要窗口是股跌債漲，不是劇本一寫的股債同跌；紀要沒有再推升殖利率，1 月升息機率約 85%（CME FedWatch，二手引述：StockTitan 引 CNBC，美東 13:56／14:06）跟公布前一樣。FedWatch 原頁**待補**（無人值守，不開瀏覽器）。
- **計分格（12/30 收對 12/29 收，財政部 30 年）**：5.46% → **5.47%（+1bp）**，落在 −4～+4bp → **0**（不支持劇本一，也不支持劇本三）。
- **殖利率（財政部 12/30，對 12/29）**：2 年 4.83%（−2bp）、5 年 4.87%（−2bp）、7 年 4.95%（−2bp）、10 年 5.06%（−1bp）、20 年 5.50%（+1bp）、30 年 5.47%（+1bp）。對 12/24 起點：2 年 −2bp、10 年 +2bp、30 年 +4bp；曲線變陡。
- **芝加哥 PMI（12 月，台北 22:45）**：**53.9**（預期 56.1、前值 57.4），降 3.5 點、8 月以來最低，連續第 4 個月在 50 以上（MNI／ISM-Chicago，Seeking Alpha、Advisor Perspectives 12/30）；各家預期 56.0～56.6 不一，物價分項**待補**。公布後 30 分 ES −0.08%、ZB −0.09%（公布反應表），數據偏弱但債市沒漲。
- **補前幾天的待補**：7 年期（12/29）發行前殖利率 4.970%、得標 4.985%，尾差 **1.5bp**（2023 年 12 月以來最大）；（ZeroHedge、Tokenpost 等 12/29 報導）；2 年、5 年期的發行前殖利率依 12/29 那則記的尾差回推為 4.860%、4.880%。日本 11 月工業生產初值月增 **+0.2%**（預期 +1.3%、前值 −1.4%），年增 4.8%；零售年增 **2.2%**（預期 2.7%、前值修正為 3.7%）；製造業預測調查 12 月 +2.4%、1 月 +13.6%（investingLive 12/28 美東）。12/29 美東開盤前 ZB 一度 −1.0% 的原因仍**待補**。
- **美東收盤（系統 17:00 快照，單日／對上週收 12/24）**：ES 7,388（−0.86%／**−1.41%**）、NQ 27,793（−0.76%／−1.70%）、ZB 105.19（−0.18%／**−0.50%**）、黃金 3,532（−0.64%／−3.13%）、USD/JPY 162.42（−0.16%／+0.30%）、VIX 16.82（+8.2%／+13.5%）；美元指數 106.98（+0.17%）、原油 77.07（−2.1%）、銅 5.48（+0.8%）、10 年期期貨 +0.06%。現貨：標普 7,331.44（−0.84%，連跌三天）、那指綜合 24,729.82（−0.83%）、道瓊 49,962.51（−0.98%，跌破 5 萬）、羅素 2000 2,645.17（−1.53%）（The Company Chronicle、StockTitan 12/30）。
- **原因（有日期的報導）**：約 86% 的標普成分股收跌，11 個類股 ETF 全數收跌（原物料 −1.70% 最多、健康照護 −0.56% 最少），科技類股 −0.63% 反而比大盤少跌；輝達 −2.5%、美光 −2.0%、CoreWeave −4.7%。網路安全股逆勢大漲（CIBR +3.0%），報導連到 Google 揭露 Gemini 模型程式碼遭複製後對 AI 被用於網路攻擊的擔憂；原油跌 2.4%（EIA 庫存增 500 萬桶）。報導另寫小型股跌幅約是標普兩倍，原因是小公司浮動利率負債多、對升息較敏感（判斷屬報導觀點）（StockTitan、The Company Chronicle 12/30）。

**劇本對照（第 3 天，起點 12/24 收、已過 77%）**

| 劇本 | 每天看 | 12/30 | 方向 |
|---|---|---|---|
| 一 紀要偏鷹、利率壓股 | 30 年 5.50%、標售尾差、紀要 | 紀要偏鷹、7 年尾差 1.5bp；30 年 5.47% | 驅動符合、利率沒跟上 |
| 二 年末行情延續 | ES 守 7,494、NQ 不落後、VIX<16 | ES 7,388、VIX 16.82 | 三項都不符 |
| 三 年底回吐、資金回債 | ES<7,390、ZB≥106.5、VIX≥17、金債同漲 | ES 7,388、VIX 盤中 17.43；ZB 105.19、黃金 −0.6% | 股市符合、債市不符 |

- 照判定規則仍判**劇本一**（ES −1.41%、ZB −0.50%）。劇本權重（依已過 77% 的走勢更新）：63／18／18 → **84／1／15**。
- **劇本一的驅動符合**：紀要的措辭比「升息後觀察」鷹，連同上兩天三檔標售偏弱，劇本一寫的利率面利空都出現了。
- **機制部分不符**（判斷）：劇本一的傳導是「30 年突破 5.50% → 估值壓縮 → 股債同跌」。12/30 股市的確從 AI 個股擴散成全面下跌（12/29 道瓊 −0.05% → 12/30 −0.98%、羅素 −0.22% → −1.53%），比前一天更像利率壓股；但這天殖利率沒有升，30 年只比起點高 4bp、收在 5.47%，跌幅也大多發生在紀要前，紀要後的 30 分鐘還是股跌債漲。ES 對起點 −1.41%，比劇本一中心 −0.73% 多跌一倍，ZB −0.50% 卻只到劇本一中心 −1.10% 的一半：股市的跌幅超過利率能解釋的部分。週收若判一，記分卡要記「判定對、傳導不對」：利率面利空在，但股跌的主因是 AI／網路安全疑慮與年底賣壓（判斷）。
- **劇本二**：ES 要再漲 1.43% 才回到起點，約 1.73 個剩餘隱含 1σ，接近出局。
- **劇本三**：股市這半邊出現了（ES 收盤剛好跌破 12/22 收的 7,390、VIX 盤中 17.43），債市這半邊沒有（ZB 要漲回 105.72、黃金連跌）；12/31 美債現貨 14:00 提早收，年底再平衡買債是劇本三僅剩的路。
- **落點**：ES 7,388、NQ 27,793 在劇本一（ES 7,375～7,505）與三（7,346～7,500）帶內，低於劇本二帶下緣；ZB 105.19 回到劇本一帶內（103.81～105.30），也在劇本二帶，低於劇本三帶下緣 106.04；黃金 3,532 低於三條帶的下緣（最低 3,594）；USD/JPY 162.42 在三條帶的重疊處；VIX 16.82 高於劇本二帶上緣 16.06，在一、三帶內。

- **跟選擇權比**（12/31 到期價平，固定時點 UTC 12/30：ES 21:52、NQ 21:22、ZB 21:59）：ES 15.8%（12/29 12.1%）→ 到期前（約 1 個日曆日）±0.83%；NQ 21.2%（17.8%）→ ±1.11%；ZB 12.5%（9.5%）→ ±0.65%。12/29 → 12/30 單日實際對前一天隱含的 1 日 1σ：ES 1.36 倍、NQ 0.82 倍、ZB 0.36 倍（股市的實際波動超過隱含，債市遠小於隱含）。
- **改判的距離**：ES 週收收回 7,494 以上＝再漲 1.43%，約 1.73σ；ES 收跌時 ZB 回到 105.72 以上＝再漲 0.51%，約 0.77σ。用剩餘隱含波動與 ES–ZB 相關 −0.59 純算：一 74%／二 4%／三 22%；劇本權重（含劇本中心）給一 84%。
- **VIX 期限與 SKEW**（系統讀數 12/30 22:37 UTC）：9 天 14.80＜30 天 16.82＜3 個月 19.12（正斜率），SKEW 149.14（極端）。9 天 VIX 從 13.08 升到 14.80（+13%），比 30 天升得多；VIX 對起點 +13.5%，超過年末週的季節性疊加（三劇本 +4.7%，W53-2）與元旦前中位數（約 +5.9%，W52-4 的對照），週六一併記。
- **相關性（20 個交易日，系統收盤快照，剔除 ES 換月日）**：ES–ZB −0.59、NQ–ES 0.95、USD/JPY–ZB +0.31、黃金–ZB 0.04、黃金–美元指數 −0.69、VIX–ES −0.92。系統讀數：市場狀態 B（MOVE 88.6）；去槓桿監控最新一筆 12/29：脆弱度低、已降溫、HY 利差 28 天 −5bp；風險環境 37.0 防禦（12/30）；12/30 那筆**待補**。
- **尾部清單**：去槓桿型壓力日沒發生（股債同跌但 ZB 只 −0.18%、HY 利差仍收窄、黃金跌而非與債同漲）；30 年收 5.47%（尾部線 5.50%）；VIX 16.82（線 30）；USD/JPY 162.42（干預位置 163.5～164 沒碰到）。
- **12/31 看什麼**：中國 12 月官方 PMI（台北 09:30）、初領失業金（台北 21:30，預期 18.9 萬）；美債現貨美東 14:00 提早收、CME 期貨到 17:00；2／5／7 年期標售 12/31 交割；晶片出口管制法案 1/1 生效。週收回填在台北 1/1 06:30。

不構成投資建議。

### 12/30 06:43　週二收盤：7 年標售倍數 2021 年以來最低、AI 與記憶體股領跌，ES −0.56%、ZB −0.33%（對起點）；照規則改判劇本一（權重 63／18／18）

- **時點**：12/29（週二）美東 17:00 收盤快照（ES、NQ、ZB 為 3 月合約，黃金 2 月合約）。換月檢查 ES、NQ、ZB、黃金都沒有新的換月。
- **日本 11 月工業生產初值、零售（台北 12/29 07:50）**：**待補**（經產省原稿無人值守抓不到，新聞搜尋也沒有 2026 年的稿）。
- **美國房價（台北 22:00）**：Case-Shiller 10 月 20 城年增 **2.4%**（預期 2.4%、前月 2.6%），全國 1.9%（前月 2.1%），經季調後 20 城月增 +0.2%（標普原稿 12/29）。FHFA 10 月月增 **−0.6%**（預期 +0.1%；9 月由 0.0% 修正為 +0.1%），年增 1.5%（FHFA 原稿）。公布後 30 分 ES +0.01%、ZB −0.06%（30 分快照；系統公布反應表這天沒有紀錄）。
- **7 年期公債標售（台北 12/30 02:00，TreasuryDirect）**：440 億得標 **4.985%**（11 月 4.708%），倍數 **2.30**（前 6 次平均 2.47；2021 年 12 月 2.21 以來最低，n=63 次中第 3 低），競標得標中間接 50.5%（前 6 次平均 60.3%）、直接 34.0%、交易商 15.5%（前 6 次平均 11.4%）。尾差要比標售截止時的發行前殖利率，**待補**。三檔標售合計 1,830 億都偏弱（2／5 年見上一則）。標售後 30 分 ZB −0.09%、ES −0.04%、NQ −0.14%（30 分快照），之後收回。
- **殖利率（財政部 12/29，對 12/28）**：2 年 4.85%（0）、5 年 4.89%（+2bp）、7 年 4.97%（+3bp）、10 年 **5.07%**（+3bp）、20 年 5.49%（+2bp）、30 年 **5.46%**（+2bp）；對 12/24 起點 10 年、30 年都 +3bp。報導寫 10 年盤中一度突破 5.10%、11/19 以來最高（Eurasia Business News 12/29），30 年美東 6:53 報 5.506%（StockTitan 12/29）。
- **盤中（30 分快照）**：ZB 台北 19:00（美東 06:00）104.75，比前一天收盤 −1.0%（約對應 30 年 5.50%），美股開盤後收回到 105.3 上下；夜盤賣壓的原因**待補**。ES 美東開盤前 7,468～7,477，美東 10:00 後一路下滑，14:00 最低 7,441，收 7,452。黃金整個美股時段單邊走低（3,605 → 3,555）。
- **Fed 1 月**：CME FedWatch **待補**（無人值守，不開瀏覽器）。紀要台北 12/31 03:00 公布。
- **美東收盤（系統 17:00 快照，單日／對上週收 12/24）**：ES 7,452（−0.40%／**−0.56%**）、NQ 28,006（−0.68%／−0.94%）、ZB 105.38（−0.41%／**−0.33%**）、黃金 3,555（−1.43%／−2.51%）、USD/JPY 162.68（+0.03%／+0.46%）、VIX 15.55（+0.8%／+4.9%）；美元指數 106.80（+0.34%／+0.69%）、原油 78.73（−1.7%／−2.7%）、銅 5.44（−0.7%／−1.4%）。現貨：標普 7,393.40（−0.34%）、那指綜合 24,936.33（−0.61%）、道瓊 50,455.94（−0.05%）、羅素 2000 2,686.33（−0.22%）（美聯社、CNBC 12/29）。
- **原因（有日期的報導）**：大型科技股與晶片股拖累：美光 −4.5%（報導寫擔心中國長鑫的競爭）、Alphabet −1.6%（8-K 揭露 12/24～25 兩個 Gemini 模型的程式碼遭複製，公司說客戶與訓練資料沒有被存取）、輝達 −1.2%，晶片 ETF SMH −1.7%（StockTitan、CNBC 12/29）。晶片出口管制法案 1/1 生效，報導寫中國外交部警告會「堅決反制」、沒說是什麼措施（StockTitan 12/29）。古巴空襲後旅遊股續弱；網路安全股逆勢上漲（BUG ETF +2.3%）。美聯社寫約 58% 的標普成分股收跌。

**劇本對照（第 2 天，起點 12/24 收、已過 52%）**

| 劇本 | 每天看 | 12/29 | 方向 |
|---|---|---|---|
| 一 紀要偏鷹、利率壓股 | 30 年 5.50%、標售尾差、原油 | 30 年收 5.46%（盤中約 5.51%）、7 年倍數 2.30 | 驅動符合、股市傳導不像 |
| 二 年末行情延續 | ES 守 7,494、NQ 不落後、VIX<16 | ES 7,452、NQ 單日多跌 0.28 點、VIX 15.55 | 價格不符，VIX 還在 16 下 |
| 三 年底回吐、資金回債 | ES<7,390、ZB≥106.5、VIX≥17、金債同漲 | ES 低點 7,441、ZB 105.38、黃金 −1.4% | 價格與機制都不符 |

- 照判定規則由三改判**劇本一**（ES −0.56%、ZB −0.33%）。劇本權重（依已過 52% 的走勢更新）：22／39／39 → **63／18／18**。
- **劇本一的驅動符合**（判斷）：三檔標售一檔比一檔弱，7 年的倍數是近 5 年最低、間接買盤比前 6 次平均少約 10 個百分點、交易商接手的比例變高；長端殖利率在美東開盤前衝到 5.50% 附近。這是劇本一寫的「標售壓力 → 30 年突破 5.50%」的前半段。
- **機制部分不符**（判斷）：劇本一的傳導是「長端利率上行 → 估值壓縮 → 股債同跌」，該是全面下跌、利率敏感的小型股跌得多。實際上道瓊 −0.05%、羅素 −0.22%，跌幅集中在 AI／記憶體股，而且各有自己的消息（Alphabet 遭竊、記憶體競爭、法案反制）；30 年收盤也回到 5.46%，沒站上 5.50%。週收若照規則判成一，要記成「利率面符合、股市下跌的主因不在利率」。ES–ZB 20 日相關仍是 −0.62（W51-4 的條件成立），這天是少見的股債同跌日。
- **劇本二**：ES 要漲回 0.56% 才回到起點，NQ 單日比 ES 多跌 0.28 個百分點、對起點多跌 0.38 個百分點（落後），只剩 VIX 守在 16 下。
- **劇本三**：ZB 跌、黃金跌、VIX 沒到 17，資金回債的訊號都沒有出現。
- **落點**：ES 7,452、NQ 28,006 在劇本一（ES 7,375～7,505）與三（7,346～7,500）帶內，低於劇本二帶下緣（ES 7,512、NQ 28,255）；ZB 105.38 只在劇本二帶（104.33～106.34），略高於劇本一帶上緣 105.30、低於劇本三帶下緣 106.04；黃金 3,555 低於三條帶的下緣（最低 3,594）；USD/JPY 162.68、VIX 15.55 在三條帶的重疊處。

- **跟選擇權比**（12/31 到期價平，固定時點 UTC 12/29：ES 22:00、NQ 21:44、ZB 21:29）：ES 12.1%（12/28 12.1%）→ 到期前（約 2.0 個日曆日）±0.89%；NQ 17.8%（17.3%）→ ±1.31%；ZB 9.5%（8.8%）→ ±0.70%。12/28 → 12/29 單日實際對前一天隱含的 1 日 1σ：ES 0.6 倍、NQ 0.8 倍、ZB 0.9 倍（ZB 的隱含升最多，判斷：紀要前的債市避險）。
- **改判的距離**：ES 週收收回 7,494 以上＝再漲 0.56%，約 0.63 個剩餘隱含 1σ；ES 收跌時 ZB 回到 105.72 以上＝再漲 0.33%，約 0.46σ。用剩餘隱含波動與 ES–ZB 相關 −0.62 純算：一 44%／二 26%／三 30%；劇本權重（含劇本中心）給一 63%。
- **VIX 期限與 SKEW**（系統讀數 12/29 22:37 UTC）：9 天 13.08＜30 天 15.55＜3 個月 18.45（正斜率），SKEW 149.95（極端）。9 天 VIX 從 13.37 降到 13.08、30 天小升（判斷：元旦休市的時間價值開始從短天期扣掉，W52-4 要看的就是 12/30～31 這段）。
- **相關性（20 個交易日，系統收盤快照）**：ES–ZB −0.62、NQ–ES 0.95、USD/JPY–ZB +0.30、黃金–ZB 0.03、黃金–美元指數 −0.69。黃金這天 −1.4%、美元 +0.34%，下跌跟美元走強同向（判斷）。系統讀數：市場狀態 B（MOVE 89.1；本週有芝加哥 PMI、7 年標售、紀要）；去槓桿監控最新一筆 12/28：脆弱度低、已降溫、HY 利差 28 天 −13bp、風險環境 38.7 防禦；12/29 **待補**。
- **尾部清單**：去槓桿型壓力日沒發生（股債同跌但幅度小、HY 利差仍收窄）；30 年收 5.46%（尾部線 5.50%，盤中曾碰到）；VIX 15.55（線 30）；USD/JPY 30 分快照最高 162.76（干預位置 163.5～164.0 沒到）；地緣：古巴沒有新的攻擊報導，FAA 延長美國航空公司避開古巴部分空域到 12/30。
- **本週要記的調整**：W52-5（政策／地緣節點）第二個觀察點：法案反制警告＋AI 個股消息這天 NQ −0.68%（≥ 0.5% 門檻）、ES −0.40%，註明支持的是股市下跌那一側（判定落在劇本一，股市下跌的原因跟劇本一的利率傳導不同），週收回填時一起記。W53-3（年末週黃金 +0.8）：黃金對起點 −2.51%、低於三條帶，目前方向相反。W53-2（年末週 VIX）：VIX 對起點 +4.9%。W52-3 這天只有一項一級數據（FHFA）大幅低於預期，不計次。

### 12/29 06:44　週一收盤：美國空襲古巴、大型科技股拖累，ES −0.15%、ZB +0.09%；照規則像劇本三但機制不符（權重 22／39／39）

- **時點**：12/28（週一）美東 17:00 收盤快照（ES、NQ、ZB 為 3 月合約，黃金 2 月合約）。換月檢查 ES、NQ、ZB、黃金都沒有新的換月。
- **週末消息（有日期的報導）**：美國週末空襲古巴的無人機與飛彈設施，川普 12/28 宣布；美國官員說南方司令部用 F-35 摧毀空中與海上攻擊無人機、哈瓦那港一處軍事設施與海軍造船廠（CNBC 12/28）。川普告訴《華爾街日報》，除非古巴報復，否則不預期再攻擊（TheStreet、CNBC 12/28）。晶片出口管制法案：川普 12/27（美東週日）表示不簽署、但也不否決，讓它未經簽署成為法律（CNBC、TheStreet 12/28；生效日報導沒寫）。同晚他也發文稱聯準會是「最危險的敵人」並要求降息（CNBC 12/28）。
- **日銀 12 月會議意見摘要（台北 12/28 07:50，日銀原文）**：多數意見支持在經濟與物價符合預期時繼續升息；點名日圓貶值對物價的影響變大、不升息「風險相當大」；下次起「每次會議不預設時點與步調」；另有兩則主張暫停（先看過去升息的效果、美國 AI 投資停滯與股價下跌的風險）。USD/JPY 收 162.63（+0.43%），摘要沒有撐住日圓（判斷：美元指數同日 +0.34%，美元全面走強）。
- **美國 11 月先期指標（台北 21:30，普查局原文）**：商品貿易逆差 **1,627 億**（預期 1,457 億；10 月修正 1,497 億），出口 −66 億、進口 +65 億；報導稱創紀錄、主因 AI 相關進口（TheStreet 12/28）。批發庫存 +0.2%（預期 +0.5%；10 月修正 +1.1%）、零售庫存 −0.1%。判斷：淨出口會拖累第 4 季 GDP 追蹤值（GDPNow 更新**待補**）。公布後 30 分 ES +0.10%、NQ +0.18%、ZB +0.06%（系統公布反應），市場沒有當成長恐慌。
- **達拉斯 Fed 製造業（台北 23:30，達拉斯 Fed 原文）**：一般商業活動 **−1.9**（11 月 6.8），生產 20.2（+16 點）、新訂單 5.1（11 月 −1.0）；原物料價格 45.8（11 月 41.7，序列平均 28.2）、成品價格 25.7（−4 點）。CNBC 寫「20.2 高於預期 7.5」；判斷：7.5 對應的是一般商業活動（前值 6.8），以這格比是低於預期。
- **公債標售（TreasuryDirect、TheStreet 12/28）**：2 年 690 億得標 4.864%（WI 4.860%，尾差 0.4bp、3 月以來最大；2024 年 5 月以來最高得標殖利率），倍數 2.47（3 月以來最低、6 個月平均 2.63），間接 56.0%、直接 34.1%、交易商 9.9%。5 年 700 億得標 4.888%（WI 4.880%，尾差 0.8bp、9 月以來最大、連續第 14 個月有尾差），倍數 2.26（11 月 2.37），間接 61.4%、直接 28.8%、交易商 9.8%。報導評兩檔需求都偏弱（假期前買盤薄、同日兩檔）。
- **殖利率（財政部 12/28，對 12/24）**：2 年 4.85%（0）、5 年 4.87%（+1bp）、10 年 5.04%（0）、20 年 5.47%（+1bp）、30 年 **5.44%**（+1bp）。標售偏弱只讓中段升 1bp，30 年離 5.50% 還有 6bp。
- **Fed 1 月**：CME FedWatch **待補**（無人值守，不開瀏覽器）。
- **美東收盤（系統 17:00 快照，對上週收 12/24）**：ES 7,483（−0.15%）、NQ 28,199（−0.26%）、ZB 105.81（+0.09%）、黃金 3,607（−1.10%）、USD/JPY 162.63（+0.43%）、VIX 15.43（+4.1%）；美元指數 106.43（+0.34%）、原油 80.10（−1.0%）、銅 5.48（−0.7%）。現貨：標普 7,418.97（−0.16%）、那指綜合 25,090.63（−0.38%）、道瓊 50,481.92（−0.11%）、羅素 2000 2,692.19（−0.3%）（美聯社 12/28）。
- **盤中（30 分快照）**：美股開盤前跌得最深：ES 台北 20:30（美東 07:30）最低 7,447（−0.63%）、NQ 27,949（−1.15%），VIX 盤前 17.27；美股盤中現貨標普最低 7,379.10（TheStreet），之後一路收回，美東午後回到 7,480 上下。
- **原因（有日期的報導）**：大型科技股拖累最多：Alphabet、Meta 約 −1%、Tesla −2%、Apple、Microsoft −0.6%，輝達持平，大型股合計拖累約 14 點、指數只跌 12 點（TheStreet 12/28）；旅遊股因空襲下跌（美聯社 12/28）。11 個類股 4 漲 7 跌，能源 +0.5% 最強、通訊服務 −1% 最弱。費城半導體開盤 −1.7%、收盤 +0.8%（ASML +4.3%、Lam +3.8%、KLA +2.3%），法案生效沒有打到半導體。布蘭特在空襲消息後一度站上 82 美元、收盤 −0.7%；黃金 −1.1%、美元 +0.3%，報導寫避險買盤流向美元（CNBC 12/28）。天然氣 −14%（暖冬預報）。CNBC 另記盤後晶片股走弱（輝達 −3.0%、美光 −3.7%、AMD −3%），原因**待補**；17:00 快照 NQ 沒有明顯反映（判斷）。

**劇本對照（第 1 天，起點 12/24 收、已過 27%）**

| 劇本 | 每天看 | 12/28 | 方向 |
|---|---|---|---|
| 一 紀要偏鷹、利率壓股 | 30 年 5.50%、標售尾差、原油 | 30 年 5.44%、2／5 年尾差、油 −0.9% | 驅動部分出現，ZB 沒跌 |
| 二 年末行情延續 | ES 守 7,494、NQ 不落後、VIX<16 | ES 7,483、NQ 略落後、VIX 15.43 | 差 0.15%，訊號大多仍在 |
| 三 年底回吐、資金回債 | ES<7,390、ZB≥106.5、VIX≥17、金債同漲 | ES 低點 7,447、ZB 105.81、黃金 −1.1% | 價格符合、機制不符 |

- 照判定規則目前是劇本三（ES −0.15%、ZB +0.09%）。劇本權重（依已過 27% 的走勢更新）：22／50／28 → **22／39／39**。
- **機制不符**（判斷）：劇本三寫的是「聖誕行情提前用掉＋年底股債再平衡＋晶片法案 → 股跌債漲、VIX 17 以上」。實際的下跌來自週末地緣消息與大型科技股，美股開盤前最深、盤中收回；VIX 收 15.43、黃金反跌 1.1%（避險資金去美元、不是黃金）、ZB 只 +0.09%，看不到資金回到公債。晶片法案落地，半導體反而收漲。這天的「股跌債漲」幅度都在雜訊內，週收若照這個走勢判成三，要記成價格符合、驅動不符。
- **劇本一**：驅動部分出現——2／5 年標售都偏弱、2 年得標殖利率是 2024 年 5 月以來最高；但傳導沒出現，30 年只升 1bp、ZB 小漲。商品逆差擴大屬於成長面利空，沒有轉成買債（判斷：升息循環中的弱成長數據，跟 W52-3 的觀察同向，但這天只有一項二級數據大幅低於預期，不計次）。ES–ZB 20 日相關 −0.60，負相關仍深（W51-4）。12/30 7 年標售與 12/31 紀要是劇本一的關卡。
- **劇本二**：ES 只低於起點 0.15%，VIX 守在 16 下、費半收漲；NQ −0.26% 比 ES 多跌 0.11 個百分點，落後主要來自 Alphabet、Meta、Tesla，不是 AI 晶片。
- **落點**：ES 7,483、NQ 28,199 在劇本一（ES 7,375～7,505）與三（7,346～7,500）帶內，略低於劇本二帶下緣（ES 7,512、NQ 28,255）；ZB 105.81 只在劇本二帶（104.33～106.34），離劇本一上緣 105.30、劇本三下緣 106.04 都還有距離；黃金 3,607 在一、二帶內、低於三帶下緣 3,638；USD/JPY、VIX 在三條帶的重疊處。

- **跟選擇權比**（12/31 到期價平，固定時點 UTC：ES 21:40、NQ 21:19、ZB 21:03）：ES 12.1%（12/24 9.3%）→ 到期前（約 3.0 個日曆日）±1.09%；NQ 17.3%（13.2%）→ ±1.56%；ZB 8.8%（7.0%）→ ±0.79%。12/24 → 12/28（4 個日曆日）的實際漲跌對 12/24 隱含 1σ：ES 0.16 倍、NQ 0.19 倍、ZB 0.12 倍。三項隱含波動都比節前高 1.8～4.1 個百分點（判斷：假期壓低的短天期波動回補，加上空襲與紀要；跟 W53-2 寫的機制同向）。
- **改判的距離**：ES 週收收回 7,494 以上＝再漲 0.15%，約 0.14 個剩餘隱含 1σ，純波動算約 44%；劇本權重給二 39%。ES 收跌時，ZB 只要轉跌 0.09%（約 0.11σ）就從三改判一，一和三之間幾乎是擲硬幣。
- **VIX 期限與 SKEW**：9 天 13.37＜30 天 15.43＜3 個月 18.25（正斜率），SKEW 152.4（極端）（系統讀數 12/28 22:11 UTC）。9 天 VIX 從 11.71 升到 13.37（+14%），比 30 天 VIX 升得多。
- **相關性（20 個交易日 11/30–12/28，系統收盤快照，排除 12/25 休市）**：ES–ZB −0.60、NQ–ES 0.95、USD/JPY–ZB −0.09、黃金–ZB 0.04。系統讀數：風險環境 40.95、防禦（12/28）；市場狀態 B（MOVE 88.7；本週有芝加哥 PMI、紀要）；去槓桿監控最新一筆仍是 12/24（已降溫、HY 利差 28 天 −14bp），12/28 **待補**。
- **尾部清單**：去槓桿型壓力日、股債同跌都沒發生；30 年 5.44%（尾部線 5.50%）；VIX 收 15.43（線 30）；USD/JPY 30 分快照最高 162.73（干預位置 163.5～164.0 沒到）；地緣：古巴空襲已發生，油價先漲後回吐，報導寫只在古巴報復時才再攻擊。
- **本週要記的調整**：W52-5（政策／地緣節點）第一個觀察點出現：古巴空襲＋晶片法案這天 ES −0.15%、NQ −0.26%、原油 −0.9%，單日變化都未達 0.5% 門檻，週收回填時記一次。W53-2（年末週 VIX）：聖誕假期後第 1 天 VIX +4.1%（14.82 → 15.43）、盤前最高 17.27。

</details>

<details markdown="block">
<summary>各劇本 × 各資產落點與案例（同狀態窗口 n=138／96／59＋年末週 21 年＋紀要日 47 次）</summary>

### 方法

- **劇本的案例**＝同狀態、同特徵的歷史 4 日窗口：2005 起，起點 VIX 12～19（現在 14.82）、前 5 日標普漲 ≥ 2.0／2.5／3.0%（現在 +3.26%，三個相鄰門檻）、股債 60 日相關為負（現在 −0.35），去重疊。每個窗口用判定規則分給一個劇本。
- **中心**＝三個門檻裡該劇本窗口中位數，再取中位數；**標準差**＝該劇本窗口的標準差，取三門檻中位數；**落點帶**＝中心 ± 標準差（約 68%），不再疊加期間 1σ（標準差已含期間波動）。
- 狀態最接近的 2 個窗口只列參考，不進中心（12/16 留一法實測：只用中位數的誤差較小）。
- **季節疊加**：本週＝每年最後 4 個交易日。年末週案例庫（2005–2025，n=21，見下）對同狀態窗口的差距，VIX 三個劇本都加 +4.7 個百分點、黃金三個劇本都加 +0.8；其他資產不加（差距方向不一致，見下）。季節性對劇本機率的影響另外算在機率（W53-1）。
- **事件疊加**：FOMC 紀要不疊加（紀要日 n=47，見下）；公債標售、芝加哥 PMI、初領失業金不疊加。
- 資料：Yahoo Finance 日線（標普代表 ES、那指 100 代表 NQ、30 年殖利率換算 ZB〔ZB% ≈ −12.83 × 殖利率變動百分點〕、黃金期貨連續近月、USD/JPY、VIX）；起點價位用系統 12/24 美東 17:00 快照。

### 各資產落點（上週收＝12/24 美東 17:00）

#### ES 標普期貨（7,494）

| 劇本 | 門檻 2／2.5／3 中位數 | 中心 | 標準差 | 落點帶 | 調整 |
|---|---|---|---|---|---|
| 一 紀要偏鷹、利率壓股 | −0.73%／−0.86%／−0.52% | **−0.73%**（7,440） | ±0.87% | 7,375–7,505 | 無 |
| 二 年末行情延續 | +0.88%／+0.96%／+0.99% | **+0.96%**（7,566） | ±0.72% | 7,512–7,620 | 無 |
| 三 年底回吐、資金回債 | −0.92%／−1.01%／−0.96% | **−0.96%**（7,423） | ±1.03% | 7,346–7,500 | 無 |

#### NQ 那指期貨（28,272）

| 劇本 | 門檻 2／2.5／3 中位數 | 中心 | 標準差 | 落點帶 | 調整 |
|---|---|---|---|---|---|
| 一 | −1.01%／−1.27%／−0.94% | **−1.01%**（27,987） | ±1.16% | 27,659–28,315 | 無 |
| 二 | +1.09%／+1.09%／+0.94% | **+1.09%**（28,580） | ±1.15% | 28,255–28,906 | 無 |
| 三 | −0.90%／−1.32%／−1.71% | **−1.32%**（27,899） | ±1.59% | 27,450–28,348 | 無 |

#### ZB 30 年美債（105.72）

| 劇本 | 門檻 2／2.5／3 中位數 | 中心 | 標準差 | 落點帶 | 調整 |
|---|---|---|---|---|---|
| 一 | −0.64%／−1.10%／−1.22% | **−1.10%**（104.55） | ±0.71% | 103.81–105.30 | 無 |
| 二 | −0.37%／−0.44%／−0.26% | **−0.37%**（105.33） | ±0.95% | 104.33–106.34 | 無 |
| 三 | +0.94%／+0.89%／+1.08% | **+0.94%**（106.71） | ±0.64% | 106.04–107.38 | 無 |

#### 黃金（3,647）

| 劇本 | 門檻 2／2.5／3 中位數 | 中心 | 標準差 | 落點帶 | 調整 |
|---|---|---|---|---|---|
| 一 | +0.14%／−1.16%／+0.13% | **+0.93%**（3,681） | ±2.38% | 3,594–3,767 | 年末週疊加 +0.8 |
| 二 | +0.29%／+0.07%／−0.08% | **+0.87%**（3,678） | ±2.05% | 3,604–3,753 | 年末週疊加 +0.8 |
| 三 | +0.76%／+1.11%／+0.82% | **+1.62%**（3,706） | ±1.84% | 3,638–3,773 | 年末週疊加 +0.8 |

#### USD/JPY（161.94）

| 劇本 | 門檻 2／2.5／3 中位數 | 中心 | 標準差 | 落點帶 | 調整 |
|---|---|---|---|---|---|
| 一 | +0.36%／+0.58%／+0.64% | **+0.58%**（162.87） | ±1.01% | 161.23–164.51 | 無（163.5 以上有干預風險，見尾部） |
| 二 | +0.44%／+0.43%／+0.10% | **+0.43%**（162.63） | ±1.14% | 160.79–164.48 | 無（同上） |
| 三 | −0.36%／−0.51%／−0.07% | **−0.36%**（161.36） | ±0.89% | 159.91–162.80 | 無 |

#### VIX（14.82）

| 劇本 | 門檻 2／2.5／3 中位數 | 中心 | 標準差 | 落點帶 | 調整 |
|---|---|---|---|---|---|
| 一 | +9.59%／+6.63%／+1.44% | **+11.33%**（16.50） | ±9.38% | 15.11–17.89 | 年末週疊加 +4.7 |
| 二 | −2.71%／−3.47%／−2.94% | **+1.75%**（15.08） | ±6.60% | 14.10–16.06 | 年末週疊加 +4.7 |
| 三 | +8.18%／+8.54%／+10.06% | **+13.24%**（16.78） | ±10.93% | 15.16–18.40 | 年末週疊加 +4.7 |

**VIX 疊加 +4.7 怎麼來**：年末週案例裡起點 VIX < 19 的 15 年，劇本 一／二／三 各 5 年，VIX 中位數 +10.99%（2012、2015、2021、2024、2025）、+1.76%（2006、2010、2013、2019、2023）、+20.97%（2005、2007、2014、2016、2017）；對同狀態全年窗口的劇本中心 +6.63／−2.94／+8.54，差 +4.4／+4.7／+12.4，取中位數 +4.7，三個劇本共用（判斷：劇本三的 +12.4 來自 2014 希臘、2007 布托遇刺這類窗口內事件，不單獨加給劇本三）。用 VIX < 19 的子樣本，是因為 VIX 的百分比變動跟起點水準有關，機率的狀態條件也是 VIX 12～19；用全部 21 年則是 +4.1。年末最後 2 個交易日 VIX 的中位數 +5.28%（n=21），也就是說年末週的 VIX 回升主要在最後兩天。

**黃金疊加 +0.8 怎麼來**：年末週全部 21 年，劇本 一 6 年中位數 +0.59%、二 8 年 +1.11%、三 7 年 +1.60%；對同狀態窗口中心 +0.13／+0.07／+0.82，差 +0.46／+1.04／+0.78，取中位數 +0.8。先排除換月假象：同窗口用 GLD（不換月）重算，跟黃金期貨連續近月的差距中位數 +0.06 個百分點；GLD 年末週中位數 +1.02%、21 年有 17 年上漲，所有 4 日窗口中位數 +0.2%（n=1,381）。用 VIX < 19 的子樣本會是 +1.3，取較小的 +0.8（判斷：黃金跟 VIX 狀態無關，用樣本大的那組）。2025 年末週黃金 −3.59% 是 CME 上調貴金屬保證金（12/29）造成，沒有剔除（取中位數，影響小）。

**為什麼其他資產不疊加**：年末週各劇本中位數對同狀態窗口中心的差——ES −0.67／+0.68／−1.10 對 −0.73／+0.96／−0.96，差 +0.06／−0.28／−0.14；ZB −0.40／−0.43／+1.09 對 −1.10／−0.37／+0.94，差 +0.70／−0.06／+0.15；USD/JPY +0.29／−0.43／−0.64 對 +0.58／+0.43／−0.36，差 −0.29／−0.86／−0.28。美股、美債各劇本的差距有正有負、取中位數接近 0；USD/JPY 一致偏負但 n=6～8、標準差約 1%，不加（判斷：日圓年末偏強，週六回填記一次）。年末週的影響主要在「哪個劇本會出現」，已算進機率。

### 機率的基準率

| 門檻（前 5 日標普） | n | 劇本一 | 劇本二 | 劇本三 |
|---|---|---|---|---|
| 漲 ≥ 2.0% | 138 | 23（16.7%） | 82（59.4%） | 33（23.9%） |
| 漲 ≥ 2.5% | 96 | 16（16.7%） | 58（60.4%） | 22（22.9%） |
| 漲 ≥ 3.0% | 59 | 7（11.9%） | 39（66.1%） | 13（22.0%） |
| 全部 4 日窗口（不分狀態） | 1,379 | 229（16.6%） | 812（58.9%） | 338（24.5%） |
| 年末週（每年最後 4 個交易日） | 21 | 6（28.6%） | 8（38.1%） | 7（33.3%） |

- 第二組（起點前 2 日像劇本二）：n=132／92／56，劇本一／二／三是 22／78／32、15／55／22、7／36／13，三門檻中位數 16.3／59.8／23.9%。
- 同狀態的條件幾乎沒有改變全年基準率（17／59／25），這一型的窗口本來就是「上漲後續漲的機率約六成」。
- 季節調整（W53-1）：年末週對全年窗口的差 +12.0／−20.8／+8.8 個百分點，取一半 +6.0／−10.4／+4.4。只取一半是因為 n=21 小，而且年末週跟同狀態條件是分開算的，兩者重疊的部分（年末週裡也符合同狀態的年）會被算兩次（判斷）。
- 年末週再加狀態條件：起點 VIX < 19 n=15 是 5／5／5；前 5 日標普漲 n=14 是 3／4／7；VIX < 19 且前 5 日漲 n=12 是 3／4／5；前 5 日漲 ≥ 2% n=7 是 2／1／4。越接近今年的狀態，劇本二越少，但 n 都在 15 以下，沒有再加碼（判斷）。

### 參考：狀態最接近的窗口（門檻 2.5%，不進中心）

| 劇本 | 窗口 | 起點 VIX | 前 5 日 | ES | NQ | ZB | 黃金 | USD/JPY | VIX |
|---|---|---|---|---|---|---|---|---|---|
| 一 | 2023-06-15→06-22 | 14.5 | +3.07% | −0.99% | −0.94% | −0.31% | −2.11% | +1.97% | −10.97% |
| 一 | 2025-12-24→12-31 | 13.5 | +3.13% | −1.25% | −1.58% | −0.54% | −3.59% | +0.15% | +10.99% |
| 二 | 2016-07-01→07-08 | 14.8 | +3.22% | +1.28% | +2.05% | +1.68% | +1.49% | −2.21% | −10.63% |
| 二 | 2015-11-20→11-27 | 15.5 | +3.27% | +0.05% | −0.13% | +0.22% | −1.88% | −0.23% | −2.26% |
| 三 | 2012-07-19→07-25 | 15.4 | +3.13% | −2.81% | −4.01% | +1.89% | +2.05% | −0.81% | +25.18% |
| 三 | 2019-02-04→02-08 | 15.7 | +3.06% | −0.62% | −0.67% | +1.08% | −0.05% | +0.29% | −0.06% |

- 去年的年末週（2025-12-24→12-31）就是狀態最接近劇本一的窗口：聖誕前 5 天標普漲 3.1%、VIX 13.5，之後 4 天標普 −1.25%、ZB −0.54%、VIX +11%；窗口內有中國環台軍演（12/29）、CME 上調貴金屬保證金（12/29）、FOMC 紀要（12/30）。

### 年末週案例庫（每年最後 4 個交易日，2005–2025）

起點＝倒數第 5 個交易日收盤、終點＝最後一個交易日收盤（Yahoo 日線）；「窗口內」＝起點收盤後到終點收盤的事件，「前」＝起點前 5 個交易日內、市場還在消化的事（研究代理查證，多數依新聞摘要，標「查無」＝沒找到，不代表沒有）。

| 年 | 起點 VIX | 前 5 日 | 劇本 | ES | NQ | ZB | 黃金 | USD/JPY | VIX | 窗口內／前 |
|---|---|---|---|---|---|---|---|---|---|---|
| 2005 | 10.3 | +0.11% | 三 | −1.61 | −2.24 | +0.05 | +2.80 | +1.39 | +17.5 | 12/27 殖利率曲線首次倒掛 |
| 2006 | 11.4 | −1.14% | 二 | +0.53 | +0.47 | −0.71 | +2.60 | −0.01 | +1.8 | 消費信心、成屋優於預期 |
| 2007 | 18.6 | +3.50% | 三 | −1.88 | −2.05 | +2.04 | +2.72 | −2.20 | +21.0 | 12/27 布托遇刺 |
| 2008 | 44.2 | −4.01% | 二 | +4.04 | +2.31 | −0.73 | +4.31 | +0.17 | −9.5 | 加薩開戰；GMAC 注資 |
| 2009 | 19.5 | +2.77% | 三 | −1.01 | −0.51 | +0.59 | −0.81 | +1.60 | +11.4 | 12/25 客機炸彈未遂 |
| 2010 | 17.7 | +1.10% | 二 | +0.01 | −0.54 | +0.77 | +2.80 | −1.74 | +0.5 | 前：中國升息一碼 |
| 2011 | 20.7 | +3.74% | 三 | −0.61 | −0.43 | +2.25 | −2.42 | −0.64 | +12.9 | 歐債、荷姆茲威脅；前：LTRO |
| 2012 | 17.8 | −0.26% | 一 | −0.03 | +0.11 | −0.12 | +0.98 | +1.84 | +1.0 | 財政懸崖，12/31 協議 |
| 2013 | 12.5 | +2.94% | 二 | +0.82 | +0.54 | −0.81 | −0.27 | +0.73 | +9.9 | 10 年債破 3%；前：縮減購債 |
| 2014 | 14.4 | +3.43% | 三 | −1.10 | −1.09 | +1.09 | +0.89 | −1.02 | +33.6 | 12/29 希臘提前大選 |
| 2015 | 15.7 | +0.94% | 一 | −0.83 | −0.64 | −0.65 | −1.57 | −0.40 | +15.7 | 油價、能源股；前：首次升息 |
| 2016 | 11.4 | +0.25% | 三 | −1.10 | −1.55 | +0.68 | +1.60 | −1.08 | +22.7 | 12/29 制裁俄羅斯 |
| 2017 | 9.9 | +0.28% | 三 | −0.36 | −1.06 | +1.21 | +2.42 | −0.40 | +11.5 | 蘋果需求下修；前：稅改簽署 |
| 2018 | 36.1 | −7.65% | 二 | +6.62 | +7.30 | −0.22 | +0.85 | −0.65 | −29.5 | 停擺中、12/26 大反彈 |
| 2019 | 12.7 | +0.97% | 二 | +0.23 | +0.39 | −0.64 | +1.36 | −0.47 | +8.8 | 伊拉克空襲；第一階段協議 |
| 2020 | 21.5 | −0.52% | 二 | +1.43 | +1.39 | +0.23 | +0.63 | −0.42 | +5.7 | 紓困案簽署 |
| 2021 | 17.7 | +3.69% | 一 | −0.52 | −1.49 | −0.24 | +1.09 | +0.64 | −2.6 | Omicron 高檔震盪 |
| 2022 | 20.9 | −0.20% | 一 | −0.14 | −0.42 | −1.90 | +1.22 | +0.42 | +3.8 | 中國解封、特斯拉 −11%；前：日銀放寬 YCC |
| 2023 | 13.0 | +0.75% | 二 | +0.32 | +0.29 | +0.45 | +0.13 | −0.45 | −4.5 | 紐時告 OpenAI；九週連漲 |
| 2024 | 14.3 | −0.17% | 一 | −2.62 | −3.60 | −0.27 | +0.21 | −0.11 | +21.6 | 科技股賣壓、債限預告；前：鷹派降息 |
| 2025 | 13.5 | +3.13% | 一 | −1.25 | −1.58 | −0.54 | −3.59 | +0.15 | +11.0 | 環台軍演、CME 保證金、紀要 |

（各資產欄為 %）

- 全部 21 年：劇本 一 6／二 8／三 7；中位數 ES −0.36%、NQ −0.51%、ZB −0.12%、黃金 +0.98%、USD/JPY −0.40%、VIX +9.94%。
- **干擾怎麼處理**：大多數年份的窗口內都有事件（見表右欄：地緣政治、財政僵局、個股），年末週本來就常有假期中發生、流動性薄時被放大的事；沒有逐年剔除，季節調整只取一半，部分原因就是這個（判斷）。2008、2018 是大跌後的反彈（起點 VIX 44、36），都判劇本二；剔除這兩年的 n=19 是 6／6／7，劇本二更少，所以保留它們對劇本二是偏保守。
- 跟聖誕週（W52 用的案例庫：聖誕節前最後 4 個交易日，21 年劇本二 15 次）相反：年末週起點前 5 日標普漲 ≥ 2% 的 7 年裡，只有 2013 續漲，其餘 6 年（2007、2009、2011、2014、2021、2025）都回吐。

### FOMC 紀要日（2021-02～2026-11，n=47）：前一交易日收 → 紀要日收

| 資產 | 中位數 | 變動幅度中位數 | 所有交易日的變動幅度中位數 | 升息循環中 n=22 中位數 | 範圍 |
|---|---|---|---|---|---|
| ES | +0.13% | 0.41% | 0.56% | −0.21% | −1.94～+9.52% |
| NQ | +0.05% | 0.57% | 0.79% | −0.05% | −3.12～+12.02% |
| ZB | −0.04% | 0.41% | 0.44% | −0.01% | −1.74～+1.19% |
| 黃金 | +0.16% | 0.58% | 0.53% | −0.04% | −3.16～+3.19% |
| USD/JPY | +0.18% | 0.31% | 0.27% | +0.28% | −1.05～+1.07% |
| VIX | −0.52% | 3.63% | 4.05% | +0.21% | −35.8～+20.4% |

- 紀要日的變動不比平常日大（美股反而小），ES 上漲 53%；升息循環中的 22 次 ZB 中位數 −0.01%，偏鷹偏鴿各半。所以紀要不疊加在落點上，只做計分格（門檻 ±4bp ≈ ZB ±0.5%，紀要日 ZB 變動幅度 ≥ 0.5% 的有 40%，第 75 百分位 0.83%）。
- 同日干擾：範圍的極端值（ES +9.52%、NQ +12.02%）是 2025-04-09，當天宣布暫緩對等關稅 90 天，跟紀要無關；2023-04-12、2024-04-10 紀要日同天公布 CPI（2024-04-10 ZB −1.74% 主要是 CPI）。這幾天沒有剔除：計分格門檻用的是中位數與四分位數，受極端值影響小（判斷）。其餘紀要日的同日數據沒有逐日查，待補。
- 升息循環中的 22 次（ES／ZB／VIX，%）：2022-04-06 −0.97／−0.62／+5.1、05-25 +0.95／+0.10／−3.7、07-06 +0.36／−1.12／−2.9、08-17 −0.72／−0.42／+1.1、10-12 −0.33／+0.23／−0.2、11-23 +0.59／+1.17／−4.4；2023-01-04 +0.75／+0.94／−3.9、02-22 −0.16／+0.63／−2.5、04-12 −0.41／−0.41／−0.1、05-24 −0.73／−0.18／+8.1、07-05 −0.20／−0.95／+4.5、08-16 −0.76／−0.54／+1.9、10-11 +0.43／+1.19／−5.5、11-21 −0.20／−0.06／−0.5；2024-01-03 −0.80／+0.37／+6.4、02-21 +0.13／−0.55／−0.5、04-10 −0.95／−1.74／+5.5、05-22 −0.27／+0.04／+3.6、07-03 +0.51／+1.10／+0.5、08-21 +0.42／+0.24／+2.5；2026-10-07 −0.22／−0.26／+0.5、11-18 −0.23／+0.59／−3.5。

### 長假前 VIX（W52-4 的驗證，本週不套用）

- W52-4（待驗證）：長假前 2 個交易日 VIX 中位數 −2.28%（起點 VIX 12～19，n=74），同區間所有 2 日 −0.08%（n=2,939），超額 −2.2 個百分點；假期後第一天 +3.71%。
- 但**元旦前**的子樣本相反：n=10 中位數約 +5.9%（2005 +6.34、2006 +8.65、2009 +8.35、2011 −0.51、2015 +13.25、2016 +8.42、2017 +5.44、2020 −1.43、2022 −2.12、2023 +0.16）。年末週疊加 +4.7 已含這段，所以本週不再套用 W52-4 的 −2.2。
- 驗證照 W52-4 自己的條件記一次：12/30、12/31 兩天 VIX 合計跌 ≥ 5% 且收在劇本中心之下＝成立；反之不成立（判斷：本週預期不成立）。

</details>

<details markdown="block">
<summary>背景：W52 結果、系統讀數、選擇權隱含、知識庫、相關性</summary>

### 現況（12/24 美東收盤；12/25 休市）

**上週（W52）結果**：劇本二「聖誕行情延續」成立，ES 對 12/18 收 +1.68%（劇本二中心 +0.94%，貼帶上緣）；機制兩處不符：NQ 落後 ES 1.1 個百分點（12/22 晶片出口管制法案、輝達評級），VIX 跌 14.8%（超過疊加後中心 −5.9%，假期前兩天就跌 14.6%）。助力是沒寫到的油價回吐與美中休兵延長 6 個月（12/23）。30 年殖利率照樣升到 5.43%，股市沒受影響（W51-4 成立第 1 次）。

| 資產 | 12/24 收 | 週漲跌（對 12/18） | 本週 1σ（4 天） |
|---|---|---|---|
| ES | 7,494 | +1.68% | 7,299–7,689 |
| NQ | 28,272 | +0.57% | 27,282–29,263 |
| ZB | 105.72 | −0.70% | 104.56–106.87 |
| 黃金 | 3,647 | −0.76% | 3,535–3,759 |
| USD/JPY | 161.94 | +0.10% | 161.18–162.69 |
| VIX | 14.82 | −14.8% | 11.84–17.80 |

- 財政部收盤殖利率（12/24）：2 年 4.85%、10 年 5.04%、20 年 5.46%、30 年 5.43%（12/17 是 5.38%）。
- 今年以來（Yahoo 日線，2025 年底 → 12/24）：標普 +8.6%（6,845.5 → 7,430.93）、那指 100 +10.9%、黃金 −16.0%（4,341 → 3,647）、USD/JPY 156.41 → 161.81、30 年殖利率 4.84% → 5.43%（+59bp，ZB 約 −7.6%）、10 年 4.17% → 5.04%。
- 美元指數 106.06（對 12/17 持平）；原油 80.93。
- 1σ＝近 20 個交易日日報酬標準差 × √4（本週 4 個交易日）。ES 的 20 日實現波動 20.3%（系統，12/24），一年的 86 百分位。
- 12/24、12/25 休市已從交易日計算排除（本週修正：先前把 12/25 這個休市時段算成交易日，週一收盤的已過比例會從約 25% 變成 50%，劇本權重跑太快；已加回歸測試）。

### 主軸：年末最後 4 個交易日

- **季節性跟聖誕週相反**：聖誕週（W52）21 年裡劇本二 15 次；年末週（每年最後 4 個交易日）只有 8 次，標普中位數 −0.36%、VIX 中位數 +9.9%，最後 2 天 VIX 中位數 +5.3%。今年聖誕前 5 天標普漲 3.3%，年末週裡前 5 日漲 ≥ 2% 的 7 年只有 2013 續漲（判斷：年初的資金流入與稅務考量讓部分賣盤延到 1 月，但每年最後幾天常見獲利了結與作帳後的回吐）。
- **沒有央行決議**：聯準會 12/9 升到 4.00–4.25%，下次 1/26–27（不附經濟預測）；FedWatch 1 月再升 1 碼約 85%、3 月前累計 2 碼約 64%（12/24 二手引述，CME 原站待補）；Kalshi 約 70%。日銀 1.50%，下次 1/21–22。
- **本週唯一的政策事件**：12/30（美東 14:00，台北 12/31 03:00）FOMC 12/8–9 會議紀要（聯準會官方日程）。看「多數支持連續升息」還是「升息後觀察」的措辭。
- **公債供給**：2 年 690 億（12/28 美東 11:30 截標）、5 年 700 億（12/28 13:00）、7 年 440 億（12/29 13:00），共 1,830 億（TreasuryDirect）。
- **數據**：12/28 商品貿易逆差（預期 1,457 億、前值 1,503 億）、達拉斯 Fed 製造業；12/29 Case-Shiller／FHFA 房價；12/30 芝加哥 PMI（預期 56.1、前值 57.4）；12/31 初領失業金（預期 18.9 萬、前值 18.1 萬）、中國官方 PMI（預期 49.3／49.7）。11 月成屋待完成銷售已在 12/17 公布（NAR），本週沒有。系統經濟日曆 12/26～1/5 沒有事件，日程以官方與有日期的預告稿為準。
- **休市**：1/1 美、日、中休市；SIFMA 建議美債 12/31 14:00（美東）提早收；美股與 CME 期貨 12/31 正常收盤；東京 12/31～1/3 休市。
- **政治與貿易**：晶片出口管制法案（S. 6088）12/21 送總統，總統 12/24 表示會簽，推算期限 1/1；美中休兵延長 6 個月，但可能的晶片出口限制與稀土反制仍是風險（CNBC 12/24）；新國會 1 月就任（民主黨掌國會）。
- **年底再平衡**：今年股債表現差約 16 個百分點（標普 +8.6%、ZB 約 −7.6%），方向是賣股買債；金額沒有找到有日期的估計，待補。

### 用到的系統知識

| 來源 | 重點 | 用在 |
|---|---|---|
| 年末週案例庫（本週建，n=21，ingest 進知識庫） | 劇本 一 6／二 8／三 7；VIX 中位數 +9.9%、最後 2 天 +5.3%；黃金 GLD 17/21 年上漲 | 機率 W53-1、VIX 疊加 W53-2、黃金疊加 W53-3 |
| FOMC 紀要日反應（本週算，n=47） | 紀要日變動幅度不比平常大（ES 0.41% 對 0.56%）；升息循環 22 次 ZB 中位數 −0.01% | 不疊加；計分格門檻 ±4bp |
| 知識庫：聖誕週跨資產反應判讀框架（12/20 建，n=21） | 聖誕週劇本二 15/21；W52 驗證：判定對、VIX 降幅低估 | 對照：本週季節性方向相反 |
| 知識庫：危機解除後回補與 Risk-On 判讀框架（觀察中，n=1） | 失效＝VIX 回到起點以上、黃金與美債一起漲 | 劇本三的每天看 |
| 知識庫：買預期賣事實（驗證 23、否證 1） | 預期中的事件公布後走勢常反向 | 紀要若只確認 1 月升息（已定價約 85%），反應可能反向（判斷） |
| 知識庫：數據前的部位布局（引用 262 次、信心 0.8） | 重要事件前先布局 | 12/29～30 的走勢只記不判 |
| 研究頁〈AI 融資壓力時間表〉 | 12/8～2/5 是高壓測試段（價格與利差波動）；融資真正卡住最可能 2027-10～2028-01 | 劇本三的驅動之一（晶片法案、NQ 落後） |
| 去槓桿監控（12/24） | 脆弱度低、「已降溫」；HY 利差 28 天 −14bp；市場溫度 48.6；ES–ZB 20 日相關 −0.53；燈號無 | 劇本二確認、尾部 |
| 風險環境指數（12/24） | 41.7 防禦 | 背景 |
| 市場狀態（12/24） | C（MOVE 82.7）；本週數據型態（上週）A | — |
| 選擇權情緒（12/24） | VIX9D 11.71＜VIX 14.82＜VIX3M 18.71（正斜率）；SKEW 152.4（極端） | 劇本二確認；尾部（SKEW 高＝市場買下跌保護） |
| 評分矩陣（最後一筆） | ES −3.01、NQ −3.74、ZB +0.73、黃金 −0.99、VIX +3.39、流動性 −5.03 | 只當背景：仍反映 12 月中前的跌勢（判斷） |
| 待驗證調整（帳本） | W51-4 負相關深時利率不壓股（1/1）；W52-2 AI 專屬利空時 NQ 中心；W52-4 長假前 VIX；W52-5 政策／地緣節點進每天看 | 機率不加碼劇本一（W51-4）；每天看加晶片法案與油價（W52-5）；W52-4 本週不套用（見案例） |

- W52 每日紀錄：權重 68 → 91 → 82 → 97 → 99，一路指向劇本二；12/22 是唯一轉弱的一天（晶片法案、沙烏地設施遇襲）。

### 選擇權隱含（12/31 到期價平，12/24 美東收盤前快照）

| 資產 | 價平 IV | 到期前幅度（約 7.1 個日曆日） | 劇本加權的週收分布 |
|---|---|---|---|
| ES | 9.3% | ±1.29% | 中心 +0.05%、標準差約 1.24% |
| NQ | 13.2% | ±1.84% | — |
| ZB | 7.0% | ±0.98% | 中心 −0.16%、標準差約 1.11% |

- 快照時間固定：ES 12/24 17:52、NQ 17:29、ZB 18:14（UTC）。ES、ZB 的隱含幅度跟劇本加權分布的寬度幾乎一樣（判斷：假期週隱含波動偏低，跟 VIX9D 11.7 一致；年末週 VIX 回升若出現，隱含幅度會跟著擴大）。落點帶沒有因為選擇權調整。

### 各資產

- **美股**：ES 7,494、NQ 28,272。上週漲勢由非科技股帶動（12/24 約九成成分股上漲），NQ 落後。劇本二的帶（ES 7,512～7,620）在上週收之上；劇本一（7,375～7,505）與三（7,346～7,500）幾乎重疊，靠 ZB 分。
- **美債**：ZB 105.72、30 年 5.43%（今年最高）。5.50% 是尾部線；股債 20 日相關 −0.53，債跌時股漲（W51-4）。年底再平衡與避險是劇本三的買盤來源；公債標售與紀要是劇本一的賣壓來源。
- **黃金**：3,647，今年 −16%。三條帶完全重疊，本週不靠黃金判斷劇本；年末週季節性偏多（+0.8 疊加）。
- **日圓**：USD/JPY 161.94。163.5～164.0 是 2026-07-30 干預位置，12/11 財務大臣警告「果斷行動」；東京 12/31～1/3 休市，年末流動性更薄。12/28 日銀 12 月會議意見摘要（升到 1.5% 那次）。
- **VIX**：14.82。年末週 VIX 中位數 +9.9%，三個劇本中心都高於起點；劇本二守住 16 以下、劇本三 17 以上。

### 相關性

| 組合 | 數值 | 讀法 |
|---|---|---|
| ES–ZB 20 日（系統，12/24） | −0.53 | 負相關（12/18 −0.48）：債跌股漲，股債同跌（劇本一）的基準條件不利 |
| 標普–ZB 60 日（Yahoo 日線換算，12/24） | −0.35 | 機率的狀態條件（取股債負相關的窗口） |

### 壓力日

- W52 沒有股、債、金同跌的去槓桿型壓力日（12/22 小幅同跌，監控已降溫，不算）；W50 的疊加區間（n=3）仍待驗證，寫在尾部清單。

</details>

<details markdown="block">
<summary>執行計畫：日曆、檢查點、盯盤價位、本週要驗證的調整</summary>

### 檢查點（台北時間）

| 時間 | 事件 | 看什麼 | 動作 |
|---|---|---|---|
| 12/28 07:50 | 日銀 12 月會議意見摘要 | 升到 1.5% 那次會議，對下一步的措辭 | 只記錄 |
| 12/28 21:30 | 商品貿易逆差（11 月初值）、批發庫存 | 逆差 1,457 億（前值 1,503 億）；庫存待補 | 只記錄 |
| 12/28 23:30 | 達拉斯 Fed 製造業 | 待補 | 只記錄 |
| 12/29 00:30 | 2 年期標售 690 億 | 得標利率對發行前、投標倍數 | 只記錄（劇本一的訊號） |
| 12/29 02:00 | 5 年期標售 700 億 | 同上 | 只記錄（劇本一的訊號） |
| 12/29 06:30 | 週間更新 | 週一收盤、劇本對照第 1 天；聖誕假期後第 1 天的 VIX（W53-2） | 更新報價、加一欄 |
| 12/29 07:50 | 日本工業生產、零售 | 工業生產月增 +1.3%（前值 −1.4%）；零售年增 2.7%（3.6%） | 只記錄 |
| 12/29 22:00 | Case-Shiller、FHFA 房價 | 待補 | 只記錄 |
| 12/30 02:00 | 7 年期標售 440 億 | 得標利率對發行前 | 只記錄（劇本一的訊號） |
| 12/30 06:30 | 週間更新 | 週二收盤、劇本對照第 2 天 | 更新 |
| 12/30 22:45 | 芝加哥 PMI | 56.1（前值 57.4） | 只記錄 |
| 12/31 03:00 | FOMC 12 月會議紀要 | 「多數支持連續升息」或「升息後觀察」 | 計分格：12/30 收的 30 年殖利率對 12/29 |
| 12/31 06:30 | 週間更新 | 週三收盤、紀要當天的讀法 | 更新、填計分格 |
| 12/31 09:30 | 中國官方 PMI | 製造業 49.3（49.4）、非製造業 49.7（49.7） | 只記錄 |
| 12/31 21:30 | 初領失業金 | 18.9 萬（前值 18.1 萬） | 只記錄 |
| 1/1 03:00 | 美債現貨提早收（12/31 14:00 美東） | 期貨照常到美東 17:00 | — |
| 1/1 06:30 | 週收回填 | 12/31 美東 17:00 快照，機械判定劇本、記分卡 | 回填 |
| 1/2 06:30 | 補記 | 1/1 休市沒有新收盤，只補待補項 | 補待補項 |

- 每天另看：總統對晶片出口管制法案的決定（推算期限 1/1；W52-5 的第一個觀察點）、原油、美中稀土與晶片消息。
- 事件當天的讀法等美東 17:00 收盤後再定；盤中只記過程。紀要只記公布前後與當天收盤，色條不加總。

### 盯盤價位

| 資產 | 上週收 | 價位 | 意義 |
|---|---|---|---|
| ES | 7,494 | 7,494 | 上週收＝判定線：收在之上（含持平）判劇本二 |
| ES | 7,494 | 7,512～7,620 | 劇本二落點帶（中心 7,566） |
| ES | 7,494 | 7,390 | 12/22 收；跌破＝劇本三的每天看 |
| ES | 7,494 | 7,375～7,505／7,346～7,500 | 劇本一／三落點帶（幾乎重疊，靠 ZB 分） |
| ES | 7,494 | 7,299／7,689 | 期間 1σ |
| NQ | 28,272 | 28,255～28,906／27,450～28,348 | 劇本二／三落點帶 |
| ZB | 105.72 | 105.72 | 上週收：ES 跌時判一或三的分界 |
| ZB | 105.72 | 106.5 | 劇本三的每天看 |
| ZB | 105.72 | 103.81～105.30／106.04～107.38 | 劇本一／三落點帶 |
| 30 年殖利率 | 5.43% | 5.50% | 劇本一的尾部線（ZB 約 −0.9%） |
| VIX | 14.82 | 16 | 劇本二的每天看（帶上緣 16.06） |
| VIX | 14.82 | 17／18.40 | 劇本三的每天看／帶上緣 |
| USD/JPY | 161.94 | 163.5～164.0 | 2026-07-30 干預位置 |
| USD/JPY | 161.94 | 161.18／162.69 | 期間 1σ |
| 黃金 | 3,647 | 3,535／3,759 | 期間 1σ（三個劇本的帶重疊，不判劇本） |

### 本週要驗證的調整

| 調整 | 目前 | 本週怎麼驗 |
|---|---|---|
| W50-1 落點分兩欄記 | 觀察 2/2 | 紀要是計分格但不是落點事件窗口；只記週收，不計次 |
| W50-2 壓力日疊加區間 | 待驗證 0 次 | 遇到股、債、金同跌的壓力日才記 |
| W50-3 黃金另看壓力日 | 待驗證 0 次 | 同上 |
| W51-1 大跌週後反彈遇打折訊號取 0 | 觀察 0/1 | 本週不是大跌週後；不計次 |
| W51-2 同步升息週加碼劇本一 | 觀察 0/1 | 本週沒有央行決議；不計次 |
| W51-3 AI 疑慮型下跌後的反彈幅度 | 待驗證 | 本週不是下跌後的反彈劇本；不計次 |
| W51-4 負相關深時利率不壓股 | 待驗證 1/1 | ES–ZB 20 日相關 −0.53；記週收是否判劇本一，及紀要日 30 年殖利率與 ES 的方向 |
| W52-1 聖誕週季節性 | 待驗證 0/1 | 本週不是聖誕週；不計次 |
| W52-2 AI 專屬利空時 NQ 的中心 | 待驗證 0/1 | 晶片法案簽署當週若 NQ−ES 差 ≤ −0.5 個百分點，記兩種中心哪個離週收近 |
| W52-3 升息循環中弱成長數據不觸發買債 | 待驗證 1/1 | 同日 ≥ 2 項二級以上成長數據大幅低於預期才記 |
| W52-4 長假前 VIX | 待驗證 0 次 | 12/30～12/31 兩日 VIX 變化；跌 ≥ 5% 且週收低於劇本中心＝成立（本週不套用，預期不成立） |
| W52-5 政策／地緣節點進每天看 | 待驗證 0 次 | 晶片法案決定當天 ES 或 NQ 單日變化 ≥ 0.5% 且方向跟註明的劇本一致＝成立 |
| W53-1 年末週季節性 | 待驗證 | 週收判定；機率分數跟沒調整的 16.5／60.1／23.4 比 |
| W53-2 年末週 VIX 疊加 +4.7 | 待驗證 | 週收 VIX 離疊加後中心近，還是疊加前中心近；記 12/28 VIX 變化 |
| W53-3 年末週黃金疊加 +0.8 | 待驗證 | 週收黃金離疊加後中心近，還是疊加前中心近 |

- 採用門檻：同一項驗證 ≥ 3 次且成立 ≥ 2/3 採用；≥ 3 次且成立 ≤ 1/3 否決；其餘繼續觀察。

</details>

<details markdown="block">
<summary>資料來源與方法</summary>

### 資料來源與方法

- **價格**：個人交易系統的行情快照（美東 17:00 收盤；盤中每 30 分）。上週收＝12/24 美東 17:00（提早收盤日，該快照＝收盤價）；週收＝12/31 美東 17:00。ES、NQ 為 3 月合約，黃金 2 月合約。
- **1σ**：近 20 個交易日日報酬的標準差 × √4（本週 4 個交易日；12/24 之後的 12/25 休市與 1/1 休市不算交易日）。
- **劇本案例**：Yahoo Finance 日線 2004-06～2026-12-24（標普 ^GSPC、那指 100 ^NDX、30 年殖利率 ^TYX、黃金期貨 GC=F、USD/JPY、VIX；黃金另用 GLD 對照換月）。ZB＝−12.83 × 30 年殖利率變動（百分點），係數來自 W51 系統快照實測（R²=0.949）。窗口＝4 個交易日，去重疊；狀態＝起點 VIX 12～19、前 5 日標普漲 ≥ 2.0／2.5／3.0%、標普與 ZB 的 60 日相關為負。中心＝三門檻該劇本中位數的中位數，寬度＝標準差。
- **年末週案例**：同一份日線，每年最後 4 個交易日（2005–2025，n=21）；窗口內與窗口前的事件由研究代理查證：[聯準會歷年聲明](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm)、CNNMoney、NPR、PBS、CNBC、Bloomberg、AP、Al Jazeera 等有日期的報導（多數依新聞摘要核對，未逐頁開啟；部分是非通訊社來源）。本週 ingest 進知識庫。
- **FOMC 紀要日**：[聯準會 FOMC 日程](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm)列出的紀要公布日（2021-02～2026-11，n=47），前一交易日收 → 紀要日收。
- **選擇權隱含**：系統隱含波動曲面，12/31 到期的價平 IV（12/24 美東收盤前的固定時點），幅度＝IV × √(約 7.1／365)。
- **系統讀數**：去槓桿監控、風險環境、市場狀態、選擇權情緒、經濟數據型態（12/24～26）；評分矩陣最後一筆。
- **殖利率**：[財政部每日殖利率曲線](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/daily-treasury-rates.csv/2026/all?type=daily_treasury_yield_curve&field_tdr_date_value=2026&page&_format=csv)（12/24）。
- **日程（官方）**：[聯準會 12 月行事曆](https://www.federalreserve.gov/newsevents/2026-december.htm)（紀要 12/30 14:00 美東）、[TreasuryDirect 標售查詢](https://www.treasurydirect.gov/TA_WS/securities/search?startDate=2026-12-24&endDate=2027-01-12&format=json)（2／5／7 年期截標時間）、[日銀會議日程](https://www.boj.or.jp/en/mopo/mpmsche_minu/index.htm)、[日銀發布行事曆](https://www.boj.or.jp/en/about/calendar/index.htm)（12/28 意見摘要）、[SIFMA 假期建議](https://www.sifma.org/resources/guides/holiday-schedule/)（12/31 14:00 提早收）、[CME 交易時間](https://www.cmegroup.com/trading-hours#tradeDate=2027-01-01)（12/31 正常收盤、1/1 無交易）、[達拉斯 Fed 製造業調查](https://www.dallasfed.org/research/surveys/tmos)（12/28）、[NAR 成屋待完成銷售](https://www.nar.realtor/newsroom/pending-home-sales-decreased-0-6-percent-in-november-2026)（11 月數據 12/17 已公布）。
- **預期值與本週預告**：[Schaeffer's 下週預告](https://www.schaeffersresearch.com/content/news/2026/12/23/the-week-ahead-fed-minutes-highlight-new-years-week)（12/23）、[FXStreet 下週預告](https://www.fxstreet.com/analysis/forecasting-the-upcoming-week-nothing-but-the-fomc-minutes-202612241458)（12/24）、[CNBC 下週展望](https://www.cnbc.com/2026/12/24/stock-market-next-week-outlook-for-dec-28-2026-jan-1-2027.html)（12/24）、[NDFX 每日市場更新](https://www.ndfxbonus.com/fomc-minutes-china-pmi-daily-market-update-dec-26-2026/)（12/26）。
- **升息定價**：[Metal.com 轉引 FedWatch](https://news.metal.com/newscontent/X6YOUEEXR7XP6VYR3HQO3QOXB346JM5JXMGDPMA-us-fed-likely-to-hike-rates-by-25-basis-points-in-january-50-basis-points-by-march)（12/24，二手）、[Kalshi 1 月決議市場](https://kalshi.com/markets/KXFEDDECISION/KXFEDDECISION-27JAN)。
- **晶片出口管制法案**：[國會法案狀態（S. 6088）](https://www.govinfo.gov/bulkdata/BILLSTATUS/119/s/BILLSTATUS-119s6088.xml)、[ABC：總統表示會簽](https://abcnews.com/Politics/trump-hell-sign-chip-export-control-bill-congress/story?id=139175009)（12/24）、[憲法第一條第七項](https://www.archives.gov/founding-docs/constitution-transcript)（10 天期限；最後一天 1/1 是推算）。
- **公開日曆**：週日早上執行時公開經濟日曆還是上一週的檔，系統日曆 12/26～1/5 沒有事件，所以日程以官方與上面幾篇有日期的預告稿為準。
- **待補**：CME FedWatch 原站讀數（無人值守不開瀏覽器）、批發庫存與達拉斯 Fed 與房價指數的預期與前值、標售的發行前利率、CME 股指 12/31 結算時間、2026 年底退休基金再平衡的估計金額。週間更新補。
- **限制**：同狀態窗口 n=59～138、年末週只有 21 次且多數年份窗口內有事件；黃金連續近月有換月價差（已用 GLD 對照）；ZB 用殖利率換算，不是期貨實價；假期週流動性薄，落點帶可能低估波動。

</details>

> 本文是個人研究與追蹤紀錄，不構成任何投資建議。
{: .prompt-warning }

<script>
(function(){function o(){var h=decodeURIComponent(location.hash.slice(1));if(!h)return;var t=document.getElementById(h);if(!t)return;
var d=t.closest('details');while(d){d.open=true;d=d.parentElement?d.parentElement.closest('details'):null;}t.scrollIntoView();}
window.addEventListener('hashchange',o);document.addEventListener('DOMContentLoaded',o);})();
</script>
