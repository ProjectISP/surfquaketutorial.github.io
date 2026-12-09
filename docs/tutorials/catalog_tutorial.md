# <span style="color:darkcyan;"> **Seismicity Maps and Statistics Tutorial** </span>

In the previous tutorials we went through the whole chain of event analysis: picking, association, location, focal mechanisms, source parameters and moment tensors. At the end, `surfquake buildcatalog` joined all these results in **one catalog**. Now it is time to look at the catalog as a whole and ask two questions:

- **Where** are the earthquakes? Which faults or clusters are active, and at what depth? → `plotmap`
- **When** did they happen? Is the seismicity steady, or are there swarms and sequences? Does the size distribution of the earthquakes change with time? → `cat_stats`

In this tutorial we will:

1. Prepare the **catalog** with `buildcatalog`.
2. Write the **map config** and draw the **seismicity map**.
3. Read the map: clusters, depth sections, focal mechanisms and stations.
4. Use the **filters** to remove poorly located events.
5. Write the **statistics config** and draw the **time evolution** of the seismicity.
6. Understand the **b-value** and the **magnitude of completeness**.
7. Make a **video** of the seismicity.
8. Run everything from **Python** and from a **bash script**.

We use the full Andorra dataset of the surfQuake paper (Cabieces et al., 2022): one year of continuous data, from 1 October 2021 to 30 September 2022, recorded by the stations of the Pyrenees around Andorra. The data were processed with the same steps as in the previous tutorials, and the result is a catalog of **2533 events**, with four moment tensors.

```
--andorra
    --metadata
        --stations.xml
    --configs
        --map_config.ini           (new)
        --stats_config.ini         (new)
    --location                     (from the location step, *.hyp files)
    --source                       (source_summary.txt)
    --mti                          (summary_mti.txt)
    --focmec                       (focmec_catalog.txt)
    --catalog                      (created by buildcatalog)
        --catalog.xml
        --catalog_obj.pkl
        --catalog_surf.txt
        --buildcatalog.log
    --figures                      (created by plotmap and cat_stats)
```


All the commands are run from the folder that contains `andorra`. Both `plotmap` and `cat_stats` take a few seconds; with `basemap = gebco`, add the time to download the topography.

---

## Step 1: The catalog

`buildcatalog` reads the location files (`*.hyp`) and adds, event by event, the magnitudes of the source module, the moment tensors and the first-polarity mechanisms. Each summary row is matched to the event with the closest origin time (within `-t` seconds).

```bash
surfquake buildcatalog -e ./andorra/location -s ./andorra/source/source_summary.txt -m ./andorra/mti/summary_mti.txt -p ./andorra/focmec/focmec_catalog.txt -o ./andorra/catalog
```

The file that we need is `catalog/catalog.xml`, a standard QuakeML file: it can also be read with ObsPy or opened in other programs. Open `catalog/buildcatalog.log` to check how many rows of each summary were matched to an event.

The **preferred magnitude** of each event is Mw from the moment tensor if it exists, then Mw from the source module, then ML. The **preferred mechanism** is the moment tensor, if it exists, and otherwise the first-polarity mechanism. Both commands of this tutorial use these preferred values.

---

## Step 2: The seismicity map

Create the template of the map config:

```bash
surfquake make_config -c map_config -o ./andorra/configs
```

Every key is optional: an empty key takes its default. For this map we change only a few of them:

```ini
[Filter]
mechanism = any

[Map]
extent = auto
margin = 1.25
basemap = gebco

[Events]
color_by = depth
cmap = rainbow_r
cross_sections = True

[Mechanisms]
mechanisms = preferred
layout = ring

[Stations]
stations = all
station_names = True
```

<!-- FILL: the values you finally used. -->

- `basemap = gebco` downloads the GEBCO topography and bathymetry. Without internet, surfquake uses the simple land and sea basemap.
- `layout = ring` places the beachballs around the seismicity and links each one to its epicentre, so they do not hide the events.

Draw the map:

```bash
surfquake plotmap -q ./andorra/catalog/catalog.xml -c ./andorra/configs/map_config.ini -i ./andorra/metadata/stations.xml -o ./andorra/figures/catalog_map.png
```

![Seismicity map](img/catalog_map.png)

**Figure 1.** Seismicity of the Andorra dataset, from 1 October 2021 to 30 September 2022. Epicentres coloured by depth and sized by magnitude, on the GEBCO topography. Black triangles: stations. Beachballs: the four moment tensors, linked to their epicentres. Below and right: depth against longitude and against latitude.

---

## Step 3: Reading the map

**The seismicity.** Most of the 2533 events are in the axial zone of the Pyrenees, around the network, between about 0.5°E and 2.5°E. There are dense clusters around 42.5°N 1.5°E and 42.9°N 1.85°E. The depth sections show that these clusters are not shallow: they are between about 15 and 30 km depth.

**Interactive map.** Open the map with `--show` instead of `-o`. When you zoom in on a cluster, the depth sections are updated and show only the events inside the window. This is a fast way to look at the depth of each cluster separately.

