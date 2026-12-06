# 데이터 수집 시제품 결과

생성: 2026-12-06 23:47 UTC · 기준월: 2026-11까지

## US

### 기대 관계 검증

결과: ✅ 27 · 🟡 2 · ⚪ 6

- 기간: 1947-01 ~ 2026-11 · 변화량 기준 상관계수 (금리는 차이, 가격은 로그 변화율)
- `r 1m`: 월간 변화끼리 · `r 12m`: 12개월 변화끼리 (경기 흐름에 가까움, 겹치는 구간이라 표본이 실제보다 적은 효과)
- `최근 관계선`: 앱 관계선 기준(3개월 변화 · 60개월 창 · 순위 상관)의 최신값 · `부호 유지율`: 같은 기준의 롤링 창 중 기대 부호와 같은 비율
- 판정 (`r 12m` 기준): ✅ 부호 일치·|r|≥0.3 · 🟡 부호 일치·약함 · ⚪ 거의 0 (|r|<0.15) · ❌ 반대 부호·|r|≥0.15

- `순위 12m`: 12개월 변화의 순위 상관 (극단값 영향 제거). `r 12m`과 차이가 크면 특정 사건(예: 2020년 코로나)이 결과를 좌우한 것

| A → B | 지연 | 기대 | r 1m | r 12m | 순위 12m | 최근 관계선 | 부호 유지율 | n | 판정 |
|---|---|---|---|---|---|---|---|---|---|
| Fed Funds Rate → 2Y Treasury Yield | 0 | + | +0.57 | +0.85 | +0.83 | +0.44 | 96% | 594 | ✅ |
| Fed Funds Rate → 3M Treasury Bill | 0 | + | +0.80 | +0.97 | +0.97 | +0.92 | 100% | 531 | ✅ |
| 2Y Treasury Yield → 10Y Treasury Yield | 0 | + | +0.87 | +0.89 | +0.86 | +0.88 | 100% | 594 | ✅ |
| 10Y Treasury Yield → 30Y Treasury Yield | 0 | + | +0.96 | +0.97 | +0.96 | +0.94 | 100% | 586 | ✅ |
| Fed Funds Rate → Yield Curve (10Y-2Y) | 0 | − | -0.62 | -0.75 | -0.76 | -0.51 | 99% | 594 | ✅ |
| CPI Inflation (YoY) → Fed Funds Rate | 6 | + | +0.04 | +0.23 | +0.26 | +0.23 | 61% | 856 | 🟡 |
| Core CPI (YoY) → Fed Funds Rate | 6 | + | +0.04 | +0.12 | +0.22 | +0.28 | 65% | 808 | ⚪ |
| Unemployment Rate → Fed Funds Rate | 3 | − | -0.05 | -0.46 | -0.58 | -0.39 | 87% | 856 | ✅ |
| Fed Balance Sheet → 10Y Real Yield (TIPS) | 0 | − | +0.20 | -0.10 | -0.19 | +0.05 | 43% | 275 | ⚪ |
| 10Y Real Yield (TIPS) → 10Y Treasury Yield | 0 | + | +0.78 | +0.80 | +0.76 | +0.94 | 100% | 275 | ✅ |
| 5Y Breakeven Inflation → 10Y Treasury Yield | 0 | + | +0.26 | +0.34 | +0.34 | +0.31 | 100% | 275 | ✅ |
| Industrial Production → Unemployment Rate | 0 | − | -0.61 | -0.77 | -0.69 | -0.21 | 98% | 932 | ✅ |
| Nonfarm Payrolls (change) → Unemployment Rate | 0 | − | -0.90 | -0.88 | -0.78 | -0.32 | 97% | 933 | ✅ |
| Employment-Population Ratio → Unemployment Rate | 0 | − | -0.84 | -0.92 | -0.81 | -0.31 | 99% | 933 | ✅ |
| Unemployment Rate → Wage Growth (YoY) | 6 | − | -0.01 | -0.15 | -0.29 | +0.07 | 37% | 224 | 🟡 |
| Job Openings (JOLTS) → Wage Growth (YoY) | 0 | + | -0.25 | -0.11 | +0.17 | +0.20 | 45% | 224 | ⚪ |
| Unemployment Rate → CPI Inflation (YoY) | 12 | − | +0.12 | -0.04 | -0.19 | +0.13 | 60% | 920 | ⚪ |
| M2 Money Supply → CPI Inflation (YoY) | 12 | + | +0.20 | +0.32 | +0.23 | +0.22 | 83% | 788 | ✅ |
| WTI Crude Oil → CPI Inflation (YoY) | 0 | + | +0.42 | +0.68 | +0.72 | +0.66 | 100% | 524 | ✅ |
| PPI Final Demand (YoY) → CPI Inflation (YoY) | 3 | + | +0.17 | +0.85 | +0.69 | +0.33 | 59% | 175 | ✅ |
| WTI Crude Oil → 5Y Breakeven Inflation | 0 | + | +0.43 | +0.67 | +0.63 | +0.66 | 100% | 275 | ✅ |
| Excess Bond Premium → Industrial Production | 6 | − | -0.09 | -0.50 | -0.47 | -0.07 | 83% | 628 | ✅ |
| Yield Curve (10Y-2Y) → Unemployment Rate | 12 | − | +0.02 | +0.05 | +0.05 | -0.29 | 57% | 580 | ⚪ |
| Copper → Industrial Production | 0 | + | +0.10 | +0.40 | +0.30 | +0.12 | 83% | 790 | ✅ |
| Fed Funds Rate → US Dollar Index (Broad) | 0 | + | -0.18 | +0.04 | +0.16 | +0.07 | 57% | 239 | ⚪ |
| US Dollar Index (Broad) → EUR/USD | 0 | − | -0.82 | -0.86 | -0.83 | -0.91 | 100% | 239 | ✅ |
| US Dollar Index (Broad) → USD/JPY | 0 | + | +0.31 | +0.30 | +0.28 | +0.69 | 100% | 239 | ✅ |
| US Dollar Index (Broad) → Gold | 0 | − | -0.42 | -0.52 | -0.53 | -0.51 | 100% | 239 | ✅ |
| US Dollar Index (Broad) → WTI Crude Oil | 0 | − | -0.42 | -0.65 | -0.54 | +0.19 | 91% | 239 | ✅ |
| US Dollar Index (Broad) → Copper | 0 | − | -0.56 | -0.77 | -0.76 | -0.41 | 100% | 239 | ✅ |
| 10Y Real Yield (TIPS) → Gold | 0 | − | -0.45 | -0.44 | -0.42 | -0.58 | 98% | 275 | ✅ |
| 10Y Real Yield (TIPS) → Bitcoin | 0 | − | -0.06 | -0.31 | -0.23 | -0.22 | 81% | 146 | ✅ |
| Gold → Silver | 0 | + | +0.69 | +0.77 | +0.71 | +0.84 | 99% | 791 | ✅ |
| WTI Crude Oil → Brent Crude Oil | 0 | + | +0.93 | +0.98 | +0.98 | +0.98 | 100% | 527 | ✅ |
| Bitcoin → Ethereum | 0 | + | +0.55 | +0.89 | +0.89 | +0.85 | 100% | 124 | ✅ |

