# Seismicity Maps and Statistics

Once the events are located and characterized, `surfquake buildcatalog` joins all the results in one QuakeML catalog (`catalog.xml`). Two commands read this catalog and show it:

| Command | What it shows | Config template |
|---|---|---|
| `plotmap` | **Where**: map of the epicentres, depth sections, focal mechanisms and stations. | `map_config.ini` |
| `cat_stats` | **When**: time evolution of the number of events, magnitudes, seismic moment, depth and b-value; optionally, a video of the map. | `stats_config.ini` |

Both commands work with any QuakeML catalog (or the `catalog_obj.pkl` of `buildcatalog`), and both use the **same event filters** (`[Filter]` section). So you can select a group of events once and look at it in space with `plotmap` and in time with `cat_stats`.

```
locate / source / mti / focmec  -->  buildcatalog  -->  catalog.xml  -->  plotmap    (map.png)
                                                                     -->  cat_stats  (stats.png, stats_bvalues.csv, evolution.mp4)
```

---

## Event filters (common to both commands)

The `[Filter]` section is the same in `map_config.ini` and `stats_config.ini`. Every key is optional: an empty key applies no limit.

| Key | Unit | Meaning |
|---|---|---|
| `starttime`, `endtime` | YYYY-MM-DD HH:MM:SS | Time span. |
| `lat_min`, `lat_max`, `lon_min`, `lon_max` | deg | Region. |
| `depth_min`, `depth_max` | km | Depth. |
| `mag_min`, `mag_max` | — | Preferred magnitude of each event. |
| `max_rms` | s | Largest RMS of the location. |
| `max_gap` | deg | Largest azimuthal gap. |
| `min_phases` | — | Minimum number of phases used in the location. |
| `max_horizontal_error` | km | Largest horizontal location error. |
| `mechanism` | — | `any`, `with` (MTI or FOCMEC), `mti`, `focmec` or `without` (no mechanism). |

How the filters work:

- The values are taken from the **preferred origin** and the **preferred magnitude** of each event.
- An event without the value needed by an active filter is left out. For example, with `mag_min = 1` the events without magnitude are left out; with `max_rms = 0.5` the events without RMS are left out.
- Both commands print how many events each filter removed, for example `120 events left out by depth`. Read these lines to check that the filters do what you want.

---

## Seismicity map: `plotmap`

### Command line

```
Key Arguments:
    -q, --quakeml        [REQUIRED] QuakeML catalog (catalog_obj.pkl also accepted)
    -c, --config         [OPTIONAL] map_config.ini (defaults for everything not given)
    -i, --inventory      [OPTIONAL] Station metadata (StationXML, dataless...) to plot the stations
    -o, --output         [OPTIONAL] Figure file (png, pdf, svg, jpg)
    -s, --save_catalog   [OPTIONAL] Write the filtered catalog (QuakeML)
    --show               [OPTIONAL] Open the interactive figure (default when -o is not given)
```

```bash
>> surfquake make_config -c map_config -o ./configs
>> surfquake plotmap -q ./catalog/catalog.xml -c ./configs/map_config.ini -i ./metadata/stations.xml -o ./map.png
>> surfquake plotmap -q ./catalog/catalog.xml --show
```

The figure has:

- the **map**, with the epicentres coloured by depth (or by origin time) and sized by magnitude;
- two **depth sections**: depth against longitude (below the map) and depth against latitude (right of the map);
- the **focal mechanisms** as beachballs: moment tensors (MTI) and first-polarity mechanisms (FOCMEC);
- the **stations** of the inventory, if `-i` is given;
- a magnitude legend and a depth (or time) colour bar.

With `--show`, the figure is interactive: when you zoom or pan the map, the depth sections are updated and show only the events inside the visible window (`section_visible_only`).

With `-s`, the events that pass the filters are written to a new QuakeML file. This is useful to keep a selection, for example the events of one cluster, and use it with `cat_stats` or other tools.

### Basemap

surfquake always produces a map. It tries, in this order:

1. `basemap = gebco`: the GEBCO topography and bathymetry from its WMS service. It needs internet access.
2. `basemap = simple`, or when GEBCO does not answer within `wms_timeout` seconds: land and sea in two colours, with coastlines and borders (Natural Earth, downloaded once by cartopy and then cached).
3. If Natural Earth is not available either (offline and nothing cached), the sea colour only.

