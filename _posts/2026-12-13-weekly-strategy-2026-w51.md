---
title: "每週策略 2026-W51：日銀、歐、英同週升息，美國只剩二級數據"
date: 2026-12-13 05:13:00 +0800
last_modified_at: 2026-12-14 02:36:59 +0800
categories: [每週策略]
tags: [每週策略, 美債, 美股, 黃金, 日圓, 日銀, PPI, 零售銷售]
description: "12/14–12/18：日銀、ECB、BoE 預期同週升息，美國只有 PPI、零售、初領等二級數據。四格計分（PPI、零售、日銀各 ±1，初領 ±0.5），用歷史偏差算出路徑一 7%、二 84%、三 9%。這類數據公布後 30 分的反應只有 CPI 的 1/4–1/3，三條路徑的落點都擠在上週收附近；週收要看事件以外的走勢與 USD/JPY 162。"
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
@keyframes wsx-draw{from{stroke-dashoffset:1}to{stroke-dashoffset:0}}
@keyframes wsx-slide{from{transform:translateY(var(--dy)) scaleY(var(--sy))}}
@keyframes wsx-pop{from{opacity:0;transform:scale(.2)}}
@keyframes wsx-ring{0%{opacity:.9;transform:scale(1)}100%{opacity:0;transform:scale(3.4)}}
@keyframes wsx-gslide{from{transform:translateX(var(--dx))}}
@keyframes wsx-grow{from{transform:scaleY(0)}}
@keyframes wsx-walk{0%{transform:none}100%{transform:none}}
.wsx .pl{animation:wsx-draw 1.6s cubic-bezier(.3,.7,.4,1) .15s both}
.wsx .zn{animation:wsx-slide .9s ease-in-out 1.7s both}
.wsx .dot{animation:wsx-pop .35s ease-out 1.6s both}
.wsx .ring{animation:wsx-ring 1.4s ease-out 2s 3}
.wsx .walk{animation:wsx-walk 2.4s steps(1,end) .3s both}
.wsx .act{animation:wsx-gslide .9s ease-in-out .4s both}
.wsx .seg{animation:wsx-grow .45s ease-out both;animation-delay:calc(var(--i)*.2s + .2s)}
@media (prefers-reduced-motion:reduce){.wsx .pl,.wsx .zn,.wsx .dot,.wsx .walk,.wsx .act,.wsx .seg{animation:none}.wsx .ring{display:none}}
@media (max-width:720px){
.wsx .status{grid-template-columns:minmax(0,1fr) auto}.wsx .status .st-m{grid-column:1/-1;grid-row:2}
.wsx .panels{grid-template-columns:none;grid-auto-flow:column;grid-auto-columns:86%;overflow-x:auto;scroll-snap-type:x mandatory;overscroll-behavior-x:contain;padding-bottom:6px}
.wsx .pc{scroll-snap-align:start}
.wsx .g-row{grid-template-columns:minmax(0,1fr);grid-template-areas:"meta" "res" "svg"}.wsx .g-res{justify-content:flex-start}
.wsx .g-svg .lab,.wsx .g-svg .inbar{font-size:15px}
.wsx .mini .t{display:none}.wsx .mini td,.wsx .mini th{white-space:normal;padding:4px 6px}
.wsx .tl{grid-template-columns:repeat(3,minmax(0,1fr))}
}
</style>

## 報價與修正後的路徑

