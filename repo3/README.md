Olympic Medal Data Analysis

🎯 Objective
The goal of this project is to explore and analyze the Olympic medal dataset to uncover meaningful insights about global performance trends.
The analysis focuses on:
Identifying which countries dominate in terms of total medal count.
Understanding how medal counts have evolved over time.
Studying the distribution of Gold, Silver, and Bronze medals among top nations.

🧰 Tools & Libraries Used
Python
Pandas
Matplotlib
Seaborn

📂 Dataset Information
athlete_events.csv — Contains detailed athlete and event data from the modern Olympic Games.
noc_regions.csv — Maps NOC (National Olympic Committee) codes to their respective countries/regions.
The two datasets were merged using:
df = df.merge(noc, on="NOC", how="left")

📊 Key Analysis Performed
1️⃣ Total Medals by Country
A bar chart was created to highlight the Top 10 countries by total Olympic medals.
Visualization:
sns.barplot(x=country_medals.values, y=country_medals.index, palette="viridis")

2️⃣ Medal Trends Over Time
A line graph compared the yearly medal counts of major countries such as the USA, China, Russia, India, and the UK.
This helped visualize long-term performance trends.

3️⃣ Medal Type Distribution
A stacked bar chart was used to display the Gold, Silver, and Bronze distribution for the top 5 countries.

🔍 Key Insights
🇺🇸 USA remains the most dominant country in Olympic history with the highest medal tally.
🇨🇳 China’s medal count surged dramatically after the early 2000s.
🇮🇳 India has shown steady improvement but still trails behind relative to its population.
🏝️ Smaller nations often perform exceptionally well in niche sports.
🥇 The variation in Gold, Silver, and Bronze distribution reflects intense competition among leading nations.

[Top 10 Countries by Medals]
[Medal Trends Over Time]
[Medal Type Distribution]

💡 Future Enhancements
Add interactive dashboards using Plotly or Power BI
Include athlete-level performance trends
Build country-specific reports or predictive models for future Olympics

🧑‍💻 Author
Suryank Malik
🎓 B.Tech (3rd Year)
💼 AI & Machine Learning Internship – Global Next Consulting India Pvt. Ltd.
📅 Submission Date: Aug 2025

📚 References
Kaggle: Olympic Athlete Events Dataset
Pandas Documentation
Matplotlib Official Site
Seaborn Documentation
