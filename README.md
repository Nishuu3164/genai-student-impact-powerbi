# GenAI Impact on Student Performance & Wellbeing (Power BI)

An interactive two-page Power BI report analyzing **50,000 student records** across academic majors, study habits, institutional AI policies, exam anxiety, and skill retention.

## Dashboard Preview

### Page 1: GenAI Usage, Skill Retention & What-If Simulator
![Page 1 Preview](images/Page1-overview.png)
- **KPI Overview:** Tracks Total Students (50K), Avg GPA Change (+0.20), Avg Weekly GenAI Hours (8.43), and Avg Skill Retention (75.80).
- **Sweet Spot vs. Burnout Quadrant:** Scatter analysis mapping weekly GenAI hours against skill retention segmented by burnout risk level with dynamic reference lines.
- **Interactive What-If Simulator:** Numeric range parameter (`-50%` to `+50%`) modeling how changes in weekly GenAI usage shift projected skill retention across majors.

### Page 2: Academic Progression, Study Balance & Institutional Policy
![Page 2 Preview](images/Page2-progression.png)
- **Policy vs. Burnout Mix:** 100% stacked breakdown comparing burnout risk across *Strict Ban*, *Allowed With Citation*, and *Actively Encouraged* policies.
- **Exam Anxiety & Dependency Matrix:** Conditional-formatted heatmap showing how exam anxiety escalates with perceived AI dependency (1–10) across prompt engineering skill tiers.
- **Academic Cohort Progression:** Pre- vs. post-semester GPA across custom-sorted academic years (*Freshman* through *Graduate*) alongside traditional vs. GenAI study hours by major.

## Technical Implementation
- **Data Modeling & DAX:** Built custom aggregation measures, conditional scenario measures (`Simulated Skill Retention`), and dynamic reference lines.
- **Power Query:** Cleaned categorical labels and implemented a custom sort-order table (`Year_Sort_Order`) to resolve circular dependency constraints and enforce chronological cohort ordering.
- **UX & Visual Design:** Structured a 16:9 two-page layout with cross-filtering slicers (`Year_of_Study`, `Primary_Use_Case`), zero-clutter axis scaling, and color-coded risk indicators.