<div class="wsx"><div class="status"><div class="st-v"><span class="wk">路徑判定（重做版）</span><span class="verdict v0">待判定</span></div><div class="st-m"><span class="wk">計分 <b>0</b>（日銀兩格，12/19 06:30 判定）</span><svg class="meter-svg" viewBox="0 0 300 50" role="img" aria-label="計分走勢：0"><rect class="z3" x="11.0" y="18" width="87.1" height="16" rx="3"/><text class="inbar" x="54.5" y="30" text-anchor="middle">路徑三</text><rect class="z2" x="100.1" y="18" width="99.8" height="16" rx="3"/><text class="inbar" x="150.0" y="30" text-anchor="middle">路徑二</text><rect class="z1" x="201.9" y="18" width="87.1" height="16" rx="3"/><text class="inbar" x="245.5" y="30" text-anchor="middle">路徑一</text><text class="lab" x="99.1" y="46" text-anchor="middle">−2</text><text class="lab" x="200.9" y="46" text-anchor="middle">+2</text><g class="walk"><path class="mk" d="M144.0,4 L156.0,4 L150.0,15 Z"/></g></svg></div><div class="st-t"><span class="wk">報價</span><span class="big">12/12 06:00（上週收）</span><span class="wk">第一次更新 12/15 06:30；日銀約 12/18 11:00、植田 14:30</span></div></div><p class="wk" style="margin:0">原版計分格：計分 <b>0</b>（四格，PPI 12/16 06:30 起計分），判定 <b>待判定</b></p><ul class="lines"><li>12/14 重做：主軸改成日銀升息後的指引＋日圓 163 干預線；機率 一 18%／二 74%／三 8%，依系統先例與研究，原版保留記分。</li><li>最可能＝升息但不承諾：過去 4 次同型週，日圓都貶、VIX 都跌、美股都漲（4/4）；日圓往上有干預線，落點 161～163。</li><li>風險在路徑一：鷹派升息→套利平倉，NQ 與 VIX 受衝擊最大（2024-07）；干預則相反，美元跌、黃金與美股漲（7/30）。</li></ul><div class="panels"><div class="pc"><div class="pc-h"><span class="pc-name">ES 標普期貨</span><span><span class="pc-px">7,084</span> <span class="pc-chg">0%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="ES 標普期貨本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="85.4" width="216.0" height="49.1"/><rect class="z2 tint" x="6.0" y="23.5" width="216.0" height="46.2"/><rect class="z3 tint" x="6.0" y="69.8" width="216.0" height="15.6"/><line class="prev" x1="6.0" y1="71.5" x2="222.0" y2="71.5"/><text class="lab" x="8.0" y="68.5">上週收</text><line class="ev" x1="77.1" y1="14.0" x2="77.1" y2="140.0"/><text class="lab" x="75.1" y="11.0" text-anchor="end">PPI</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">零售</text><line class="ev" x1="187.8" y1="14.0" x2="187.8" y2="140.0"/><text class="lab" x="189.8" y="11.0" text-anchor="start">日銀</text><path class="pl" pathLength="1" d="M6.0,71.5"/><rect class="zo" x="226.0" y="72.7" width="16.0" height="2.3"/><rect class="zo" x="226.0" y="70.3" width="16.0" height="2.3"/><rect class="zo" x="226.0" y="68.0" width="16.0" height="2.3"/><rect class="z1 zn" x="226.0" y="85.4" width="16.0" height="49.1" style="--dy:-12.7px;--sy:0.048"/><rect class="z2 zn" x="226.0" y="23.5" width="16.0" height="46.2" style="--dy:46.8px;--sy:0.051"/><rect class="z3 zn" x="226.0" y="69.8" width="16.0" height="15.6" style="--dy:-1.8px;--sy:0.150"/><text class="zl z2t" x="246" y="50.2">②<tspan> 38%</tspan></text><text class="zl z3t" x="246" y="81.1">③<tspan> 15%</tspan></text><text class="zl z1t" x="246" y="113.4">①<tspan> 29%</tspan></text><circle class="ring" cx="6.0" cy="71.5" r="3.5"/><circle class="dot" cx="6.0" cy="71.5" r="3.5"/></svg><p class="pc-cap"><i class="sw z2"></i>週收最可能：<b>路徑二</b> 38%</p></div><div class="pc"><div class="pc-h"><span class="pc-name">NQ 那指期貨</span><span><span class="pc-px">26,343</span> <span class="pc-chg">0%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="NQ 那指期貨本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="87.1" width="216.0" height="47.4"/><rect class="z2 tint" x="6.0" y="23.5" width="216.0" height="46.3"/><rect class="z3 tint" x="6.0" y="69.8" width="216.0" height="17.3"/><line class="prev" x1="6.0" y1="73.2" x2="222.0" y2="73.2"/><text class="lab" x="8.0" y="70.2">上週收</text><line class="ev" x1="77.1" y1="14.0" x2="77.1" y2="140.0"/><text class="lab" x="75.1" y="11.0" text-anchor="end">PPI</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">零售</text><line class="ev" x1="187.8" y1="14.0" x2="187.8" y2="140.0"/><text class="lab" x="189.8" y="11.0" text-anchor="start">日銀</text><path class="pl" pathLength="1" d="M6.0,73.2"/><rect class="zo" x="226.0" y="74.6" width="16.0" height="2.7"/><rect class="zo" x="226.0" y="71.9" width="16.0" height="2.7"/><rect class="zo" x="226.0" y="69.2" width="16.0" height="2.7"/><rect class="z1 zn" x="226.0" y="87.1" width="16.0" height="47.4" style="--dy:-12.5px;--sy:0.056"/><rect class="z2 zn" x="226.0" y="23.5" width="16.0" height="46.3" style="--dy:48.4px;--sy:0.058"/><rect class="z3 zn" x="226.0" y="69.8" width="16.0" height="17.3" style="--dy:-0.6px;--sy:0.155"/><text class="zl z2t" x="246" y="50.2">②<tspan> 39%</tspan></text><text class="zl z3t" x="246" y="81.9">③<tspan> 17%</tspan></text><text class="zl z1t" x="246" y="114.3">①<tspan> 27%</tspan></text><circle class="ring" cx="6.0" cy="73.2" r="3.5"/><circle class="dot" cx="6.0" cy="73.2" r="3.5"/></svg><p class="pc-cap"><i class="sw z2"></i>週收最可能：<b>路徑二</b> 39%</p></div><div class="pc"><div class="pc-h"><span class="pc-name">ZB 30 年美債</span><span><span class="pc-px">107.75</span> <span class="pc-chg">0%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="ZB 30 年美債本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="23.5" width="216.0" height="44.0"/><rect class="z2 tint" x="6.0" y="67.6" width="216.0" height="22.9"/><rect class="z3 tint" x="6.0" y="90.4" width="216.0" height="44.0"/><line class="prev" x1="6.0" y1="93.3" x2="222.0" y2="93.3"/><text class="lab" x="8.0" y="90.3">上週收</text><line class="ev" x1="77.1" y1="14.0" x2="77.1" y2="140.0"/><text class="lab" x="75.1" y="11.0" text-anchor="end">PPI</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">零售</text><line class="ev" x1="187.8" y1="14.0" x2="187.8" y2="140.0"/><text class="lab" x="189.8" y="11.0" text-anchor="start">日銀</text><path class="pl" pathLength="1" d="M6.0,93.3"/><rect class="zo" x="226.0" y="98.7" width="16.0" height="10.9"/><rect class="zo" x="226.0" y="87.9" width="16.0" height="10.9"/><rect class="zo" x="226.0" y="77.0" width="16.0" height="10.9"/><rect class="z1 zn" x="226.0" y="23.5" width="16.0" height="44.0" style="--dy:75.2px;--sy:0.247"/><rect class="z2 zn" x="226.0" y="67.6" width="16.0" height="22.9" style="--dy:20.3px;--sy:0.475"/><rect class="z3 zn" x="226.0" y="90.4" width="16.0" height="44.0" style="--dy:-13.4px;--sy:0.247"/><text class="zl z1t" x="246" y="49.1">①<tspan> 34%</tspan></text><text class="zl z2t" x="246" y="82.5">②<tspan> 27%</tspan></text><text class="zl z3t" x="246" y="115.9">③<tspan> 30%</tspan></text><circle class="ring" cx="6.0" cy="93.3" r="3.5"/><circle class="dot" cx="6.0" cy="93.3" r="3.5"/></svg><p class="pc-cap"><i class="sw z1"></i>週收最可能：<b>路徑一</b> 34%</p></div><div class="pc"><div class="pc-h"><span class="pc-name">GC 黃金</span><span><span class="pc-px">3,753</span> <span class="pc-chg">0%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="GC 黃金本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="83.0" width="216.0" height="51.4"/><rect class="z2 tint" x="6.0" y="23.5" width="216.0" height="48.4"/><rect class="z3 tint" x="6.0" y="72.0" width="216.0" height="11.1"/><line class="prev" x1="6.0" y1="72.0" x2="222.0" y2="72.0"/><text class="lab" x="8.0" y="69.0">上週收</text><line class="ev" x1="77.1" y1="14.0" x2="77.1" y2="140.0"/><text class="lab" x="75.1" y="11.0" text-anchor="end">PPI</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">零售</text><line class="ev" x1="187.8" y1="14.0" x2="187.8" y2="140.0"/><text class="lab" x="189.8" y="11.0" text-anchor="start">日銀</text><path class="pl" pathLength="1" d="M6.0,72.0"/><rect class="zo" x="226.0" y="75.2" width="16.0" height="6.4"/><rect class="zo" x="226.0" y="68.7" width="16.0" height="6.4"/><rect class="zo" x="226.0" y="62.3" width="16.0" height="6.4"/><rect class="z1 zn" x="226.0" y="83.0" width="16.0" height="51.4" style="--dy:-7.9px;--sy:0.125"/><rect class="z2 zn" x="226.0" y="23.5" width="16.0" height="48.4" style="--dy:45.2px;--sy:0.133"/><rect class="z3 zn" x="226.0" y="72.0" width="16.0" height="11.1" style="--dy:-9.7px;--sy:0.582"/><text class="zl z2t" x="246" y="51.3">②<tspan> 36%</tspan></text><text class="zl z3t" x="246" y="81.0">③<tspan> 10%</tspan></text><text class="zl z1t" x="246" y="112.2">①<tspan> 32%</tspan></text><circle class="ring" cx="6.0" cy="72.0" r="3.5"/><circle class="dot" cx="6.0" cy="72.0" r="3.5"/></svg><p class="pc-cap"><i class="sw z2"></i>週收最可能：<b>路徑二</b> 36%</p></div><div class="pc"><div class="pc-h"><span class="pc-name">USD/JPY</span><span><span class="pc-px">161.37</span> <span class="pc-chg">0%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="USD/JPY本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="89.2" width="216.0" height="45.3"/><rect class="z2 tint" x="6.0" y="46.5" width="216.0" height="42.7"/><rect class="z3 tint" x="6.0" y="23.5" width="216.0" height="23.0"/><line class="prev" x1="6.0" y1="70.9" x2="222.0" y2="70.9"/><text class="lab" x="8.0" y="67.9">上週收</text><line class="ev" x1="77.1" y1="14.0" x2="77.1" y2="140.0"/><text class="lab" x="75.1" y="11.0" text-anchor="end">PPI</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">零售</text><line class="ev" x1="187.8" y1="14.0" x2="187.8" y2="140.0"/><text class="lab" x="189.8" y="11.0" text-anchor="start">日銀</text><path class="pl" pathLength="1" d="M6.0,70.9"/><rect class="zo" x="226.0" y="66.6" width="16.0" height="2.8"/><rect class="zo" x="226.0" y="69.5" width="16.0" height="2.8"/><rect class="zo" x="226.0" y="72.3" width="16.0" height="2.8"/><rect class="z1 zn" x="226.0" y="89.2" width="16.0" height="45.3" style="--dy:-22.5px;--sy:0.063"/><rect class="z2 zn" x="226.0" y="46.5" width="16.0" height="42.7" style="--dy:23.0px;--sy:0.067"/><rect class="z3 zn" x="226.0" y="23.5" width="16.0" height="23.0" style="--dy:48.8px;--sy:0.124"/><text class="zl z3t" x="246" y="38.5">③<tspan> 12%</tspan></text><text class="zl z2t" x="246" y="71.3">②<tspan> 70%</tspan></text><text class="zl z1t" x="246" y="115.3">①<tspan> 18%</tspan></text><circle class="ring" cx="6.0" cy="70.9" r="3.5"/><circle class="dot" cx="6.0" cy="70.9" r="3.5"/></svg><p class="pc-cap"><i class="sw z2"></i>週收最可能：<b>路徑二</b> 70%</p></div><div class="pc"><div class="pc-h"><span class="pc-name">VIX</span><span><span class="pc-px">23.25</span> <span class="pc-chg">0%</span></span></div><svg viewBox="0 0 290 160" role="img" aria-label="VIX本週走勢與三條路徑的週收區間"><line class="grid" x1="49.2" y1="18.0" x2="49.2" y2="140.0"/><line class="grid" x1="92.4" y1="18.0" x2="92.4" y2="140.0"/><line class="grid" x1="135.6" y1="18.0" x2="135.6" y2="140.0"/><line class="grid" x1="178.8" y1="18.0" x2="178.8" y2="140.0"/><text class="lab" x="27.6" y="154" text-anchor="middle">週一</text><text class="lab" x="70.8" y="154" text-anchor="middle">週二</text><text class="lab" x="114.0" y="154" text-anchor="middle">週三</text><text class="lab" x="157.2" y="154" text-anchor="middle">週四</text><text class="lab" x="200.4" y="154" text-anchor="middle">週五</text><rect class="z1 tint" x="6.0" y="23.5" width="216.0" height="49.8"/><rect class="z2 tint" x="6.0" y="91.0" width="216.0" height="43.5"/><rect class="z3 tint" x="6.0" y="73.3" width="216.0" height="17.7"/><line class="prev" x1="6.0" y1="89.1" x2="222.0" y2="89.1"/><text class="lab" x="8.0" y="86.1">上週收</text><line class="ev" x1="77.1" y1="14.0" x2="77.1" y2="140.0"/><text class="lab" x="75.1" y="11.0" text-anchor="end">PPI</text><line class="ev" x1="120.3" y1="14.0" x2="120.3" y2="140.0"/><text class="lab" x="122.3" y="11.0" text-anchor="start">零售</text><line class="ev" x1="187.8" y1="14.0" x2="187.8" y2="140.0"/><text class="lab" x="189.8" y="11.0" text-anchor="start">日銀</text><path class="pl" pathLength="1" d="M6.0,89.1"/><rect class="zo" x="226.0" y="83.0" width="16.0" height="4.1"/><rect class="zo" x="226.0" y="87.1" width="16.0" height="4.1"/><rect class="zo" x="226.0" y="91.1" width="16.0" height="4.1"/><rect class="z1 zn" x="226.0" y="23.5" width="16.0" height="49.8" style="--dy:59.4px;--sy:0.082"/><rect class="z2 zn" x="226.0" y="91.0" width="16.0" height="43.5" style="--dy:-3.9px;--sy:0.094"/><rect class="z3 zn" x="226.0" y="73.3" width="16.0" height="17.7" style="--dy:17.8px;--sy:0.231"/><text class="zl z1t" x="246" y="51.9">①<tspan> 29%</tspan></text><text class="zl z3t" x="246" y="85.7">③<tspan> 18%</tspan></text><text class="zl z2t" x="246" y="116.2">②<tspan> 37%</tspan></text><circle class="ring" cx="6.0" cy="89.1" r="3.5"/><circle class="dot" cx="6.0" cy="89.1" r="3.5"/></svg><p class="pc-cap"><i class="sw z2"></i>週收最可能：<b>路徑二</b> 37%</p></div></div><div class="key"><span><i class="kz"></i>最新路徑帶（12/14 重做）</span><span><i class="ko"></i>原版（12/13 原版）</span><span><i class="kd"></i>最新報價</span><span><i class="ke"></i>本週大事件</span><span>右欄 ①②③＝路徑一、二、三；數字是週收落在該路徑的機率（12/12 06:00）</span></div></div>

