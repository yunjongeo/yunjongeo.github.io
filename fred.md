---
layout: default
title: Yunjong Eo
tab: FRED at a glance
---
Professor of Economics, Korea University

## FRED at a glance

<style>
.fred { display: block; width: 100%; height: 400px; border: 0; background: #ffffff; }
@media (max-width: 720px) { .fred { height: 520px; } }
</style>

<iframe class="fred" src="https://fred.stlouisfed.org/fred-glance-widget.php?series_ids=FEDFUNDS,GS10,GDPC1,UNRATE,PCEPI,CPIAUCSL&amp;transformations=lin,lin,pc1,lin,pc1,pc1" title="FRED at a glance, U.S. economic data from the Federal Reserve Bank of St. Louis"></iframe>

### Natural rate of unemployment

<p><strong id="nrou">4.39</strong>% in <span id="nrou-q">Q4 2026</span>
CBO estimate, <a href="https://fred.stlouisfed.org/series/NROU">Noncyclical Rate of Unemployment</a>, February 2026 release</p>

<script>
/* CBO 자연실업률(FRED NROU, 2026년 2월 27일 갱신). 오늘 날짜의 분기 값을 골라 보여 줍니다.
   CBO가 새 전망을 내면 https://fred.stlouisfed.org/data/NROU 에서 아래 숫자와 위의 발표 시기를 바꾸세요. */
(function () {
  var values = {
    2026: [4.40, 4.40, 4.39, 4.39],
    2027: [4.38, 4.38, 4.37, 4.37],
    2028: [4.36, 4.36, 4.35, 4.35],
    2029: [4.34, 4.33, 4.33, 4.32],
    2030: [4.31, 4.30, 4.30, 4.29]
  };
  var now = new Date(), year = now.getFullYear(), q = Math.floor(now.getMonth() / 3);
  if (!values[year]) return;
  document.getElementById('nrou').textContent = values[year][q].toFixed(2);
  document.getElementById('nrou-q').textContent = 'Q' + (q + 1) + ' ' + year;
})();
</script>
