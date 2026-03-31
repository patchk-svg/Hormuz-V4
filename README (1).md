# Hormuz Disruption ETF Screener v3

Quantitative scoring model for identifying stocks most likely to benefit from the Strait of Hormuz closure (March 2026). Now includes **Infrastructure Destruction Impact** — tracking confirmed facility damage, repair timelines, and permanent capacity loss.

**Live Site:** [View the Screener →](https://yourusername.github.io/hormuz-screener/)

## What It Does

Scores 30 stock candidates across 9 sectors on 6 supply-disruption dimensions:

| Dimension | Default Weight | What It Measures |
|-----------|--------|-----------------|
| Supply Disruption | 25% | % of global supply transiting Hormuz or under force majeure |
| Insulation Advantage | 20% | Operates outside disruption zone, sells into shortage |
| **Destruction Impact** | **20%** | **NEW: Confirmed facility damage creating structural shortage beyond strait reopening** |
| Demand Urgency | 15% | Seasonal/critical demand pressure right now |
| Duration Leverage | 10% | Compounds the longer the strait stays closed |
| Essential Goods Premium | 10% | Must-buy regardless of price |

All weights are adjustable via sliders. Sector filters let you focus on specific themes.

## Infrastructure Damage Database

Tracks 12 confirmed strikes across 6 nations with repair timelines, cost estimates, and beneficiary mapping:

- **Qatar Ras Laffan** — 17% LNG capacity destroyed, 3–5 year repair, $26B rebuild
- **Saudi Ras Tanura** — 550K bpd refinery shut down
- **Saudi SAMREF (Yanbu)** — Red Sea bypass route hit
- **Kuwait refineries** — Mina al-Ahmadi & Mina Abdullah fires (750K bpd combined)
- **UAE Fujairah & Habshan** — Reduced ops, gas shut down
- **Iran South Pars** — 4 gas treatment plants damaged (escalation trigger)
- **Oman Duqm & Salalah** — Bypass ports struck
- **Bahrain Bapco** — Refinery + desalination targeted

## Sectors Covered

- **Energy** — E&Ps, Majors, Refiners, LNG, Services
- **Shipping** — Crude tankers, LNG carriers
- **Defense** — Prime contractors
- **Fertilizer** — Nitrogen, potash
- **Industrial Gas** — Helium/specialty gas distributors
- **Copper** — Miners and ETFs
- **Rare Earth** — Metallization and processing
- **Gold** — Miners, streamers, ETFs (DXY-conditional thesis)
- **Materials** — Aluminum

## Deployment

This is a single `index.html` file — no build step, no dependencies, no server required.

To run locally: open `index.html` in any browser.

Hosted via GitHub Pages.

## Disclaimer

This is a research scoring framework, NOT financial advice. All data is approximate and based on publicly available reporting as of late March 2026. Validate with your own due diligence.

---

*Built by The Wealth Society*
