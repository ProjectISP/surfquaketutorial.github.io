# <span style="color:darkcyan;"> **Event Analysis: Association and Location Tutorial 6** </span>

At the end of [Tutorial 5](picking_tutorial.md) we had the folder `tutorial5/picks` full of arrival times: the daily folder `20210126` with one file per station and phase, `nll_picks.txt` with all the picks and `nll_picks_polarities.txt` with the first-motion polarities of PolarCAP. That is a lot of information, but it is still a list of **loose picks**: PhaseNet picked every station alone and has no idea which pick belongs to which earthquake, or where the earthquakes are. In this tutorial we will answer those two questions with the commands `associate` and `locate`:

1. Understand what the **associator REAL** does with the picks.
2. Prepare the REAL **config file** for the Granada network.
3. **Associate** the picks into earthquakes, keeping the polarities.
4. Read the **output files** of the associator.
5. Understand how **NonLinLoc** locates an earthquake.
6. Prepare the **1D velocity model** and the **grid**.
7. **Locate** the earthquakes and read the residuals.
8. Improve the locations by choosing the **stations** and applying **station corrections**.
9. Read the location files `.hyp` and check that the **polarities** are ready for the focal mechanisms.
10. Run everything from **Python** and from a **bash script**.

We continue with the same data: the Granada sequence of **26 January 2021**, from 21:00 to 22:30 UTC, with the three earthquakes of magnitude around 4 at 21:36:32, 21:44:18 and 21:54:55 UTC. We keep working in the same folder, `tutorial5`, so the picks of Tutorial 5 are used directly. We only need to add two config files and the velocity model:

```
--tutorial5
    --data
    --metadata
        --ES_network.xml
    --configs
        --typical_config.yaml
        --plotting_config.yaml
        --real_config.ini          (new)
        --nll_config.ini           (new)
    --model1D                      (new)
        --modelP
        --modelS
    --project
        --granada
    --picks                        (from Tutorial 5)
        --20210126
        --nll_picks.txt
        --nll_picks_polarities.txt
    --associate                    (created by surfquake)
        --work
        --output
    --location                     (created by surfquake)
```

!!! note
    If you did not finish Tutorial 5, go back and run Steps 2, 3 and 7 (project, pick and polarity). Without `nll_picks_polarities.txt` everything in this tutorial works too, but the location files will not contain the polarities that we need for the focal mechanisms.

All the commands of this tutorial are run from the folder that contains `tutorial5`. Association takes about one minute and a half the first time; location takes a few seconds.

---

## Step 1: What does the associator do?

Open `tutorial5/picks/nll_picks.txt` and look at the picks around 21:36. You will find the P and S picks of the first big earthquake, but also picks of small aftershocks, picks of noise and, sometimes, the same arrival picked twice. The **associator** must find groups of picks that can be explained by **one earthquake**: an origin time and a hypocentre that predict all the arrival times of the group.

