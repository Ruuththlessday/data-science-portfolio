# Ruth Tan — Data Science Portfolio

## About Me

I am a postgraduate student in Data Science,
specializing in Marketing Analytics at the
University of Macau. My interests include
exploratory data analysis, data visualization,
and business analytics.

## Technical Skills

- Python and pandas
- Exploratory data analysis
- Data cleaning and preprocessing
- Matplotlib and seaborn
- Statistical analysis
- Machine learning
- GitHub and project documentation


## Featured project: Education, Salary, and Working Hours

**Research question:** How do education levels relate to annual salary and weekly working hours in the supplied dataset?

**Tools and methods:** Python, pandas, matplotlib, seaborn, squarify; category proportions, treemaps, and violin plots.

**Dataset:** 500 observations across five education groups. The violin plots use the 385 observations with age below 65. The data source and salary currency were not specified in the exercise.

### Education levels in the dataset

![Treemap of five education groups](images/education_treemap.png)

The bachelor's-degree-or-higher group accounts for **47.4%** of the dataset.
**Key Finding:** This treemap illustrates the distribution of respondents across different education levels, allowing readers to compare the relative size of each group.

### Salary and working-hour distributions

![Violin plots of annual salary and weekly work hours by education](images/salary_working_hours_violin.png)

Among participants younger than 65, the bachelor's-or-higher group has a median annual salary of **61,000**, compared with **29,000** for the high-school-diploma group. Median weekly hours across education groups range from **37 to 40**.
**Key Finding:** The violin plot compares salary distributions across education levels, highlighting differences in median salaries and the spread of earnings.

### Limitations and next steps

These are descriptive patterns and do not demonstrate causality. The exercise does not document the dataset's source, location, currency, or sampling method. Future work could check representativeness and control for other factors such as age and work experience.

**Project status:** Completed classroom exercise.

**Project code and full README:** [View the project repository](https://github.com/Ruuththlessday/data-science-project)


## Mapping the World's Languages

**Research question:** How do language distribution, word order and recorded endangerment vary by region?

**Methods:** The team integrated Glottolog, WALS and a community mirror of the UNESCO Atlas, then produced maps, grouped summaries and a dashboard.

**Key findings:** Word order was available for 1,375 of 8,304 geocoded records (16.6%). Recorded endangered shares were 56% in South America (373/671) and 13% in Africa (296/2,336).

**Limitations:** Word-order coverage varies, and the endangerment comparison depends on the mirror's coverage.

**Project status:** Completed team coursework.

![fig3 endangerment share](images/fig3_endangerment_share.png)

[Project repository](https://github.com/Ruuththlessday/cisc7204-language-project)

## Assignment 01: King County House Prices

**Research question:** How well do housing features predict sale prices?

**Methods:** The notebook uses exploratory plots, linear regression, polynomial features and Ridge regression.

**Key findings:** The saved notebook reports test R² of 0.648 for Ridge and 0.700 with second-degree polynomial features.

**Limitations:** Scores come from one split of a regional course dataset.

**Project status:** Completed classroom exercise.

![waterfront price](images/waterfront-price.png)

[Project repository](https://github.com/Ruuththlessday/cisc7204-assignment-01)

## Assignment 02: Automobile Sales and Recessions

**Research question:** How do average automobile sales compare across recession and non-recession periods?

**Methods:** The notebook groups sales by period and vehicle type and compares descriptive averages with charts.

**Key findings:** The saved comparison shows lower mean automobile sales in recession periods.

**Limitations:** Descriptive averages from the course data do not establish a causal effect.

**Project status:** Completed classroom exercise.

![sales by recession](images/sales-by-recession.png)

[Project repository](https://github.com/Ruuththlessday/cisc7204-assignment-02)
