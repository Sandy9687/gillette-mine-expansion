# Powder River Basin coal mines from space: bare land against coal output, 2017 to 2024

Live page: https://sandy9687.github.io/projects/gillette-mine-expansion/

The coal mines south of Gillette, Wyoming produce more coal than any other region in the United States. Their output fell from 305 to 185 million tons between 2017 and 2024. This project uses eight early summers of Sentinel-2 imagery to measure the bare ground at nine of the mines. It then compares that ground with each mine's production as reported to the Mine Safety and Health Administration (MSHA).

## Main results

- Coal output fell 39%. Bare ground in the nine mine areas did not fall with it: 44,795 acres in 2017 and 44,444 acres in 2024. Coal per acre of open ground fell 39%, from about 6,800 to 4,200 tons.
- From 2018 to 2020 the mines opened 8,621 acres of ground that had been green the summer before, and 2,553 acres of bare ground turned green. From 2022 to 2024 the pattern reversed: 2,122 acres opened and 7,484 acres turned green.
- Coal Creek, whose output fell 83%, is the only mine whose bare ground roughly halved.

## Method

All the code is in `mine_expansion.ipynb`, which is split into explained sections.

1. **Production.** Coal production by mine comes from MSHA quarterly open data for producing coal mines in Campbell and Converse counties.
2. **Land cover check.** An annual 10 m land cover product is checked first and rejected. Its bare-ground share drifts from 25% to 9% over the same years, so it can't be used to measure change.
3. **Sentinel-2 imagery.** Level-2A scenes come from Microsoft Planetary Computer. Each green season runs from 15 May to 15 July.
   - The 8 clearest scenes per tile are used, across 6 tiles.
   - Red and near-infrared bands are read at 20 m. Clouds, shadows and snow are masked with the scene classification layer.
   - For each 30 m cell, the notebook counts how often NDVI was below 0.15 (bare) or 0.25 and above (vegetated).
4. **Mine areas.** A cell joins a mine area if it was bare in at least 3 of the 8 summers and lies in a patch of 1,000 acres or more that overlaps an OpenStreetMap mine outline.
   - Each patch is split by giving every cell to the nearest outline within 3 km. This separates mines that touch through the rail line.
   - Unnamed outlines take the name of the nearest MSHA mine within 5 km.
5. **Yearly measures.** For each year the notebook computes:
   - bare acres;
   - acres opened (green the year before, bare this year);
   - acres that turned green.

   A false-change rate measured in open rangeland away from the mines serves as a noise check.

## Limits

- **Dry springs.** A dry spring makes more ground look bare. This shows in 2020 and 2021.
- **NDVI cutoff.** Two other cutoffs (0.12 and 0.18) give the same flat trend.
- **Bare acres are not permit acres.** Bare acres include land being reclaimed before plants take hold, so they are not the disturbed area in a mine permit.
- **Approximate names.** The names Coal Creek and Antelope come from MSHA points near unnamed outlines.
- **MSHA coordinates.** Some MSHA mine coordinates are far off, so they are used only for names, never for locations.

## Run it

```
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute mine_expansion.ipynb
```

The first run reads about 350 Sentinel-2 scenes over the network and takes several hours on a laptop. Each summer is saved in `data/raw/` as it finishes, so a stopped run picks up where it left off. No login is needed.

## Data sources

- Sentinel-2 Level-2A, Copernicus / ESA, via Microsoft Planetary Computer
- MSHA Mines and quarterly production open data
- OpenStreetMap mine outlines (landuse=quarry), via the Overpass API, © OpenStreetMap contributors
- Base maps on the page: USGS The National Map
