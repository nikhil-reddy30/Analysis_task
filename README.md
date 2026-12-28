# Job Board Application Analysis

Analysis of student job applications, July to September 2026 (made-up data): 1,206 raw rows, 1,200 after cleaning.

## Results
| Question | Answer |
|---|---|
| Most hires per 100 applications | Referral (10.7), not true in every role category |
| Shortlisted: all 4 steps vs fewer | 48.4% vs 9.3% |
| Median reply time: paid vs unpaid | 3 days vs 7 days |
| No reply: paid vs unpaid | 13.1% vs 29.6% |


## Cleaning
- Removed 6 duplicate rows
- Standardised 9 work mode labels
- Marked 15 blank sources as "unknown"

## Run it
    pip install -r requirements.txt
    python analysis.py

## Files
- `analysis.py`: cleaning, analysis and chart
- `note.md`: note to the manager
- `chart.png`: shortlist rate chart
- `job-board-applications.csv`: raw data

## Limitations
- Hire counts by role category are very small.
- The link between completion and shortlisting does not prove cause.
- 74 applicants were shortlisted without finishing all 4 steps; this needs checking.
