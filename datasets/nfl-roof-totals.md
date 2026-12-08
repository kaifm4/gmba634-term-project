# Should a sportsbook trader use different opening totals for outdoor games and games under a dome or closed roof?

## Who decides what
A sportsbook trader decides whether roof type should inform the opening over/under line.

## Data
- Publisher: nflverse project
- Link: https://github.com/nflverse/nflverse-data/releases/tag/schedules
- Date accessed: Pending student-confirmed download date.
- License or terms: [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) appears in the repository license. The course card reports no separate license statement on the release page.
- Repo rule: LINK ONLY

## What one row means
One row represents one scheduled National Football League game.

## What I did in my tool (Excel or Tableau)
The course recipe specifies the setup below. Student execution and results are pending.

- Columns planned: Season (`season`), game type (`game_type`), home and away scores (`home_score` and `away_score`), roof type (`roof`) and posted over/under line (`total_line`).
- Planned filters: Keep seasons from 2015 onward and regular-season games (`REG`). Exclude games with a blank home or away score.
- Planned main pivot: Rows are roof types, columns are seasons and values are average posted over/under lines.
- Planned check pivot: Same rows and columns, counting nonblank posted over/under lines.
- Rows after my filters: Pending actual filtered row count.
- Check pivot expected count: Pending the count recorded before viewing the check pivot.
- Check pivot observed count: Pending the check pivot grand total and any mismatch explanation.
- Pivot file: Pending student export at `analysis/nfl-roof-totals-pivot.csv`.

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