## 本週事件：預期與實際

<div class="wsx"><div><div class="g-row"><div class="g-meta"><b>重做版計分格（12/14，日銀兩格；≥ +2 路徑一、≤ −2 路徑三）</b></div></div><div class="g-row"><div class="g-meta"><span class="g-time">12/18（五）約 11:00</span><b>日銀政策利率</b> <span class="g-w">±2</span><span class="g-pre">不升息直接判路徑三｜前值 1.25%</span></div><div class="g-svg"><svg viewBox="0 0 400 64" role="img" aria-label="日銀政策利率：預期與實際"><rect class="z3" x="11.0" y="22" width="140.5" height="20" rx="3"/><text class="inbar" x="81.2" y="36.5" text-anchor="middle">−2</text><text class="lab" x="81.2" y="58" text-anchor="middle">維持 1.25%</text><rect class="z2" x="153.5" y="22" width="93.0" height="20" rx="3"/><text class="inbar" x="200.0" y="36.5" text-anchor="middle">0</text><text class="lab" x="200.0" y="58" text-anchor="middle">升到 1.50%</text><rect class="z1" x="248.5" y="22" width="140.5" height="20" rx="3"/><text class="inbar" x="318.8" y="36.5" text-anchor="middle">+2</text><text class="lab" x="318.8" y="58" text-anchor="middle">≥ 1.75%</text><path class="exp" d="M200.0,6 l5,5 l-5,5 l-5,-5 Z"/><text class="lab" x="208.0" y="15" text-anchor="start">定價 93% 升</text></svg></div><div class="g-res"><span class="badge sp">待公布</span></div></div><div class="g-row"><div class="g-meta"><span class="g-time">12/17 美東收盤 → 12/18 美東收盤</span><b>日銀當天 USD/JPY</b> <span class="g-w">±2</span><span class="g-pre">先例：升息不承諾 −0.3～+1.2%（n=5）、鷹派 −2.2%（2024-07）、不升 +2.4%（2024-12）</span></div><div class="g-svg"><svg viewBox="0 0 400 64" role="img" aria-label="日銀當天 USD/JPY：預期與實際"><rect class="z3" x="11.0" y="22" width="74.0" height="20" rx="3"/><text class="inbar" x="48.0" y="36.5" text-anchor="middle">−2</text><text class="lab" x="48.0" y="58" text-anchor="middle">≥ +1.5% 日圓急貶</text><rect class="z2" x="87.0" y="22" width="188.0" height="20" rx="3"/><text class="inbar" x="181.0" y="36.5" text-anchor="middle">0</text><text class="lab" x="181.0" y="58" text-anchor="middle">−1.0～+1.5%</text><rect class="z1" x="277.0" y="22" width="112.0" height="20" rx="3"/><text class="inbar" x="333.0" y="36.5" text-anchor="middle">+2</text><text class="lab" x="333.0" y="58" text-anchor="middle">≤ −1.0% 日圓急升</text><path class="exp" d="M134.6,6 l5,5 l-5,5 l-5,-5 Z"/><text class="lab" x="142.6" y="15" text-anchor="start">先例 +0.9%</text></svg></div><div class="g-res"><span class="badge sp">待公布</span></div></div><div class="g-row"><div class="g-meta"><b>原版計分格（12/13，四格；照原規則另記）</b></div></div><div class="g-row"><div class="g-meta"><span class="g-time">12/15（二）21:30</span><b>美 11 月核心 PPI 月增</b> <span class="g-w">±1</span><span class="g-pre">預期：共識 0.2%｜前值 0.3%</span></div><div class="g-svg"><svg viewBox="0 0 400 64" role="img" aria-label="美 11 月核心 PPI 月增：預期與實際"><rect class="z3" x="11.0" y="22" width="150.0" height="20" rx="3"/><text class="inbar" x="86.0" y="36.5" text-anchor="middle">−1</text><text class="lab" x="86.0" y="58" text-anchor="middle">≤ 0.1%</text><rect class="z2" x="163.0" y="22" width="74.0" height="20" rx="3"/><text class="inbar" x="200.0" y="36.5" text-anchor="middle">0</text><text class="lab" x="200.0" y="58" text-anchor="middle">0.2%</text><rect class="z1" x="239.0" y="22" width="150.0" height="20" rx="3"/><text class="inbar" x="314.0" y="36.5" text-anchor="middle">+1</text><text class="lab" x="314.0" y="58" text-anchor="middle">≥ 0.3%</text><path class="exp" d="M200.0,6 l5,5 l-5,5 l-5,-5 Z"/><text class="lab" x="208.0" y="15" text-anchor="start">共識 0.2%</text></svg></div><div class="g-res"><span class="badge sp">待公布</span></div></div><div class="g-row"><div class="g-meta"><span class="g-time">12/16（三）21:30</span><b>美 11 月零售扣除汽車</b> <span class="g-w">±1</span><span class="g-pre">預期：共識 −0.1%｜前值 0.6%</span></div><div class="g-svg"><svg viewBox="0 0 400 64" role="img" aria-label="美 11 月零售扣除汽車：預期與實際"><rect class="z3" x="11.0" y="22" width="109.8" height="20" rx="3"/><text class="inbar" x="65.9" y="36.5" text-anchor="middle">−1</text><text class="lab" x="65.9" y="58" text-anchor="middle">≤ −0.5%</text><rect class="z2" x="122.8" y="22" width="154.5" height="20" rx="3"/><text class="inbar" x="200.0" y="36.5" text-anchor="middle">0</text><text class="lab" x="200.0" y="58" text-anchor="middle">−0.4～+0.2%</text><rect class="z1" x="279.2" y="22" width="109.8" height="20" rx="3"/><text class="inbar" x="334.1" y="36.5" text-anchor="middle">+1</text><text class="lab" x="334.1" y="58" text-anchor="middle">≥ +0.3%</text><path class="exp" d="M200.0,6 l5,5 l-5,5 l-5,-5 Z"/><text class="lab" x="208.0" y="15" text-anchor="start">共識 −0.1%</text></svg></div><div class="g-res"><span class="badge sp">待公布</span></div></div><div class="g-row"><div class="g-meta"><span class="g-time">12/17（四）21:30</span><b>美初領失業金（對共識）</b> <span class="g-w">±0.5</span><span class="g-pre">預期：共識待補｜前值 19.3 萬</span></div><div class="g-svg"><svg viewBox="0 0 400 64" role="img" aria-label="美初領失業金（對共識）：預期與實際"><rect class="z3" x="11.0" y="22" width="112.0" height="20" rx="3"/><text class="inbar" x="67.0" y="36.5" text-anchor="middle">−0.5</text><text class="lab" x="67.0" y="58" text-anchor="middle">多 ≥ 1 萬</text><rect class="z2" x="125.0" y="22" width="150.0" height="20" rx="3"/><text class="inbar" x="200.0" y="36.5" text-anchor="middle">0</text><text class="lab" x="200.0" y="58" text-anchor="middle">±1 萬內</text><rect class="z1" x="277.0" y="22" width="112.0" height="20" rx="3"/><text class="inbar" x="333.0" y="36.5" text-anchor="middle">+0.5</text><text class="lab" x="333.0" y="58" text-anchor="middle">少 ≥ 1 萬</text><path class="exp" d="M200.0,6 l5,5 l-5,5 l-5,-5 Z"/><text class="lab" x="208.0" y="15" text-anchor="start">共識（待補）</text></svg></div><div class="g-res"><span class="badge sp">待公布</span></div></div><div class="g-row"><div class="g-meta"><span class="g-time">12/18（五）約 11:00</span><b>日銀政策利率</b> <span class="g-w">±1</span><span class="g-pre">預期：路透調查 70／70 升息、定價 93%｜前值 1.25%</span></div><div class="g-svg"><svg viewBox="0 0 400 64" role="img" aria-label="日銀政策利率：預期與實際"><rect class="z3" x="11.0" y="22" width="140.5" height="20" rx="3"/><text class="inbar" x="81.2" y="36.5" text-anchor="middle">−1</text><text class="lab" x="81.2" y="58" text-anchor="middle">維持 1.25%</text><rect class="z2" x="153.5" y="22" width="93.0" height="20" rx="3"/><text class="inbar" x="200.0" y="36.5" text-anchor="middle">0</text><text class="lab" x="200.0" y="58" text-anchor="middle">升到 1.50%</text><rect class="z1" x="248.5" y="22" width="140.5" height="20" rx="3"/><text class="inbar" x="318.8" y="36.5" text-anchor="middle">+1</text><text class="lab" x="318.8" y="58" text-anchor="middle">≥ 1.75%</text><path class="exp" d="M200.0,6 l5,5 l-5,5 l-5,-5 Z"/><text class="lab" x="208.0" y="15" text-anchor="start">共識 1.50%</text></svg></div><div class="g-res"><span class="badge sp">待公布</span></div></div></div><div class="key"><span><i class="kx"></i>預期（共識／市場定價／基準）</span><span><i class="kd2"></i>實際</span><span>色條裡的數字＝落在該區的分數，顏色＝往哪條路徑</span></div><div style="overflow-x:auto"><table class="mini"><thead><tr><th class="t">時間</th><th>不計分的數據</th><th>預期</th><th>前值</th><th>實際</th></tr></thead><tbody><tr><td class="t">12/14 07:50</td><td>日本短觀 大型製造業</td><td>+26</td><td>+24</td><td>—</td></tr><tr><td class="t">12/15 15:00</td><td>英國失業率</td><td>4.6%</td><td>4.6%</td><td>—</td></tr><tr><td class="t">12/15 21:30</td><td>美 11 月整體 PPI 月增</td><td>−0.2%</td><td>0.3%</td><td>—</td></tr><tr><td class="t">12/15</td><td>中國 11 月工業、零售</td><td>待補</td><td>4.8%、0.4%</td><td>—</td></tr><tr><td class="t">12/16 15:00</td><td>英國 11 月 CPI 年增</td><td>3.7%</td><td>3.6%</td><td>—</td></tr><tr><td class="t">12/16 21:30</td><td>美 11 月零售銷售月增</td><td>0.0%</td><td>0.2%</td><td>—</td></tr><tr><td class="t">12/17 20:00</td><td>英國央行利率</td><td>4.25%</td><td>4.00%</td><td>—</td></tr><tr><td class="t">12/17 21:15</td><td>ECB 主要再融資利率</td><td>2.90%</td><td>2.65%</td><td>—</td></tr><tr><td class="t">12/18 07:30</td><td>日本 11 月核心 CPI 年增</td><td>2.6%</td><td>2.2%</td><td>—</td></tr></tbody></table></div></div>

