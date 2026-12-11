[home](index.html) | [about](about.html) | [resume](resume.html) |
[kilauea](kilauea.html) | [shrimpfarm_organic_dv.md](shrimpfarm_organic_dv.md.html) |
[lake district national park](lake district national park.html) | [newyork_covid19.md](newyork_covid19.md.html)
# Kilauea 2018 Eruption: Seeing Through Smoke with Landsat Imagery

**Tools:** ArcGIS Online Map Viewer, ArcGIS StoryMaps
**Completed:** [Ocotber 2026]

Short-wave infrared Landsat 8 image from August 2, 2018 showing the Kilauea eruption extent outlined in red, with active lava glowing red beneath smoke and clouds<img width="1650" height="1275" alt="kilauea eruption event 2018_dv md" src="https://github.com/user-attachments/assets/4cd3b92f-7c27-4e09-81e1-9ded0f9726a8" />

*Interactive version, live as of [October 2026]: [public StoryMap link]*

## The question
How can satellite imagery show what happened during the 2018 Kilauea
eruption, especially when thick smoke hides the lava from a normal
photograph-style view?

## Data
- **Imagery:** Landsat 8, courtesy of the U.S. Geological Survey, with scenes from March 27, July 17, and August 2, 2018, and February 26, 2019.
- **Eruption boundary:** Kilauea 2018 Lava Flow Extents, courtesy of Esri (Learn ArcGIS).

## Method
I added four Landsat 8 scenes and the lava flow boundary to a web map in
ArcGIS Online. I displayed the March 2018 and February 2019 scenes as natural
color (bands 4, 3, 2), and the July and August 2018 scenes as short-wave
infrared (bands 7, 5, 4) to see through smoke. I adjusted brightness and
contrast for each date, saved a bookmark of the eruption extent, and shared
the map publicly. I then built a StoryMap with a four-date sidecar and a
swipe map comparing before and after. This project was adapted from Esri's
Learn ArcGIS lesson *Explore dynamic imagery of a volcano eruption*.

## A design choice I made and why
I used the short-wave infrared band combination (7, 5, 4) for the two images
taken during the eruption. In natural color, smoke covered the ground and the
lava was invisible. Short-wave infrared passes through smoke better, so the
active lava shows up in bright red. Using natural color for the before and
after images and infrared only for the eruption dates keeps each image
suited to what it needs to show.

## A limitation of this map
The map only has four dates, and Landsat does not photograph the same spot
every day, so most of the three-month eruption is missing. Clouds also cover
parts of the August image. The result shows the eruption's beginning, middle,
and aftermath, but not how fast the lava moved.

## What I would do differently
I would add imagery from satellites that pass over more often, so the
story could show the lava advancing week by week instead of in four
snapshots. I would also pair the images with data such as the dates the
fissures opened, so readers can connect each image to what was happening.
