# CEQAnet sample: Class 4 notices for forest and fuels projects

Data: [`ceqanet-class4-sample.csv`](ceqanet-class4-sample.csv) (44 records, compiled Dec 7, 2026).

## Why

At the Dec 4, 2026 retreat the subcommittee asked how Class 4 (Guidelines §15304) is used in
practice for forest and fuels work: how large, with what methods, and with what resource
review. This sample is the evidence for the finder's Class 4 rules and a source of example
projects for the exemption cards.

## How it was built

- CEQAnet's search page could not be used (it is behind a check against automated traffic),
  so records were found through web searches restricted to `ceqanet.lci.ca.gov` and then read
  one at a time.
- 25 records were read from their CEQAnet record pages. 19 were read from the text of the
  filed notice PDF, because only the attachment turned up in search.
- Search terms favoured Nevada and Placer counties, then other Sierra Nevada counties, plus
  Sierra Nevada Conservancy and CAL FIRE as lead agencies.

## Columns worth explaining

- `class4`: `yes`, `partly` (Class 4 for the non-federal part, PRC §4799.05(d)(1) for the
  federal part), or `no` (kept as a comparison record).
- `disturbance_level`: my reading of the methods, using the finder's categories: `hand`,
  `light` (off-road equipment such as masticators and tracked chippers), `heavy` (tractor
  piling, skid trails, dozer line, road grading), `burn` (burning only). It is not a field in
  the notices.
- `resource_checks`: what the notice itself says. A notice is a one-to-three page summary, so
  "none named" does not mean no survey was done.

## Limits

- This is a convenience sample, not a random one. It over-represents the Truckee area, the
  Sierra Nevada Conservancy and CAL FIRE, and it cannot support statements about how common
  anything is statewide.
- A filed notice shows what an agency was willing to sign. It does not show the exemption
  would survive a challenge.
- Four notices are poor scans (Scotts Flat, Martis Peak, TTAD Western Fuel Break, Sawmill).
  Their fields were read from OCR text and should be checked against the PDF before quoting.
- Six records have no exact date; the year or month comes from the file or document number
  and is marked in `notes`.
- Two records are outside the Sierra Nevada (Modoc, San Bernardino) and one is reforestation,
  not fuels. They are flagged in `scope` or `notes`.
