# Rapid Earthquake Association and Location (REAL)

The associator groups the P and S picks of many stations into earthquakes. A pick is only a time at one station; after the association, each earthquake has an origin time, a first location and the list of picks that belong to it. Picks that fit no earthquake (noise, teleseisms, false detections) are left out.

surfquake uses REAL (Zhang et al., 2019). This page explains how surfquake runs REAL, what each parameter of the configuration file does, and how to choose its values. For the complete description of REAL, see the [<span style="color:#5DADE2;">REAL user guide</span>](https://github.com/Dal-mzhang/REAL/blob/master/REAL_userguide_July2021.pdf){: target="_blank" rel="noopener noreferrer" }. For a worked example with real data, see the [<span style="color:#5DADE2;">Location tutorial</span>](tutorials/location_tutorial.md).

---

## How REAL associates picks

REAL works day by day. For each P pick of the day, called the **initiating pick**:

1. It builds a 3D grid of trial hypocentres around the station of that pick (Figure 1a, b).
2. At each node, it predicts the P and S arrival times at every station with the travel-time table, and counts the picks that fall inside a time window around each prediction (Figure 1c).
3. The node with the most picks (and the smallest time residual) is the candidate event.
4. Candidates closer in time than `EVENT_TIME_WINDOW` are the same earthquake seen from different initiating picks: only the one with more picks is kept. Candidates with fewer picks than the thresholds are removed (Figure 1d).
5. The surviving events are relocated with simulated annealing.

![REAL parameters](img/real_parameters.png)

**Figure 1.** The REAL parameters drawn with the Granada example of the [<span style="color:#5DADE2;">Location tutorial</span>](tutorials/location_tutorial.md). **(a)** The search grid (blue dots) is centred on the station of the initiating pick (UMV15, orange), not on the geographic frame (purple). The dashed green circle is the reach of the travel-time table. **(b)** Depth section of the same grid: 17 × 17 nodes every 0.6° and 6 depths every 10 km. The green ticks on the right are the depths of the travel-time table, every 2 km. **(c)** Picks of the 21:36 earthquake against distance. A trial hypocentre keeps the picks inside the P and S windows (shaded); filled symbols are the picks REAL associated, open symbols the picks it left out. **(d)** P and S picks of the 6 events found. The grey bands are the `EVENT_TIME_WINDOW` around each origin time; the dashed lines are the minimum numbers of P and S picks.

---

## Events Associator from CLI

```
Key Arguments:
        -i, --inventory_file     [REQUIRED] Path to station metadata (XML or RESP)
        -p, --picks_folder       [REQUIRED] Folder containing station pick files
        -c, --config_file        [REQUIRED] Path to REAL .ini configuration file
        -w, --work_dir           [REQUIRED] Working directory for REAL intermediate output
        -s, --save_dir           [REQUIRED] Output directory for associated pick results
        -v, --verbose            [OPTIONAL] Enable detailed logging
```

### Interactive help

```bash
>> surfquake associate -h
```

### Run the associator from CLI

```bash
>> surfquake associate -i ./metadata/ES_network.xml -p ./picks -c ./configs/real_config.ini -w ./associate/work -s ./associate/output
```

### Input: the picks folder

The picks folder is the output folder of `surfquake pick`. REAL reads only its **daily folders**, named `yyyymmdd` (for example `20210126`), with one file per station and phase (`ES.EADA.P.txt`, `ES.EADA.S.txt`). Other files and folders are ignored by REAL.

The `.txt` and `.csv` files at the top of the picks folder (`nll_picks.txt`, `nll_picks_polarities.txt` from `surfquake polarity`, ...) are used after the association, to fill the component and the first-motion polarity of each associated pick in `nll_input.txt`.

### Output files

The output folder (`-s`) contains:

| File | Content |
|---|---|
| `catalog_sel.txt` | One line per event: number, date, origin time, time residual, latitude, longitude, depth, magnitude (not calibrated), number of P, S and P+S picks, stations with P and S, azimuthal gap. |
| `phase_sel.txt` | The same event lines, each followed by its associated picks: network, station, phase, arrival time (s of the day), travel time, amplitude, residual, weight, azimuth. |
| `hypolocSA.dat`, `hypophase.dat` | Events relocated with simulated annealing, and their phases in hypoinverse format. |
| `phase_sel_total.txt` | All the events and picks, as read by surfquake. |
| `nll_input.txt` | The associated picks in NonLinLoc format, with components and polarities. **This is the input of `surfquake locate`.** |
| `t_dist.dat` | Travel time against distance of the associated picks, to check the association. |

The working folder (`-w`) keeps the station file (`station.dat`), the travel-time table (`ttdb.txt`) and `ttdb_info.json`. The table is reused while the velocity model and the travel-time grid do not change.

---

## Config files

The parameters of the associator are stored in a `.ini` file.

### Create a template config file

```
Key Arguments:
            -c, --config_type    [REQUIRED]         Config type
            -o, --output_folder  [REQUIRED]         Output_folder for saving configuration
```

```bash
>> surfquake make_config -c real_config -o ./configs
```

```
[GEOGRAPHIC_FRAME]
LAT_REF_MAX = 43.0000
LAT_REF_MIN = 42.0000
LON_REF_MIN = 0.8000
LON_REF_MAX = 2.2000
DEPTH = 20.00
#
[GRID_SEARCH_PARAMETERS]
HORIZONTAL_SEARCH_RANGE = 4.80
DEPTH_SEARCH_RANGE = 50.00
EVENT_TIME_WINDOW = 120.00
HORIZONTAL_SEARCH_GRID_SIZE = 0.60
DEPTH_SEARCH_GRID_SIZE = 10.00
#
[TRAVEL_TIME_GRID_SEARCH]
HORIZONTAL_RANGE = 5.00
DEPTH_RANGE = 50.00
DEPTH_GRID_RESOLUTION_SIZE = 2.00
HORIZONTAL_GRID_RESOLUTION_SIZE = 0.01
# Optional: 1D velocity model (TauP .nd or .tvel) to compute the travel-time table.
# Leave it empty to use the model distributed with surfquake.
VELOCITY_MODEL =
#
[THRESHOLD_PICKS]
MIN_NUM_P_WAVE_PICKS = 3
MIN_NUM_S_WAVE_PICKS = 1
NUM_STATIONS_RECORDED = 1
```

---

## Parametrization details

Each parameter becomes one value of the REAL command line. The table shows where it goes:

| Section | Parameter | Unit | REAL option |
|---|---|---|---|
| GEOGRAPHIC_FRAME | `LAT_REF_MAX`, `LAT_REF_MIN` | deg | `-D` (centre latitude) |
| | `LON_REF_MAX`, `LON_REF_MIN` | deg | (only for a check) |
| | `DEPTH` | km | not used |
| GRID_SEARCH_PARAMETERS | `HORIZONTAL_SEARCH_RANGE` | deg | `-R` rx |
| | `DEPTH_SEARCH_RANGE` | km | `-R` rh |
| | `HORIZONTAL_SEARCH_GRID_SIZE` | deg | `-R` tdx |
| | `DEPTH_SEARCH_GRID_SIZE` | km | `-R` tdh |
| | `EVENT_TIME_WINDOW` | s | `-R` tint |
| TRAVEL_TIME_GRID_SEARCH | `HORIZONTAL_RANGE` | deg | `-G` trx |
| | `DEPTH_RANGE` | km | `-G` trh |
| | `HORIZONTAL_GRID_RESOLUTION_SIZE` | deg | `-G` tdx |
| | `DEPTH_GRID_RESOLUTION_SIZE` | km | `-G` tdh |
| | `VELOCITY_MODEL` | file | travel-time table (TauP) |
| THRESHOLD_PICKS | `MIN_NUM_P_WAVE_PICKS` | picks | `-S` np0 |
| | `MIN_NUM_S_WAVE_PICKS` | picks | `-S` ns0 |
| | `NUM_STATIONS_RECORDED` | stations | `-S` npsboth0 |

### Geographic frame

- `LAT_REF_MAX` / `LAT_REF_MIN`, `LON_REF_MAX` / `LON_REF_MIN`: limits of the study area.
- `DEPTH`: kept for compatibility. It is not used.

The frame does **not** limit the search: REAL searches around the station of each initiating pick (Figure 1a). surfquake uses the frame only for two things:

- The mean of `LAT_REF_MAX` and `LAT_REF_MIN` is the centre latitude that REAL uses to convert degrees of longitude to km.
- If the distance from the centre of the frame to its corner is larger than `HORIZONTAL_RANGE`, surfquake prints a warning: the travel-time table may not reach the whole area.

So the frame only needs to cover your network and your seismicity.

### Grid search parameters

- `HORIZONTAL_SEARCH_RANGE`: the grid goes from −range to +range around the station of the initiating pick, in latitude and longitude.
- `HORIZONTAL_SEARCH_GRID_SIZE`: distance between nodes in latitude. In longitude, it is divided by cos(centre latitude), so both steps are the same in km.
- `DEPTH_SEARCH_RANGE`: the grid goes from 0 km to this depth.
- `DEPTH_SEARCH_GRID_SIZE`: distance between nodes in depth.
- `EVENT_TIME_WINDOW`: two candidate events with origin times closer than this window are the same earthquake; the one with more picks is kept.

**How large is the grid?** Call $r_x$ = `HORIZONTAL_SEARCH_RANGE`, $d_x$ = `HORIZONTAL_SEARCH_GRID_SIZE`, $r_z$ = `DEPTH_SEARCH_RANGE` and $d_z$ = `DEPTH_SEARCH_GRID_SIZE`. The number of trial hypocentres is

$$
N = \left(\frac{2\,r_x}{d_x} + 1\right)^2 \left(\frac{r_z}{d_z} + 1\right)
$$

and REAL tests all of them for every P pick of the day. With the template values, $N = 17 \times 17 \times 6 = 1734$. Halving both steps gives $33 \times 33 \times 11 = 11979$ nodes, seven times slower.

**The grid size also sets the time tolerance.** A pick is accepted at a node if it arrives within a window around the predicted time. The half-width of the window is the time that P (or S) needs to cross one cell of the grid:

$$
\Delta t_P = \frac{\sqrt{2\,(111.19\,d_x)^2 + d_z^2}}{6.2\ \text{km/s}}, \qquad \Delta t_S = \Delta t_P\,\frac{6.2}{3.3}
$$

With 0.6° and 10 km, $\Delta t_P = 15.3$ s and $\Delta t_S = 28.8$ s (the shaded bands of Figure 1c). A coarse grid gives wide windows: it is fast and robust for a first association, and the location step (`surfquake locate`) gives the precise hypocentre. A fine grid gives narrow windows, which separate close events better but may lose picks if the velocity model is poor.

How to choose them:

- `HORIZONTAL_SEARCH_RANGE` must reach the events from the station that picks them first. For a local network, the size of the network is enough. Larger ranges only cost time.
- `HORIZONTAL_SEARCH_GRID_SIZE`: about the station spacing or a fraction of it. For a regional network (stations 20–50 km apart), 0.1–0.6°; for a dense local network, 0.01–0.05°, with a small search range so that $N$ stays reasonable.
- `DEPTH_SEARCH_RANGE`: the deepest expected event. `DEPTH_SEARCH_GRID_SIZE`: 2–10 km.
- `EVENT_TIME_WINDOW`: shorter than the time between two consecutive earthquakes. REAL raises it to at least $2\,\Delta t_S$. For aftershock sequences and swarms, use the shortest value; for low seismicity, 60–120 s.

### Travel-time grid search

- `HORIZONTAL_RANGE`: largest epicentral distance of the table. REAL uses picks only from stations closer than `HORIZONTAL_RANGE` − 0.05° to the trial hypocentre (the green circle in Figure 1a).
- `DEPTH_RANGE`: deepest source of the table.
- `HORIZONTAL_GRID_RESOLUTION_SIZE`, `DEPTH_GRID_RESOLUTION_SIZE`: steps of the table. REAL interpolates between them.
- `VELOCITY_MODEL` (optional): 1D model in TauP `.nd` or `.tvel` format. If empty, surfquake uses its own model. See `surfquake associate -h` for the format and an example.

surfquake computes the table with TauP before running REAL. How to choose them:

- `HORIZONTAL_RANGE` must cover the largest distance between an event and the stations that record it. It should also be larger than `HORIZONTAL_SEARCH_RANGE`.
- `DEPTH_RANGE` must be at least `DEPTH_SEARCH_RANGE`.
- 0.01° and 1–2 km are good steps.

!!! warning
    Each range must be a multiple of its step, and the table must have at most 20000 lines, because REAL does not read more. The number of lines is about (`HORIZONTAL_RANGE` / step) × (`DEPTH_RANGE` / step + 1): 500 × 26 = 13000 with the template values. If not, surfquake stops before running REAL and tells you which value to change.

### Pick thresholds

An event is kept only if it has at least:

- `MIN_NUM_P_WAVE_PICKS` P picks,
- `MIN_NUM_S_WAVE_PICKS` S picks,
- `MIN_NUM_P_WAVE_PICKS` + `MIN_NUM_S_WAVE_PICKS` picks in total,
- `NUM_STATIONS_RECORDED` stations with both a P and an S pick.

Low thresholds find small events but also false ones; high thresholds keep only well-recorded events. A good start is 3–4 P picks and 1–2 S picks. Begin with permissive values, look at `catalog_sel.txt` and `t_dist.dat`, and raise them if you find false events.

### Fixed values

surfquake runs REAL with these values, which are not in the configuration file:

| REAL option | Value | Meaning |
|---|---|---|
| `-V` vp0/vs0 | 6.2 / 3.3 km/s | Mean P and S velocities, used for the time windows (not for the travel times, which come from the table). |
| `-S` std0 | 5 s | Largest time residual of an event. |
| `-S` dtps | 0 s | Smallest S − P time. |
| `-S` nrt | 2 | Window length factor: the window is $\pm\Delta t$ around the prediction. |
| `-S` drt | 0.01 | Initiating picks closer than drt·$\Delta t_P$ to a better one are skipped. |
| `-S` nxd | 6 | Events farther than nxd·`HORIZONTAL_RANGE` from their nearest station are removed (in practice, none). |
| `-S` rsel | 10 | Picks with residual larger than rsel times the event residual are removed. |

---

## Events Associator from Library

### Classes

[`RealCore`](https://github.com/rcabdia/SurfQuakeCore/blob/main/surfquakecore/real/real_core.py)

```python
class RealCore:
    def __init__(self, metadata_file: str, real_config: Union[str, RealConfig], picking_directory: str,
                 working_directory: str, output_directory: str):

        """
        ----------
        Parameters
        ----------
        metadata_file str: Path to the station metadata (coordinates and instrument response).
        real_config: Either the path to a real_config.ini or a RealConfig object.
        picking_directory str: Folder with the daily pick folders (output of surfquake pick).
        working_directory str: Folder for intermediate files: station file and travel-time table.
        output_directory str: Folder for the output files (catalog_sel.txt, phase_sel.txt, nll_input.txt ...).
        """
```

### Methods

[`run_real`](https://github.com/rcabdia/SurfQuakeCore/blob/main/surfquakecore/real/real_core.py)

```python
# instance method
def run_real(self):
    # computes (or reuses) the travel-time table, runs REAL day by day
    # and writes the output files
```

### Example using library

```python linenums="1"
from surfquakecore.real.real_core import RealCore

# Station metadata
inventory_path = "./metadata/ES_network.xml"

# Output folder of surfquake pick (daily folders yyyymmdd)
picks_path = "./picks"

# Working and output folders
working_directory = "./associate/work"
output_directory = "./associate/output"

# REAL configuration
config_path = "./configs/real_config.ini"

# Run association
rc = RealCore(inventory_path, config_path, picks_path, working_directory, output_directory)
rc.run_real()
print("End of the association, see the results in:", output_directory)
```

---

## References

- Zhang, Miao, et al. "Rapid earthquake association and location." *Seismological Research Letters* 90.6 (2019): 2276–2284.
- Crotwell, H. Philip, Thomas J. Owens, and Jeroen Ritsema. "The TauP Toolkit: Flexible seismic travel-time and ray-path utilities." *Seismological Research Letters* 70.2 (1999): 154–160.
