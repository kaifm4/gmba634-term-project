# Which bikeshare systems should a city use as models when planning new docks?

## Who decides what
A city transportation director compares annual trip totals across systems to decide which systems to use as models for new docks.

## Data
- Publisher: U.S. Department of Transportation, Bureau of Transportation Statistics
- Link: https://data.bts.gov/d/cvai-skrf
- Original download date: Undocumented.
- License or terms: Public Domain U.S. Government, per [publisher terms](https://www.usa.gov/government-works).
- Repo rule: LINK ONLY

## What one row means
One row summarizes trips for a bikeshare system, year, assigned reporting period and trip type.

## What I did in my tool (Excel or Tableau)
The course recipe defines the following comparison. Execution in Excel or Tableau is undocumented.

- Source columns: Alternate system name (`sysname_alt`), year (`year`), assigned reporting period (`assigned_month`), trip count (`num_trip`) and trip type (`trip_type`).
- Recipe filters: Use assigned months 1 through 12 to exclude overlapping reporting codes. Retain each trip type.
- Recipe main pivot: Rows are system names, columns are years and values are summed trip counts.
- Recipe check pivot: Same rows and columns, counting nonblank trip-count records.
The submission includes no filtered row count, recorded check totals or pivot export.

## What the numbers show
**Reading the measure.** Use the ordinary reporting periods before summing annual trips. The special period codes overlap with months already represented, so including both would count trips twice.

No student-built aggregate table is included.

## My finding
No quantitative finding reported.

## What this data cannot show
**Source interpretation.** System totals can identify cities worth studying. Choosing a dock location requires station-level demand and information about nearby alternatives.

## What I checked
The submission contains no record of a student pivot check or D4 review.

## Number trail
See the [number trail](https://github.com/kaifm4/gmba634-term-project/blob/main/analysis/number-trail.md).
