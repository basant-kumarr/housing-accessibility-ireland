# Housing Accessibility in Ireland: a client project for Age Friendly Ireland

<p align="center">
  <img src="docs/images/hero.webp" width="100%" alt="Housing Accessibility: client consultancy for Age Friendly Ireland. Households affected projected from 16.94 percent in 2022 to 22.35 percent in 2050, and 349,155 people who reported the difficulty in Census 2022. Artwork from the portfolio: an older couple on a bench by a river, beside signs for health services, public transport, accessible cities and community inclusion.">
</p>

**How many Irish households will include someone with difficulty walking, climbing stairs, reaching, lifting or carrying, and what should national policy do about it?**

MSc Business Analytics consultancy project, Maynooth University · CSO Census 2022 · population projections to 2050 · international policy benchmarking

[**Case study**](https://basant-kumar.netlify.app/age-friendly-ireland.html) · [Dashboard source](https://github.com/basant-kumarr/ireland-stair-accessibility-dashboard) · [Portfolio](https://basant-kumar.netlify.app/)


---

## Client

**Age Friendly Ireland** works with every Irish local authority to make communities more inclusive for older people, including housing, universal design and services that help people age independently.

## The problem

Homes built around stairs become harder to live in as residents lose mobility. Age Friendly Ireland needed a defensible, data-driven estimate of the share of Irish households with someone who has difficulty with basic physical activities, including climbing stairs, today and in future decades, to inform housing policy, universal design standards and adaptation planning.

## Objective

- Estimate the share of households with at least one member reporting CSO Census question Q15(c) difficulty: walking, climbing stairs, reaching, lifting or carrying.
- Project that share to 2030, 2040 and 2050.
- Benchmark Ireland's housing-adaptation policy internationally and recommend changes.

## My contribution

Four-person team (Basant Kumar, Abhijit Kumar, Pallavi Kethi Reddy, Shanjai Chinnamma Reddy).

**My part**

- **Comparative evidence base:** structured the evidence from global studies, through the EU context (Eurostat and EU policy reports) and three comparator countries, Australia, Sweden and Denmark, to Ireland.
- **Definitions:** identified where the Census Q15(c) question and Eurostat measures differ, and aligned them so the countries were compared on a consistent basis, presenting results as comparable scenarios rather than forced exact matches.
- **Individual consulting report** for the engagement (module MI6274).
- **[The Rising Step](https://github.com/basant-kumarr/ireland-stair-accessibility-dashboard):** published the public dashboard of the team's results, with method and limitations sections.

**Team work:** problem framing, data preparation and the projection model; the literature review; a separate Power BI dashboard; the five recommendations and the executive presentation to the client.

Case study: [basant-kumar.netlify.app/age-friendly-ireland.html](https://basant-kumar.netlify.app/age-friendly-ireland.html)

## How it works

<p align="center">
  <img src="docs/images/workflow.webp" width="100%" alt="Workflow diagram. CSO Census 2022 F4006 prevalence and CSO PEC19 Method M2 projections feed a prevalence-times-projection model, which gives people affected and then household share. International benchmarking leads to five recommendations and an executive presentation to the client.">
</p>

1. **Prevalence.** Q15(c) rates by sex and age band (0–3, 4–64, 65+) from Census 2022 (CSO statistic F4006).
2. **Projection.** The 2022 rates are held constant and applied to official CSO population projections (PEC19, Method M2) for 2030, 2040 and 2050.
3. **Households.** Person-level estimates are converted to the share of households affected, using the 2022 household-size distribution.

**Why this method.** Ireland's Q15(c) wording is too recent to support a reliable time series for ARIMA or ETS models. Dynamic microsimulation would need individual-level transition data that does not yet exist for this Census question. Prevalence × projection uses only published CSO data and can be checked line by line.

## Results

<p align="center">
  <img src="docs/images/projection.webp" width="100%" alt="Two bar charts. Share of Irish households with an affected member, the team's modelled estimate: 16.94 percent in 2022, then projected 18.20 percent in 2030, 20.16 percent in 2040 and 22.35 percent in 2050. People with Q15(c) difficulty in Census 2022 by age band: 2,166 aged 0 to 3, 160,249 aged 4 to 64 and 186,740 aged 65 and over, 349,155 in total.">
</p>

| Year | Households with an affected member |
|---|---|
| 2022 (modelled from the Census count of 349,155 people) | 16.94% |
| 2030 (projected) | 18.20% |
| 2040 (projected) | 20.16% |
| 2050 (projected) | 22.35% |

Projected counts of people for 2030 to 2050 are held back until they are reconciled with the original coursework data.

- By 2050, more than **one in five** Irish households are projected to include someone with difficulty in basic physical activities such as walking or climbing stairs.
- Adults aged **65 and over** account for almost all of the projected growth.
- Older women report higher prevalence than older men in every age band.
- The team's client summary also estimated **more than 100,000 additional affected households** by 2050 if policy does not change.

### The Rising Step dashboard

<p align="center">
  <img src="docs/images/dashboard.webp" width="100%" alt="Screenshot of The Rising Step dashboard. Headline: by 2050, more than one in five Irish households are projected to include someone with difficulty in basic physical activities such as walking or climbing stairs. Key figures: 22.35 percent of households by 2050, 349,155 people in Census 2022, and 16.94 percent of households in 2022 (modelled), with a bar chart rising from 16.94 percent in 2022 to 22.35 percent in 2050.">
</p>

## International policy benchmarking

| Country | Policy model | Key feature |
|---|---|---|
| Ireland | Minimum standards | Part M and Part K building regulations; means-tested adaptation grants |
| Australia | Prevention first | Livable Housing Design Standards mandatory since 2023 |
| Sweden | Rights based | Housing Adaptation Act: a legal right to adaptations |
| Denmark | Community driven | Municipal duty to provide accessible housing |

**Gap identified:** Ireland relies on minimum building standards and reactive grants. It has no universal design law, no guaranteed right to adaptations and no integrated retrofit policy.

## Recommendations delivered to the client

1. Build universal design into new building regulations, moving from reactive to preventive.
2. Establish a legal right to housing adaptations, modelled on Sweden's Housing Adaptation Act.
3. Include accessibility in Ireland's National Retrofit Plan alongside energy efficiency.
4. Improve CSO household-level data on caregiving and housing modification needs.
5. Adopt community-led local delivery of adaptation support, following Denmark.

## Technology and data

| Item | Role in the project |
|---|---|
| CSO Census 2022, statistic F4006 | Q15(c) prevalence by age band and sex |
| CSO PEC19, Method M2 | Official population projections to 2050 |
| Prevalence × projection model | Turns 2022 rates and future populations into people and household estimates |
| HTML, CSS, JavaScript, inline SVG | The dashboard: hand-built charts, no chart library, no build step |
| WHO, Eurostat, ABS, SCB, UNECE sources | International policy benchmarking |

## Limitations

- Prevalence by age and sex is held at 2022 levels; medical and assistive-technology changes are not modelled.
- Migration-related shifts in prevalence are not modelled.
- Household composition is fixed at the 2022 distribution.
- No county-level breakdown, because CSO prevalence data is not published at that resolution.
- These are scenario projections, not certain outcomes.
- Census question Q15(c) covers walking, climbing stairs, reaching, lifting or carrying; there is no stairs-only Census measure, so every figure is broader than stairs alone.
- Household shares are modelled: each person is treated as equally likely to be affected, with a fixed household-size mix.
- The 2022 rate uses the projection series' 2022 population (5,183,966) rather than the Census count (5,149,139), a difference of about 0.1 percentage points on the 2022 household share.

## Repository contents

| Path | Contents |
|---|---|
| `README.md` | This project write-up |
| `docs/images/` | Figures used above; the projection chart is drawn from the dashboard's data |

The dashboard's source code lives in [ireland-stair-accessibility-dashboard](https://github.com/basant-kumarr/ireland-stair-accessibility-dashboard).

---

**Basant Kumar** · MSc Business Analytics, Maynooth University · [Portfolio](https://basant-kumar.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/basantsingh-/) · [GitHub](https://github.com/basant-kumarr)