### 목록에 없는 강한 관계 (r 12m 상위 15, 설명 추가 후보)

| A | B | r 12m | n |
|---|---|---|---|
| Nonfarm Payrolls (change) | Employment-Population Ratio | +0.93 | 933 |
| 2Y Treasury Yield | 3M Treasury Bill | +0.90 | 531 |
| 2Y Treasury Yield | 30Y Treasury Yield | +0.80 | 586 |
| Yield Curve (10Y-2Y) | 3M Treasury Bill | -0.77 | 531 |
| PPI Final Demand (YoY) | 5Y Breakeven Inflation | +0.75 | 180 |
| Industrial Production | Job Openings (JOLTS) | +0.72 | 299 |
| 30Y Treasury Yield | 10Y Real Yield (TIPS) | +0.72 | 275 |
| CPI Inflation (YoY) | Core CPI (YoY) | +0.72 | 812 |
| 5Y Breakeven Inflation | Excess Bond Premium | -0.71 | 274 |
| Unemployment Rate | Job Openings (JOLTS) | -0.71 | 297 |
| Industrial Production | Employment-Population Ratio | +0.70 | 932 |
| PPI Final Demand (YoY) | Natural Gas (US) | +0.70 | 180 |
| 5Y Breakeven Inflation | Copper | +0.70 | 275 |
| 2Y Treasury Yield | Yield Curve (10Y-2Y) | -0.68 | 594 |
| Labor Force Participation | Employment-Population Ratio | +0.67 | 933 |

### 데이터 범위