```bash
surfquake plotmap -q ./andorra/catalog/catalog.xml -c ./andorra/configs/map_config.ini -i ./andorra/metadata/stations.xml --show
```

---

## Step 4: Filtering the catalog

The `[Filter]` section selects the events to plot. All the filters use the preferred origin and the preferred magnitude, and an event without the value needed by a filter is left out. To keep only well-located events, edit `map_config.ini`:

```ini
[Filter]
depth_min = 0.5
depth_max = 40
max_rms = 0.5
max_gap = 270
min_phases = 6
```

and draw the map again, saving also the selected events with `-s`:

```bash
surfquake plotmap -q ./andorra/catalog/catalog.xml -c ./andorra/configs/map_config.ini -i ./andorra/metadata/stations.xml -o ./andorra/figures/catalog_map_filtered.png -s ./andorra/catalog/catalog_filtered.xml
```

Read the terminal output: surfquake prints how many events each filter removed. If one filter removes almost everything, its limit is too strict.

!!! tip
    The filters are also useful to select a group of events without quality criteria: a time span (`starttime`, `endtime`), a region (`lat_min` ... `lon_max`), the events with a focal mechanism (`mechanism = with`), or the largest events (`mag_min`).

---

## Step 5: The time evolution of the seismicity

Create the template of the statistics config:

```bash
surfquake make_config -c stats_config -o ./andorra/configs
```

The `[Filter]` section is the same as in the map config. For the figure of this tutorial, we keep all the defaults:

```ini
[Filter]
mechanism = any

[Stats]
bin = auto
magnitude = preferred
moment = auto
bvalue = True
window = 150
step = 10
mc_method = maxc
mc_correction = 0.2
mag_bin = 0.1
min_events_above_mc = 50
```

Run it:

```bash
surfquake cat_stats -q ./andorra/catalog/catalog.xml -c ./andorra/configs/stats_config.ini -o ./andorra/figures/statistics.png
```

```
<!-- FILL: terminal output (events, events without magnitude, sources of the seismic moment). -->
```

![Statistics](img/statistics.png)

**Figure 3.** Time evolution of the seismicity of the Andorra dataset. a) Events per week (bars) and cumulative number of events (red). b) Magnitude of each event and cumulative seismic moment (blue). c) Depth of each event, coloured by depth and sized by magnitude. d) b-value (blue, with its uncertainty) and magnitude of completeness (orange, dashed) in sliding windows of 150 events, moved by 10 events.

The time span is one year, so `bin = auto` chooses **one week** per bar.

**a) Number of events.** The cumulative curve grows almost linearly, at about 50 events per week: the seismicity of the area is steady. On top of it, some weeks have many more events, with the largest peak, about 140 events in one week, in February 2022.

**b) Magnitude and seismic moment.** The magnitudes go from below 0 up to about 3.5. The cumulative moment, about 3 × 10¹⁵ N·m at the end of the year, grows in **steps**: each step is one of the largest events (October 2021, February 2022, March 2022). Compare it with panel a: the number of events is controlled by the many small earthquakes, while the moment, which is the energy released, is controlled by the few largest ones.

---

## Step 6: b-value and magnitude of completeness

The **Gutenberg–Richter law** says that the number of earthquakes $N$ with magnitude $\geq M$ decreases exponentially with $M$:

$$
\log_{10} N = a - b\,M
$$

The **b-value** is the slope: with $b = 1$, there are 10 times more earthquakes of magnitude $\geq 2$ than of magnitude $\geq 3$. In most regions $b$ is close to 1. Lower values mean relatively more large earthquakes, and are often related to high stress; higher values mean relatively more small earthquakes, as in swarms or where fluids are involved.

The law is only valid above the **magnitude of completeness** $M_c$: below it, the network does not detect all the events, and the number of small events is underestimated. So `cat_stats` first estimates $M_c$ in each window (maximum curvature + 0.2) and then computes the b-value with the events above it (Aki, 1965; Utsu, 1965), with its uncertainty (Shi and Bolt, 1982).

In panel d:

- For the **whole catalog**, $b = 0.82 \pm 0.02$, with $M_c = 0.5$ and 803 events above $M_c$ (text in the panel and dotted line).
- $M_c$ (orange) changes with time between about 0.1 and 0.9. When it rises, the network detected fewer small events.
- The b-value drops to about 0.5 around February–March 2022, when the largest events occurred, and rises to about 1.2–1.3 in July 2022.
!!! warning
    Before interpreting a change of b-value, check the uncertainty band and $M_c$. A change of $M_c$ can change $b$; and with windows of 150 events, of which only some tens are above $M_c$, the uncertainty is large. Try other windows (`window`, `step`) or a fixed $M_c$ (`mc_method = fixed`, `mc = 0.8`): a real change should not depend on these choices.

The b-value series is also saved next to the figure, in `figures/statistics_bvalues.csv`, with the time of the median event of each window, its start and end, $b$, its error, $M_c$ and the number of events above $M_c$.

