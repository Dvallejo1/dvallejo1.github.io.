[home](index.html) | [about](about.html) | [resume](resume.html) |
[kilauea](kilauea.html) | [shrimpfarm_organic_dv.md](shrimpfarm_organic_dv.md.html) |
[lake district national park](lake district national park.html) | [newyork_covid19.md](newyork_covid19.md.html)

---

# Site a Sustainable Shrimp Farm: Finding Suitable Locations with GIS

**Tools:** ArcGIS Pro, Reclassify, Raster Calculator, Spatial Analyst

**Completed:** [September 2026]

Final suitability map showing the five proposed sustainable shrimp farm locations in the Gulf of Nicoya, Costa Rica <img width="1650" height="1275" alt="ShrimpFarm_Organic Shrimp" src="https://github.com/user-attachments/assets/7dd02bd0-5a0c-487d-819d-abddb825a120" />

*Final suitability map identifying five potential locations for sustainable shrimp farms in the Gulf of Nicoya, Costa Rica.*

## The question

Where are the best locations to develop sustainable organic shrimp farms in the Gulf of Nicoya, Costa Rica, while avoiding environmentally sensitive areas such as mangrove forests?

## Data

- **Land cover:** Land_Cover raster showing different land types, including rangeland, crops, trees, water, and mangroves.
- **Elevation and terrain:** Slope raster used to identify areas with relatively flat ground.
- **Water access:** Distance rasters measuring proximity to the Gulf of Nicoya and nearby rivers.
- **Road access:** Distance raster measuring proximity to existing roads.
- **Study area:** Gulf of Nicoya, Costa Rica.

## Method

I used ArcGIS Pro to evaluate potential locations for sustainable shrimp farms throughout the Gulf of Nicoya. I started by examining five geographic criteria: distance to salt water, distance to rivers, distance to roads, land cover, and slope.

Using the Reclassify tool, I assigned each criterion a suitability score ranging from 1 to 10, with 10 representing the most suitable conditions. I then used Raster Calculator to combine the five criteria into a weighted suitability model. Access to salt water received the highest weight, followed by river access, slope, land cover, and road access.

The final suitability model was used with the Locate Regions tool to identify five potential farm locations, covering a combined area of 3,000 hectares, with at least five kilometers separating each location.

## A design choice I made and why

I gave the greatest weight to proximity to salt water because shrimp farms require access to salt water to fill their ponds. I also considered access to freshwater rivers, nearby roads, suitable land cover, and relatively flat terrain. Another important decision was excluding mangrove forests and built-up areas from the analysis entirely by assigning them a NODATA value.

This approach helped prioritize locations that could support shrimp farming while reducing the potential environmental impact on sensitive coastal ecosystems.

## A limitation of this map

The suitability model is based on five geographic criteria, but there are other factors that could affect whether a location is actually appropriate for a shrimp farm. For example, the analysis does not fully evaluate soil conditions, water quality, land ownership, construction costs, or potential environmental impacts. Although the model identifies promising locations, additional field research and environmental assessments would be necessary before development.

## What I would do differently

If I were to improve this project, I would incorporate additional environmental and economic data, including soil composition, water quality, and existing land-use restrictions. I would also evaluate potential impacts on nearby communities and coastal ecosystems. This would provide a more complete understanding of whether the proposed locations are not only geographically suitable but also environmentally and economically sustainable.
