📊 IPL Winning Strategy Analysis
🚀 Project Overview

This project analyzes IPL match and player data to identify key factors that increase the probability of winning matches.

The analysis is performed from an IPL strategist’s perspective, focusing on:

Match strategy (toss & decision)

Venue impact

Player performance

Scoring patterns

🎯 Problem Statement

The objective of this project is to:

Identify which teams perform best at certain venues

Analyze the impact of toss decisions

Determine key performance indicators (KPIs) for winning

Understand player performance patterns

Analyze match scoring trends

👉 Goal: Provide data-driven strategies to improve winning probability

📁 Dataset Used
Files:

matches.csv

deliveries.csv

🔗 Data Relationship:

matches[id] → deliveries[match_id] (One-to-Many)

📌 Key Columns
Matches Table:

id – Match ID

season – Season

venue – Stadium

team1, team2 – Teams

toss_winner, toss_decision

winner

target_runs, target_overs

Deliveries Table:

match_id

inning, over

batter, bowler

batting_team

total_runs, is_wicket

🧹 Data Cleaning

Converted numeric columns to correct types

Fixed target_runs datatype

Filtered innings (1 & 2 only)

Handled null values

Validated relationships

🧮 Calculated Columns
Toss Match Win =
IF(matches[toss_winner] = matches[winner], 1, 0)

Chase Win =
IF(matches[toss_decision] = "field" && matches[winner] = matches[toss_winner], 1, 0)

Bat Win =
IF(matches[toss_decision] = "bat" && matches[winner] = matches[toss_winner], 1, 0)
📐 Measures Created
Matches Table
Total Matches = COUNT(matches[id])

Toss Win % =
DIVIDE(SUM(matches[Toss Match Win]), COUNT(matches[id]))

Chase Win % =
DIVIDE(SUM(matches[Chase Win]), COUNT(matches[id]))

Bat Win % =
DIVIDE(SUM(matches[Bat Win]), COUNT(matches[id]))

Avg Score = AVERAGE(matches[target_runs])

Highest Score = MAX(matches[target_runs])

Matches Won = COUNT(matches[winner])
Deliveries Table
Total Runs = SUM(deliveries[total_runs])

Total Wickets = SUM(deliveries[is_wicket])

Total Balls = COUNT(deliveries[ball])

Avg Runs = AVERAGE(deliveries[total_runs])
📊 Dashboard Overview
🔷 Page 1: IPL Winning Strategy Analysis
KPIs:

Total Matches

Toss Win %

Chase Win %

Average Score

Highest Score

Visualizations:

Wins by Team

Toss Winner vs Match Winner

Bat vs Chase Strategy

Average Score by Venue

Matches Won by Venue

Winning Score Distribution

🔷 Page 2: Player & Match Performance Impact
KPIs:

Total Runs

Total Wickets

Total Balls

Avg Run per Ball

Total Matches

Visualizations:

Top Run Scorers

Top Wicket Takers

Team Scoring Performance

Runs by Over

Wickets by Over

Run Share (1st vs 2nd inning)

🔍 Key Insights

Toss has moderate impact (~50%)

Chasing contributes significantly to wins

Winning score range: 150–180

Certain venues are high scoring

Death overs generate maximum runs

Top players strongly influence results

First innings scores are slightly higher

💡 Strategy Recommendations

Prefer chasing on batting-friendly pitches

Target 160+ runs for competitive advantage

Focus on death over performance

Select consistent high-performing players

Adapt strategy based on venue conditions

🏁 Conclusion

Winning in IPL depends on a combination of:

Toss decision

Venue conditions

Target score range

Player performance

Over-wise strategy

👉 Data-driven decision making can significantly improve match outcomes

🛠️ Tools Used

Power BI

DAX

Data Modeling

👨‍💻 Author

Nitin Agarwal
Team: Data Detectives