### Config file: `map_config.ini`

**[Map]**

| Key | Default | Meaning |
|---|---|---|
| `extent` | `auto` | `auto`, or `lon_min, lon_max, lat_min, lat_max`. |
| `margin` | 1.25 | Degrees added around the events (and stations) when `extent = auto`. |
| `stations_in_extent` | True | With `auto`, the extent also includes the stations. |
| `basemap` | `simple` | `gebco` or `simple` (see above). |
| `wms_url`, `wms_layer`, `wms_timeout` | GEBCO | WMS service, layer and timeout (s). |
| `resolution` | `10m` | Natural Earth resolution: `10m`, `50m` or `110m`. |
| `land_color`, `sea_color` | | Colours of the simple basemap. |
| `coastline`, `borders`, `gridlines` | True, False, True | Map elements. |
| `title` | empty | Empty: "N events, first date to last date". |

**[Events]**

| Key | Default | Meaning |
|---|---|---|
| `color_by` | `depth` | `depth` or `time`. |
| `cmap` | `rainbow_r` | Any Matplotlib colormap. |
| `color_min`, `color_max` | empty | Limits of the depth colour scale, in km (empty: from the data). |
| `size_scale` | 1.5 | Marker size = `size_scale` · exp(1.2 · magnitude). |
| `default_magnitude` | 2.5 | Magnitude used for the size of events without magnitude. |
| `edgecolor`, `alpha` | black, 0.9 | Marker edge colour and transparency. |
| `cross_sections` | True | Draw the depth sections. |
| `section_visible_only` | True | The sections show only the events inside the visible map window. |
| `magnitude_legend` | True | Draw the magnitude legend. |

**[Mechanisms]**

| Key | Default | Meaning |
|---|---|---|
| `mechanisms` | `preferred` | `preferred` (the preferred mechanism of each event: MTI if it exists, otherwise FOCMEC), `mti`, `focmec`, `both` or `none`. |
| `layout` | `ring` | `ring`: beachballs placed around the cluster and linked to their epicentre; `offset`: next to the epicentre; `epicenter`: on it. |
| `beach_size` | 0.06 | Beachball diameter, as a fraction of the map width. |
| `max_mechanisms` | 50 | With more mechanisms, only the largest events are drawn. |
| `mti_color`, `focmec_color` | | Colours of the compressional quadrants. |
| `beach_label` | `none` | Text under each beachball: `none`, `date` or `magnitude`. |

**[Stations]** (needs `-i`)

| Key | Default | Meaning |
|---|---|---|
| `stations` | `all` | `all`, `used` (only stations with picks in the plotted events) or `none`. |
| `station_names` | True | Write the station codes. |
| `station_size`, `station_color` | 75, black | Marker size and colour. |

**[Figure]**

| Key | Default | Meaning |
|---|---|---|
| `width`, `height` | 12, 10 | Figure size in inches. |
| `dpi` | 300 | Resolution of the saved figure. The format is taken from the extension of `-o`. |

---

## Time evolution: `cat_stats`

### Command line

```
Key Arguments:
    -q, --quakeml     [REQUIRED] QuakeML catalog (catalog_obj.pkl also accepted)
    -c, --config      [OPTIONAL] stats_config.ini (defaults for everything not given)
    -o, --output      [OPTIONAL] Figure file (png, pdf, svg, jpg)
    -v, --video       [OPTIONAL] Video file: .mp4 (needs ffmpeg, otherwise a .gif is written) or .gif
    -i, --inventory   [OPTIONAL] Station metadata to show the stations in the video
    --show            [OPTIONAL] Open the interactive figure (default when -o and -v are not given)
```

```bash
>> surfquake make_config -c stats_config -o ./configs
>> surfquake cat_stats -q ./catalog/catalog.xml -c ./configs/stats_config.ini -o ./stats.png
>> surfquake cat_stats -q ./catalog/catalog.xml -c ./configs/stats_config.ini -o ./stats.png -v ./evolution.mp4 -i ./metadata/stations.xml
```

### The figure

Four panels share the time axis:

**a) Events per time bin and cumulative number.** Bars: number of events in each bin (`bin`). Line: cumulative number of events. Steps in the cumulative curve mark swarms or aftershock sequences.

