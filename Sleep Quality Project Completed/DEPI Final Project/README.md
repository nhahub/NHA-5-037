# Sleep Health Dashboard

DEPI Final Project · Track: Data Analytics (Power BI)

An interactive Power BI dashboard on a 50,000-user sleep dataset. It shows how sleep duration, daily habits and lifestyle relate to sleep quality and next-day fatigue. Results are associations in the data, not proof of cause and effect.

## Team
Abd Elrahman Ahmed (Team Leader) · Toqa Samy · Habiba Hossam · Tarek Mohamed · Jana Walid · Youssef Mohamed

## Repository structure
```
/Project
  Final Project.pbix            Power BI report (10 pages)
  Copy of sleep_data.csv        Raw data (51,500 rows)
  calm_dawn_*.json              Report themes (use calm_dawn_final_theme.json)
/backgrounds_with_titles        Titled page backgrounds (PNG)
/Guides                         Person 2–6 single-table guides (DAX reference)
/Documentation
  Project_Proposal.docx
  Project_Documentation.docx
  Project_Infographic.png / .html
/Presentation
  Sleep_Health_Presentation.pptx   7 slides (slide 1 = intro video)
  Five_More_Minutes_40s.mp4        Intro video (also embedded in the pptx)
README.md
```

## Requirements
- Power BI Desktop (recent version)
- PowerPoint to present the slides (the intro video plays on slide 1 in Slide Show mode)

## How to run the dashboard
1. Open `Project/Final Project.pbix` in Power BI Desktop.
2. If Power BI cannot find the CSV: Home → Transform data → Data source settings → Change Source, and point to `Project/Copy of sleep_data.csv`.
3. Click Refresh, then start from the **Home** page.

## Dashboard pages
Home · Data Overview · Sleep Overview · Sleep Quality · Who Is Affected? · Who Sleeps Worse? · Daily Habits · Next-Day Impact · Key Takeaways · What-If & Data Quality

## How to run the presentation
Open `Presentation/Sleep_Health_Presentation.pptx` in PowerPoint and press F5 from slide 1. The video starts automatically; click it if it does not.

## Data preparation (summary)
51,500 raw rows → 50,000 unique users (duplicates by `user_id` removed). Text labels standardised (e.g. 33 app spellings → 6), placeholders ("?", "-", "missing", "null") turned into blanks, numeric ranges checked. Blanks are ignored in averages.

## Documentation
See `Documentation/Project_Documentation.docx` for planning, requirements, design, implementation, testing and the user manual.