## 修正時間線

<div class="wsx"><div class="tl" style="--n:2"><div class="tl-col"><span class="tl-d">12/13</span><span class="tl-l">原版</span><div class="bar"><div class="seg z1" style="height:7%;--i:0"><span> </span></div><div class="seg z2" style="height:84%;--i:0"><span>路徑二 84%</span></div><div class="seg z3" style="height:9%;--i:0"><span> </span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">一 7%／二 84%／三 9%，四格計分</span></div><div class="tl-col"><span class="tl-d">12/14</span><span class="tl-l">重做（系統知識）</span><div class="bar"><div class="seg z1" style="height:18%;--i:1"><span>路徑一 18%</span></div><div class="seg z2" style="height:74%;--i:1"><span>路徑二 74%</span></div><div class="seg z3" style="height:8%;--i:1"><span> </span></div></div><span class="tl-s">計分 <b>—</b></span><span class="tl-n">一 18%／二 74%／三 8%，日銀兩格計分</span></div></div><div class="rvs"><details class="rv" open><summary>12/14 重做：原版沒有用到系統知識</summary><div class="cr-wrap"><div class="cr"><span class="ck">觸發</span><span>原版沒有真正的預測：84% 擠在路徑二，ES 三條路徑只佔週 1σ 的 9%</span></div><div class="cr"><span class="ck">改了什麼</span><span>主軸改日銀指引＋干預線；日銀兩格計分；落點用同型先例；週收機率依路徑加權</span></div><div class="cr"><span class="ck">原因</span><span>原版只用共識±歷史誤差，沒用日銀研究頁、知識庫規則、日銀週先例、選擇權隱含</span></div><div class="cr"><span class="ck">套用後</span><span>一 18%／二 74%／三 8%；最可能：日圓貶向 162～163，美股、美債小漲，VIX 回落</span></div><div class="cr"><span class="ck">驗證</span><span>12/19 回填：兩版各算機率分數、落點命中，比較重做是否較好</span></div></div></details></div></div>

