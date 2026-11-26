# Melbourne Solar Forecast Dashboard

A browser-based solar generation forecast dashboard for residential solar systems in Melbourne, Australia.

The dashboard uses live weather forecast data from Open-Meteo to estimate solar production for a rooftop solar installation in Pascoe Vale, VIC.

---

## Features

- 7-day solar generation forecast
- Hourly generation profile
- Weather-based colour coding
- Supports different solar system sizes
- Supports multiple panel orientations
  - North
  - East-West
  - South
- Uses live forecast weather data
- Runs entirely in the browser
- No server required

---

## Data Source

Weather forecast data is provided by:

- Open-Meteo Forecast API

For more information:

https://open-meteo.com/

---

## Assumptions

The dashboard estimates solar generation using:

```text
Solar Generation (kWh)
=
Solar Irradiance
× System Size
× Orientation Factor
× Performance Ratio
```

Default performance ratio:

```text
82%
```

Orientation factors:

| Orientation | Factor |
|------------|---------:|
| North | 1.00 |
| East-West | 0.92 |
| South | 0.75 |

These values are approximate and intended for residential forecasting rather than engineering design.

---

## Installation

### Option 1: Run Locally

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/melbourne-solar-dashboard.git
```

Open:

```text
index.html
```

in your web browser.

---

### Option 2: Run a Local Web Server

Using Python:

```bash
cd melbourne-solar-dashboard
python -m http.server 8000
```

Browse to:

```text
http://localhost:8000
```

---

## GitHub Pages Deployment

1. Push the repository to GitHub.
2. Open:

```text
Settings
→ Pages
```

3. Under:

```text
Build and deployment
```

select:

```text
Deploy from a branch
```

4. Choose:

```text
Branch: main
Folder: /root
```

5. Save.

Your dashboard will be published at:

```text
https://YOUR_USERNAME.github.io/melbourne-solar-dashboard/
```

---

## Project Structure

```text
/
├── index.html
├── README.md
```

---

## Future Enhancements

Planned improvements include:

- Roof pitch adjustment
- Roof azimuth adjustment
- Battery modelling
- Feed-in tariff calculations
- Export vs self-consumption estimates
- Annual production estimates
- Historical weather comparison
- BOM forecast integration
- Powerwall forecasting
- Electricity cost savings analysis

---

## Disclaimer

This tool provides estimated solar generation only.

Actual production depends on:

- Panel technology
- Inverter efficiency
- Roof pitch
- Roof azimuth
- Soiling
- Shading
- Local weather conditions

Do not use this tool for engineering, financial, or contractual decisions without independent verification.

---

## License

MIT License

Copyright (c) 2026
