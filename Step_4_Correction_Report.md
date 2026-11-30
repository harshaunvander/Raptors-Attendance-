# MGTS 103 — Step 4 Correction and Verification Report
Toronto Raptors home-game attendance | 2024–25

## Independent review
Google Gemini reviewed the initial dashboard. Its original response should be retained separately as evidence. Gemini reported missing data and charts, uncertainty about calculations, chart labeling issues and insufficient limitations.

## Response and correction record
| Review issue | Action and verification |
|---|---|
| Missing dataset | Original HTML already contained 41 rows; verified all attendance values against the workbook. Exported separate CSV for review. |
| Missing opponent chart and histogram | Original HTML contained six embedded chart images, including both charts. Regenerated all six charts from the workbook. |
| Statistical uncertainty | Recomputed total 768,573, mean 18,745.68, median 18,989, range 3,491, population SD 805.26 and sample SD 815.27. |
| Monthly comparison | Corrected review's confusion: October 19,075.67; November 19,436.20; February 18,266.43. |
| Chart scales and labels | Regenerated charts with units, titles and counts; bar charts start at zero. Line chart explicitly notes its 15,000 baseline. |
| Recommendations | Retained evidence-linked recommendations and pilot-testing approach; no causal claims. |
| Limitations | Added capacity uncertainty, opponent and day/month group sizes, star and rivalry effects. |

## Verification and remaining work
Programmatic checks confirmed 41 unique game dates, no missing attendance values, total 768,573, and exact agreement of all 41 HTML attendance values with the workbook. Histogram counts: 2, 3, 16, 20 in successive 1,000-spectator bins from 16,000 to 20,000. The source website was not independently verified. The group confirmed completion of browser rendering and group verification, including inspection of all six charts, comparison of key calculations with Excel, and public website accessibility and functionality. Gemini has not reviewed the revised files yet.

Source: supplied MGTS103_Raptors_Complete_Attendance.xlsx; https://www.basketball-reference.com/teams/TOR/2025_games.html

AI disclosure: Gemini supplied independent review; ChatGPT recalculated statistics, regenerated charts and drafted this correction record in response to the group's Step 4 request.
