# Ozone and deaths in London, 2002–2006

A worked example for [Fieldwork](https://github.com/fieldwork-app/fieldwork): a daily time series of deaths,
ozone and temperature in London, from a tutorial paper on time-series regression in environmental epidemiology
(Bhaskaran et al. 2013).

Open `fieldwork-project.json.gz` in Fieldwork, or build it step by step from the Manual tab (`manual.json`). It needs
Fieldwork 0.222 or later, where Regression takes a ratio per 10 units, a spline of the date and temperature in groups.

| Workflow | The model |
| --- | --- |
| Do days with more ozone have more deaths? | Deaths on ozone per 10 µg/m³, quasi-Poisson |
| Once season and trend are allowed for? | The same, with a cubic B-spline of the date, 35 degrees of freedom |
| And temperature? | The same, with temperature in ten groups of about equal size |

## What the paper reports, to check against

Death rate ratio per 10 µg/m³ increase in ozone, quasi-Poisson regression:

| Model | Rate ratio (95% CI) |
| --- | --- |
| Unadjusted | 0.991 (0.987–0.994) |
| Adjusted for season and long-term trend (cubic B-spline of time, 35 df) | 1.007 (1.003–1.010) |
| Also adjusted for temperature (deciles) | 1.003 (0.999–1.006) |

Fieldwork gives 0.991 (0.987–0.994), 1.007 (1.003–1.010) and 1.003 (0.999–1.006), each matching statsmodels'
quasi-Poisson GLM on the same file to within 1e-7 on the log scale (`tests/regression-london-ozone.test.mjs` in
Fieldwork).

The sequence shows confounding by season, then by temperature: ozone and deaths both follow the seasons in opposite
directions, so the unadjusted estimate points the wrong way.

## Files

| File | What it holds |
| --- | --- |
| `fieldwork-project.json.gz` | The Fieldwork project: three workflows, built by following `manual.json` |
| `manual.json` | The steps, as the Manual tab shows them |
| `data/londondataset2002_2006.dta` | Stata file as the authors published it: 1,826 days, `date`, `ozone` (µg/m³), `temperature` (°C), `relative_humidity` (%), `numdeaths` |

Fieldwork reads Stata files directly. The file has no missing values.

## What this does not establish

- **Where the series came from.** The paper does not name the sources of the deaths, ozone or weather data.
- **Terms for the data.** The paper states none; see NOTICE.txt for the basis on which the file is shared here.

## Reference

Bhaskaran K, Gasparrini A, Hajat S, Smeeth L, Armstrong B. Time series regression studies in environmental
epidemiology. *International Journal of Epidemiology*. 2013;42(4):1187–1195.
[doi:10.1093/ije/dyt092](https://doi.org/10.1093/ije/dyt092). Open access, CC BY-NC 3.0.