**b) Magnitude and cumulative seismic moment.** Each event is a stem at its origin time. The line is the cumulative seismic moment. The moment of each event is taken from (`moment = auto`):

1. the scalar moment of its moment tensor (MTI);
2. otherwise, the seismic moment $M_0$ of the source module;
3. otherwise, its Mw, with $M_0 = 10^{1.5\,M_w + 9.1}$ N·m (Hanks and Kanamori, 1979);
4. otherwise, any magnitude used as if it were Mw.

The last step is an approximation (an ML is not an Mw); surfquake prints a warning with the number of events in this case. Use `moment = mw` to leave them out. Because of the logarithm, the cumulative moment is controlled by the few largest events, while the cumulative number (panel a) is controlled by the many small ones.

**c) Depth.** Each event at its origin time and depth, coloured by depth and sized by magnitude.

**d) b-value and magnitude of completeness.** The Gutenberg–Richter law, $\log_{10} N = a - b\,M$, says that the number of events $N$ with magnitude $\geq M$ decreases exponentially with $M$. The **b-value** is the slope of this law. It is usually close to 1; low values mean relatively more large events (often related to high stress), high values mean relatively more small events (swarms, fluids, volcanic areas). The b-value is only meaningful above the **magnitude of completeness** $M_c$: below it, the network misses part of the events.

For each window of `window` events, moved by `step` events, surfquake computes:

- $M_c$, by the maximum curvature method (Wiemer and Wyss, 2000): the magnitude bin with the largest number of events, plus `mc_correction` (0.2 by default, because maximum curvature tends to underestimate $M_c$; Woessner and Wiemer, 2005). With `mc_method = fixed`, $M_c$ is the value of `mc`.
- the maximum-likelihood b-value (Aki, 1965) with the bin correction of Utsu (1965), using only the $n$ events with $M \geq M_c$:

$$
b = \frac{\log_{10} e}{\bar{M} - \left(M_c - \Delta M / 2\right)}
$$

where $\bar{M}$ is their mean magnitude and $\Delta M$ the magnitude bin (`mag_bin`);
- its uncertainty (Shi and Bolt, 1982):

$$
\sigma_b = 2.3\, b^2 \sqrt{\frac{\sum_{i=1}^{n} (M_i - \bar{M})^2}{n\,(n-1)}}
$$

The value is drawn at the time of the median event of the window, with $\pm\sigma_b$ as a shaded band. Windows with fewer than `min_events_above_mc` events above $M_c$ are skipped. The b-value and $M_c$ of the whole catalog are written in the panel and drawn as a dotted line.

!!! note
    The b-value needs many events. With the default window of 150 events and at least 50 above $M_c$, a catalog with fewer than 150 events with magnitude gives no b-value panel. Small windows follow fast changes but are noisy; check the uncertainty band before interpreting a change.

### Output files

| File | Content |
|---|---|
| `stats.png` (`-o`) | The figure. |
| `stats_bvalues.csv` | The b-value series, next to the figure: `time` (median event of the window), `start`, `end`, `b`, `error`, `mc`, `n`. |
| `evolution.mp4` (`-v`) | The video (or `.gif`). |

### The video

The video shows the map of the events (same basemap and extent options as `plotmap`) as time goes by. Each event **flashes** when it occurs (`flash` times its size) and then fades with its age, with a half-life of `fade` days. A strip below the map shows the cumulative number of events and the current time. An `.mp4` needs `ffmpeg`; if it is not installed, a `.gif` is written instead.

### Config file: `stats_config.ini`

**[Filter]**: the same filters as `plotmap` (see above).

**[Stats]**