## 細節

<details markdown="block">
<summary>12/14 重做：用了哪些系統知識、日銀週先例、三條路徑與各資產落點</summary>

### 12/14 重做：為什麼、用了什麼

**原版的問題**：機率用「共識 ± 歷史預測誤差」，落點用 PPI／零售公布後 30 分的反應。結果路徑二 84%，ES 三條路徑合計只佔週 1σ 寬度的 9%，每個資產都擠在上週收附近。系統裡已經有日銀 12/18 的研究、知識庫的已驗證規則、日銀決議週的歷史價格，原版一樣都沒用，等於沒有預測。

**重做**在週一開盤前（台北 12/14 06:00 前）發布。原版的機率、落點、計分格全部保留，照原規則另外記分；週末兩版一起對答案（機率分數、落點命中），用來檢驗「用系統知識」有沒有比較好。

#### 用到的系統知識

| 來源 | 重點 | 用在 |
|---|---|---|
| 日銀 12/18 研究（11/28） | 前 3 次升息日圓都沒升；12 月沒有展望報告 | 路徑定義、機率 |
| 同一份研究 | 槓桿日圓空單 2.4 萬口，6 月高峰的 1/6 | 路徑一幅度打折 |
| 系統日線：日銀決議週 | 下表，n=8 | 各路徑落點中心 |
| 知識庫「買預期賣事實」 | 驗證 23 次、否證 1 次 | 路徑二的反轉方向 |
| 知識庫「日圓干預階梯」 | 14 筆，樣本小 | 日圓上限、尾部 |
| 系統經濟日曆 | 本週判「政策確認型數據週」 | 美國數據不進計分 |
| 去槓桿監控（12/11） | 脆弱度中、未進入去槓桿 | 路徑一的 ZB 方向 |
| 選擇權（12/11 收盤） | ES ±2.9%、NQ ±4.0%、ZB ±1.3% | 落點寬度的尺度 |
| 評分矩陣（12/12） | ES −4.1、NQ −5.0、VIX +3.4 | 路徑二漲幅打折 |

- 「買預期賣事實」：已充分定價的事件公布、結果符合預期時，公布前的方向容易反轉。日銀升息定價 93%，日圓在會前沒有走強（停在 161），反轉的方向是日圓轉弱、風險資產鬆一口氣。
- 「日圓干預階梯」：口頭警告不改變跨資產定價，只有匯率檢查（rate check）和實質干預會；美元指數在一年高位時，日圓貶值「上有蓋」；套利平倉的尾部在 NQ 與 VIX。
- 去槓桿監控 12/11：風險環境 24.9（Risk-Off）、HY 利差 28 天 +56bp、ES 20 日實現波動在 92 百分位；ES 與 ZB 20 日相關 −0.27，美債還在當避險。
- 選擇權：12/18 到期價平隱含波動 ES 21.5%、NQ 29.4%、ZB 9.4%，換成到 12/18 的幅度如上表。SKEW 140.9 偏高，VIX 期限結構正常（9 天 23.3、3 個月 24.2）。

#### 日銀決議週先例（上週五收 → 決議週五收）

| 事件 | 類型 | 日圓 | 標普 | 那指 | ZB | 黃金 | VIX |
|---|---|---|---|---|---|---|---|
| 2024-03 | 升息不承諾 | +1.48 | +2.29 | +2.98 | — | — | −9.4 |
| 2024-07 | 鷹派 | −4.47 | −2.06 | −3.06 | — | — | +42.7 |
| 到 8/5 | 鷹派延伸 | −6.44 | −5.00 | −5.93 | — | — | +135 |
| 2024-12 | 不升息 | +1.54 | −1.99 | −2.25 | — | — | +33.0 |
| 2025-01 | 中性 | −0.46 | +1.74 | +1.55 | — | — | −7.0 |
| 2025-12 | 升息不承諾 | +1.04 | +0.83 | +1.43 | +0.57 | +1.36 | −5.3 |
| 2026-06 | 升息不承諾 | +0.71 | +1.83 | +3.57 | +0.89 | +0.17 | −5.1 |
| 2026-09 | 升息不承諾 | +2.06 | +0.69 | +1.80 | +0.26 | +0.36 | −6.5 |
| 7/30 干預 | 當天 | −2.68 | +1.65 | +3.28 | −0.79 | +3.08 | −17.3 |

- 單位：%；日圓欄是 USD/JPY（正＝日圓貶）。2025-12 起的標普、那指、ZB、黃金是系統期貨日線（ES、NQ），之前是現貨指數（FRED），期貨日線 2025-03 起才有。
- **升息不承諾 4 次**：日圓都貶（+0.7～+2.1%）、VIX 都跌（−5～−9%）、美股都漲；ZB、黃金 3/3 小漲。2025-12 那次跟本週一樣是季度結算週、日銀在週五。
- **鷹派 1 次**（2024-07 升息＋縮減購債）：日圓 −4.5%、那指 −3.1%、VIX +43%，下週一（8/5）再擴大；同週有美國非農轉弱，不全是日銀造成。
- **不升息 1 次**（2024-12）：同週 FOMC 偏鷹，美股、VIX 的反應混在一起，只拿日圓 +1.5% 當參考。
- **干預 1 次**（7/30 美東）：跟知識庫寫的「干預→套利平倉→NQ 跌」相反：美元指數 −1.0%、黃金與美股漲、ZB 跌（賣美債換日圓）。所以干預列尾部，不併進路徑一。

