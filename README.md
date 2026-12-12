![Call Center Performance Dashboard overview](screenshots/overview.jpg)

# Call Center Performance Dashboard | Power BI

A three-page interactive dashboard analysing 5,000 calls over three months.

## Key findings

- 946 calls went unanswered, nearly 1 in 5
- 89.9% of answered calls were resolved
- Yet only 49.9% of rated calls scored 4 or 5 out of 5
- Air Conditioner had the lowest answer rate (79%) but the highest resolution rate (91.4%)
- Call volume peaked at 1 PM and 11 AM
- Monthly calls fell from 1,772 in January to 1,612 in March

Pages: Overview, Agent Performance (8 agents), and Department & Customer Satisfaction

Tools: Power BI, Power Query, and DAX

A practice project built on public data.

Open `call center.pbip` in Power BI Desktop. Before refreshing, point the `Call-Center-Dataset` query's `Source` step to your local copy of `data/Call-Center-Dataset.csv`.

## Agent Performance

![Agent Performance dashboard page](screenshots/agent-performance.jpg)

Compare eight agents on total and answered calls, answer speed, answer and resolution rates, average talk time, and customer satisfaction. The top-agent card gives a quick reference, while the table and charts make it easy to compare where agents differ.

## Department & Customer Satisfaction

![Department and Customer Satisfaction dashboard page](screenshots/department-csat.jpg)

Compare call volume, answer and resolution rates, and average satisfaction across departments. The charts show the distribution of customer ratings and how average satisfaction varies by hour, department, and month.
