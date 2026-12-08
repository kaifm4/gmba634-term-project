# Should a sportsbook trader use different opening totals for outdoor games and games under a dome or closed roof?

## Who decides what
A sportsbook trader decides whether roof type should inform the opening over/under line.

## Data
- Publisher: nflverse project
- Link: https://github.com/nflverse/nflverse-data/releases/tag/schedules
- Original download date: Undocumented.
- License or terms: [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) appears in the repository license. The course card reports no separate license statement on the release page.
- Repo rule: LINK ONLY

## What one row means
One row represents one scheduled National Football League game.

## What I did in my tool (Excel or Tableau)
The course recipe defines the following comparison. Execution in Excel or Tableau is undocumented.

- Source columns: Season (`season`), game type (`game_type`), home and away scores (`home_score` and `away_score`), roof type (`roof`) and posted over/under line (`total_line`).
- Recipe filters: Keep seasons from 2015 onward and regular-season games (`REG`). Exclude games with a blank home or away score.
- Recipe main pivot: Rows are roof types, columns are seasons and values are average posted over/under lines.
- Recipe check pivot: Same rows and columns, counting nonblank posted over/under lines.
The submission includes no filtered row count, recorded check totals or pivot export.

## What the numbers show
**Reading the measure.** Separate the posted over/under line from the points scored. Comparing average lines by roof type describes how games were priced; it cannot establish how often scores beat those lines.

No student-built aggregate table is included.

## My finding
No quantitative finding reported.

## What this data cannot show
**Source interpretation.** A roof-category average alone cannot isolate a roof effect from differences in teams, venues or seasons.

## What I checked
The submission contains no record of a student pivot check or D4 review.

## Number trail
See the [number trail](https://github.com/kaifm4/gmba634-term-project/blob/main/analysis/number-trail.md).