### 三條路徑（12/14 重做）

方向照日本利率：一＝偏鷹（日銀更緊、日圓急升）、二＝符合（升到 1.50%、不承諾下一步）、三＝偏鴿（不升，或升了但讓日圓急貶）。

| 路徑 | 機率 | 計分 | 會看到 |
|---|---|---|---|
| 一 鷹派升息 | 18% | ≥ +2 | 日圓急升、NQ 跌、VIX 升 |
| 二 升息但不承諾 | 74% | −1～+1 | 日圓貶、美股反彈、VIX 跌 |
| 三 不升息或更鴿 | 8% | ≤ −2 | 日圓衝向干預線 |

**機率怎麼來**

- **三（8%）**：隔夜利率交換定價升息 93%、路透調查 70／70 預期升息，不升約 7%；「升息但日圓當天貶 1.5% 以上」在 4 次先例裡沒有發生過（最大 +1.2%），加 1 個百分點。
- **一（18%）**：2024 年以來 6 次升息，被市場讀成鷹派（當天日圓升 1% 以上）的只有 2024-07，1/6＝17%。往上的理由：田村委員說 1.25% 離中性還遠、日圓在干預線附近，日銀有理由幫日圓。往下的理由：12 月沒有展望報告、日本核心 CPI 預期 2.6%→2.2%（12/18 早上公布）、明年食品減稅會壓低帳面通膨、9 月兩位反對票是高市首相任命的。兩邊抵掉，取 18%。
- **二（74%）**：其餘。

#### 計分格（週一開盤前定好，事後不改）

| 時間（台北） | 檢查點 | 權重 | 往路徑一 | 0 | 往路徑三 |
|---|---|---|---|---|---|
| 12/18 約 11:00 | 日銀政策利率 | ±2 | ≥ 1.75% | 1.50% | 維持 1.25% |
| 12/18 06:00 → 12/19 06:00 | 日銀當天 USD/JPY | ±2 | ≤ −1.0% | −1.0～+1.5% | ≥ +1.5% |

- 判定：累計 ≥ +2 路徑一、≤ −2 路徑三，其餘路徑二。
- 「日銀當天 USD/JPY」＝12/17 美東收盤到 12/18 美東收盤（系統 30 分快照），包含日銀決議、植田記者會（台北 14:30）和美國盤。門檻依先例：升息不承諾 −0.3～+1.2%（n=5，含 2025-01 中性），鷹派 −2.2%、不升 +2.4%。
- 美國數據不進重做版計分：系統經濟日曆判本週是「政策確認型數據週」；PPI、零售公布後 30 分的反應約 CPI 的 1/4–1/3（n=9），影響的是週間漂移，不是分岔。原版四格照原規則另記。
- 極端組合：不升息但同一天干預（日圓急升）會是 −2＋2＝0，判路徑二，資產走法看尾部第 1 條。

#### 各資產落點（週收）

| 資產 | 上週收 | 路徑一 | 路徑二 | 路徑三 |
|---|---|---|---|---|
| ES | 7,084 | 6,698–6,999 | 7,095–7,378 | 6,999–7,095 |
| NQ | 26,343 | 24,241–25,869 | 26,461–28,050 | 25,869–26,461 |
| ZB | 107.75 | 108.72–110.38 | 107.86–108.72 | 106.20–107.86 |
| 黃金 | 3,753 | 3,520–3,712 | 3,753–3,934 | 3,712–3,753 |
| USD/JPY | 161.37 | 156.32–159.92 | 159.92–163.31 | 163.31–165.13 |
| VIX | 23.25 | 26.16–35.33 | 14.89–22.90 | 22.90–26.16 |

**各路徑的中心（對上週收 %）**

| 資產 | 一 | 二 | 三 |
|---|---|---|---|
| ES | −2.0 | +0.7 | −0.4 |
| NQ | −3.0 | +1.5 | −0.6 |
| ZB | +1.3 | +0.5 | −0.3 |
| 黃金 | −1.8 | +0.4 | −0.4 |
| USD/JPY | −2.5 | +0.7 | +1.7 |
| VIX | +22 | −6 | +3 |

- **路徑一**：美股用 2024-07 週的幅度（標普 −2.1%、那指 −3.1%），不打折：現在 ES 實現波動在 92 百分位、HY 利差在擴大，股市本身比 2024 年 7 月脆弱。日圓、VIX 打五折（−4.5%→−2.5%、+43%→+22%）：槓桿空單只有 6 月高峰的 1/6，Fed 也在升息、利差不收斂（研究頁）。ZB、黃金用 W50 的去槓桿壓力日區間（n=3：ZB +0.4～+0.9%、黃金 −1.5～−4.1%），一週算約 1.5 天的量。
- **路徑二**：4 次同型週的中位數（期貨 n=3；日圓、VIX n=4）：ES +0.8、NQ +1.8、ZB +0.6、黃金 +0.4、VIX −5.9、日圓 +1.3。美股打一點折（評分矩陣與風險環境都偏空）；日圓 +1.3% 會到 163.4，已經過了 7 月出手的位置，取 +0.7%，上緣就是 163.3。
- **路徑三**：研究頁判「美國資產影響小、外匯劇震」。日圓 +1.7%（2024-12 不升週 +1.5%）；其他資產小幅偏弱：沒有「事件落地」的反彈，系統讀數偏防禦。
- **分區規則**（可重現）：三條路徑的中心依大小排，相鄰兩個中心取中點切開；最外側再往外延伸 1 個週 1σ（近 20 日實現波動）。所以落點的意思是「週收最像哪條路徑」，不是「一定在這個範圍」。
- **ZB 分不出路徑**：三個中心只差 1.6 個百分點，跟週 1σ（±1.1%）差不多，週收機率接近三等分。知識庫也寫干預對美債有「賣儲備」與「避險買盤」兩條相反的路。

#### 週收機率怎麼算

- 每條路徑一個常態分布：中心＝現價 ×（1＋該路徑的中心），σ＝近 20 日實現波動換成剩餘時間、扣掉三條路徑之間的分散（下限一半）；三個分布照路徑機率加權。
- 日銀結果出來以後（12/18 03:00 UTC 之後），路徑的反應已經在價格裡：中心改成現價，路徑機率改成實際的路徑。
- 12/14 的結果：ES、NQ、黃金、VIX 最可能都在路徑二（36～39%），USD/JPY 路徑二 70%；ZB 接近三等分。

#### 尾部

1. **干預（匯率檢查或實質）**：USD/JPY 到 163.2～163.9 時機率最高，路徑二、三都可能碰到。7/30 先例當天：日圓 +2.7%、美元指數 −1.0%、黃金 +3.1%、NQ +3.3%、ZB −0.8%。日圓會落進路徑一的區間，但美股不會跟著跌。
2. **研究頁的路徑四**：鷹派升息＋美國端衝擊＋年底量薄，股、債、黃金一起跌。訊號：ES 與 ZB 20 日相關轉正（12/11 −0.27）、黃金與 NQ 同跌天數增加（12/11 1 天）、USD/JPY 一週內跌破 155。
3. **AI 信用**：HY 利差 28 天 +56bp（12/11）、Anthropic 12/15 第一批解鎖（研究頁）。NQ 可能單獨走弱，跟日銀無關；發生時記在歸因，不改路徑判定。
4. **季度結算**：12/18 台北 22:30 美股開盤，ES／NQ 12 月合約以開盤特別報價結算，日銀結果比它早 10 小時以上；週五收盤有 S&P 指數季度調整，量會放大。

