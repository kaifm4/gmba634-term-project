# Which bikeshare systems should a city use as models when planning new docks?

## Who decides what
A city transportation director compares annual trip totals across systems to decide which systems to use as models for new docks.

## Data
- Publisher: U.S. Department of Transportation, Bureau of Transportation Statistics
- Link: https://data.bts.gov/d/cvai-skrf
- Date accessed: Pending student-confirmed download date.
- License or terms: Public Domain U.S. Government, per [publisher terms](https://www.usa.gov/government-works).
- Repo rule: LINK ONLY

## What one row means
One row summarizes trips for a bikeshare system, year, assigned reporting period and trip type.

## What I did in my tool (Excel or Tableau)
The course recipe specifies the setup below. Student execution and results are pending.

- Columns planned: Alternate system name (`sysname_alt`), year (`year`), assigned reporting period (`assigned_month`), trip count (`num_trip`) and trip type (`trip_type`).
- Planned filters: Use assigned months 1 through 12 to exclude overlapping reporting codes. Retain each trip type.
- Planned main pivot: Rows are system names, columns are years and values are summed trip counts.
- Planned check pivot: Same rows and columns, counting nonblank trip-count records.
- Rows after my filters: Pending actual filtered row count.
- Check pivot expected count: Pending the count recorded before viewing the check pivot.
- Check pivot observed count: Pending the check pivot grand total and any mismatch explanation.
- Pivot file: Pending student export at `analysis/bikeshare-system-trips-pivot.csv`.

## What the numbers show
Pending the student-built main pivot with row and column labels.

## My finding
Pending student-written finding.

## What this data cannot show
Pending the student’s specific limitation and why it matters for the decision.

## What I checked
Pending the student’s checks, the course’s per-dataset AI check (D4) and any documented before-and-after correction.

## Number trail
See the [number trail](https://github.com/kaifm4/gmba634-term-project/blob/main/analysis/number-trail.md). Entries are pending the student’s finding and exact pivot references.
