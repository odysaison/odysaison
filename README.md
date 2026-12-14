# OdySaison 🧭

**Find where to travel based on real 2021–2025 climate data—not 30-year-old averages.**

🌐 Live site: [odysaison.com](https://odysaison.com)

## Features
- **Real recent climate data (2021–2025):** Copernicus ERA5 & Open-Meteo historical reanalysis aggregated across **24 fortnights/year** for **85+ destinations** (Europe, overseas territories & worldwide).
- **Actionable weather metrics:** median air max (P50), **P90 heatwave peak**, sea surface temperature, and average rainy days.
- **Multimodal transport:** indicative round-trip flight prices by month from French & border airports, plus **low-carbon train alternatives** (duration, direct & night trains).
- **Pre-filled trip toolbox:** dynamic deep links with destination, origin airport, and selected fortnight (stays, flights, activities, car rentals, non-EU eSIMs).

## Tech Stack
- **Frontend:** Astro, Tailwind CSS, TypeScript
- **Data pipeline:** Python (ERA5 / Open-Meteo aggregation)
