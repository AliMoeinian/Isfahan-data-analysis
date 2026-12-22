<div align="center">

<img src="assets/banner.jpg" alt="Isfahan in Data — Interactive Municipal Dashboard Banner" width="100%" />

# Isfahan in Data · Shahr-e Zendegi

**Interactive Urban Data Analytics Dashboard built on Official Isfahan Municipal Statistical Yearbooks (1387–1404 SH)**

[![Live Dashboard](https://img.shields.io/badge/Live%20Dashboard-GitHub%20Pages-64e3d5?style=for-the-badge&logo=githubpages&logoColor=0d192d)](https://alimoeinian.github.io/Isfahan-data-analysis/)
[![Author](https://img.shields.io/badge/Author-Ali%20Moeinian-ffd06a?style=for-the-badge&logo=github&logoColor=0d192d)](https://github.com/AliMoeinian)
[![Coverage](https://img.shields.io/badge/Data%20Coverage-1387--1404%20SH-13243e?style=for-the-badge)](https://plan.isfahan.ir/statistics)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-a44c28?style=for-the-badge)](./LICENSE)

[Explore the Live Dashboard](https://alimoeinian.github.io/Isfahan-data-analysis/) · [Research Questions](#-research-questions) · [Key Findings](#-key-findings) · [License](#-license)

</div>

---

## Overview

**Isfahan in Data** (*شهر زندگی — Shahr-e Zendegi*) is an interactive, Persian RTL web dashboard prepared for the **Shahr-e Zendegi Urban Management Data Analysis Competition**. It distills official municipal statistical yearbooks published by **Isfahan Municipality (1387–1404 SH)** into clear, explorable, evidence-based visualizations across population, urban services, seasonality, heritage tourism, hotels, and mobility.

The entire application ships as a **self-contained, responsive HTML dashboard** with embedded typography, interactive SVG charts, sensitivity checks, and one-click CSV data exports — optimized for both desktop and mobile devices.

---

## Key Findings

| Metric | Value | Context |
| :--- | :---: | :--- |
| **Population Covered** | **2,076,052** | Across Isfahan's 15 municipal districts (edition 1404) |
| **Urban Trips (1404 Edition)** | **527,227** | Baseline regional trip demand |
| **Priority Districts (Services × Pop.)** | **Regions 7, 8, 10 & 14** | Screened baseline intersection across sensitivity checks |
| **Monthly Seasonality Records** | **1,104** | Multi-year monthly series across urban & tourism indicators |
| **Heritage Visits Change (1398 → 1404)** | **−45.8%** | From 2.58M down to 1.40M visits; top 2 sites hold **63.7%** |
| **Foreign Hotel Share (1398 → 1404)** | **27.6% → 8.9%** | Domestic arrivals indexed to **109.4** (1398 = 100) |

---

## Research Questions

1. **District Services & Population** — How are urban recreation services and population balanced across Isfahan's 15 districts, and which regions consistently emerge as top priorities?
2. **Peak Months & Seasonality** — Which months drive peak demand across public attractions, transport, metro, airports, and hotels?
3. **Historical Heritage Visits** — How has fixed-panel attendance at major heritage sites shifted between 1398 and 1404, and where are the sharpest declines concentrated?
4. **Hotels & Cross-Series Mobility** — How do domestic vs. international hotel arrivals compare against airport, terminal, and heritage visitation indices?

In addition to the four core panels, the dashboard includes dedicated sections for **Sensitivity & Deeper Analysis**, **Supplementary Charts**, and **Data Quality & Official Sources**.

---

## Features

- **Interactive Visualizations** — Dynamic SVG charts with tooltips, series toggles, and dropdown filters.
- **Mobile-Ready Navigation** — Smooth collapsible navigation drawer (لیست کشویی) with backdrop blur, keyboard (Esc) support, and responsive KPI/card layouts for small screens.
- **One-Click CSV Export** — Export the active panel's underlying dataset directly from the browser (UTF-8 with BOM for seamless Excel/Persian compatibility).
- **Zero External Dependencies** — Bundled Vazirmatn font and embedded JSON dataset inside a single standalone index.html.
- **Transparent Methodology** — Explicit discrepancy notes, sensitivity checks, and direct links to official municipal yearbook archives.

---

## Data Source

Official statistical yearbooks published by **Isfahan Municipality** — Deputy of Planning & Strategic Development:
- Archive: [plan.isfahan.ir/statistics](https://plan.isfahan.ir/statistics)

---

## Author

**Ali Moeinian**
- GitHub: [@AliMoeinian](https://github.com/AliMoeinian)
- Project Repository: [Isfahan-data-analysis](https://github.com/AliMoeinian/Isfahan-data-analysis)

---

## License

**Copyright © 2026 Ali Moeinian. All Rights Reserved.**

This repository and its contents are **proprietary**. Copying, modifying, redistributing, republishing, or reusing any part of this project without prior written permission from the author is strictly prohibited. See the full [LICENSE](./LICENSE) file for details.