</details>

<details markdown="block">
<summary>更新紀錄（週間與週末，最新在上）</summary>

### 12/14 02:36　重做：用系統知識重新預測（週一開盤前）

**原版的問題**：機率用「共識 ± 歷史預測誤差」，落點用 PPI／零售的 30 分反應，結果路徑二 84%、ES 三條路徑合計只佔週 1σ 寬度的 9%，每個資產都擠在上週收附近。這沒有用到系統裡任何關於日銀與日圓的研究，等於沒有預測。

**重做**（週一開盤前發布，原版保留、照原計分格另記）：

| 項目 | 原版（12/13） | 重做（12/14） |
|---|---|---|
| 主軸 | 美國 PPI、零售、初領＋日銀利率 | 日銀升息後的指引＋日圓干預線 |
| 機率 | 7／84／9 | 18／74／8 |
| 依據 | 共識、預測誤差 | 日銀週先例（n=8）、研究頁、知識庫規則 |
| 落點 | 30 分反應，擠在上週收 | 同型週的週收反應，方向分開 |

用到的知識、先例表、各資產落點在最上面的「12/14 重做」細節。

</details>

<details markdown="block">
<summary>原版（12/13）：路徑定義、計分規則與尾部清單</summary>

### 三條路徑（12/13 原版）

本週路徑的方向照美國利率：路徑一＝偏熱偏鷹（利率往上）、二＝符合預期、三＝偏冷偏鴿（利率往下）。判定只看下表四格的計分累計。

| 路徑 | 機率 | 計分累計 | 典型組合 | 讀法 |
|---|---|---|---|---|
| 一 偏熱偏鷹 | 7% | ≥ +2 | PPI、零售都偏熱 | 1 月升息往確定靠 |
| 二 符合預期 | 84% | −1.5～+1.5 | 四格互抵或都在預期內 | 利率路徑不變 |
| 三 偏冷偏鴿 | 9% | ≤ −2 | PPI、零售都偏冷，或日銀不升息再加一格偏冷 | 1 月升息定價下修 |

**各資產在三條路徑的方向（事件窗口）**

| 資產 | 路徑一 | 路徑二 | 路徑三 |
|---|---|---|---|
| ZB 30 年美債 | 跌 | ±1 次反應內 | 漲 |
| ES、NQ | 跌 | ±1 次反應內 | 漲 |
| 黃金 | 跌 | ±1 次反應內 | 漲 |
| USD/JPY | 升 | ±1 次反應內 | 跌 |
| VIX | 升 | ±1 次反應內 | 跌 |

- 例外：路徑三如果是「日銀不升息」造成的，USD/JPY 會往上（日圓轉弱），跟上表相反，放進尾部清單。
- 方向本身不穩（見「機率與落點的算法」）：過去 6 次有明顯偏差的 PPI、零售公布，ZB 方向對 2 次、反 3 次、不動 1 次。所以本週落點照 W50 的做法分兩欄記：事件窗口（判讀對不對）與週收（價格落在哪）。

#### 計分規則（週一前定好，事後不改）

| 時間（台北） | 檢查點 | 權重 | 往路徑一 | 0 | 往路徑三 |
|---|---|---|---|---|---|
| 12/15（二）21:30 | 美 11 月核心 PPI 月增 | ±1 | ≥ 0.3% | 0.2% | ≤ 0.1% |
| 12/16（三）21:30 | 美 11 月零售扣除汽車 | ±1 | ≥ +0.3% | −0.4～+0.2% | ≤ −0.5% |
| 12/17（四）21:30 | 美初領失業金（對共識） | ±0.5 | 少 ≥ 1 萬 | ±1 萬內 | 多 ≥ 1 萬 |
| 12/18（五）約 11:00 | 日銀政策利率 | ±1 | ≥ 1.75% | 1.50% | 維持 1.25% |

- 判定：累計 ≥ +2 路徑一、≤ −2 路徑三，其餘路徑二。
- **權重依歷史反應大小**：PPI、零售公布後 30 分的平均反應 ZB 0.19%、ES 0.10%（2026 年 7–11 月，n=9）；CPI 是 ZB 0.50%、ES 0.45%（n=6）。前者約是 CPI 的 1/4–1/3，W50 給 CPI ±2，這兩項給 ±1。
- **日銀 ±1**：升到 1.50% 已定價 93%，只有「不升息」是意外；升 50bp 沒有定價。決議時間不固定，約台北 11:00 前後。
- **初領 ±0.5**：週一還沒有共識，門檻寫成「對共識的偏差」，公布前補上共識（只補基準，不改門檻）。前值 19.3 萬。
- 零售用「扣除汽車」而不是控制組：控制組的共識查不到（待補），扣除汽車的共識 −0.1% 有兩家預告稿一致。
- 不計分但要記：日本短觀、英國 CPI、BoE、ECB、日本 CPI、美國工業生產、費城聯準會等（見「本週事件」下方表格）。

#### 機率與落點的算法

**機率**（四格當成互相獨立，加總後判定）

| 檢查點 | 中心 | σ（n） | 往一 | 0 | 往三 |
|---|---|---|---|---|---|
| 核心 PPI | 共識 0.2% | 0.35 個百分點（12） | 44% | 11% | 44% |
| 零售扣除汽車 | 共識 −0.1% | 0.40 個百分點（11） | 19% | 62% | 19% |
| 初領 | 共識 | 0.82 萬（26） | 11% | 78% | 11% |
| 日銀 | 定價 | — | 0% | 93% | 7% |

- σ＝系統經濟日曆裡「實際 − 預期」的均方根：核心 PPI 2025/11–2026/10 共 12 次（高於 5、符合 1、低於 6）、零售扣除汽車 2025/11–2026/09 共 11 次（10 月系統沒有預期）、初領 2026/6 起 26 週。
- 核心 PPI 看未四捨五入值：≥ 0.25% 進位成 0.3%（+1），< 0.15% 是 0.1% 以下（−1）；零售 ≥ +0.25%（+1）、< −0.45%（−1）。
- 結果：路徑一 6.9%、二 83.8%、三 9.3% → **7／84／9**。
- 限制（判斷）：PPI 與零售同一個月的偏差可能有關（同一個需求與物價趨勢），當成獨立會低估「兩格同向」，也就是低估路徑一、三。

**落點**＝上週收 ×（1＋事件窗口反應）。m＝PPI、零售公布前後 30 分的平均反應絕對值（2026 年 7–11 月，n=9）：ES 0.10%、NQ 0.17%、ZB 0.19%、黃金 0.32%；USD/JPY 0.07%、VIX 1.6%（30 分快照、公布前後 1 小時，n=3）。路徑二＝上週收 ±1m；路徑一、三＝往該方向 1m～3m（要兩格同向、每格約 1m）。

