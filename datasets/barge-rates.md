# Which river location should a grain shipper book barges from next season?

## Who decides what
A grain shipper decides which river location to book barges from for next season.

## Data
- Publisher: U.S. Department of Transportation, Bureau of Transportation Statistics
- Link: https://data.bts.gov/d/y5ut-ibwt
- Original download date: Undocumented.
- License or terms: Public Domain U.S. Government, per [publisher terms](https://www.usa.gov/government-works).
- Repo rule: LINK ONLY

## What one row means
One row is a weekly downbound grain barge rate observation for one river location, in dollars per ton when a rate is available.

## What I did in my tool (Excel or Tableau)
The course recipe defines the following comparison. Execution in Excel or Tableau is undocumented.

- Source columns: River location (`measure1`), year (`year`), weekly rate (`value1`), rate units (`units`) and record identifier (`id`).
- Recipe filters: Use the downbound grain barge rates extract. Keep blank rates as blanks. The recipe specifies no additional pivot filters.
- Recipe main pivot: Rows are river locations, columns are years and values are average weekly rates.
- Recipe check pivot: Same rows and columns, counting record identifiers.
The submission includes no filtered row count, recorded check totals or pivot export.

## What the numbers show
**Reading the measure.** Compare average dollars per ton at each river location over the same full years. Leave missing weekly quotes blank: entering zero would pull the average down.

No student-built aggregate table is included.

## My finding
No quantitative finding reported.

## What this data cannot show
**Source interpretation.** A location average can guide a request for quotes. A shipper still needs a quote for its own loading week and shipment.

## What I checked
The submission contains no record of a student pivot check or D4 review.

## Number trail
See the [number trail](https://github.com/kaifm4/gmba634-term-project/blob/main/analysis/number-trail.md).
