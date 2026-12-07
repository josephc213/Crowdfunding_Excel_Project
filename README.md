\# Crowdfunding Campaign Analysis in Excel



\## Project Overview



This project analyzes 1,000 crowdfunding campaigns to identify which campaign characteristics were associated with higher success rates. Using Excel, I compared outcomes by funding goal, campaign timing, category, and subcategory. I also examined how backer counts differed between successful and failed campaigns.



\## Data Cleaning and Preparation



\- Converted campaign launch and end dates from Unix timestamps to Excel dates so campaigns could be grouped by month.

\- Split the combined category and subcategory field into two columns using Excel text functions.

\- Calculated \*\*percent funded\*\* by dividing the amount pledged by the funding goal.

\- Calculated \*\*average pledge per backer\*\* for campaigns with at least one backer.

\- Grouped campaigns into funding-goal ranges and excluded campaigns that were still live from the funding-goal comparison.



\## Key Findings



\### Category and Subcategory



Theater had the most successful campaigns by count, with 187 successes out of 344 campaigns, for a success rate of about 54%. Technology (66.7%), photography (61.9%), and publishing (59.7%) all had higher success rates. Comparing rates accounted for differences in how many campaigns each category contained.



Web campaigns succeeded more often than mobile game campaigns both across all countries (71% vs. 31%) and within the U.S. (68% vs. 27%).



\### Campaign Timing



June had the highest success rate at \*\*63.2%\*\*, while July had the most successful campaigns, with \*\*58 out of 94\*\*. August had the lowest success rate at \*\*48.2%\*\*. Differences in the mix of campaign categories and funding goals may partly explain the monthly pattern.



\### Funding Goals



Every campaign in three midrange goal groups succeeded (15,000–19,999, 20,000–24,999, and 30,000–34,999). Among funding-goal groups with more than 200 campaigns each, the \*\*1,000–4,999\*\* range had the highest success rate. Campaigns with goals above \*\*50,000\*\* had the lowest success rate overall.



\### Backer Counts



Successful campaigns had a median of \*\*201 backers\*\*, compared with \*\*114.5\*\* for failed campaigns, a difference of about \*\*87 backers\*\*. A few campaigns attracted unusually large numbers of backers, so the median better represented a typical campaign in each group.



\## Conclusion



Creators can use these results to benchmark their funding goals and backer targets against campaigns in similar categories. The early-summer pattern provides a starting point for launch planning, although campaign mix may influence which months appear strongest.



\## Project Files



\- \[Excel workbook](Crowdfunding\_Data.xlsx)

\- \[Full project report](Crowdfunding%20Report.pdf)