| Key | Default | Meaning |
|---|---|---|
| `bin` | `auto` | Time bin of panel a: `auto`, `1h`, `6h`, `12h`, `1d`, `1w`, `1m`, `1y`. `auto` chooses from the time span: up to 3 days, 1 hour; up to 120 days, 1 day; up to 3 years, 1 week; up to 20 years, 1 month; more, 1 year. |
| `magnitude` | `preferred` | Magnitude of panels b and d: `preferred`, `ML` or `Mw`. |
| `moment` | `auto` | Cumulative moment: `auto`, `mw` or `off` (see panel b). |
| `highlight_mag` | empty | Draw a vertical line and label on every panel for events of at least this magnitude. |
| `bvalue` | True | Draw panel d. |
| `window`, `step` | 150, 10 | Sliding window and step, in number of events. |
| `mc_method` | `maxc` | `maxc` (maximum curvature + `mc_correction`) or `fixed` (value in `mc`). |
| `mc`, `mc_correction` | empty, 0.2 | Fixed $M_c$; correction added to the maximum curvature. |
| `mag_bin` | 0.1 | Magnitude bin $\Delta M$. |
| `min_events_above_mc` | 50 | Windows with fewer events above $M_c$ are skipped. |
| `cmap`, `size_scale` | `rainbow_r`, 0.5 | Colormap and marker size of panel c. |
| `title` | empty | Empty: "N events, first date to last date". |
| `width`, `height`, `dpi` | 12, 12, 300 | Figure size (inches) and resolution. |

**[Video]**

| Key | Default | Meaning |
|---|---|---|
| `duration`, `fps` | 15, 10 | Length (s) and frames per second. The frames are spread over the whole time span. |
| `fade` | empty | Half-life of the fading, in days (empty: 1/20 of the time span). |
| `flash` | 2.5 | Size factor of an event when it occurs. |
| `video_size_scale` | 3 | Marker size = `video_size_scale` · exp(1.2 · magnitude). |
| `video_dpi`, `video_width`, `video_height` | 120, 9, empty | Resolution and size (inches); empty height: from the shape of the map. |

**[Map]**: basemap of the video, same keys as in `map_config.ini` (`extent`, `margin`, `stations_in_extent`, `basemap`, `wms_url`, `wms_layer`, `wms_timeout`, `resolution`, `land_color`, `sea_color`, `gridlines`).

---

## From Python

```python linenums="1"
from obspy import read_inventory
from surfquakecore.seismic_plot.plot_map import MapConfig, SeismicMap, load_catalog
from surfquakecore.seismic_plot.cat_stats import CatalogStats, StatsConfig

catalog = load_catalog("./catalog/catalog.xml")
inventory = read_inventory("./metadata/stations.xml")

# Map (MapConfig() gives the defaults)
map_cfg = MapConfig.from_file("./configs/map_config.ini")
sm = SeismicMap(catalog, map_cfg, inventory=inventory)
sm.plot()
sm.save("./map.png")
sm.filtered_catalog().write("./catalog_selected.xml", format="QUAKEML")

# Statistics: the filters and the video basemap come from the same file
stats_file = "./configs/stats_config.ini"
map_cfg = MapConfig.from_file(stats_file, other_sections=("Stats", "Video"))
cs = CatalogStats(catalog, StatsConfig.from_file(stats_file), map_config=map_cfg)
cs.plot()
cs.save("./stats.png")                 # also writes stats_bvalues.csv
print(cs.bvalues.head())
cs.video("./evolution.mp4", inventory=inventory)
```

The functions `plot_map(...)` and `cat_stats(...)` of the same modules do everything in one call, as the command line does.

---

## References

- Aki, Keiiti. "Maximum likelihood estimate of b in the formula log N = a − bM and its confidence limits." *Bulletin of the Earthquake Research Institute* 43 (1965): 237–239.
- Gutenberg, Beno, and Charles F. Richter. "Frequency of earthquakes in California." *Bulletin of the Seismological Society of America* 34.4 (1944): 185–188.
- Hanks, Thomas C., and Hiroo Kanamori. "A moment magnitude scale." *Journal of Geophysical Research* 84.B5 (1979): 2348–2350.
- Shi, Yaolin, and Bruce A. Bolt. "The standard error of the magnitude-frequency b value." *Bulletin of the Seismological Society of America* 72.5 (1982): 1677–1687.
- Utsu, Tokuji. "A method for determining the value of b in a formula log n = a − bM showing the magnitude-frequency relation for earthquakes." *Geophysical Bulletin of Hokkaido University* 13 (1965): 99–103.
- Wiemer, Stefan, and Max Wyss. "Minimum magnitude of completeness in earthquake catalogs: Examples from Alaska, the western United States, and Japan." *Bulletin of the Seismological Society of America* 90.4 (2000): 859–869.
- Woessner, Jochen, and Stefan Wiemer. "Assessing the quality of earthquake catalogues: Estimating the magnitude of completeness and its uncertainty." *Bulletin of the Seismological Society of America* 95.2 (2005): 684–698.
