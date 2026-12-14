# Trainuck timetables

The rail timetables the Trainuck app downloads for its cities other than Edmonton, rebuilt every Sunday
from each city's GTFS feed by a GitHub Action in the Trainuck project. Please don't edit these files
by hand: the next run replaces them.

- `index.json`: each city's build time, the dates it covers, its lines, trips and size. The app reads this
  first and downloads only the cities newer than the ones on the phone.
- `cities/<city>.json`: a city's timetable, in the format of Edmonton LRT Live's `lrt.json`.
- `feeds-seen.json`: the ETag, date and size of each feed every city was last built from.

| City | Dates | Trips | Built |
|---|---|---|---|
| Calgary | 2026-11-30 – 2027-03-14 | 4,111 | 2026-12-06 |
| Montréal | 2026-10-26 – 2027-03-21 | 17,071 | 2026-12-14 |
| Ottawa | 2026-12-11 – 2027-01-23 | 4,965 | 2026-12-14 |
| Toronto | 2026-12-14 – 2026-12-19 | 20,554 | 2026-12-14 |
| Metro Vancouver | 2026-09-07 – 2027-01-03 | 5,442 | 2026-12-14 |
| Waterloo Region | 2026-07-05 – 2028-07-03 | 939 | 2026-12-06 |

## Data and licences

The timetables are derived from open data:

| City | Feed | Licence |
|---|---|---|
| Calgary | Calgary Transit, data.calgary.ca (npk7-z3bj) | Open Government Licence – City of Calgary |
| Ottawa | OC Transpo GTFS, VIA Rail | OC Transpo open data terms, VIA Rail open data terms |
| Waterloo Region | GRT ION light rail feed, GO Transit (Metrolinx), VIA Rail, Waterloo Central Railway's Christmas trains (from its booking calendar) | Region of Waterloo open data licence, Metrolinx open data terms, VIA Rail open data terms |
| Toronto | TTC, GO Transit and UP Express (Metrolinx), VIA Rail, Amtrak | City of Toronto Open Data Licence, Metrolinx open data terms, VIA Rail open data terms, Amtrak published GTFS |
| Vancouver | TransLink, VIA Rail, Amtrak | TransLink open data terms, VIA Rail open data terms, Amtrak published GTFS |
| Montréal | STM, REM, exo (trains), VIA Rail, Amtrak | STM open data terms, REM open data terms, CC BY 4.0 (exo), VIA Rail open data terms, Amtrak published GTFS |

Local track geometry © OpenStreetMap contributors (ODbL). VIA track corrections contain information
licensed under the [Open Government Licence – Canada](https://open.canada.ca/en/open-government-licence-canada).

Trainuck is a personal project, not made by or connected with any of these agencies. For service
changes and alerts, check the agency.
