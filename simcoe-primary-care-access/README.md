# Primary Care Access in Simcoe County: Travel Time Analysis

Which Simcoe County municipalities have the longest drive to team-based primary care, and where would one new clinic help the most?

This project estimates driving time from every populated neighbourhood (2021 Census dissemination area) in seven Simcoe County municipalities to its nearest team-based primary care site. It then tests the effect of adding one hypothetical clinic in each municipality.

Group capstone project, Business Analytics Postgraduate Certificate, Seneca Polytechnic (2026).

Team: Sinthujah Gunasekaram, Isha, Prarthana, Gulshan, and Justian.

My role: Data sourcing, collection, cleaning, and integration; geospatial and population-weighted travel-time analysis using Python and OpenRouteService; healthcare facility placement and scenario modelling; data visualization; and presentation of findings and strategic recommendations.

**Baseline: driving time to the nearest primary care site**
![Baseline dashboard](tableau/baseline_dashboard.png)

**Impact of adding one clinic in each municipality**
![Scenario dashboard](tableau/scenario_dashboard.png)
## Key findings

| Municipality | Population | Avg. drive to nearest site (min) |
|---|---:|---:|
| Essa | 22,970 | **25.5** |
| Severn | 14,576 | **20.4** |
| Oro-Medonte | 23,017 | 12.9 |
| Innisfil | 43,326 | 8.7 |
| Barrie | 147,829 | 7.6 |
| Bradford West Gwillimbury | 42,880 | 6.1 |
| Orillia | 33,411 | 4.9 |

*Population-weighted average driving time. Region-wide average: 9.5 minutes across 328,009 residents.*

- **Essa has the longest travel times.** Residents drive about 25.5 minutes on average, more than three times Barrie's average.
- **A clinic in Essa would have the largest effect.** It would cut Essa's average from 25.5 to 10.9 minutes (57%) and lower the region-wide average by about 1 minute (11%). About 18,200 residents would save 5 minutes or more.
- **A clinic in Barrie would reach the most people, but saves less time per person.** About 69,300 residents would get a shorter drive, but most would save under 5 minutes.
- **Severn remains underserved.** Its population is spread out, so a single central clinic lowers its average by only 11% (20.4 to 18.2 minutes).

## Approach

1. **Data cleaning** (`01_data_cleaning.ipynb`): Filtered the 2021 Census geographic attribute file (~500,000 dissemination blocks across Canada) to seven Simcoe County municipalities, then aggregated to 497 populated dissemination areas with a representative point for each.
2. **Baseline travel times** (`02_travel_time_analysis.ipynb`): Used the openrouteservice Matrix API to calculate driving times from each dissemination area to 8 existing team-based primary care sites (family health teams, community health centres, nurse practitioner-led clinics). Kept the nearest site and calculated a population-weighted average for each municipality.
3. **Scenario analysis** (`03_scenario_analysis.ipynb`): Placed a hypothetical clinic at each municipality's population-weighted centre and recalculated travel times. Compared regional and local improvement, residents who benefit, and residents saving 5 minutes or more.
4. **Visualization**: Built a Tableau dashboard of baseline access and scenario results (`tableau/`).

## Tools

Python (pandas, NumPy), openrouteservice API, Jupyter, Tableau

## Repository structure

```
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_travel_time_analysis.ipynb
│   └── 03_scenario_analysis.ipynb
├── data/
│   ├── raw/          # source files (see Data sources)
│   ├── processed/    # cleaned dissemination areas
│   └── output/       # travel-time and scenario results
├── tableau/          # Tableau packaged workbook
└── images/           # dashboard screenshots
```

## Data sources

- **Statistics Canada**, 2021 Census Geographic Attribute File (catalogue 92-151-X). Not included because of its size (~300 MB). To rerun notebook 01, download it from Statistics Canada and save it as `data/raw/2021_92-151_X.csv`.
- **Ontario Ministry of Health**, health service locations (`data/raw/healthcare_facilities.csv`).
- **openrouteservice** (© openrouteservice.org | OpenStreetMap contributors), driving times.

## How to run

```bash
pip install -r requirements.txt
```

Notebooks 02 and 03 call the openrouteservice API and ask for a free API key when they run. The key is entered at runtime and never saved in the code. All results are already saved in `data/output/`, so you can review the analysis without running the API calls.

## Limitations

- Driving times only. Transit, walking, and traffic conditions are not modelled.
- Each dissemination area is represented by one point, so travel times within an area vary.
- Measures distance to the nearest site only, not clinic capacity, wait times, or whether a site is accepting patients.
- Hypothetical clinics are placed at the population-weighted centre, not at real available sites.
- Population figures come from the 2021 Census.