!!! tip
    Run `cat_stats` on the filtered catalog of Step 4 (`-q ./andorra/catalog/catalog_filtered.xml`), or use the same `[Filter]` options in `stats_config.ini`. The lines of events at the grid limits disappear from panel c.

---

## Step 7: A video of the seismicity

With `-v`, `cat_stats` also makes a video of the map: each event flashes when it occurs and then fades with time, and a strip below the map shows the cumulative number of events. The `[Map]` section of `stats_config.ini` controls the basemap of the video, with the same keys as the map config.

```ini
[Video]
duration = 30
fps = 15
fade = 7
flash = 2.5

[Map]
basemap = gebco
margin = 0.25
```

- `duration` and `fps`: a video of 30 s at 15 frames per second has 450 frames, so each frame is about 20 hours of the year.
- `fade = 7`: an event loses half of its colour after one week.

```bash
surfquake cat_stats -q ./andorra/catalog/catalog.xml -c ./andorra/configs/stats_config.ini -o ./andorra/figures/statistics.png -v ./andorra/figures/evolution.mp4 -i ./andorra/metadata/stations.xml
```

The `.mp4` needs `ffmpeg`; if it is not installed, surfquake writes a `.gif` instead.


---

## Step 8: Run everything from Python and from a bash script

### Python

```python linenums="1"
from obspy import read_inventory
from surfquakecore.seismic_plot.plot_map import MapConfig, SeismicMap, load_catalog
from surfquakecore.seismic_plot.cat_stats import CatalogStats, StatsConfig

catalog = load_catalog("./andorra/catalog/catalog.xml")
inventory = read_inventory("./andorra/metadata/stations.xml")

# Map and filtered catalog
map_cfg = MapConfig.from_file("./andorra/configs/map_config.ini")
sm = SeismicMap(catalog, map_cfg, inventory=inventory)
print(sm.rejected)                     # events left out by each filter
sm.plot()
sm.save("./andorra/figures/catalog_map.png")
sm.filtered_catalog().write("./andorra/catalog/catalog_filtered.xml", format="QUAKEML")

# Time evolution, b-value and video
stats_file = "./andorra/configs/stats_config.ini"
cs = CatalogStats(catalog, StatsConfig.from_file(stats_file),
                  map_config=MapConfig.from_file(stats_file, other_sections=("Stats", "Video")))
cs.plot()
cs.save("./andorra/figures/statistics.png")
print(cs.bvalues[["time", "b", "error", "mc", "n"]].describe())
cs.video("./andorra/figures/evolution.mp4", inventory=inventory)
```

### Bash script

```bash
#!/bin/bash
BASE=./andorra

surfquake buildcatalog -e $BASE/location -s $BASE/source/source_summary.txt -m $BASE/mti/summary_mti.txt -p $BASE/focmec/focmec_catalog.txt -o $BASE/catalog
surfquake plotmap -q $BASE/catalog/catalog.xml -c $BASE/configs/map_config.ini -i $BASE/metadata/stations.xml -o $BASE/figures/catalog_map.png -s $BASE/catalog/catalog_filtered.xml
surfquake cat_stats -q $BASE/catalog/catalog.xml -c $BASE/configs/stats_config.ini -o $BASE/figures/statistics.png -v $BASE/figures/evolution.mp4 -i $BASE/metadata/stations.xml
```

---

## Summary

- `buildcatalog` joins locations, magnitudes and focal mechanisms in one QuakeML catalog.
- `plotmap` shows **where**: the epicentres, their depth, the focal mechanisms and the stations.
- `cat_stats` shows **when**: the number of events, the magnitudes and seismic moment, the depth and the b-value with time.
- Both commands share the same **filters**. Events at the limits of the location grid, or far from the network, must be removed before interpreting the depth or the statistics.
- The b-value is only meaningful above the magnitude of completeness, and its changes must be larger than their uncertainty.

---

## References

- Aki, Keiiti. "Maximum likelihood estimate of b in the formula log N = a − bM and its confidence limits." *Bulletin of the Earthquake Research Institute* 43 (1965): 237–239.
- Cabieces, Roberto. et al (2025). surfQuake: A new Python toolbox for the workflow process of seismic sources. Seismological Research Letters, 96(5), 3231-3243.
- Gutenberg, Beno, and Charles F. Richter. "Frequency of earthquakes in California." *Bulletin of the Seismological Society of America* 34.4 (1944): 185–188.
- Shi, Yaolin, and Bruce A. Bolt. "The standard error of the magnitude-frequency b value." *Bulletin of the Seismological Society of America* 72.5 (1982): 1677–1687.
- Utsu, Tokuji. "A method for determining the value of b in a formula log n = a − bM showing the magnitude-frequency relation for earthquakes." *Geophysical Bulletin of Hokkaido University* 13 (1965): 99–103.
- Wiemer, Stefan, and Max Wyss. "Minimum magnitude of completeness in earthquake catalogs: Examples from Alaska, the western United States, and Japan." *Bulletin of the Seismological Society of America* 90.4 (2000): 859–869.
