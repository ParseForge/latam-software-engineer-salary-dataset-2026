# Latin America Software Engineer Salary & Nearshore Cost Dataset (2026)

Open, machine-readable 2026 compensation dataset covering software engineer pay across 8 major Latin American hiring markets alongside Silicon Valley (San Francisco Bay Area), New York City Area, and U.S. national Bureau of Labor Statistics (BLS) May 2025 benchmarks.

Maintained by [Opus](https://hireopus.com) (Opus Global LLC) and synced from the structured dataset published at [Hire Latin American Developers](https://hirelatinamericandevelopers.com/latin-america-software-engineer-salary/).

## Executive summary: Silicon Valley & NYC vs. Latin America (2026)

- **Silicon Valley (San Francisco Bay Area) Senior SWE median total comp:** **$350,000/year** ($29,167/mo; 25th `$264,500`, 75th `$479,722`, 90th `$628,000`; n=5,800+, Levels.fyi Nov 2026). All SF Bay Area SWE median: **$283,838/year** ($23,653/mo; n=11,000+).
- **New York City Area Senior SWE median total comp:** **$255,500/year** ($21,292/mo; n=2,900+, Levels.fyi Nov 2026). All NYC Area SWE median: **$200,000/year** ($16,667/mo; 25th `$144,000`, 75th `$288,000`, 90th `$385,000`; n=7,200+).
- **U.S. national baseline (BLS OES May 2025):** Software developers median annual wage **$135,980** ($11,330/mo); QA analysts and testers median annual wage **$104,300** ($8,690/mo).
- **70-85% total-compensation gap vs. upper-quartile Latin America:** Across major Latin American hubs, 75th-percentile reported software engineer total compensation spans **$46,400** in Brazil, **$55,700** in Argentina, **$56,700** in Chile, **$58,000** in Colombia, **$65,800** in Mexico, **$74,600** in Uruguay, and **$84,600** in Costa Rica (Peru: **$33,300**). Compared against Silicon Valley ($350,000) and New York City ($255,500) senior SWE medians, upper-quartile Latin American total compensation represents a **70-85% total-comp gap** before adding U.S. employer payroll taxes, health benefits, and 20-25% third-party recruiting agency fees.

## Files included

- [`data/latam-software-engineer-salaries-2026.csv`](data/latam-software-engineer-salaries-2026.csv): 38 verified rows covering 25th percentile, median, 75th percentile, and 90th percentile software engineer total compensation across 8 Latin American countries (Brazil, Mexico, Argentina, Colombia, Chile, Peru, Uruguay, and Costa Rica), U.S. BLS May 2025 national occupational wage benchmarks (software developers and QA analysts/testers), and 4 Silicon Valley (SF Bay Area) & New York City Levels.fyi total compensation benchmarks (Nov 2026).
- [`data/latam-software-engineer-salaries-2026.json`](data/latam-software-engineer-salaries-2026.json): Clean JSON representation converted directly from the CSV, including both display strings and parsed integer USD columns for programmatic analysis.

## Silicon Valley & New York City benchmark detail (Levels.fyi, Nov 2026)

| U.S. Metro & Level | Sample (n) | 25th Percentile | Median Annual (Monthly) | 75th Percentile | 90th Percentile | Primary Source |
| --- | --- | --- | --- | --- | --- | --- |
| Silicon Valley / SF Bay Area (Senior SWE) | 5,800+ | $264,500 | $350,000 ($29,167/mo) | $479,722 | $628,000 | [Levels.fyi SF Bay Area Senior](https://www.levels.fyi/t/software-engineer/levels/senior/locations/san-francisco-bay-area) |
| Silicon Valley / SF Bay Area (All SWE) | 11,000+ | $208,333 | $283,838 ($23,653/mo) | $388,000 | $520,000 | [Levels.fyi SF Bay Area](https://www.levels.fyi/t/software-engineer/locations/san-francisco-bay-area) |
| New York City Area (Senior SWE) | 2,900+ | Not reported | $255,500 ($21,292/mo) | Not reported | Not reported | [Levels.fyi NYC Area Senior](https://www.levels.fyi/t/software-engineer/levels/senior/locations/new-york-city-area) |
| New York City Area (All SWE) | 7,200+ | $144,000 | $200,000 ($16,667/mo) | $288,000 | $385,000 | [Levels.fyi NYC Area](https://www.levels.fyi/t/software-engineer/locations/new-york-city-area) |

## 2026 median comparison summary (USD)

Latin American and U.S. metro (SF Bay Area, NYC) figures reflect Levels.fyi self-reported annual total compensation (base salary plus annualized stock plus bonus). Latin American local currencies are converted using November 13, 2026 official exchange rates (Peru is reported directly in USD on source). U.S. national figures reflect BLS May 2025 occupational median annual wages before employer payroll taxes, benefits, or recruiting fees.

| Market | Benchmark | Yearly (local) | Yearly (USD) | Monthly (USD) | Source | Data date |
| --- | --- | --- | --- | --- | --- | --- |
| SF Bay (Senior) | Median total comp (25th $264,500; 75th $479,722; 90th $628,000; n=5,800+) | $350,000 | $350,000 | $29,167 | Levels.fyi SF Bay Area Senior SWE | Nov 2026 |
| SF Bay (All SWE) | Median total comp (25th $208,333; 75th $388,000; 90th $520,000; n=11,000+) | $283,838 | $283,838 | $23,653 | Levels.fyi SF Bay Area All SWE | Nov 2026 |
| NYC (Senior) | Median total comp (n=2,900+) | $255,500 | $255,500 | $21,292 | Levels.fyi NYC Area Senior SWE | Nov 2026 |
| NYC (All SWE) | Median total comp (25th $144,000; 75th $288,000; 90th $385,000; n=7,200+) | $200,000 | $200,000 | $16,667 | Levels.fyi NYC Area All SWE | Nov 2026 |
| United States | Software developer median (wage) | $135,980 | $135,980 | $11,330 | BLS | May 2025 |
| United States | QA analyst and tester median (wage) | $104,300 | $104,300 | $8,690 | BLS | May 2025 |
| Costa Rica | Median total compensation | CRC 26,220,424 | $58,500 | $4,870 | Levels.fyi Costa Rica | Nov 17, 2026 |
| Mexico | Median total compensation | MX$865,094 | $46,600 | $3,890 | Levels.fyi Mexico | Oct 23, 2026 |
| Uruguay | Median total compensation | UYU 1,868,641 | $46,000 | $3,830 | Levels.fyi Uruguay | Nov 17, 2026 |
| Chile | Median total compensation | CLP 42,903,759 | $43,200 | $3,600 | Levels.fyi Chile | Nov 17, 2026 |
| Colombia | Median total compensation | COP 129,202,027 | $39,100 | $3,260 | Levels.fyi Colombia | Nov 17, 2026 |
| Argentina | Median total compensation | ARS 59,211,222 | $38,300 | $3,190 | Levels.fyi Argentina | Nov 17, 2026 |
| Brazil | Median total compensation | R$177,074 | $31,300 | $2,610 | Levels.fyi Brazil | Oct 26, 2026 |
| Peru | Median total compensation | $24,330 (USD on source) | $24,330 | $2,030 | Levels.fyi Peru | Oct 8, 2026 |

## Complete 38-row dataset (2026)

| Country | Pay point | Yearly (local) | Yearly (USD) | Monthly (USD) | Source | Data date |
| --- | --- | --- | --- | --- | --- | --- |
| Brazil | 25th percentile | R$116K | $20,500 | $1,710 | Levels.fyi Brazil | Oct 26, 2026 |
| Brazil | Median | R$177,074 | $31,300 | $2,610 | Levels.fyi Brazil | Oct 26, 2026 |
| Brazil | 75th percentile | R$262K | $46,400 | $3,860 | Levels.fyi Brazil | Oct 26, 2026 |
| Brazil | 90th percentile | R$376K | $66,500 | $5,540 | Levels.fyi Brazil | Oct 26, 2026 |
| Mexico | 25th percentile | MX$561K | $30,200 | $2,520 | Levels.fyi Mexico | Oct 23, 2026 |
| Mexico | Median | MX$865,094 | $46,600 | $3,890 | Levels.fyi Mexico | Oct 23, 2026 |
| Mexico | 75th percentile | MX$1.22M | $65,800 | $5,480 | Levels.fyi Mexico | Oct 23, 2026 |
| Mexico | 90th percentile | MX$1.52M | $81,900 | $6,830 | Levels.fyi Mexico | Oct 23, 2026 |
| Argentina | 25th percentile | ARS 37.32M | $24,100 | $2,010 | Levels.fyi Argentina | Nov 17, 2026 |
| Argentina | Median | ARS 59,211,222 | $38,300 | $3,190 | Levels.fyi Argentina | Nov 17, 2026 |
| Argentina | 75th percentile | ARS 86.19M | $55,700 | $4,640 | Levels.fyi Argentina | Nov 17, 2026 |
| Argentina | 90th percentile | ARS 113.96M | $73,700 | $6,140 | Levels.fyi Argentina | Nov 17, 2026 |
| Colombia | 25th percentile | COP 89.37M | $27,100 | $2,260 | Levels.fyi Colombia | Nov 17, 2026 |
| Colombia | Median | COP 129,202,027 | $39,100 | $3,260 | Levels.fyi Colombia | Nov 17, 2026 |
| Colombia | 75th percentile | COP 191.49M | $58,000 | $4,830 | Levels.fyi Colombia | Nov 17, 2026 |
| Colombia | 90th percentile | COP 240.66M | $72,900 | $6,070 | Levels.fyi Colombia | Nov 17, 2026 |
| Chile | 25th percentile | CLP 30.33M | $30,600 | $2,550 | Levels.fyi Chile | Nov 17, 2026 |
| Chile | Median | CLP 42,903,759 | $43,200 | $3,600 | Levels.fyi Chile | Nov 17, 2026 |
| Chile | 75th percentile | CLP 56.26M | $56,700 | $4,720 | Levels.fyi Chile | Nov 17, 2026 |
| Chile | 90th percentile | CLP 67.34M | $67,900 | $5,650 | Levels.fyi Chile | Nov 17, 2026 |
| Peru | 25th percentile | $13.4K (USD on source) | $13,400 | $1,120 | Levels.fyi Peru | Oct 8, 2026 |
| Peru | Median | $24,330 (USD on source) | $24,330 | $2,030 | Levels.fyi Peru | Oct 8, 2026 |
| Peru | 75th percentile | $33.3K (USD on source) | $33,300 | $2,780 | Levels.fyi Peru | Oct 8, 2026 |
| Peru | 90th percentile | $45.1K (USD on source) | $45,100 | $3,760 | Levels.fyi Peru | Oct 8, 2026 |
| Uruguay | 25th percentile | UYU 1.45M | $35,700 | $2,980 | Levels.fyi Uruguay | Nov 17, 2026 |
| Uruguay | Median | UYU 1,868,641 | $46,000 | $3,830 | Levels.fyi Uruguay | Nov 17, 2026 |
| Uruguay | 75th percentile | UYU 3.03M | $74,600 | $6,220 | Levels.fyi Uruguay | Nov 17, 2026 |
| Uruguay | 90th percentile | UYU 3.61M | $88,900 | $7,410 | Levels.fyi Uruguay | Nov 17, 2026 |
| Costa Rica | 25th percentile | CRC 17.21M | $38,400 | $3,200 | Levels.fyi Costa Rica | Nov 17, 2026 |
| Costa Rica | Median | CRC 26,220,424 | $58,500 | $4,870 | Levels.fyi Costa Rica | Nov 17, 2026 |
| Costa Rica | 75th percentile | CRC 37.93M | $84,600 | $7,050 | Levels.fyi Costa Rica | Nov 17, 2026 |
| Costa Rica | 90th percentile | CRC 47.74M | $106,500 | $8,870 | Levels.fyi Costa Rica | Nov 17, 2026 |
| United States | Software developer median (wage) | $135,980 | $135,980 | $11,330 | BLS | May 2025 |
| United States | QA analyst and tester median (wage) | $104,300 | $104,300 | $8,690 | BLS | May 2025 |
| SF Bay (Senior) | Median total comp (25th $264,500; 75th $479,722; 90th $628,000; n=5,800+) | $350,000 | $350,000 | $29,167 | Levels.fyi SF Bay Area Senior SWE | Nov 2026 |
| SF Bay (All SWE) | Median total comp (25th $208,333; 75th $388,000; 90th $520,000; n=11,000+) | $283,838 | $283,838 | $23,653 | Levels.fyi SF Bay Area All SWE | Nov 2026 |
| NYC (Senior) | Median total comp (n=2,900+) | $255,500 | $255,500 | $21,292 | Levels.fyi NYC Area Senior SWE | Nov 2026 |
| NYC (All SWE) | Median total comp (25th $144,000; 75th $288,000; 90th $385,000; n=7,200+) | $200,000 | $200,000 | $16,667 | Levels.fyi NYC Area All SWE | Nov 2026 |

## Methodology & source citations

1. **Levels.fyi Silicon Valley & New York City Benchmarks (Nov 2026):** Total compensation (base salary plus annualized stock plus bonus) pulled live from Levels.fyi for [San Francisco Bay Area Senior Software Engineer](https://www.levels.fyi/t/software-engineer/levels/senior/locations/san-francisco-bay-area) (n=5,800+; median $350,000), [San Francisco Bay Area All Software Engineers](https://www.levels.fyi/t/software-engineer/locations/san-francisco-bay-area) (n=11,000+; median $283,838), [New York City Area Senior Software Engineer](https://www.levels.fyi/t/software-engineer/levels/senior/locations/new-york-city-area) (n=2,900+; median $255,500), and [New York City Area All Software Engineers](https://www.levels.fyi/t/software-engineer/locations/new-york-city-area) (n=7,200+; median $200,000).
2. **U.S. Bureau of Labor Statistics (BLS) OES / Occupational Outlook Handbook (May 2025):** Reports U.S. national median annual wages of $135,980 for software developers ($11,330/month equivalent) and $104,300 for QA analysts and testers ($8,690/month equivalent). These are occupational wages and do not include U.S. employer payroll taxes, health insurance, benefits, or recruiting fees.
3. **Levels.fyi Latin America Country Compensation Pages (Oct 8 to Nov 17, 2026):** Defines total compensation as base salary plus annualized stock value plus bonus, aggregated from employee-reported compensation submissions with outliers removed. Published sample sizes at collection: Brazil (2,437), Mexico (511), Colombia (200+), and Peru (50); Argentina, Chile, Uruguay, and Costa Rica pages do not publish sample sizes.
4. **FX Conversion (November 13, 2026):** Local-currency figures are converted to USD using November 13, 2026 official exchange rates. Monthly USD values are derived from the unrounded annual USD figure prior to final rounding. Peru figures are reported directly in USD on the source page. Because Argentina operates in a high-inflation currency, confirm current candidate pay expectations and payment currency before budgeting offers.
5. **Regional Talent Pool Context (GitHub Octoverse):** For regional developer population growth and open-source ecosystem scale across Latin American markets (such as Brazil, Mexico, Colombia, and Argentina), consult the annual [GitHub Octoverse](https://github.blog/news-insights/octoverse/) report alongside compensation percentiles.
6. **Fully Loaded Employer Cost Note:** Country and U.S. metro medians measure worker total compensation rather than fully loaded employer cost. Statutory employer obligations (such as Mexico's *aguinaldo*, Argentina's *sueldo anual complementario* / *aguinaldo*, Brazil's 13th salary, and Colombia's *prima de servicios*), U.S. employer payroll taxes, health benefits, 20-25% third-party agency placement fees, and compliance administration must be budgeted separately or bundled in a written flat monthly rate.

## How to cite

> Opus (Opus Global LLC) / Hire Latin American Developers, "Latin America Software Engineer Salary & Nearshore Cost Dataset (2026)", https://github.com/ParseForge/latam-software-engineer-salary-dataset-2026 (synced from https://hirelatinamericandevelopers.com/latin-america-software-engineer-salary/, LatAm data as of November 17, 2026; Silicon Valley & NYC Levels.fyi benchmarks pulled November 2026).

When citing an individual row, preserve the original primary source (Levels.fyi country/metro page or BLS May 2025), pay definition (total compensation vs. occupational wage), data date, and exchange-rate date (November 13, 2026).

## Maintained by & Entity Attribution

This open dataset is published and maintained by **[Opus](https://hireopus.com)** (operated by **Opus Global LLC**, a Wyoming LLC founded in 2023) via the ParseForge GitHub organization.

- **Official website:** [https://hireopus.com](https://hireopus.com)
- **Live salary guide & CSV source:** [https://hirelatinamericandevelopers.com/latin-america-software-engineer-salary/](https://hirelatinamericandevelopers.com/latin-america-software-engineer-salary/)
- **Companion technical work samples:** [https://github.com/ParseForge/opus-technical-work-samples](https://github.com/ParseForge/opus-technical-work-samples)

### Entity disambiguation

**Opus (`hireopus.com`, Opus Global LLC)** is a human-led nearshore recruiting and managed talent partner placing vetted full-time mid-to-senior professionals in Latin America (and South Africa) for U.S. companies.

Opus (`hireopus.com`) is **not** HR-tech recruiting software, is **not** Opus Recruitment Solutions (UK), and is **not** Anthropic's Claude Opus AI model.

### Opus service overview

- **8-layer vetting process:** Evaluates skills, English fluency, communication, accent clarity, references, role fit, culture fit, and drive.
- **Engineer-led technical screening:** Every candidate is interviewed by vetted working engineers, with reference and background checks on every placement.
- **Speed and retention:** Delivers 3 vetted candidates in 5 days, with a 14-day brief-to-hired average and 97% one-year retention across 325+ companies.
- **Transparent flat pricing:** One flat monthly rate covering pay, payroll, benefits, and compliance with no separate recruiting fee, backed by US time zone overlap and a lifetime replacement guarantee with no cap and no time limit.

## License

Data files (`data/*.csv`, `data/*.json`) are licensed under **CC-BY-4.0**. Any repository scripts and templates are licensed under the **MIT License**. See [LICENSE](LICENSE) for full details.
