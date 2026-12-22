# Data Center Water Benchmarks

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23290085.svg)](https://doi.org/10.5281/zenodo.23290085)

Publicly disclosed data center and AI water figures, each traced to its publisher: water usage effectiveness (WUE) by operator and region, yearly water withdrawal, discharge and consumption by site, and water per AI prompt and per model trained.

- **168 rows**. Rows 166 to 168 (v2026.12.22) add a December 2026 estimate for 1,451 US data centers in 2024 (Han et al., preprint). Rows 105 to 165 (v2026.12.12) add yearly water by data center location from Microsoft (29 locations, year to June 2025) and Meta (20 named data centers, 2025), both with the electricity each location used; yearly totals for Microsoft, Amazon, Equinix and Digital Realty; Meta's 2025 WUE; and OpenAI's measured water per query (July 2026). Rows 87 to 104 add water on record for AI and hyperscale campuses (xAI Colossus, Meta Hyperion, Project Blue, OpenAI and Oracle Stargate Abilene, Microsoft Fairwater) and US totals from Lawrence Berkeley National Laboratory and Texas from HARC. The first 86 come from 10 publishers: Google (water by data center location, 2025: 40 named sites, other sites and the total; fleet WUE 2023 and 2024; Gemini water per prompt, May 2025), Amazon Web Services (global and 17 cloud regions, 2025), Microsoft (global and 3 regions, FY24 and FY25), Equinix and Digital Realty (portfolio WUE, 2025), the European Commission (EU average WUE, 2024), Meta (data center WUE 2020 to 2024 and 2024 water consumption), OpenAI (ChatGPT water per query, 2025), Microsoft (modelled water and energy per typical query, 2026), Mistral AI (life-cycle water per Le Chat response and for Mistral Large 2) and Li et al. (GPT-3 per-response and training estimates).
- **Each value is copied exactly** as the publisher printed it. The only derived values are `consumption_million_litres` on Google's rows (US gallons × 3.785411784). Microsoft and Equinix print litres and Meta prints gallons, and each is left in the unit it was published in.
- **Retrieved 11 October 2026** (rows 72 to 85: 12 October 2026; rows 86 to 104: 22 October 2026; rows 105 to 165: 12 December 2026; rows 166 to 168: 22 December 2026). Every row records its source URL and the table or document it came from.

Interactive versions with calculators: https://greencalculus.com/data/data-center-water-usage/ (data centers) and https://greencalculus.com/data/ai-water-usage/ (water per AI prompt).

## Columns

| Column | Meaning |
|---|---|
| `id` | Row id, stable within a version |
| `publisher` | Who published the figure |
| `metric` | `wue` (litres per kWh of IT energy), `site_volume` (water per year, in the publisher's unit), `per_prompt` (water per AI prompt or response) or `training` (water to train one model) |
| `scope` | `fleet`, `company`, `site`, `other_sites`, `cloud_region`, `geographic_region`, `regulatory_average`; for AI rows `median_prompt`, `average_prompt`, `typical_response`, `estimate` or `model_lifetime` |
| `facility_or_region` | The site, region or population the figure describes |
| `country` | ISO 3166-1 alpha-2 code where the figure is for one country |
| `period` | Calendar or fiscal year |
| `wue_l_per_kwh` | WUE as published (`wue` rows) |
| `withdrawal_million_gal`, `discharge_million_gal`, `consumption_million_gal` | As published (`site_volume` rows); consumption = withdrawal − discharge |
| `consumption_million_litres` | Google rows: derived, consumption × 3.785411784. Microsoft, Meta 2024 and Equinix rows: as published |
| `source_title`, `source_url`, `source_date`, `retrieved` | Where and when the figure was read |
| `notes` | Quotes, definitions and caveats |
| `energy_wh_per_prompt` | Energy per prompt in Wh, where the publisher gives it (`per_prompt` rows) |
| `water_ml_per_prompt` | Water per prompt or response in mL (`per_prompt` rows); OpenAI's 0.000085 US gallons is given as 0.32 |
| `water_million_litres` | Water in million litres (`training` rows) |
| `water_scope` | What the AI water figure counts: on-site cooling only, cooling plus electricity generation, or the full life cycle |
| `value`, `unit` | Value and unit as published (`campus_water` and `national_estimate` rows); a range is written `low-high` |
| `figure_type` | What kind of number it is: `utility_bills`, `operator_projection`, `operator_estimate`, `operator_statement`, `state_registration`, `state_regulator`, `development_proposal`, `operator_report`, `press_report`, `advocacy_group_report`, `model_estimate` |
| `withdrawal_million_litres`, `discharge_million_litres` | As published, for publishers that print litres (Microsoft, Equinix) |
| `electricity_mwh` | Electricity the location used in the same year (Microsoft and Meta `site_volume` rows). Total electricity, not IT energy, so water divided by it is not a WUE |
| `non_potable_pct` | Share of the withdrawal that was not drinking water, where Microsoft prints it |

## Read before comparing

- **US totals count power station water differently (v2026.12.22).** LBNL includes evaporation from hydropower reservoirs; Han et al. leave it out, which explains most of the gap between them. Row water-0168 is their total with it included. Their sample is 1,451 data centers, not all of them.
- **Withdrawn is not consumed (v2026.12.12).** Google and Meta give both by location. Microsoft's location table and Amazon's total are withdrawal only. Compare like with like.
- **Years differ.** Google and Meta report calendar 2025; Microsoft's locations cover July 2024 to June 2025.
- **Meta's WUE wording changed.** Its 2025 index describes WUE as water withdrawn per kWh of IT load, its 2026 report as water consumed. The 2021 to 2024 values are identical in both.
- **WUE definitions differ slightly.** AWS counts water *withdrawn* per kWh of IT load; Microsoft counts water used for humidification and cooling; the EU average counts total water input and excludes sites that report zero water (dry cooling), which pushes it up.
- **Site water is only part of the story.** Power stations use water too. That upstream water is not in the site and company figures; the calculator on the page above adds it from WRI/WSP (2020) grid factors.
- **Litres are not impact.** The same volume matters far more in a water-stressed basin. Check a site's basin in WRI Aqueduct.
- **AI per-prompt figures are not like for like.** They run from 0.002 mL to 45 mL mainly because they count different things: Google's 0.26 mL is on-site cooling water only, Li et al. add the water used to generate the electricity and assume 4 Wh per response, and Mistral's 45 mL is a full life cycle including server manufacturing. OpenAI did not say what its 2025 figure of 0.32 mL covers; its December 2026 study measures on-site water only, with a median of 0.002 mL and a mean of 0.97 mL per query. Compare `water_scope` and `energy_wh_per_prompt` before comparing values.
- **Campus figures are different kinds of number (v2026.10.22.2).** A permit or registration is a ceiling, a projection is a plan, and only bills or reports measure use. Meta's Louisiana campus is registered for about 15 times its projected use. Compare `figure_type` before comparing values.
- **Added (v2026.10.22).** Microsoft's per-query water range (0.0 to 0.067 mL on site, modelled by Microsoft researchers, June 2026) as row water-0086; the upper end is in `water_ml_per_prompt`. Earlier versions missed it.
- **Correction (v2026.10.12.1).** Earlier versions said Meta publishes no data center water figures. That was wrong: Meta's 2025 Environmental Data Index gives annual data center WUE (0.19 L/kWh in 2024) and water withdrawal and consumption by site. Meta's rows are added in this version.

## Licence and citation

The compilation is released under **CC BY 4.0**. The figures are facts published by the organisations named in each row; cite them as well as this dataset.

Cite as: Say, J. (2026). *Data Center Water Benchmarks* (Version 2026.12.22) [Data set]. GreenCalculus. https://doi.org/10.5281/zenodo.23290085

Corrections: open an issue on this repository with the row id and the source.
