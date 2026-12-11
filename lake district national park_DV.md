[home](index.html) | [about](about.html) | [resume](resume.html) |
[kilauea](kilauea.html) | [shrimpfarm_organic_dv.md](shrimpfarm_organic_dv.md.html) |
[lake district national park](lake district national park.html) | [newyork_covid19.md](newyork_covid19.md.html)
---
# Lake District Fells: Height and Prominence of England's Peaks

**Tools:** ArcGIS Online Map Viewer, ArcGIS StoryMaps, Arcade
**Completed:** Ocotober 2026

Web map of Lake District fells shown as green triangles sized by height and shaded by prominence over a hillshade basemap<img width="1650" height="1275" alt="lake district national park_DV md (1)" src="https://github.com/user-attachments/assets/e223449b-5347-474b-9099-8066dc357457" />


*Interactive version, live as of [October 2026]: [[public StoryMap link](https://arcg.is/4DzjK4)]*

## The question
Which fells in England's Lake District stand out, and how can a map show
both how tall a peak is and how distinct it is from its neighbors? The map
is aimed at hikers and international visitors.

## Data
- **Fells:** The Database of British and Irish Hills, v18 (CSV of peaks with height and prominence).
- **National parks:** National Parks (England), Natural England and Defra, via ArcGIS Living Atlas (2024).
- **Lakes:** UK Centre for Ecology & Hydrology, Spatial inventory of UK waterbodies (Taylor, 2021).
- **Rivers:** Esri UK and Ordnance Survey (2024).
- **Basemap:** GB Light Grey, GB Hillshade, and GB Cartographic from Esri UK (Ordnance Survey, OS Zoomstack).

## Method
I uploaded the fells CSV to ArcGIS Online as a hosted feature layer and fixed
field types and display names. I styled the peaks with triangles sized by
height and colored by prominence, then added the National Parks layer, a
filtered copy for the Lake District, and visibility ranges so each layer
appears at the right scale. I switched to a British National Grid basemap,
added hillshade and contours, and layered lakes and rivers clipped to the
park. I then wrote pop-ups and labels in Map Viewer and built a five-slide
guided story in ArcGIS StoryMaps. This project followed Esri's tutorial
series *Cartographic creations with web maps*.

## A design choice I made and why
I flipped the color ramp so the darkest triangles represent the most
prominent peaks, and I set the draw order so those dark triangles sit on top
of the lighter ones. Most readers assume darker means more, and in a crowded
area, the peaks that matter most should also be the easiest to see. Without
this, the most prominent peaks were buried under pale yellow triangles.

## A limitation of this map
I filtered peak labels to fells with at least 250 meters of prominence. That
cutoff was set by eye, not by a standard, so it hides the names of most
peaks and could leave out a fell a hiker is looking for. Readers have to
open a pop-up to find the name of any peak that falls below the cutoff.

## What I would do differently
I would add hiking trail and parking data, since this map is meant for
hikers and currently shows where the peaks are but not how to reach them. I
would also choose the label cutoff by testing it with a few real readers
instead of picking a number on my own.

---