| 資產 | 上週收 | 路徑一 | 路徑二 | 路徑三 | 週 1σ |
|---|---|---|---|---|---|
| ES | 7,084 | 7,063–7,077 | 7,077–7,091 | 7,091–7,106 | 6,840–7,329 |
| NQ | 26,343 | 26,205–26,297 | 26,297–26,389 | 26,389–26,480 | 25,030–27,656 |
| ZB | 107.75 | 107.14–107.55 | 107.55–107.95 | 107.95–108.36 | 106.52–108.98 |
| 黃金 | 3,753 | 3,717–3,741 | 3,741–3,765 | 3,765–3,789 | 3,588–3,919 |
| USD/JPY | 161.37 | 161.48–161.71 | 161.26–161.48 | 161.03–161.26 | 160.36–162.38 |
| VIX | 23.25 | 23.63–24.38 | 22.87–23.63 | 22.12–22.87 | 16.29–30.21 |

- 落點很窄、都在週 1σ 的中間一小段：這週的事件本身推不了多少，週收主要由事件以外的走勢決定。上方報價圖右欄的機率是「週收落在該區間」，三條路徑各只有 2–13%，其餘落在三條路徑外（低側、高側約各半）。
- 所以記分時：事件窗口（四格公布前後的累計變動）看路徑判讀；週收看 1σ。

#### 尾部清單

| 尾部 | 觸發線 | 為什麼要看 |
|---|---|---|
| 日銀不升息 | 12/18 維持 1.25%（定價 7%） | 日圓急貶，USD/JPY 破 162、干預風險 |
| 干預或日圓急升 | USD/JPY 一天跌 > 2 圓 | 套利平倉，股債金可能同跌 |
| 股債同跌 | ES–ZB 20 日相關轉正（12/11 −0.37） | 美債不再替股票避險 |
| 長債賣壓 | 30 年殖利率 > 5.50%（12/11 5.26%） | 期限溢價往上 |
| 恐慌 | VIX 收盤 > 30（12/11 23.25） | 壓力日型態 |
| 去槓桿壓力日 | ES 一天跌 > 1.2% 且黃金也跌 | 12/10 型，套用壓力日區間（待驗證） |
| 中美休兵破局 | 12/14–15 G20 沒有延長 | 關稅風險回到桌面 |

</details>

<details markdown="block">
<summary>原版（12/13）：背景分析：現況、主軸、各資產、相關性、壓力日</summary>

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

### 主軸：三家央行同週升息，美國只有二級數據

- **日銀（12/17–18）**：路透 12/1–9 調查 70 位經濟學家全部預期升 1 碼到 1.50%，多數預期 3 月底前再升一次；市場定價 93%（Newsquawk 12/11）。11 月會議 8–1 維持（高田主張升息）。前三次升息（2025-12、2026-06、2026-09）日圓都沒有站穩升值（n=3），升息本身已定價，意外只在「不升」或「明說加快」。
- **ECB（12/17 台北 21:15）**：主要再融資利率預期 2.65% → 2.90%（存款利率 2.50% → 2.75%）。
- **英國央行（12/17 台北 20:00）**：Bank Rate 預期 4.00% → 4.25%；Newsquawk 寫委員意見接近對半，前一天的英國 CPI（預期 3.7%、前值 3.6%）是關鍵。
- **美國**：PPI（12/15）、零售（12/16）、初領（12/17），都是二級數據；公布後 30 分的反應約 CPI 的 1/4–1/3（見路徑細節）。Fed 主席 Warsh 上週說初領是勞動市場強弱最好的指標。
- **日本 CPI（12/18 台北 07:30）**：核心年增預期 2.6%、前值 2.2%，比日銀決議早約 3.5 小時。
- **12/18 同時是 ES、NQ 季度結算日**（四巫日），日銀決議比美股開盤早 10 小時以上。
- **G20（邁阿密，12/14–15）**：川習會，焦點是 2027/1/10 到期的貿易休兵能不能延長。
- **公債供給**：本週只有短期國庫券標售；下一場中長期是 12/22 的 20 年期（財政部）。

### 各資產

- **美債**：ZB 107.75，1σ 106.52–108.98。本週沒有中長期標售，利率方向看 PPI、零售與海外央行；30 年殖利率 5.50% 是尾部線。
- **日圓**：USD/JPY 161.37，上週高點 161.73（12/10，30 分快照）；162 是多篇預告稿點名的阻力，1σ 上緣 162.38。日銀升息已定價，日圓方向主要看美債與美元：USD/JPY ≈ −0.18×ZB＋0.40×美元指數（日報酬 %，W50 調整，觀察中）。日本財務省多次口頭警告，干預放在尾部。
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
<summary>原版（12/13）：執行計畫：檢查點、盯盤價位、本週要驗證的調整</summary>

### 檢查點（台北時間）

| 時間 | 事件 | 看什麼 | 動作 |
|---|---|---|---|
| 12/14 07:50 | 日本短觀 | 大型製造業 +26（前值 +24） | 只記錄 |
| 12/14–15 | G20 川習會 | 貿易休兵是否延長 | 破局 → 尾部 |
| 12/15 06:30 | 週間更新 | 週一收盤、短觀、G20 | 更新報價 |
| 12/15 21:30 | 核心 PPI | ≥ 0.3% 或 ≤ 0.1% | 計分 ±1 |
| 12/16 15:00 | 英國 CPI | 3.7%（前值 3.6%） | 只記錄 |
| 12/16 21:30 | 零售扣除汽車 | ≥ +0.3% 或 ≤ −0.5% | 計分 ±1 |
| 12/17 20:00 | 英國央行 | 升到 4.25%？票數 | 只記錄 |
| 12/17 21:15 | ECB | 升到 2.90%？ | 只記錄 |
| 12/17 21:30 | 初領失業金 | 對共識 ±1 萬 | 計分 ±0.5 |
| 12/18 07:30 | 日本 CPI | 核心 2.6%（前值 2.2%） | 只記錄 |
| 12/18 約 11:00 | 日銀 | 1.50%？下一步怎麼說 | 計分 ±1 |
| 12/18 美股 | 四巫日 | 收盤前的波動 | 只記錄 |
| 12/19 06:30 | 週收回填 | 兩欄落點、1σ、調整驗證 | 回填 |

- 事件當天的讀法等美東 17:00 收盤後再定；盤中只記過程。
- 事件窗口＝四格各自公布前最後一個 30 分快照到公布後 1 小時的變動，加總；日銀用 12/17 美東收盤到 12/18 台北 19:00 第一個快照。

### 盯盤價位

| 資產 | 12/11 收 | 價位 | 意義 |
|---|---|---|---|
| USD/JPY | 161.37 | 162.00／160.00 | 阻力／支撐 |
| USD/JPY | 161.37 | 162.38 | 週 1σ 上緣 |
| ZB | 107.75 | 106.52／108.98 | 週 1σ |
| 30 年殖利率 | 5.26% | 5.50% | 尾部線 |
| ES | 7,084 | 6,840／7,329 | 週 1σ |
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
<summary>原版（12/13）：資料來源與方法</summary>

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
- **限制**：PPI、零售的反應樣本 9 次、方向一致的只有一部分；日銀決議沒有系統的反應紀錄（決議在台北上午，30 分快照從台北 19:00 才開始）。

</details>

> 本文是個人研究與追蹤紀錄，不構成任何投資建議。
{: .prompt-warning }

<script>
(function(){function o(){var h=decodeURIComponent(location.hash.slice(1));if(!h)return;var t=document.getElementById(h);if(!t)return;
var d=t.closest('details');while(d){d.open=true;d=d.parentElement?d.parentElement.closest('details'):null;}t.scrollIntoView();}
window.addEventListener('hashchange',o);document.addEventListener('DOMContentLoaded',o);})();
</script>
