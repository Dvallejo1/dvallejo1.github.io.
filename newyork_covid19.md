[home](index.html) | [about](about.html) | [resume](resume.html) |
[kilauea](kilauea.html) | [shrimpfarm_organic_dv.md](shrimpfarm_organic_dv.md.html) |
[lake district national park](lake district national park.html) | [newyork_covid19.md](newyork_covid19.md.html)

---

# COVID-19 Disease Outbreak: Analyzing the Geographic Distribution of Cases in New York City

**Tools:** ArcGIS Pro, Spatial Analysis, Choropleth Mapping

**Completed:** [Month Year]

![COVID-19 case distribution map showing differences in reported cases across New York City](https://github.com/user-attachments/assets/5f9f5996-f73b-4123-9be9-ca5c8b05f18f)

*Geographic representation of reported COVID-19 cases across New York City, highlighting variations in case distribution throughout the city.*

## The question

How were COVID-19 cases geographically distributed throughout New York City, and which boroughs and neighborhoods experienced the highest reported case rates? Additionally, how did the distribution of cases vary across different areas of the city?

## Data

- **COVID-19 case data:** Reported COVID-19 cases and associated case-rate information for New York City.
- **Geographic data:** New York City borough and neighborhood boundary data used to establish geographic relationships and visualize case distribution.
- **Source:** Dean Vallejo, 2026, ArcGIS.

## Method

I utilized ArcGIS Pro to analyze the geographic distribution of COVID-19 cases throughout New York City. The process involved importing the COVID-19 dataset and associating the reported case information with corresponding geographic boundaries to facilitate spatial analysis.

I developed a choropleth map using graduated symbology to represent variations in COVID-19 case rates across the city's geographic areas. This classification approach allowed me to distinguish areas with relatively higher and lower reported case rates while identifying spatial patterns in the distribution of the outbreak.

By presenting the data through geographic visualization, I was able to evaluate differences in reported COVID-19 cases across New York City and identify areas that experienced greater concentrations of infections.

## A design choice I made and why

I selected a red-to-yellow color gradient to communicate differences in COVID-19 case rates effectively. The graduated color scheme provides a visual hierarchy that allows readers to quickly distinguish areas with higher reported case rates from those with lower rates. More intense colors emphasize areas of greater concern, making significant geographic patterns easier to identify.

I also incorporated graduated classification to organize the data into meaningful ranges. This improves the map's readability and allows for more effective comparisons between geographic areas without requiring the viewer to interpret individual data values.

## A limitation of this map

A significant limitation of this analysis is that it represents COVID-19 case data from a specific reporting period and does not illustrate how the outbreak evolved over time. Additionally, the map identifies geographic differences in reported cases but does not establish the underlying factors contributing to those differences.

Variables such as population density, socioeconomic conditions, access to diagnostic testing, healthcare availability, and population demographics may have influenced the geographic distribution of reported cases. Furthermore, variations in testing availability and potential underreporting, particularly during the early stages of the pandemic, may have affected the completeness and reliability of the data.

## What I would do differently

To strengthen this analysis, I would incorporate historical COVID-19 datasets covering multiple reporting periods to evaluate how the geographic distribution of cases changed throughout the pandemic. I would also integrate additional demographic and socioeconomic datasets, including population density, healthcare accessibility, and community characteristics.

Combining these datasets would provide a more comprehensive understanding of the geographic disparities associated with COVID-19 and help identify communities that experienced a disproportionate impact from the outbreak.
