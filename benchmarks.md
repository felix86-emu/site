---
layout: page
title: Benchmarks
permalink: /benchmarks/
description: felix86 26.12 CPU benchmark results on a SpacemiT K3 board, shown as a percentage of native RISC-V speed.
bench_set: cpu2612
bench_history: cpu2608,cpu2611,cpu2610,cpu2612
bench_builds: builds2611
bench_release: felix86 26.12
---

These are the latest CPU benchmark results, for **{{ page.bench_release }}**.

{% include bench/bars-chartjs.html
   set=page.bench_set
   title="felix86 compared with native"
   subtitle="Higher is better, shown as % of native speed"
   headline=page.bench_release
   palette="red"
   compare=false
%}

## Progress over releases

{% include bench/line-history-chartjs.html
   sets=page.bench_history
   subtitle="Higher is better, shown as % of native speed for the 10 benchmarks measured in previous releases"
   palette="red"
%}