| 지표 | 출처 | 시작 | 끝 | 개월 수 |
|---|---|---|---|---|
| Fed Funds Rate | Federal Reserve Board H.15 | 1954-07 | 2026-11 | 869 |
| US Dollar Index (Broad) | Federal Reserve Board H.10 | 2006-01 | 2026-11 | 251 |
| 10Y Treasury Yield | Federal Reserve Board H.15 | 1953-04 | 2026-11 | 884 |
| 2Y Treasury Yield | Federal Reserve Board H.15 | 1976-06 | 2026-11 | 606 |
| Yield Curve (10Y-2Y) | Calculated | 1976-06 | 2026-11 | 606 |
| CPI Inflation (YoY) | BLS | 1947-01 | 2026-09 | 956 |
| Unemployment Rate | BLS | 1948-01 | 2026-11 | 946 |
| Gold | World Bank Pink Sheet | 1960-01 | 2026-11 | 803 |
| Bitcoin | Kraken | 2013-10 | 2026-11 | 158 |
| Ethereum | Kraken | 2015-08 | 2026-11 | 136 |
| Industrial Production | Federal Reserve Board G.17 | 1947-01 | 2026-10 | 958 |
| Core CPI (YoY) | BLS | 1958-01 | 2026-09 | 824 |
| PPI Final Demand (YoY) | BLS | 2010-11 | 2026-10 | 192 |
| Wage Growth (YoY) | BLS | 2007-03 | 2026-11 | 237 |
| 5Y Breakeven Inflation | Calculated (H.15) | 2003-01 | 2026-11 | 287 |
| Nonfarm Payrolls (change) | BLS | 1947-01 | 2026-11 | 959 |
| Labor Force Participation | BLS | 1948-01 | 2026-11 | 946 |
| Employment-Population Ratio | BLS | 1948-01 | 2026-11 | 946 |
| Job Openings (JOLTS) | BLS | 2000-12 | 2026-10 | 311 |
| 3M Treasury Bill | Federal Reserve Board H.15 | 1981-09 | 2026-11 | 543 |
| 30Y Treasury Yield | Federal Reserve Board H.15 | 1977-02 | 2026-11 | 598 |
| 10Y Real Yield (TIPS) | Federal Reserve Board H.15 | 2003-01 | 2026-11 | 287 |
| Excess Bond Premium | Federal Reserve Board | 1973-01 | 2026-10 | 646 |
| M2 Money Supply | Federal Reserve Board H.6 | 1959-01 | 2026-10 | 814 |
| Fed Balance Sheet | Federal Reserve Board H.4.1 | 2002-12 | 2026-11 | 288 |
| WTI Crude Oil | World Bank Pink Sheet | 1982-01 | 2026-11 | 539 |
| Brent Crude Oil | World Bank Pink Sheet | 1960-01 | 2026-11 | 803 |
| Natural Gas (US) | World Bank Pink Sheet | 1960-01 | 2026-11 | 803 |
| Copper | World Bank Pink Sheet | 1960-01 | 2026-11 | 803 |
| Silver | World Bank Pink Sheet | 1960-01 | 2026-11 | 803 |
| EUR/USD | Federal Reserve Board H.10 | 1999-01 | 2026-11 | 335 |
| USD/JPY | Federal Reserve Board H.10 | 1971-01 | 2026-11 | 671 |

파일 크기: series.json 119KB, edges.json 1071KB, theory.json 87KB

## KR

### 기대 관계 검증

결과: ✅ 8 · 🟡 1 · ⚪ 4 · ❌ 1

- 기간: 1947-01 ~ 2026-11 · 변화량 기준 상관계수 (금리는 차이, 가격은 로그 변화율)
- `r 1m`: 월간 변화끼리 · `r 12m`: 12개월 변화끼리 (경기 흐름에 가까움, 겹치는 구간이라 표본이 실제보다 적은 효과)
- `최근 관계선`: 앱 관계선 기준(3개월 변화 · 60개월 창 · 순위 상관)의 최신값 · `부호 유지율`: 같은 기준의 롤링 창 중 기대 부호와 같은 비율
- 판정 (`r 12m` 기준): ✅ 부호 일치·|r|≥0.3 · 🟡 부호 일치·약함 · ⚪ 거의 0 (|r|<0.15) · ❌ 반대 부호·|r|≥0.15

- `순위 12m`: 12개월 변화의 순위 상관 (극단값 영향 제거). `r 12m`과 차이가 크면 특정 사건(예: 2020년 코로나)이 결과를 좌우한 것