surfquake uses REAL, *Rapid Earthquake Association and Location* ([Zhang et al., 2019](https://pubs.geoscienceworld.org/ssa/srl/article/90/6/2276/572450){: target="_blank" rel="noopener noreferrer" }). The idea is simple:

1. REAL takes the **earliest P pick** that is not associated yet. The earthquake must be close to that station, so REAL builds a search grid of possible hypocentres around it (`HORIZONTAL_SEARCH_RANGE`, `DEPTH_SEARCH_RANGE`).
2. For every point of the grid, it computes the origin time from the first pick and the travel times, and **counts** how many P and S picks of the other stations arrive at the predicted time (inside a time tolerance).
3. The point that explains the largest number of picks with the smallest residuals is the candidate event. If it has enough picks (`MIN_NUM_P_WAVE_PICKS`, `MIN_NUM_S_WAVE_PICKS`, `NUM_STATIONS_RECORDED`), the event is accepted and its picks are removed from the list.
4. REAL repeats with the next free P pick until the list is empty. Finally, duplicated events and outlier picks are removed, and the events are relocated.

REAL needs the **travel times** of P and S waves for all distances and depths. They are computed once with ObsPy TauP and stored in a table, `ttdb.txt`, in the working folder.

!!! info
    REAL gives a **first location** of every event, but its grid is coarse (0.6° here). It is only a way to group the picks. The real location is done later with NonLinLoc.

---

## Step 2: The REAL config file

Create a template with:

```bash
surfquake make_config -c real_config -o ./tutorial5/configs
```

and edit `tutorial5/configs/real_config.ini` with the values for the Granada network:

```
[GEOGRAPHIC_FRAME]
LAT_REF_MAX = 38.0000
LAT_REF_MIN = 35.5000
LON_REF_MIN = -6.8000
LON_REF_MAX = -0.8000
DEPTH = 10.00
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
VELOCITY_MODEL =
#
[THRESHOLD_PICKS]
MIN_NUM_P_WAVE_PICKS = 3
MIN_NUM_S_WAVE_PICKS = 1
NUM_STATIONS_RECORDED = 1
```

Why these values?

- **Geographic frame.** The stations go from 35.3° N to 38.6° N and from 6.7° W to 1.2° W. The frame covers the sequence and most of the network.
- **Search grid.** The search goes 4.8° around the first station, every 0.6° horizontally and every 10 km in depth: $2 \times 4.8 / 0.6 + 1 = 17$ nodes in latitude and longitude, and 6 in depth, 1734 hypocentres in total. It is coarse, but it is enough to group the picks, and it is fast.
- **Event time window.** 120 s: two picks more than 2 minutes apart never belong to the same event. The three big earthquakes are separated by more than 7 minutes.
- **Travel-time table.** It must cover the largest event–station distance with some margin: 5° (about 550 km) and 50 km of depth, every 0.01° and every 2 km. That gives $500 \times 26 = 13000$ lines (500 distances and 26 depths, from 0 to 50 km), below the limit of REAL of 20000 lines.
- **Thresholds.** An event needs at least 3 P picks and 1 S pick. These are permissive values: with 19 stations we prefer to find weak events and check them later.
- **VELOCITY_MODEL.** Empty: surfquake uses its default 1D model. We will try our own model at the end of Step 4.

!!! warning
    Every range must be a multiple of its step (5.00 / 0.01 and 50 / 2 here) and the table cannot have more than 20000 lines. If not, surfquake stops before running REAL and tells you which value to change.

---

## Step 3: Associate the picks

```bash
surfquake associate -i ./tutorial5/metadata/ES_network.xml -p ./tutorial5/picks -c ./tutorial5/configs/real_config.ini -w ./tutorial5/associate/work -s ./tutorial5/associate/output
```

- `-i` the metadata: REAL needs the coordinates of the stations.
- `-p` the picks folder of Tutorial 5. REAL reads the daily folder `20210126`, and surfquake reads the polarities from the `.txt` pick files of that folder.
- `-c` the config file.
- `-w` the working folder: station file, travel-time table and temporary files.
- `-s` the output folder.

The most important lines of the output are:

```
[INFO] Computing travel-time table with mymodel.nd: 0-5.0 deg every 0.01 deg, 0-50.0 km every 2.0 km (13000 lines)
[INFO] Travel-time table written in 64.9 s: ./tutorial5/associate/work/ttdb.txt
Running real. This may take a while...
Nlat= 17 Nlon= 17 Ndep= 6 Ntotal= 1734
Actual     : Nst 19    Nps 326   Ntb 13000
before first selection: 35
remove duplicate events
after first selection: 7
before second selection: 7
remove suspicious events, outlier picks and duplicate associated picks
after second selection: 6
Relocate the 6 events using a simulated-annealing method
Finished after: 17.9 seconds
[INFO] 316 P-wave polarities read from 2 pick file(s)
```

Let's read them:

- The travel-time table took about 1 minute. It is saved in the working folder together with `ttdb_info.json`, which remembers the model and the grid. If you run `associate` again with the same values, you will see `[INFO] Reusing travel-time table ...` and that minute disappears.
- REAL used 19 stations and 326 picks.
- It found 35 candidates, but most of them were the same earthquake seen from different first stations. After removing duplicates and suspicious events, **6 events** remain.
- The **316 polarities** of PolarCAP were read (the same number we counted in Tutorial 5) and copied to the associated P picks.

---

## Step 4: The output files of the associator

The output folder contains:

```
--associate/output
    --catalog_sel.txt       the events (one line per event)
    --phase_sel.txt         the events and their associated picks
    --hypolocSA.dat         the events relocated by simulated annealing
    --hypophase.dat         the picks in hypoDD/HYPOINVERSE-like format
    --nll_input.txt         the picks of every event in NonLinLoc format (input of locate)
```

### catalog_sel.txt

```
    1   2021 01 26 21:23:46.484    77026.484  3.1643 37.2217  -3.7620   0.00 10.026 1.156   3   1   4   1 210.99
    2   2021 01 26 21:36:33.153    77793.153  2.8679 37.1749  -3.6679   0.00 12.106 0.417  18  16  34  16  61.29
    3   2021 01 26 21:44:18.992    78258.992  4.6401 37.1473  -3.7738   0.00 12.026 0.417  17  15  32  14  76.58
    4   2021 01 26 21:54:55.582    78895.582  4.6707 37.1749  -3.6679   0.00 12.268 0.412  18  15  33  15  61.29
    5   2021 01 26 22:03:40.164    79420.164  4.0228 37.4752  -3.6174   0.00  9.840 0.744   5   5  10   5 217.31
    6   2021 01 26 22:29:25.454    80965.454  3.9772 36.8752  -3.6174  50.00  9.781 0.963   4   5   9   3  89.68
```

The columns are: event number, date, origin time, origin time in seconds from the start of the day, standard deviation of the residuals (s), latitude, longitude, depth (km), median magnitude and its standard deviation (an uncalibrated amplitude magnitude, only useful to compare events), number of P picks, number of S picks, total picks, stations with both P and S, and azimuthal gap (°).

| # | Origin time (UTC) | P | S | Gap (°) | Comment |
|---|---|---|---|---|---|
| 1 | 21:23:46.5 | 3 | 1 | 211 | weak, only 4 picks |
| 2 | 21:36:33.2 | 18 | 16 | 61 | first ML 4.1 |
| 3 | 21:44:19.0 | 17 | 15 | 77 | second ML 4.1 |
| 4 | 21:54:55.6 | 18 | 15 | 61 | ML 4.3 |
| 5 | 22:03:40.2 | 5 | 5 | 217 | weak aftershock |
| 6 | 22:29:25.5 | 4 | 5 | 90 | weak aftershock |

The three big earthquakes are there, at the times we knew, with about 33 picks each. Their REAL epicentres are close to Santa Fe, but notice the values: the latitudes and longitudes jump in steps of the grid, and the depth is 0 km for all of them. That is the coarse grid of REAL. The three weak events have very few picks and large gaps: they may be real aftershocks, but their locations will be poor.

### nll_input.txt

This is the file we will give to NonLinLoc. Every event is a block of picks separated by a blank line:

```
Station_name	Instrument	Component	P_phase_onset	P_phase_descriptor	First_Motion	Date	Hourmin	Seconds	GAU	Err	Coda_duration	Amplitude	Period
EMIJ	?	?	?	P	U	20210126	2136	50.370	GAU	1.00E-01	-1.00E+00	486000000.0	-1.00E+00
EMIJ	?	?	?	S	?	20210126	2137	11.470	GAU	5.00E-01	-1.00E+00	1200000000.0	-1.00E+00
ESPR	?	?	?	P	D	20210126	2137	04.707	GAU	1.00E-01	-1.00E+00	338000000.0	-1.00E+00
ESPR	?	?	?	S	?	20210126	2137	33.717	GAU	5.00E-01	-1.00E+00	1330000000.0	-1.00E+00
EGOR	?	?	?	P	U	20210126	2136	38.370	GAU	4.00E-02	-1.00E+00	8660000000.0	-1.00E+00
...
UMV15	?	?	?	P	U	20210126	2136	33.980	GAU	2.00E-02	-1.00E+00	149000000000.0	-1.00E+00
UMV15	?	?	?	S	?	20210126	2136	35.890	GAU	7.00E-02	-1.00E+00	519000000000.0	-1.00E+00
```

Compare it with the table of polarities of the first earthquake in Tutorial 5 (Step 7): EMIJ and EGOR are **U**, ESPR is **D**. The column `First_Motion` now carries the polarities of PolarCAP, and the S picks keep `?`. The column `Err` is the pick uncertainty in seconds, computed from the PhaseNet probability: confident picks have small errors (0.02–0.1 s) and weak picks have 0.5 s. NonLinLoc uses it to weight every pick.

!!! info "Using your own velocity model in REAL"
    The default model of surfquake is a general crustal model. If you have a model of your region, write it in TauP `.nd` format and set its path in `VELOCITY_MODEL`. This is the Granada model that we will use with NonLinLoc in Step 6, written for TauP (depth, Vp, Vs, density, Qp, Qs; a repeated depth makes a discontinuity, and below the line `mantle` it continues with the default model down to the centre of the Earth):

    ```
        0.00   6.10   3.49   2.70   1456.0   600.0
       11.00   6.10   3.49   2.70   1456.0   600.0
       11.00   6.40   3.66   2.70   1456.0   600.0
       24.00   6.40   3.66   2.70   1456.0   600.0
       24.00   6.90   3.94   2.70   1456.0   600.0
       31.00   6.90   3.94   2.70   1456.0   600.0
    mantle
       31.00   8.00   4.47   3.38   1446.0   600.0
       45.63   8.04   4.47   3.38   1446.0   600.0
       60.00   8.08907   4.47715   3.37688   1447.0   600.0
    ...    (rest of the default model, down to 6371 km)
    ```

    With `VELOCITY_MODEL = ./granada.nd` (a relative path is searched from the folder of the `.ini` file), the table is computed with this model (about 5 minutes the first time, and cached as before) and REAL finds **7 events** instead of 6: the same six plus a weak one at 21:49:24 with 12 picks. The association depends on the model: a model closer to the real Earth explains more picks.

    Avoid low-velocity layers, especially for S: TauP does not find a first arrival for some distances and surfquake stops with the message `No P or S travel time at dist=..., depth=...`.

---

## Step 5: How does NonLinLoc locate an earthquake?

NonLinLoc ([Lomax et al., 2000](http://alomax.free.fr/nlloc/){: target="_blank" rel="noopener noreferrer" }) does not linearise the problem like the classical location programs. It explores the space and computes, for every possible hypocentre $\mathbf{x}$, how probable it is. The steps are:

1. **Velocity grid** (`Vel2Grid`): the velocity model is written on a grid.
2. **Travel-time grids** (`Grid2Time`): for every station and phase, the travel time from the station to every node of the grid. These are computed only once (option `-g`).
3. **Location** (`NLLoc`): for a hypocentre $\mathbf{x}$, the residual of pick $i$ is the observed minus the predicted arrival time, $r_i = t_i^{obs} - (T_0 + t_i^{calc}(\mathbf{x}))$. With Gaussian errors (`METHOD = GAU_ANALYTIC`, [Tarantola and Valette, 1982](https://www.jstage.jst.go.jp/article/jgeo1949/50/1/50_1_159/_article){: target="_blank" rel="noopener noreferrer" }), the origin time $T_0$ is solved analytically and the probability density is

$$
PDF(\mathbf{x}) \propto \exp\left(-\frac{1}{2} \sum_i \frac{r_i^2}{\sigma_i^2}\right)
$$

where $\sigma_i$ is the pick error (`Err`) plus a model error. The **oct-tree** search divides the grid into cells and keeps dividing the most probable ones, so it finds the maximum of the PDF without computing every node.

The result is not only a point: it is a **cloud of probable hypocentres** (`.scat` file). Its size and shape give the location errors.

In surfquake, all of this is done by:

```bash
surfquake locate -i <metadata> -c <nll_config.ini> -o <output_folder> -g
```

---

## Step 6: The velocity model and the grid

### The 1D model

Create the folder `tutorial5/model1D` with two files, `modelP` and `modelS`. Both files have the **same content**: NonLinLoc takes Vp from one and Vs from the other. Each line is a layer, `LAYER depth VpTop VpGrad VsTop VsGrad rhoTop rhoGrad`, with the depth to the top of the layer in km, the velocities in km/s at the top and their gradients in km/s per km. This is the model of the Granada example ([download it here](https://github.com/rcabdia/test_surfquake/tree/main/Granada/inputs/model1D){: target="_blank" rel="noopener noreferrer" }); the first lines describe the crust and the Moho at 31 km:

```
LAYER   0.0  6.1 0.0    3.49  0.0  2.7 0.0
LAYER  11.0  6.4 0.0    3.66  0.0  2.7 0.0
LAYER  24.0  6.9 0.0    3.94  0.0  2.7 0.0
LAYER  31.0  8.0 0.0    4.57  0.0  2.7 0.0
LAYER    45.63   8.0412  0.000118   4.4737  0.000353
LAYER    56.25   8.0425  0.000118   4.4775  0.000353
...
```

### The grid

Create the template and edit it:

```bash
surfquake make_config -c nll_config -o ./tutorial5/configs
```

```
[GRID_CONFIGURATION]
LATITUDE = 36.38
LONGITUDE = -4.70
DEPTH_KM = -3.0
X = 180
Y = 180
Z = 50
DX = 1
DY = 1
DZ = 1
GEO_TRANSFORMATION = SIMPLE
GRID_TYPE = SLOW_LEN
PATH_TO_PICKS = /full/path/to/tutorial5/associate/output/nll_input.txt
PATH_TO_1D_MODEL = /full/path/to/tutorial5/model1D
PATH_TO_3D_MODEL = NONE
MODEL = 1D
P_WAVE_TYPE = TRUE
S_WAVE_TYPE = TRUE
#
[TRAVEL_TIMES_CONFIGURATION]
DISTANCE_LIMIT = 300
GRID = 1D
#
[LOCATION_PARAMETERS]
SEARCH = OCT-TREE
METHOD = GAU_ANALYTIC
```

!!! warning
    Write **full paths** in `PATH_TO_PICKS` and `PATH_TO_1D_MODEL`. NonLinLoc runs inside the output folder, so a relative path would point to the wrong place.

![Screenshot](img/T6_grid.png)
<!-- IMAGE PLACEHOLDER: map with the 19 stations (triangles), the location grid (180 x 180 km, SW corner at 36.38 N, 4.70 W), its centre (37.19 N, 3.70 W) and two circles of 150 and 300 km around the centre. -->

What do these values mean?

- **GEO_TRANSFORMATION = SIMPLE** and **MODEL = 1D**: a flat local grid in km, with the 1D model. (`GLOBAL` uses the global model ak135 and ignores the 1D model; it is for regional and teleseismic events.)
- **LATITUDE, LONGITUDE**: in 1D mode, the origin of the grid is its **south-west corner**. The grid goes $X \cdot DX = 180$ km to the east and $Y \cdot DY = 180$ km to the north, so its centre is at 37.19° N, 3.70° W, right on the sequence. The earthquakes must be inside the grid; the stations do not need to be.
- **DEPTH_KM = -3** and **Z = 50**: the grid goes from 3 km **above** sea level to 47 km depth. The negative top is needed because some stations are high in the mountains (EBER is at 1690 m, EGOR at 1378 m). In NonLinLoc, depths are measured from sea level, so a negative depth means above sea level.
- **DX = DY = DZ = 1** km: the size of the cells.
- **DISTANCE_LIMIT**: only the stations closer than this distance (km) to the **centre of the grid** are used. We start with 300 km: all the stations.
- **P_WAVE_TYPE, S_WAVE_TYPE**: travel times for both phases.

For a 1D model, surfquake computes the travel times on a 2D grid (distance and depth) for every station. The 2D grid is long enough to reach every node of the location grid from every station inside `DISTANCE_LIMIT`, so no station is dropped.

---

## Step 7: The first location

```bash
surfquake locate -i ./tutorial5/metadata/ES_network.xml -c ./tutorial5/configs/nll_config.ini -o ./tutorial5/location/regional -g
```

The option `-g` computes the velocity and travel-time grids (1–2 seconds with this 1D model). For every event NonLinLoc prints how many picks it uses:

```
... 4 observations read, 4 will be used for location (.../location.20210126.212346).
... 34 observations read, 34 will be used for location (.../location.20210126.213633).
... 32 observations read, 32 will be used for location (.../location.20210126.214419).
... 33 observations read, 33 will be used for location (.../location.20210126.215456).
... 10 observations read, 10 will be used for location (.../location.20210126.220346).
... 9 observations read, 9 will be used for location (.../location.20210126.222933).
```

At the end, surfquake writes a summary of all the events in `tutorial5/location/regional/catalog.txt`:

| Origin time (UTC) | RMS (s) | Lat (°) | Lon (°) | Depth (km) | Phases | Gap (°) |
|---|---|---|---|---|---|---|
| 21:23:45.89 | 1.85 | 37.1918 | -3.7450 | 1.7 | 4 | 243 |
| 21:36:33.48 | 1.66 | 37.1524 | -3.7310 | -1.9 | 34 | 72 |
| 21:44:18.84 | 2.39 | 37.1622 | -3.7547 | -1.9 | 32 | 73 |
| 21:54:55.96 | 2.36 | 37.1652 | -3.7551 | -1.9 | 33 | 73 |
| 22:03:42.60 | 1.95 | 37.3685 | -3.6867 | 11.0 | 10 | 208 |
| 22:29:28.53 | 2.48 | 37.1625 | -3.6405 | 31.0 | 9 | 136 |

The epicentres are already better than those of REAL, but two things are wrong:

- The **RMS** of the big events is 1.7–2.4 s. With picks of 0.02–0.1 s of uncertainty, we expect a few tenths of a second.
- The three big earthquakes are at **-1.9 km**, that is, 1.9 km above sea level, at the top of the grid. The search wanted to go even higher. An earthquake stuck at the border of the grid is always a warning.

Let's look at the residuals of the first earthquake (21:36) in its `.hyp` file, sorted by distance:

| Station | Distance (km) | P residual (s) | S residual (s) |
|---|---|---|---|
| UMV15 | 8 | -0.80 | 0.14 |
| EQTA | 26 | -1.48 | -1.05 |
| ELGU | 33 | -0.30 | 1.28 |
| EGOR | 34 | -0.66 | 0.99 |
| EBER | 80 | -0.57 | - |
| E0802 | 102 | -0.86 | -0.72 |
| EMIJ | 113 | -1.67 | 5.56 |
| EADA | 136 | -0.64 | -0.24 |
| ENIJ | 137 | -0.88 | 6.29 |
| EALB | 149 | -1.21 | -0.56 |
| ECAB | 181 | -1.52 | 0.99 |
| ELOR | 183 | 1.90 | 3.40 |
| TLOR | 188 | 1.22 | 4.59 |
| ESPR | 191 | 1.28 | 7.84 |
| EZAR | 195 | 1.30 | 3.62 |
| EMUR | 231 | 1.27 | - |
| ETOB | 251 | 0.33 | 4.16 |
| EMIN | 268 | -1.22 | 7.17 |

The pattern is clear: the P waves arrive **late** at most stations beyond 180 km (positive residuals), and many distant S picks are 3–8 s late. At those distances the first arrivals travel along the Moho (Pn and Sn), and a simple 1D model cannot reproduce the real crust under the Betic Cordillera: the Moho is deeper and changes a lot from place to place. Moreover, PhaseNet often picks the strong later S phases (Sg or Lg) instead of the weak first arrival Sn. To reduce the total misfit, the search moves the hypocentre to where it can absorb part of those errors, and that pushes the earthquakes to the surface.

!!! tip
    The residuals are the best diagnosis of a location. Before trusting a hypocentre, look at them: one or two bad picks give large residuals at one or two stations; a problem of the model gives residuals that grow with the distance or change with the azimuth.

---

## Step 8: Choosing the stations

The simplest solution is to locate with the stations where our model works: the local ones. Change one line of `nll_config.ini`:

```
DISTANCE_LIMIT = 150
```

and locate again (with `-g`, because the list of stations is decided when the travel times are computed):

```bash
surfquake locate -i ./tutorial5/metadata/ES_network.xml -c ./tutorial5/configs/nll_config.ini -o ./tutorial5/location/local -g
```

Now only 9 stations are used: UMV15, EQTA, ELGU, EGOR, EBER, E0802, EMIJ, EADA and ENIJ.

| Origin time (UTC) | RMS (s) | Lat (°) | Lon (°) | Depth (km) | Phases | Gap (°) |
|---|---|---|---|---|---|---|
| 21:36:32.99 | 1.16 | 37.1631 | -3.7185 | -1.8 | 17 | 69 |
| 21:44:18.65 | 1.06 | 37.1790 | -3.7055 | 2.6 | 16 | 66 |
| 21:54:55.44 | 0.73 | 37.1900 | -3.7020 | 4.4 | 17 | 69 |
| 22:03:44.16 | 0.36 | 37.2860 | -3.6875 | 7.9 | 8 | 230 |
| 22:29:32.77 | 0.34 | 37.2224 | -3.6825 | 2.8 | 7 | 192 |

- The RMS of the big events goes down to 0.7–1.2 s, and two of them are no longer at the top of the grid.
- The gap is still small (66–69°): the local stations surround the sequence.
- The event of 21:23 is no longer located: only 2 of its 4 picks are within 150 km, and NonLinLoc needs at least 4 (`WARNING: too few observations to locate (2 available, 4 needed), skipping event.`).

The RMS is still too high. The remaining residuals have a pattern too: the same station has a similar residual in all the earthquakes. EMIJ and ENIJ, for example, have S residuals of +5 to +7 s in every event. This is what **station corrections** are for.

---

## Step 9: Station corrections

Part of every residual does not depend on the earthquake but on the station: the rocks just below it, its altitude, the real structure along the path, or, as with EMIJ and ENIJ, a systematic mistake of the picker. If we locate all the events, the **average residual** of each station and phase is an estimate of that delay. We subtract it from the observations and locate again; after a few iterations the corrections converge.

```bash
surfquake locate -i ./tutorial5/metadata/ES_network.xml -c ./tutorial5/configs/nll_config.ini -o ./tutorial5/location/local_corr -g -s -n 5
```

- `-s` applies station corrections.
- `-n 5` makes 5 iterations: the first one without corrections, and each new one with the corrections of the previous one.

The corrections of the last iteration are in `tutorial5/location/local_corr/loc/last.stat_totcorr`:

```
#         ID      Phase   Nres      TotCorr      StdDev
LOCDELAY  E0802 P 3        0.180022     0.132630
LOCDELAY  E0802 S 3        1.038388     0.132465
LOCDELAY  EADA P 3        0.244063     0.078476
...
LOCDELAY  EMIJ P 3        -1.639817    0.096982
LOCDELAY  EMIJ S 3        4.719214     0.601670
LOCDELAY  ENIJ P 2        0.046997     0.079729
LOCDELAY  ENIJ S 2        7.259544     0.369231
LOCDELAY  EQTA P 5        -0.332629    0.098162
LOCDELAY  EQTA S 5        0.114381     0.172628
LOCDELAY  UMV15 P 5        -0.388898    0.036954
LOCDELAY  UMV15 S 5        0.432356     0.037665
```

`Nres` is the number of residuals used, `TotCorr` the correction in seconds and `StdDev` its spread between events. A small spread means a consistent delay. The new catalog:

| Origin time (UTC) | RMS (s) | Lat (°) | Lon (°) | Depth (km) | Max/Min hor. error (km) | Depth error (km) | Phases | Gap (°) |
|---|---|---|---|---|---|---|---|---|
| 21:36:32.93 | 0.13 | 37.1802 | -3.7011 | 4.1 | 1.1 / 0.9 | 3.2 | 17 | 67 |
| 21:44:18.35 | 0.18 | 37.1857 | -3.6974 | 6.4 | 1.1 / 0.9 | 1.3 | 16 | 68 |
| 21:54:55.53 | 0.13 | 37.1857 | -3.6999 | 1.3 | 1.1 / 0.7 | 2.8 | 17 | 68 |
| 22:03:45.11 | 0.08 | 37.2328 | -3.6883 | 3.3 | 3.6 / 1.0 | 4.0 | 8 | 204 |
| 22:29:33.01 | 0.13 | 37.1937 | -3.6977 | 0.0 | 2.8 / 1.2 | 3.5 | 7 | 158 |

The errors are given at 90% confidence. Now the RMS is 0.1–0.2 s, the three big earthquakes are within 1 km of each other, at 37.18–37.19° N and 3.70° W, and 1–6 km deep. This agrees with what we expected for the sequence (37.19° N, 3.69° W, about 5 km deep): the three big shocks broke almost the same place of the crust, a few kilometres below Santa Fe. The weak events of 22:03 and 22:29 are close to them, but their gaps (158–204°) and their few phases make them much less reliable.

![Screenshot](img/T6_locations.png)
<!-- IMAGE PLACEHOLDER: map comparing the epicentres of the 3 big earthquakes for: REAL (catalog_sel.txt), regional (Step 7), local (Step 8) and local + station corrections (Step 9), with the stations UMV15, EQTA, ELGU and EGOR. Optionally the scatter clouds (.scat) of the final locations. -->

!!! warning
    Station corrections are powerful, but they **absorb any systematic error**, not only the station delays. With only 5 events of the same cluster, a correction of 7 s at ENIJ does not describe the Earth: it hides the fact that PhaseNet picked a later S phase at that station. The corrections improve the **relative** locations of the cluster a lot; the **absolute** location still depends on the velocity model. Use many events, check that the corrections are physically reasonable, and remove the picks that are clearly wrong.

---

## Step 10: The location files

The folder `tutorial5/location/local_corr` contains:

```
--local_corr
    --catalog.txt     the summary of all the events
    --loc             the location files (one set per event)
        --location.20210126.213633.grid0.loc.hyp
        --location.20210126.213633.grid0.loc.hdr
        --location.20210126.213633.grid0.loc.scat
        ......
        --last.stat_totcorr
    --model           velocity grids
    --time            travel-time and take-off angle grids of every station
    --stations        stations used
    --temp            NonLinLoc control files (useful to check the parameters)
```

The `.hyp` file is the complete description of one event. The first earthquake, `location.20210126.213633.grid0.loc.hyp`, starts with:

```
NLLOC ".../location.20210126.213633.grid0" "LOCATED" "Location completed."
GEOGRAPHIC  OT 2021 01 26  21 36 32.929264  Lat 37.180219 Long -3.701078 Depth 4.058594
QUALITY  Pmax 0.111874 MFmin 0.507633 MFmax 16.0571 RMS 0.126006 Nphs 17 Gap 66.8921 Dist 7.30976 ...
STATISTICS  ExpectX 88.574230 Y 88.978468 Z 2.977778  CovXX 0.174849 XY 0.00480035 XZ -0.270439 YY 0.255721 YZ 0.151968 ZZ 3.70839 ...
```

- **GEOGRAPHIC**: origin time and hypocentre (the maximum of the PDF).
- **QUALITY**: RMS, number of phases, gap and distance to the nearest station (`Dist`, 7.3 km: UMV15).
- **STATISTICS**: the mean of the cloud (`ExpectX/Y/Z`, in km inside the grid) and its covariance. The variance in depth (`ZZ`, 3.7 km²) is much larger than in the horizontal (0.17 and 0.26 km²): as usual, the depth is the worst-constrained coordinate.

Then come the phases, one line per pick:

```
PHASE ID Ins Cmp On Pha  FM Date     HrMn   Sec     Err  ErrMag    Coda      Amp       Per  >   TTpred    Res       Weight    StaLoc(X  Y         Z)        SDist    SAzim  RAz  RDip RQual    Tcorr
UMV15  ?    ?    ? P      U 20210126 2136   33.9800 GAU  2.00e-02 ... >    1.4174    0.0195    1.5251   82.2435   92.7640   -0.5490    7.3098 301.17 301.2 122.2  9    -0.3862
EQTA   ?    ?    ? P      U 20210126 2136   36.3270 GAU  2.00e-02 ... >    3.9155   -0.1694    1.5251  111.5999   91.7359   -1.1000   23.2658  83.20  83.2 102.8  9    -0.3484
ELGU   ?    ?    ? P      U 20210126 2136   38.6100 GAU  7.00e-02 ... >    5.8731   -0.0944    1.3723   95.4881   54.2410   -0.7800   35.4358 168.62 168.6  98.3  9    -0.0980
```

After the `>` sign: predicted travel time, residual, weight, station position in the grid, distance (`SDist`, km), azimuth from the event to the station (`SAzim`), and the **direction of the ray when it leaves the hypocentre**: its azimuth (`RAz`) and its dip (`RDip`, measured from the vertical: 0° is straight down, 90° horizontal, more than 90° upwards). The last column, `Tcorr`, is the station correction applied.

Now look at the column `FM`: the **polarities of PolarCAP have survived the whole chain**, pick → polarity → associate → locate. Together with `RAz` and `RDip` they are exactly what we need to draw the first motions on the focal sphere. These are the P polarities of the first earthquake that were used in the location:

| Station | Distance (km) | Polarity | RAz (°) | RDip (°) |
|---|---|---|---|---|
| UMV15 | 7.3 | U | 301.2 | 122.2 |
| EQTA | 23.3 | U | 83.2 | 102.8 |
| ELGU | 35.4 | U | 168.6 | 98.3 |
| EGOR | 37.0 | U | 257.8 | 98.9 |
| E0802 | 98.0 | U | 16.3 | 93.3 |
| EMIJ | 117.1 | U | 234.2 | 84.0 |
| EADA | 134.5 | D | 324.7 | 72.5 |
| ENIJ | 135.0 | D | 99.9 | 72.5 |

The near stations have rays going **up** (RDip > 90°) because the earthquake is deeper than them; the distant ones leave the source downwards and come back as head waves. Notice also that the stations farther than 150 km are still in the file, with their polarities, but with weight 0, distance 0 and `RDip = -1`: they were not used in the location and they have no take-off angle, so the focal mechanism step will skip them.

!!! tip
    This is the price of Step 8: 8 polarities instead of 18 for this event. If you need more polarities for the focal mechanisms, you can try a larger `DISTANCE_LIMIT` together with station corrections, but always check that the locations, and especially the depths, remain stable. A focal mechanism with a wrong depth has wrong take-off angles.

---

## Step 11: Association and location from Python

The same workflow with the library ([RealCore](https://projectisp.github.io/surfquaketutorial.github.io/associate/){: target="_blank" rel="noopener noreferrer" } and [NllManager](https://projectisp.github.io/surfquaketutorial.github.io/locate/){: target="_blank" rel="noopener noreferrer" }):

```python linenums="1"
import os
from surfquakecore.real.real_core import RealCore
from surfquakecore.earthquake_location.run_nll import NllManager, Nllcatalog

if __name__ == "__main__":
    base = os.path.abspath("./tutorial5")
    inventory = os.path.join(base, "metadata", "ES_network.xml")

    # 1. Association: the picks folder contains the daily folder and nll_picks_polarities.txt
    rc = RealCore(inventory,
                  os.path.join(base, "configs", "real_config.ini"),
                  os.path.join(base, "picks"),
                  os.path.join(base, "associate", "work"),
                  os.path.join(base, "associate", "output"))
    rc.run_real()

    # 2. Location with 5 iterations of station corrections
    out = os.path.join(base, "location", "local_corr")
    nll_manager = NllManager(os.path.join(base, "configs", "nll_config.ini"), inventory, out)
    nll_manager.clean_output_folder()
    nll_manager.vel_to_grid()      # velocity grids
    nll_manager.grid_to_time()     # travel-time grids
    for i in range(5):
        print("Location iteration", i + 1)
        nll_manager.run_nlloc(num_iter=i + 1)

    # 3. Summary of all the events
    nll_catalog = Nllcatalog(out)
    nll_catalog.run_catalog(out)
```

Remember that `PATH_TO_PICKS` in `nll_config.ini` must point to `tutorial5/associate/output/nll_input.txt`.

---

## Step 12: The bash script

The whole workflow from Tutorial 5 to here in one [bash script file](https://projectisp.github.io/surfquaketutorial.github.io/bash_script/){: target="_blank" rel="noopener noreferrer" }. Create `run_location.sh`:

```bash
#!/bin/bash
# Activate your conda environment
eval "$(conda shell.bash hook)"
conda activate surfquake  # Replace with the name of your environment

BASE=./tutorial5

# Tutorial 5: picks and polarities
surfquake project -d $BASE/data -s $BASE/project -n granada
surfquake pick -f $BASE/project/granada -o $BASE/picks -pt 0.3 -st 0.3
surfquake polarity -f $BASE/picks/nll_picks.txt -p $BASE/project/granada -o $BASE/picks/nll_picks_polarities.txt -t 0.9

# Tutorial 6: association and location
surfquake associate -i $BASE/metadata/ES_network.xml -p $BASE/picks -c $BASE/configs/real_config.ini -w $BASE/associate/work -s $BASE/associate/output
surfquake locate -i $BASE/metadata/ES_network.xml -c $BASE/configs/nll_config.ini -o $BASE/location/local_corr -g -s -n 5
```

```bash
chmod u+x run_location.sh
./run_location.sh
```

---

## What comes next?

We have five located earthquakes, and every `.hyp` file contains the polarities of PolarCAP with the take-off angles of the rays. That is all we need for the next step: the **focal mechanisms from first motions** with `surfquake focmec` and `surfquake plotmec`. All the events of the folder `loc` are solved at once. See [First Motion Polarity](https://projectisp.github.io/surfquaketutorial.github.io/focmec/){: target="_blank" rel="noopener noreferrer" }.

---

## Discussion

- The **associator** REAL turns loose picks into earthquakes: it searches a coarse grid of hypocentres around the first station and counts the picks that fit. Its locations are only a first guess.
- The **travel-time table** of REAL is computed once and reused. You can compute it with your own model (`VELOCITY_MODEL`, TauP `.nd` format), and the result of the association can change with it.
- The **polarities** of PolarCAP are copied to the associated P picks automatically if `nll_picks_polarities.txt` is in the picks folder, and they reach the location files.
- **NonLinLoc** computes the probability of every possible hypocentre. In 1D mode the grid origin is its **south-west corner**, `DEPTH_KM` must be negative if there are stations above sea level, and `DISTANCE_LIMIT` selects the stations around the centre of the grid.
- Always look at the **residuals**. Here they grow with the distance: beyond about 150 km the 1D model does not explain the first arrivals and PhaseNet often picks later S phases. An event stuck at the border of the grid is a warning.
- Using only the **local stations** and **station corrections** reduces the RMS from about 2 s to 0.1–0.2 s and gathers the three big earthquakes within 1 km, at about 37.18° N, 3.70° W and 1–6 km deep.
- Station corrections absorb any systematic error. They are excellent for relative locations, but they do not fix a wrong model or wrong picks.
- The **depth** is the worst-constrained coordinate, and it controls the take-off angles of the focal mechanisms.

---

## References

Lomax, Anthony, et al. "Probabilistic earthquake location in 3D and layered models: Introduction of a Metropolis-Gibbs method and comparison with linear locations." Advances in Seismic Event Location. Springer, Dordrecht (2000): 101-134.

Tarantola, Albert, and Bernard Valette. "Inverse problems = quest for information." Journal of Geophysics 50.1 (1982): 159-170.

Zhang, Miao, et al. "Rapid earthquake association and location." Seismological Research Letters 90.6 (2019): 2276-2284.
