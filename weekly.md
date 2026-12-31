---
layout: page
permalink: /weekly/
title: 每週策略
---

每週日寫下一週的路徑預測（股、債、金、日圓），週間依公布的數據新增修正，週末回填實際結果。下面的表與圖都從資料檔產生，用來長期追蹤預測準不準。

## 累積成績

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
@keyframes wsx-walk{0%{transform:none}}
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
<div class="wsx"><div class="panels"><div class="pc"><svg viewBox="0 0 340 170" role="img" aria-label="機率分數（越低越好）"><text class="lab" x="4" y="16" style="font-weight:700">機率分數（越低越好）</text><rect class="z2" x="53.0" y="66.6" width="36.0" height="73.4" rx="2"/><text class="lab" x="71.0" y="62.6" text-anchor="middle">0.801</text><text class="lab" x="71.0" y="154" text-anchor="middle">W50</text><rect class="z2" x="127.0" y="106.8" width="36.0" height="33.2" rx="2"/><text class="lab" x="145.0" y="102.8" text-anchor="middle">0.362</text><text class="lab" x="145.0" y="154" text-anchor="middle">W51</text><rect class="z2" x="201.0" y="125.9" width="36.0" height="14.1" rx="2"/><text class="lab" x="219.0" y="121.9" text-anchor="middle">0.154</text><text class="lab" x="219.0" y="154" text-anchor="middle">W52</text><rect class="z2" x="275.0" y="54.1" width="36.0" height="85.9" rx="2"/><text class="lab" x="293.0" y="50.1" text-anchor="middle">0.937</text><text class="lab" x="293.0" y="154" text-anchor="middle">W53</text><line x1="34" y1="78.9" x2="330" y2="78.9" style="stroke:var(--p1);stroke-dasharray:4 3"/><text class="lab" x="330" y="74.9" text-anchor="end">全猜 1/3＝0.667</text><line x1="34" y1="140" x2="330" y2="140" class="grid"/></svg><p class="pc-cap">已回填 4 週；用每週最後一版機率</p></div><div class="pc"><svg viewBox="0 0 340 170" role="img" aria-label="週收落在原版週 1σ（%）"><text class="lab" x="4" y="16" style="font-weight:700">週收落在原版週 1σ（%）</text><rect class="z2" x="53.0" y="48.3" width="36.0" height="91.7" rx="2"/><text class="lab" x="71.0" y="44.3" text-anchor="middle">83</text><text class="lab" x="71.0" y="154" text-anchor="middle">W50</text><rect class="z2" x="127.0" y="66.7" width="36.0" height="73.3" rx="2"/><text class="lab" x="145.0" y="62.7" text-anchor="middle">67</text><text class="lab" x="145.0" y="154" text-anchor="middle">W51</text><rect class="z2" x="201.0" y="30.0" width="36.0" height="110.0" rx="2"/><text class="lab" x="219.0" y="26.0" text-anchor="middle">100</text><text class="lab" x="219.0" y="154" text-anchor="middle">W52</text><rect class="z2" x="275.0" y="66.7" width="36.0" height="73.3" rx="2"/><text class="lab" x="293.0" y="62.7" text-anchor="middle">67</text><text class="lab" x="293.0" y="154" text-anchor="middle">W53</text><line x1="34" y1="65.2" x2="330" y2="65.2" style="stroke:var(--p1);stroke-dasharray:4 3"/><text class="lab" x="330" y="61.2" text-anchor="end">理論 68%</text><line x1="34" y1="140" x2="330" y2="140" class="grid"/></svg><p class="pc-cap">累計 19/24</p></div><div class="pc"><svg viewBox="0 0 340 170" role="img" aria-label="週收落點命中（%）"><text class="lab" x="4" y="16" style="font-weight:700">週收落點命中（%）</text><rect class="z2" x="53.0" y="103.3" width="36.0" height="36.7" rx="2"/><text class="lab" x="71.0" y="99.3" text-anchor="middle">33</text><text class="lab" x="71.0" y="154" text-anchor="middle">W50</text><rect class="z2" x="127.0" y="103.3" width="36.0" height="36.7" rx="2"/><text class="lab" x="145.0" y="99.3" text-anchor="middle">33</text><text class="lab" x="145.0" y="154" text-anchor="middle">W51</text><rect class="z2" x="201.0" y="48.3" width="36.0" height="91.7" rx="2"/><text class="lab" x="219.0" y="44.3" text-anchor="middle">83</text><text class="lab" x="219.0" y="154" text-anchor="middle">W52</text><rect class="z2" x="275.0" y="103.3" width="36.0" height="36.7" rx="2"/><text class="lab" x="293.0" y="99.3" text-anchor="middle">33</text><text class="lab" x="293.0" y="154" text-anchor="middle">W53</text><line x1="34" y1="140" x2="330" y2="140" class="grid"/></svg><p class="pc-cap">累計 11/24</p></div></div></div>

## 歷週紀錄

| 週次 | 期間 | 主題 | 路徑機率（一／二／三） | 實際路徑 | ZB 1σ | ZB 週收 | USD/JPY 1σ | USD/JPY 週收 |
|---|---|---|---|---|---|---|---|---|
{%- for w in site.data.weekly_strategy %}
| [{{ w.week }}]({{ w.url | relative_url }}) | {{ w.period }} | {{ w.theme }} | {{ w.paths }} | {{ w.result }} | {{ w.zb_range }} | {{ w.zb_close }} | {{ w.jpy_range }} | {{ w.jpy_close }} |
{%- endfor %}

| 週次 | 機率分數 | 週收在 1σ 內 | 落點命中 | 調整與驗證 |
|---|---|---|---|---|
{%- for w in site.data.weekly_strategy %}
| {{ w.week }} | {{ w.brier }} | {{ w.sigma_hit }} | {{ w.landing_hit }} | {{ w.adjustments }} |
{%- endfor %}

**路徑定義**：路徑一＝通膨回溫（鷹）、路徑二＝符合預期、路徑三＝通膨降溫（鴿）；尾部＝股債同跌（含干預放大）。機率分數＝Σ(各路徑機率 − 實際是否發生)²，三選一全猜 1/3 時是 0.667。

> 本頁是個人研究與追蹤紀錄，不構成任何投資建議。
{: .prompt-warning }