| A → B | 지연 | 기대 | r 1m | r 12m | 순위 12m | 최근 관계선 | 부호 유지율 | n | 판정 |
|---|---|---|---|---|---|---|---|---|---|
| BOK Base Rate → KTB 3Y Yield | 0 | + | +0.26 | +0.53 | +0.55 | +0.40 | 100% | 319 | ✅ |
| KTB 3Y Yield → KTB 10Y Yield | 0 | + | +0.90 | +0.90 | +0.90 | +0.97 | 100% | 302 | ✅ |
| BOK Base Rate → Yield Curve (10Y-3Y) | 0 | − | -0.32 | -0.71 | -0.62 | -0.55 | 100% | 302 | ✅ |
| CPI Inflation (YoY) → BOK Base Rate | 6 | + | +0.02 | +0.14 | +0.18 | +0.50 | 59% | 319 | ⚪ |
| Unemployment Rate → BOK Base Rate | 3 | − | +0.05 | -0.36 | -0.41 | -0.15 | 72% | 315 | ✅ |
| Unemployment Rate → CPI Inflation (YoY) | 12 | − | -0.04 | -0.10 | -0.04 | -0.06 | 50% | 306 | ⚪ |
| Yield Curve (10Y-3Y) → Unemployment Rate | 12 | − | -0.10 | -0.10 | +0.02 | -0.11 | 73% | 289 | ⚪ |
| Fed Funds Rate → BOK Base Rate | 3 | + | +0.25 | +0.65 | +0.53 | +0.49 | 86% | 319 | ✅ |
| 10Y Treasury Yield → KTB 10Y Yield | 0 | + | +0.58 | +0.63 | +0.61 | +0.65 | 100% | 302 | ✅ |
| KR-US Policy Rate Gap → USD/KRW | 0 | − | +0.09 | +0.29 | +0.17 | -0.03 | 43% | 319 | ❌ |
| US Dollar Index (Broad) → USD/KRW | 0 | + | +0.73 | +0.67 | +0.65 | +0.68 | 100% | 239 | ✅ |
| USD/KRW → CPI Inflation (YoY) | 6 | + | -0.07 | -0.12 | -0.16 | +0.01 | 16% | 530 | ⚪ |
| WTI Crude Oil → CPI Inflation (YoY) | 3 | + | +0.09 | +0.29 | +0.30 | +0.30 | 85% | 524 | 🟡 |
| Bitcoin → Ethereum | 0 | + | +0.55 | +0.89 | +0.89 | +0.85 | 100% | 124 | ✅ |

### 목록에 없는 강한 관계 (r 12m 상위 15, 설명 추가 후보)

| A | B | r 12m | n |
|---|---|---|---|
| KR-US Policy Rate Gap | Fed Funds Rate | -0.82 | 319 |
| US Dollar Index (Broad) | WTI Crude Oil | -0.65 | 239 |
| US Dollar Index (Broad) | Bitcoin | -0.61 | 146 |
| USD/KRW | Bitcoin | -0.61 | 146 |
| USD/KRW | Ethereum | -0.60 | 124 |
| Fed Funds Rate | 10Y Treasury Yield | +0.59 | 857 |
| US Dollar Index (Broad) | Ethereum | -0.54 | 124 |
| KTB 3Y Yield | CPI Inflation (YoY) | +0.54 | 367 |
| US Dollar Index (Broad) | Gold | -0.52 | 239 |
| BOK Base Rate | WTI Crude Oil | +0.46 | 319 |
| Yield Curve (10Y-3Y) | Fed Funds Rate | -0.45 | 302 |
| Yield Curve (10Y-3Y) | Bitcoin | +0.43 | 146 |
| KR-US Policy Rate Gap | 10Y Treasury Yield | -0.43 | 319 |
| 10Y Treasury Yield | WTI Crude Oil | +0.41 | 527 |
| USD/KRW | WTI Crude Oil | -0.40 | 527 |

### 데이터 범위

| 지표 | 출처 | 시작 | 끝 | 개월 수 |
|---|---|---|---|---|
| BOK Base Rate | Bank of Korea ECOS | 1999-05 | 2026-11 | 331 |
| USD/KRW | Federal Reserve Board H.10 | 1981-04 | 2026-11 | 548 |
| KTB 10Y Yield | Bank of Korea ECOS | 2000-10 | 2026-11 | 314 |
| KTB 3Y Yield | Bank of Korea ECOS | 1995-05 | 2026-11 | 379 |
| Yield Curve (10Y-3Y) | Calculated | 2000-10 | 2026-11 | 314 |
| CPI Inflation (YoY) | Bank of Korea ECOS | 1966-01 | 2026-11 | 731 |
| Unemployment Rate | Bank of Korea ECOS | 1999-06 | 2026-10 | 329 |
| KR-US Policy Rate Gap | Calculated | 1999-05 | 2026-11 | 331 |
| Fed Funds Rate | Federal Reserve Board H.15 | 1954-07 | 2026-11 | 869 |
| US Dollar Index (Broad) | Federal Reserve Board H.10 | 2006-01 | 2026-11 | 251 |
| 10Y Treasury Yield | Federal Reserve Board H.15 | 1953-04 | 2026-11 | 884 |
| Gold | World Bank Pink Sheet | 1960-01 | 2026-11 | 803 |
| Bitcoin | Kraken | 2013-10 | 2026-11 | 158 |
| Ethereum | Kraken | 2015-08 | 2026-11 | 136 |
| WTI Crude Oil | World Bank Pink Sheet | 1982-01 | 2026-11 | 539 |

파일 크기: series.json 42KB, edges.json 152KB, theory.json 21KB
