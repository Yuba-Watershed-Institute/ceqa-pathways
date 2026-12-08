# CEQAnet evidence: how fuels and forest projects are exempted in practice

Compiled December 7, 2026. Two data files sit beside this note:

| File | What it is |
|---|---|
| [`ceqanet-fuels-notices-2022-2026.csv`](ceqanet-fuels-notices-2022-2026.csv) | **Six-county count.** Every fuels or forest notice of exemption found on CEQAnet for Nevada, Placer, Sierra, Yuba, El Dorado and Plumas counties, Jan 3, 2022 to Dec 7, 2026 (303 rows). The figures on the site come from this file. |
| [`ceqanet-class4-sample.csv`](ceqanet-class4-sample.csv) | **Earlier convenience sample.** 44 notices found through web search, wider than six counties, with detail read from the notice PDFs. Kept for the detail; not used for counts. |

## Why

At the Dec 4, 2026 retreat the subcommittee asked how Class 4 (Guidelines §15304) is used in
practice for forest and fuels work: how large, with what methods, and with what resource
review. This is the evidence for the finder's Class 4 rules and a source of example projects.

## The six-county count

### How it was built

1. Chris Friedel exported CEQAnet's advanced-search results as CSV, one county at a time:
   document type "notice of exemption", all dates from 2022 on. Six files, 4,226 rows.
2. Rows were de-duplicated by document link: 3,615 unique notices.
3. 94 notices listing more than ten counties (statewide programs) were set aside.
4. A keyword screen on title, description and reasons (fuel reduction, fuel break,
   mastication, prescribed fire, forest health, vegetation management, defensible space,
   hazard tree, thinning, reforestation and similar) left 375 candidates.
5. Each candidate was read by title, and by description where the title was unclear, and
   put in one category:

| Category | Notices |
|---|---|
| Fuels or forest treatment | 218 (205 projects once repeat filings are removed) |
| Post-fire recovery (salvage, reforestation, hazard trees, debris) | 36 |
| Planning or capacity grant | 41 |
| Restoration that is not fuels work | 8 |
| Unrelated (dropped from the file) | 72 |

### What it shows

Among the 205 fuels or forest treatment projects:

| Exemption cited (a notice can cite several) | Projects |
|---|---|
| Class 4, §15304 | 143 (70%) |
| NEPA-based statutory exemption, PRC §4799.05(d) | 41 |
| Class 1, §15301 | 18 |
| SB 131, PRC §21080.49 | 10 |
| Class 7, §15307 | 5 |
| SERP, PRC §21080.56 | 2 |

Among the 143 Class 4 projects:

- **Scale.** 100 gave an acreage (75 in the acres field, 25 only in the description). 54 were
  50 ac or less, 33 between 50 and 300 ac, 8 between 300 and 1,000 ac, and 5 over 1,000 ac.
  The median is 43 ac. The five largest: Garden Valley Fuels Reduction (up to about 2,300 ac),
  Fire Adapted 50 Phase III (1,950), Eastern Plumas Wildfire Protection (1,536), Northstar
  2024–2029 program (1,514) and Emigrant Gap Demonstration State Forest Fuelbreak (1,157).
- **Burning.** 32 include prescribed or cultural fire; 17 are burn-only, most of them Placer
  County RCD's Prescribed Burning on Private Lands notices.
- **Other methods named.** Hand work 64, chipping 54, mechanical 36, mastication 33, pile
  burning 32, herbicide 14, grazing 5.
- **Resource review.** Only 3 name a survey or records search in the fields CEQAnet exports.

Nevada County: 61 treatment projects, of which 38 cite Class 4, 10 the NEPA-based exemption,
9 SB 131 and 8 Class 1. Nine of the ten SB 131 notices in the whole count are in Nevada County.

Post-fire recovery is a separate pattern: of 32 projects, 16 used an emergency exemption and 8
used Class 4, some of them very large (reforestation of about 9,200 ac; recovery work of
1,100 and 1,200 ac).

### Columns worth explaining

- `category`: assigned by reading, as above. `repeat_filing` marks a later filing for a project
  already in the file (an amendment, or the same notice filed for a second county).
- `exemptions`: parsed from the exemption status and citation fields. `citation_as_filed` keeps
  the first 160 characters of what the agency typed.
- `acres` and `acres_source`: `field` is CEQAnet's acres field; `description` means the figure
  was pulled from the description text and is less certain.
- `methods`, `disturbance_level`, `names_survey_or_records_search`: keyword matches on the
  description and reasons. `disturbance_level` uses the finder's categories (`hand`, `light`,
  `heavy`, `burn only`).

### Limits

- **CEQAnet may miss some 2022–2023 notices.** Before 2024 a local agency could file a
  notice only with its county clerk. Since Jan 1, 2024, SB 69 requires a notice filed with
  the county clerk to be filed with OPR as well (OPR memo, Dec 5, 2023), so gaps should be
  limited to the first two years of the count. This count covers what reached the State
  Clearinghouse.
- **The keyword screen can miss projects** whose title and description use none of the terms.
- **Categories are one reader's judgment** from titles and summaries, not from the full notice.
- **Method and survey figures are floors.** They come from short summary fields; 41 Class 4
  notices name no method at all, and a notice that names no survey may still have had one.
  Some lead agencies keep the review behind the notice off CEQAnet: Truckee Fire, following
  CAL FIRE's procedure, runs cultural-resource and CNDDB checks and records them in an
  Environmental Review Report for Exempt Projects (ERRF) kept at the district office
  (Dillon Sheedy, RPF, Dec 8, 2026).
- **Acreage is what the notice states.** It may be a project area, not the area treated, and
  30% of Class 4 notices give none.
- **A filed notice is not a tested one.** It shows what an agency was willing to sign, not that
  the exemption would survive a challenge.
- The raw exports are not in the repository. They contain agency staff contact details.

## The earlier convenience sample

Built before the exports were available. CEQAnet's search page could not be used (it is behind
a check against automated traffic), so records were found through web searches restricted to
`ceqanet.lci.ca.gov` and read one at a time: 25 from record pages and 19 from the text of the
filed notice PDF. It favours Nevada and Placer counties, the Sierra Nevada Conservancy and
CAL FIRE, and reaches into Butte, Amador, Calaveras, Tuolumne, Mariposa and Fresno counties.

Use it for detail the export lacks, not for counts:

- Five notices cite a Forest Practice §1038 exemption alongside Class 4.
- Five name specific resource review (a CNDDB search, an archaeological survey report, a
  nesting-bird condition).
- `disturbance_level` and `resource_checks` are read from the notice text, not keyword-matched.

Four of its notices are poor scans (Scotts Flat, Martis Peak, TTAD Western Fuel Break, Sawmill);
check them against the PDF before quoting. Six have only an approximate date, marked in `notes`.
