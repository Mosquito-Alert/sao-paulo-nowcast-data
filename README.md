# São Paulo mosquito nowcast: data

**Gathering data: do not rely on these estimates yet.**

Daily estimates of the activity of *Aedes* mosquitoes in São Paulo, Brazil, from the weather and a model of the counts of
two smart traps that ran in São Paulo, Santos, Brasília and Rio de Janeiro between 2021 and 2023; no smart trap runs in
the city now, and the estimates have not been checked against other data. This repository holds every estimate
published by the site [labs.mosquitoalert.com/sao-paulo-nowcast](https://labs.mosquitoalert.com/sao-paulo-nowcast/), and is
updated every morning. The site's own code is in
[Mosquito-Alert/sao-paulo-nowcast](https://github.com/Mosquito-Alert/sao-paulo-nowcast). The site is a preview: it is still
being built, and the files below may change.

The estimates adapt the smart-trap model of the article *Nowcasting, Hindcasting, and Forecasting Urban Vector
Mosquitoes for Public Health Decision-Making* (Palmer et al., [preprint](https://doi.org/10.64898/2026.12.19.775505)), developed for Barcelona, to two traps that
each ran a few months in four Brazilian cities: São Paulo (December 2021 to March 2022), Santos (April to October
2022), Brasília (September 2022 to January 2023) and Rio de Janeiro (February to May 2023), places inferred from each
trap's own thermometer. Every morning the model is fitted again to all their hours, every hour counted, night as day,
with each city's hourly ERA5-Land weather record, and run with the weather of São Paulo. It relates the catch to the hour's
temperature and wind, the day's humidity and that of the 30 days before, and the time of day relative to sunrise and
sunset. Its level is that of an average of the traps over their five stays, so that the estimates change from city
to city, and from place to place on the map, with the weather only. No trap stayed a whole year in one city: the
model has no season of its own, and the course of the year comes from the weather alone. Where the weather goes
beyond what the traps saw, it is held at the edge of that range, and the log of runs says on which days. The
estimates end about six days before the day they are published, as the weather record does. The days after that, up
to the day of publication, are given as provisional estimates, made with the weather of ECMWF's operational forecast
model (IFS) adjusted to ERA5-Land (for the day of publication itself, that morning's forecast). Each morning's issue
replaces the provisional days of the day before, and they never enter the series.

## The files

Everything is plain CSV or JSON. Dates are days in Brasília time. In `data/`, values are rounded to four significant
digits; the archive keeps them as published.

| File | What it holds |
|---|---|
| `data/series_citywide.csv` | The estimates of every day as first published, from 1 January 2026: the expected catch of a smart trap (`smart_trap_catch_mean`), with its 90% interval (`_q05`, `_q95`), and the day each was published (`issue_date`). The days before the site's first run were estimated by that run. |
| `data/provisional_citywide.csv` | The provisional days of the newest issue: the days after the last day of the series, up to the day of publication, with the same columns. Replaced every morning. |
| `data/hourly_citywide.csv` | The hourly forecast of the newest issue: the expected catch of a smart trap in each hour of the day of publication and the six days after it, with its 90% interval, from that morning's ECMWF forecast (IFS) adjusted to ERA5-Land. Each row is an hour, given by its start in UTC (`time_utc`) and in Brasília time (`date`, `hour`); `latest.json` gives each day's sunrise, sunset and total. Replaced every morning. |
| `data/series_cells_YYYY.csv` | The squares of the site's map, one file a year: for each day and each of ERA5-Land's weather cells within 40 km of the city centre (`cell`; squares of 0.1°, about 10 km across), the expected catch of a smart trap placed there (`smart_trap_catch_mean`, with its 90% interval, `_q05`, `_q95`), from that cell's weather alone, with the model of the daily estimates, and whether an input of the day went beyond the weather the model was fitted on and was held at the edge of what it has seen (`held`). Computed again every morning for every day, with that morning's model, and not kept in the archive. |
| `data/provisional_cells.csv` | The same for the provisional days of the newest issue. Replaced every morning. |
| `data/geo/cells.geojson` | The squares: each cell's square, cut to the circle of 40 km round the city centre, with the cell's name and grid point (`cell`, `latitude`, `longitude`). On a coast, a square that ERA5-Land counts as sea would take the values of the neighbouring cell nearest to its land, with `sea` true; the circle is inland, so `sea` is false for all. |
| `data/cells.json` | The squares at a glance: how many, the model, the first and last day, the provisional days and the day of the issue. |
| `data/reports_ma.csv` | The circles of the site's map: every report that Mosquito Alert's participation page counts for Brazil within 40 km of the centre of São Paulo (adult mosquitoes, bites and breeding sites), except those their participants deleted: the day, the position rounded to four decimals of a degree (about 10 m), the type of report, an adult's species once Mosquito Alert's experts or its AI with high confidence have identified it, and whether the experts did (`validated`). `data/reports_ma.json` counts them. Updated every day. |
| `data/runs.csv` | One line for each morning's run: when it started, what it did, and its notes. |
| `data/latest.json` | The newest issue at a glance. |
| `archive/as_issued/YYYY/MM/DD/` | Every morning's issue exactly as published, never revised: the new days of the series, the provisional days, the hourly forecast (`hourly_citywide.csv`, and `hourly_days.csv` with each day's sunrise, sunset and total), the run's record (the newest data of each source and the model's summary) and checksums (`SHA256SUMS`). On a morning when the weather record has not advanced, no day enters the series. |

Each day's estimate in the series is kept as it was first published: later data do not revise it. That makes it
possible to check the nowcasts against what happened with exactly what was known each morning.

**Expected catch of a smart trap**: the number of female *Aedes* mosquitoes that a smart trap would catch in a day in São
Paulo, at the average level of the two traps' five stays: a level, not a count of the city's mosquitoes. A smart trap
tells *Aedes* from *Culex*, but not *Aedes aegypti* from *Aedes albopictus*, which both live in Brazil's cities. An hour
counts when the trap sent its test pulses. The series is for the city, with the mean weather of ERA5-Land cells near its
centre. The squares of the map give the same model's estimate with each cell's weather: from square to square it changes
only with the weather, so they show the weather's effect on the expected catch from place to place, not differences in
mosquito populations between places.

## Licence

The files are under the [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
licence (`LICENSE`). The smart-trap counts are those of two Senscape smart traps in Brazil, 2021-2023. The weather
behind the estimates is ERA5-Land, from the Copernicus Climate Change Service (the estimates contain modified
Copernicus Climate Change Service information). The weather of the provisional days and of the hourly forecast is
ECMWF's IFS model (ECMWF, CC BY 4.0), from [Open-Meteo](https://open-meteo.com/) (CC BY 4.0).

## How to cite

Palmer JRB, Eritja R, Sanpera-Calbet I, Montalvo T, Encarnação J, Michaelakis A, Molina I, Bartumeus F.
Nowcasting, Hindcasting, and Forecasting Urban Vector Mosquitoes for Public Health Decision-Making. Preprint, bioRxiv: [doi:10.64898/2026.12.19.775505](https://doi.org/10.64898/2026.12.19.775505).
Code: [doi:10.5281/zenodo.24609858](https://doi.org/10.5281/zenodo.24609858).

## Funding

This project has received funding from the European Research Council (ERC) under the European Union’s Horizon 2020
research and innovation programme (Grant agreement No. 853271), and from the European Union's Horizon Europe
programme (E4Warning, 101086640). The content of this website represents the views of the author only and is his
sole responsibility. The European Commission does not accept any responsibility for the use that may be made of the
information it contains.
