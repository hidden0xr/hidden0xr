# EcoTwin: Real-time Energy Savings Simulator for Smart Cities

**Event:** Geospatial Hackathon, 17 and 18 August 2025  
**Team:** Rayan Filfilan (team lead) and Mohannad Ali Al-Thaqafi  
**Recognition:** Certificate of appreciation from the General Authority for Survey and Geospatial Information (GEOSA), issued 19 August 2025  
**Status:** Hackathon prototype running on mock data. Not deployed, not used by a municipality.

## Problem

Municipalities and developers have few interactive tools for estimating what an energy upgrade will save before they pay for it. Most estimates come from general reports or long studies, not from the building or neighbourhood in front of them.

## What we built

A bilingual (Arabic and English) web prototype that places buildings on an interactive city map and lets a decision maker try energy interventions:

- Thermal insulation, solar panels, green roofs, HVAC upgrades and smart systems, set as a percentage (0 to 100%) or switched on and off.
- For each scenario the engine returns energy saved (kWh), cost in SAR, CO2 reduction, ROI, payback period and lifetime savings.
- A dashboard and analytics view summarise savings across buildings and districts.

**Stack:** Next.js with i18n, Mapbox GL, Node.js.

## How the simulation works

The engine is deterministic: the same inputs always give the same result. It uses stated assumptions:

| Assumption | Value |
| :--- | :--- |
| Electricity cost | 0.18 SAR per kWh |
| Emissions | 0.4 kg CO2 per kWh |
| Intervention lifetime | 5 years |
| Diminishing factor when combining interventions | 0.9 |
| Maximum total saving | 85% |

Core formulas: energy saved = baseline × saving %, cost = area × intensity × unit cost, CO2 = kWh saved × 0.4 / 1000. Tests cover energy, cost, ROI, CO2, payback and edge cases.

### Worked example from the pitch

A full HVAC upgrade on a building using 1,000,000 kWh a year:

- Energy saved: 35% = 350,000 kWh a year, worth 63,000 SAR a year.
- Cost: 10,000 m² × 45 SAR = 450,000 SAR.
- Five-year savings: 315,000 SAR, so ROI is −30% and payback is about 86 months.

The engine shows this upgrade as a loss over its lifetime. Flagging upgrades that do not pay back is part of what the tool is for.

## My role

I led the team and the pitch: problem framing, scope for a two-day event, the simulation assumptions and the presentation in Arabic and English.

## Limits

The numbers come from mock data and the assumptions above. The pitch mentions a 20 to 30% reduction potential; that is a projection, not a measured result.

[Portfolio overview](README.md) · [LinkedIn](https://www.linkedin.com/in/rfilfilan/)
