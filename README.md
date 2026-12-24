# Social Media Performance Analytics

**Author:** Aswani Devi V V  
**Internship:** ElevanceSkills | Twitter Analytics Dashboard – Power BI

## Overview
A two-page interactive Power BI report analyzing historical Twitter activity from June to October 2020.

## Tools
Power BI Desktop, Power Query, DAX, Excel.

## Data preparation
Import Tweet.xlsx into Power BI Desktop using Get Data > Excel. In Power Query, inspect column quality, missing values, duplicates and types. Preserve tweet IDs as text; use whole numbers for counts and decimal numbers for rates. Parse the time field, including its UTC offset, and derive Tweet Date. Create a DateTable with month-year, chronological sort key and weekday fields; relate DateTable[Date] to the tweet date. Review excluded records before finalizing.

## KPI snapshot
| Metric | Value |
|---|---:|
| Total tweets | 1,166 |
| Impressions | 911,698 |
| Engagements | 92,244 |
| Engagement rate | 10.12% |
| Likes | 7,883 |
| Replies | 1,127 |
| Retweets | 471 |

## Six analytical tasks
1. **Tweet interaction by content category:** Compare URL, profile and hashtag clicks using a clustered bar chart. Mixed content records 4,540 clicks and 0.76% CTR according to the dashboard notes. Prioritize mixed content for traffic.
2. **Engagement rate by content category:** Mixed content achieves 14.11% versus 2.53% for hashtag content. Test mixed formats and improve hashtag selection.
3. **Media interaction by weekday:** Friday leads with approximately 55K media views and 49K media engagements. Test Friday publishing while monitoring performance across weeks.
4. **Audience interaction:** Likes (7,883) exceed replies (1,127) and retweets (471). Use questions and shareable content to encourage deeper interaction.
5. **Monthly engagement trend:** July 2020 peaks at 64,880 engagements, followed by a sharp decline in August. Investigate posting volume and content mix before attributing causes.
6. **Top 10 weekday tweets:** The leading tweet has 2,704 interactions; the next has 163. Review successful content patterns and verify weekday filtering and ranking by tweet ID.

## How to run
1. Add the original `Tweet.xlsx` and `TweetDashboard.pbix` to this folder.
2. Open the PBIX in Power BI Desktop.
3. If required, update the Excel source in Transform data > Data source settings and refresh.
4. Use Month Year and Content Category slicers; Ctrl+click navigation and reset buttons in Desktop.
5. Review the overall insights alongside the charts.

## Dashboard previews
![01_Content_Analysis](Dashboard_Screenshots/01_Content_Analysis.png)

![02_Audience_Analysis](Dashboard_Screenshots/02_Audience_Analysis.png)

## Files
- `Project_Report.pdf`: methodology and findings
- `Project_Presentation.pptx`: presentation
- `Project_Links.txt`: links to complete before submission
- `Dashboard_Screenshots/`: dashboard previews

## Validation and limitations
The original reported row count was 1,181, while the dashboard shows 1,166 tweets. Reconcile the 15-record difference (errors, duplicates, blank IDs or filters) before submission. Verify content classification against actual tweet text, tooltip fields, weekday filters, ranking, date relationships and all slicer/reset/navigation actions. Static overall insights describe the full dataset, not filtered selections. The PBIX and workbook were not available for independent verification; values are transcribed from screenshots. The report uses historical June–October 2020 data; live publishing does not establish real-time refresh.
