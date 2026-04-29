# Carbon Footprint Tracker 🌍

An interactive web app that estimates your annual CO₂ emissions based on transport, home energy, and diet — and visualises how you compare to global, EU, and UAE averages.

**[Live Demo →](https://your-username.github.io/carbon-footprint-tracker)**

---

## Features

- **Real-time calculations** — sliders update your footprint instantly using real-world emission factors
- **Donut chart breakdown** — see which category contributes most to your footprint
- **Global comparison** — bar chart comparing you to global, EU, and UAE averages
- **Tree offset metric** — calculates how many trees would be needed to absorb your annual emissions
- **Personalised verdict** — colour-coded feedback with targeted tips based on your results

## How It Works

The calculator uses established carbon emission factors:

| Category | Emission Factor |
|---|---|
| Car travel | 0.21 kg CO₂ per km |
| Flights | ~1,800 kg CO₂ per flight |
| Electricity | 0.4 kg CO₂ per kWh |
| Air conditioning | 1.5 kW average draw × grid factor |
| Meat consumption | 3.5 kg CO₂ per meat meal |
| Tree offset | ~21 kg CO₂ absorbed per tree per year |

## Tech Stack

- **HTML5** — structure and layout
- **CSS3** — responsive styling, grid layout, custom slider styling
- **Vanilla JavaScript** — live calculation logic, DOM manipulation
- **[Chart.js](https://www.chartjs.org/)** — donut chart and data visualisation

## Getting Started

No installation needed. Just open `index.html` in any browser.

```bash
git clone https://github.com/your-username/carbon-footprint-tracker.git
cd carbon-footprint-tracker
open index.html
```

Or deploy instantly for free using **GitHub Pages** (see below).

## Deploying to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)` folder
4. Click **Save** — your live URL will appear within a minute

## Project Background

Built as part of a personal initiative to apply programming skills to environmental engineering problems. The project explores how data visualisation can make abstract concepts like carbon emissions tangible and actionable for everyday users.

**Areas for future development:**
- Add renewable energy input (e.g. solar panels owned)
- Include public transport as a lower-emission alternative to car travel
- Store historical footprint data using localStorage to track progress over time
- Add country-specific electricity grid emission factors

## License

MIT — free to use, modify, and share.
