# <span style="color:darkcyan;"> **Event Analysis: Moment Tensor Inversion Tutorial 10** </span>

In [Tutorial 8](focmec_tutorial.md) we found the focal mechanisms of the Granada earthquakes from the **first-motion polarities**, and in [Tutorial 9](source_tutorial.md) their size from the **S-wave spectra**. Both methods use only a small part of the seismogram: the sign of the first P motion or the amplitude spectrum of a few seconds of S waves. In this last tutorial we use the **whole waveform**: we look for the **moment tensor** that, propagated through an Earth model, reproduces the long-period ground motion recorded at regional stations. The moment tensor gives at the same time the mechanism, the seismic moment and the position and time of the **centroid**, the "centre of mass" of the rupture.

We use the command `mti`, which runs **Bayesian ISOLA** ([Vackář et al., 2017](https://academic.oup.com/gji/article/210/2/693/3747443){: target="_blank" rel="noopener noreferrer" }) on the three big earthquakes of the sequence of **26 January 2021**: 21:36:32, 21:44:18 and 21:54:55 UTC. We will:

1. Understand what a **moment tensor inversion** does, and what the **centroid** is.
2. Choose the **stations** and the **frequency band**.
3. Prepare the **Earth model**.
4. Prepare a **template** config file.
5. Build a **catalog** from the locations and the source parameters, and generate **one config file per event** from it.
6. Run `mti`, saving the **Green's functions**.
7. Read the results: the **log**, the **figures** and the **summary**.
8. Judge the solutions: variance reduction, grid edges, double-couple percentage, and the comparison with Tutorials 8 and 9.
9. Improve the solutions.
10. Add the moment tensors to the final **catalog**.
11. Run everything from **Python** and from a **bash script**.

We keep working in the same folder, `tutorial5`:

```
--tutorial5
    --data
    --metadata
        --ES_network.xml
    --configs
        --Iberia.dat                (new: Earth model for the Green's functions)
        --mti_template.ini          (new)
        --mti                       (created by surfquake: one config file per event)
    --project
        --granada                   (Tutorial 5)
    --location
        --local_corr
            --loc                   (Tutorial 6: .hyp files)
    --source
        --mechanism
            --source_summary.txt    (Tutorial 9)
    --catalog                       (created by surfquake)
    --mti                           (created by surfquake)
```

!!! warning
    The moment tensor inversion is the most demanding step of the whole workflow. For every event, surfquake computes the Green's functions (the response of the Earth model to elementary sources) for **every station** and **every point** of a grid of trial positions, several hundred of them. Read the whole tutorial before running anything, and always save the Green's functions (`--save_green`, Step 6): you will then be able to repeat the inversion with other stations without computing them again.

---

## Step 1: What does a moment tensor inversion do?

An earthquake that is small compared with the wavelengths we look at can be described as a **point source**: a moment tensor $M_{pq}$ (a symmetric 3 × 3 matrix, 6 independent components) acting at one point, the **centroid**, at one time, the **centroid time**. The displacement recorded at a station is then a linear combination of Green's functions:

$$
u_n(t) = \sum_{p,q} M_{pq} \, \left[ G_{np,q} * s \right](t)
$$

where $G_{np,q}$ is the response of the Earth model at the station (component $n$) to a force couple $pq$ at the source, and $s(t)$ is the **source time function** (here a triangle of 2 s, `SOURCE_DURATION`). For a fixed centroid position and time, finding $M_{pq}$ is a **linear** least-squares problem. ISOLA solves it for every point of a grid of positions and for every time shift, and keeps the combination that fits the data best.

The fit is measured by the **variance reduction**:

$$
VR = 1 - \frac{\sum (d - s)^2}{\sum d^2}
$$

where $d$ are the observed and $s$ the synthetic seismograms. $VR = 1$ (100%) is a perfect fit; $VR = 0$ means the synthetics explain nothing.

From the moment tensor we get:

- the **scalar moment** $M_0$ and the **moment magnitude** ([Hanks and Kanamori, 1979](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/JB084iB05p02348){: target="_blank" rel="noopener noreferrer" }):

$$
M_w = \frac{2}{3}\left(\log_{10} M_0 - 9.1\right)
$$

- its decomposition into an **isotropic** part (volume change), a **double couple** (DC, slip on a plane fault) and a **compensated linear vector dipole** (CLVD) ([Jost and Herrmann, 1989](https://pubs.geoscienceworld.org/ssa/srl/article/60/2/37/142195){: target="_blank" rel="noopener noreferrer" }). With `DEVIATORIC = True` the isotropic part is forced to zero (5 independent components), which is the usual choice for tectonic earthquakes. A pure shear rupture is 100% DC;
- the two **nodal planes** (strike, dip and rake) of the double couple, as in Tutorial 8.

Three things make this method different from the first motions of Tutorial 8:

- It uses **low frequencies** (here 0.04–0.08 Hz, periods of 12.5–25 s). At these frequencies the Earth looks simple, and a 1D model can reproduce the waveforms; at higher frequencies the 3D structure (the basin, the topography of the Moho) makes the synthetics wrong.
- It uses **all the components** and the whole waveform, not only one number per station. A few well-placed stations are enough.
- It gives the **centroid**, not the hypocentre: the hypocentre is where the rupture **started** (the first P arrival, Tutorial 6), the centroid is the average position of the slip. For a magnitude 4 the rupture is about 1 km long, so both should be close.

**Bayesian ISOLA** adds two things to the classic ISOLA ([Sokos and Zahradník, 2008](https://www.sciencedirect.com/science/article/pii/S0098300407002476){: target="_blank" rel="noopener noreferrer" }): the noise of every station is measured before the event and used to weight the data (the **covariance matrix**), and the result is a probability distribution, so every parameter comes with its uncertainty. The Green's functions are computed with the discrete wavenumber method ([Bouchon, 1981](https://pubs.geoscienceworld.org/ssa/bssa/article/71/4/959/118344){: target="_blank" rel="noopener noreferrer" }; [Cotton and Coutant, 1997](https://academic.oup.com/gji/article/128/3/676/617652){: target="_blank" rel="noopener noreferrer" }), which gives the complete wavefield, including the near field. Close stations are not a problem.

---

## Step 2: Stations and frequencies

### Which stations?

These are the stations of the project (19 stations), sorted by distance from the epicentre of Tutorial 6:

| Station | Distance (km) | Azimuth (°) | Sensor | Used |
|---|---|---|---|---|
| UMV15 | 7 | 301 | short period (1 s) | no |
| EQTA | 23 | 83 | broadband 120 s | yes |
| ELGU | 35 | 169 | broadband 120 s | yes |
| EGOR | 37 | 258 | broadband 120 s | yes |
| EBER | 79 | 113 | broadband 120 s | yes |
| E0802 | 98 | 17 | broadband 120 s | Step 9 |
| EMIJ | 117 | 235 | broadband 120 s | yes |
| EADA | 134 | 325 | broadband 120 s | yes |
| ENIJ | 135 | 99 | broadband (only Z in the data) | no |
| EALB | 150 | 156 | broadband 120 s | yes |
| ELOR | 180 | 73 | broadband 20 s | yes |
| ECAB | 181 | 304 | broadband 100 s | yes |
| TLOR | 186 | 73 | broadband 120 s | no |
| EZAR | 193 | 66 | broadband 120 s | no |
| ESPR | 195 | 260 | broadband 100 s | yes |
| EMLI | 220 | 162 | broadband 120 s | no |
| EMUR | 230 | 71 | broadband 100 s | no |
| ETOB | 250 | 49 | broadband 120 s | no |
| EMIN | 271 | 285 | broadband 120 s | no |

We use the 10 stations of the reference configuration of the Granada example: three-component **broadband** stations between 20 and 200 km, distributed around the source.

- **UMV15** is a short-period sensor (natural period 1 s): it does not record the 12–25 s periods we need.
- Beyond 200 km the synthetics of a 1D model become less reliable, and the closer stations already cover the azimuths.
- ELOR, TLOR, EZAR and EMUR are all in the same direction (66–73°): one of them (ELOR) is enough.
- There is a **gap in the north**, between EADA (325°) and ELOR (73°). E0802, at 17°, fills it. We leave it out on purpose and add it in Step 9, to see how much the coverage matters.

### Which frequencies?

`MIN_FREQ = 0.04` and `MAX_FREQ = 0.08` Hz.

- The **upper limit** is set by the Earth model: the shorter the period, the more the waveforms depend on details that a 1D model does not have. For regional distances and magnitudes around 4, 0.08–0.1 Hz is a typical upper limit.
- The **lower limit** is set by the signal: a magnitude 4 earthquake radiates little energy at long periods, and below 0.03–0.04 Hz the noise of the broadband stations dominates.
- The earthquakes must be **point sources** in this band. With corner frequencies of about 2 Hz (Tutorial 9) and ruptures of about 1 km, they are: the shortest wavelength (S waves at 0.08 Hz) is about 45 km.

!!! note
    surfquake prepares the waveforms before the inversion: it cuts 10 minutes before and 10 minutes after the origin time, removes the instrument response (velocity, pre-filter 0.010–0.014 Hz) and rotates the horizontal components to N and E. The 10 minutes before the origin are needed for the **noise** of the covariance matrix, and they must be longer than the inversion window (about 200 s with these frequencies). Our data start at 21:00, so the three events have enough noise before them. But the earthquakes are only 8 and 10 minutes apart: the noise windows of 21:44 and 21:54 can contain the waves of the previous earthquake. That makes the noise look stronger than it really is, so those events get slightly less weight on some stations.

---

## Step 3: The Earth model

The Green's functions are computed in a 1D model with the format of ISOLA. Download `Iberia.dat` from the [Granada example](https://github.com/rcabdia/test_surfquake/tree/main/Granada/inputs/model_mti){: target="_blank" rel="noopener noreferrer" } and copy it to `tutorial5/configs`:

```
Crustal model                  IBERIA
number of layers 
   7
Parameters of the layers
depth of layer top(km)   Vp(km/s)    Vs(km/s)    Rho(g/cm**3)    Qp     Qs
      0.0                 6.10       3.490        2.920         300    300
     11.0                 6.40       3.660        2.980         300    300
     24.0                 6.90       3.940        3.080         300    300
     31.0                 8.00       4.570        3.300         300    300
     45.6                 8.04       4.474        3.308         300    300
     56.2                 8.04       4.478        3.309         300    300
     66.9                 8.04       4.481        3.309         300    300
*************************************************************************
```

The crust is the same model we used for the location (Tutorial 6) and for the source parameters (Tutorial 9): 6.1, 6.4 and 6.9 km/s and the Moho at 31 km. Unlike the other models, this one also has the density in g/cm³ and the quality factors $Q_P$ and $Q_S$ of every layer. Keep the format exactly as it is: the header lines, the number of layers and the final line of asterisks.

---

## Step 4: The template config file

A config file of `mti` describes **one event**: its origin, the stations, the inversion parameters and the processing. We will write it once as a **template**, and surfquake will copy it for every event of the catalog, changing only the origin (Step 5).

```bash
surfquake make_config -c mti_config -o ./tutorial5/configs
```

Rename the file to `mti_template.ini` and edit it:

```
[ORIGIN]
ORIGIN_DATE = 26/01/2021 21:36:32.929264
LATITUDE = 37.180219
LONGITUDE = -3.701078
DEPTH_KM = 4.06
MAGNITUDE = 3.6

[STATIONS_AND_CHANNELS]
EQTA = .+
EGOR = .+
ELGU = .+
EBER = .+
EMIJ = .+
EADA = .+
EALB = .+
ECAB = .+
ELOR = .+
ESPR = .+

[MTI_PARAMETERS]
EARTH_MODEL_FILE = /full/path/to/tutorial5/configs/Iberia.dat
LOCATION_UNC = 3000
TIME_UNC = 1.0
DEVIATORIC = True
DEPTH_UNC = 3000
COVARIANCE = True
RUPTURE_VELOCITY = 2500
SOURCE_TYPE = Triangle
MIN_DIST = 5
MAX_DIST = 500
MAX_NUMBER_STATIONS = 20
SOURCE_DURATION = 2

[SIGNAL_PROCESSING]
REMOVE_RESPONSE = True
MAX_FREQ = 0.08
MIN_FREQ = 0.04
RMS_THRESH = 5.0
```

- **[ORIGIN]**: the section of the template is not used, because every event will get its own. It must still be valid. `ORIGIN_DATE` is always **day/month/year** (`26/01/2021 21:36:32.93`); the ISO format (`2021-01-26 21:36:32.93`) is also accepted.
- **[STATIONS_AND_CHANNELS]**: one line per station, with its channels separated by commas or a regular expression. `.+` takes all the channels of the station in the project. For a station with more than one instrument, write the channels explicitly (Step 9).
- **EARTH_MODEL_FILE**: the model of Step 3. Write the **full path**: the file is read from wherever you run the command.
- **LOCATION_UNC** and **DEPTH_UNC** (m): the size of the grid of trial centroids around the hypocentre. surfquake adds the estimated rupture length to them, so with 3000 m the grid has a radius of about 4–5 km. The number of grid points is limited (a few hundred), so a larger grid has a coarser step.
- **TIME_UNC** (s): the time shifts tested around the origin time.
- **DEVIATORIC = True**: no isotropic component (Step 1).
- **COVARIANCE = True**: computes the cross-covariance of the noise between the components of every station, not only the noise of each component.
- **SOURCE_TYPE**, **SOURCE_DURATION**: a triangular source time function of 2 s. **RUPTURE_VELOCITY** (m/s) is used to estimate the rupture length from the magnitude.
- **MIN_DIST**, **MAX_DIST** (km) and **MAX_NUMBER_STATIONS**: stations outside the distance range are not used, and at most 20 stations are kept. With `MIN_DIST = 0` and `MAX_DIST = 0` surfquake chooses the distances from the magnitude.
- **REMOVE_RESPONSE = True**: the instrument response is removed (Step 2).
- **RMS_THRESH**: a component is used only if its signal-to-noise ratio is at least 5. This is an automatic quality control: noisy or broken components are rejected (Step 7).

!!! note
    `MAGNITUDE` is not only informative: surfquake uses it to estimate the rupture length (and therefore the size of the grid and the time shifts) and the expected duration of the signal for the RMS test. A magnitude that is too small gives a grid that is too small.

---

## Step 5: From the catalog to the config files

We could write the three config files by hand, copying the origins from the `.hyp` files. With many events it is better to let surfquake do it in two commands.

### Build the catalog

`buildcatalog` reads the `.hyp` files of the location and, optionally, the summary of the source parameters, and writes a catalog with the origins and the magnitudes (ML and Mw) of every event:

```bash
surfquake buildcatalog -e ./tutorial5/location/local_corr/loc -s ./tutorial5/source/mechanism/source_summary.txt -o ./tutorial5/catalog
```

- `-e` the folder with the `.hyp` files of Tutorial 6.
- `-s` the summary of Tutorial 9: it adds ML and Mw to the events.
- `-o` the output folder. It contains `catalog` (QuakeML), `catalog_obj.pkl` (the catalog for the other commands) and `catalog_surf.txt` (a table).

### Generate one config file per event

`buildmticonfig` selects the events of the catalog and writes a config file for each of them, with the origin and magnitude of the event and everything else from the template:

```bash
surfquake buildmticonfig -c ./tutorial5/catalog/catalog_obj.pkl -t ./tutorial5/configs/mti_template.ini -o ./tutorial5/configs/mti -s "26/01/2021, 21:00:00.0" -e "26/01/2021, 22:30:00.0" -l 36.5 -a 38.0 -d -4.5 -k -3.0 -w -5 -f 30 -g 3.0 -p 7.0
```

- `-c` the catalog, `-t` the template, `-o` the folder for the config files.
- `-s`, `-e` the time window (day/month/year).
- `-l`, `-a`, `-d`, `-k` the minimum and maximum latitude and longitude; `-w`, `-f` the minimum and maximum depth (km); `-g`, `-p` the minimum and maximum magnitude. Give all of them.

The magnitude filter uses the **ML** of each event: with `-g 3.0` we keep the three big earthquakes (ML 4.0–4.2, Tutorial 9) and drop the weak events of 22:03 and 22:29. The folder `tutorial5/configs/mti` now contains one file per event, named after the origin time (day_month_year_hhmmss, the same name as its output folder in Step 6):

```
--configs
    --mti
        --26_01_2021_213632.ini
        --26_01_2021_214418.ini
        --26_01_2021_215455.ini
```

and each one has the origin of Tutorial 6 and the **Mw** of Tutorial 9:

```
[ORIGIN]
origin_date = 26/01/2021 21:36:32.929264
latitude = 37.180219
longitude = -3.701078
depth_km = 4.058594
magnitude = 3.59
...
```

!!! note
    All the dates of `mti` are **day/month/year**: the filters of the command line (`26/01/2021, 21:00:00.0`) and the `ORIGIN_DATE` of the config files (`26/01/2021 21:36:32.93`). `05/03/2021` is always 5 March. If you prefer, write the config dates in ISO format, `2021-01-26 21:36:32.93`. Old config files written month/day/year (`01/26/2021`) are still read, with a warning, when the date is impossible as day/month.

!!! info
    The magnitude of the config file is the spectral Mw of Tutorial 9 (3.5–3.75). The reference configuration of the Granada example used the catalogue magnitudes (4.2–4.5): with a smaller magnitude the estimated rupture is shorter, so the grid of trial centroids is a bit smaller (Step 4).

---

## Step 6: Run the inversion

```bash
surfquake mti -i ./tutorial5/metadata/ES_network.xml -p ./tutorial5/project/granada -c ./tutorial5/configs/mti -o ./tutorial5/mti -s --save_green
```

- `-i` the metadata, to remove the instrument response and to know the coordinates of the stations.
- `-p` the project of Tutorial 5. surfquake takes from it the files of the stations of the config file around each origin time.
- `-c` the folder with the config files (all the `.ini` files are used) or a single config file.
- `-o` the output folder.
- `-s` saves the figures and the HTML report of every event.
- `--save_green` keeps the Green's functions in `output/<event>/green`, to repeat the inversion later without computing them again (Step 9).

The three events are inverted one after the other. The output folder contains one folder per event, named after the origin time (day_month_year_hhmmss), and a summary:

```
--mti
    --26_01_2021_213632
        --inversion.json            all the results, machine readable
        --log.txt                   the report of the inversion
        --index.html                HTML report with all the figures
        --seismo_sharey.png         observed and synthetic seismograms
        --seismo_cova.png           the same, after the noise weighting
        --centroid.png              the best centroid
        --map_sum_top.png ...       the solutions over the grid (map and cross-sections)
        --slice_N-S.png ...         slices of the grid
        --uncertainty.png           mechanisms sampled from the posterior distribution
        --noise.png, spectra.png    noise and spectra of the stations
        --covariance_matrix.png     the covariance matrix
        --green                     the Green's functions (--save_green)
    --26_01_2021_214418
    --26_01_2021_215455
    --summary_mti.txt               one line per event
```

---

## Step 7: Reading the results

The numbers of this step come from the **reference run** of the Granada example (`test_surfquake/Granada/outputs/mti`), made with the same stations, Earth model and frequencies, but with the **catalogue** epicentres and a starting depth of 1 km. Your run, with the locations of Tutorial 6, will give similar but not identical values: the centroid grid is centred on a different point.

### The log of one event

Open `tutorial5/mti/26_01_2021_213632/log.txt`. The first part describes the setup:

```
Grid parameters:
  number of points:  726
  horizontal step:   797 m
  vertical step:   797 m
  grid radius:  4.326 km
  minimal depth:  1.000 km
  maximal depth:  5.326 km
Estimated rupture length:  1.326 km

Grid-search over time:
  min = -1.00 s (-96 samples)
  max =  1.53 s (153 samples)
  step = 0.12 s ( 12 samples)
```

The grid radius is `LOCATION_UNC` (3 km) plus the estimated rupture length (1.3 km). 726 trial positions, every 0.8 km, and 21 time shifts, every 0.12 s. The Green's functions are computed for every position and every station: that is why they take so long.

Then, the components that took part in the inversion:

```
Components used in inversion and their weights
station     	   	 Z 	 N 	 E 	dist	azimuth	fmin	fmax
            	   	   	   	   	(km)    	(deg)	(Hz)	(Hz)
 ES:EQTA    	HH 	1.0	1.0	1.0	  26    	 87	0.04	0.08
 ES:EGOR    	HH 	1.0	1.0	1.0	  35    	255	0.04	0.08
 ES:ELGU    	HH 	1.0	1.0	1.0	  37    	166	0.04	0.08
 ES:EBER    	HH 	1.0	1.0	1.0	  82    	114	0.04	0.08
 ES:EMIJ    	HH 	1.0	1.0	1.0	 116    	233	0.04	0.08
 ES:EADA    	HH 	1.0	1.0	1.0	 131    	326	0.04	0.08
 ES:EALB    	HH 	---	---	---	 153    	156	0.04	0.08
 ES:ECAB    	HH 	1.0	1.0	1.0	 178    	304	0.04	0.08
 ES:ELOR    	HH 	1.0	1.0	1.0	 182    	 74	0.04	0.08
 ES:ESPR    	HH 	1.0	1.0	1.0	 193    	260	0.04	0.08
```

`---` means that the component was **rejected** by the RMS test (`RMS_THRESH`): for this event, the three components of EALB. For 21:44 only its E component passed, and for 21:54 all three. The automatic selection works event by event.

Finally, the solution:

```
Centroid location:
  Centroid time: 2021-01-26 21:36:34
  Lat   37.231   Lon   -3.685   Depth   1.8 km
  ( 3986 m to the north and  3986 m to the east with respect to epicenter)
  Warning: the solution lies on the edge of the grid!
  time:  1.44 s after origin time

  Warning: the solution lies on the edge of the time-grid!
  VR:   16 %
  CN:    6
  MT [ Mrr    Mtt    Mpp    Mrt    Mrp    Mtp  ]:
     [-8.47   7.78   0.69  -4.29  -3.90   1.33 ] * 1e+14

Scalar Moment: M0 =  1.06e+15 Nm (Mw = 4.0)
  DC component:  78 %  CLVD component: -22 %   ISOtropic component: -0 %
  Fault plane 1: strike =  273, dip =  31 , slip-rake = -64
  Fault plane 2: strike =  63, dip =  62 , slip-rake = -105
```

- **Centroid**: the best position and time of the grid.
- **VR**: the variance reduction (Step 1).
- **CN**: the **condition number** of the inversion, the ratio between the largest and smallest singular values of the system. It measures how well the station geometry resolves the 5 components of the moment tensor. Small values (below about 10) are good.
- **MT**: the six components in the r, θ, φ system (up, south, east), in N·m.
- **M0, Mw**, the **DC/CLVD** percentages and the two **nodal planes**.

The **warnings** are important, and we will come back to them in Step 8.

### The summary

`summary_mti.txt` has one line per event, separated by `;`:

```
date_id;lat;long;depth;c_date;c_lat;c_longs;c_depths;mw;mo;rupture_legth;dc;clvd;vr;cn;isotropic_component;mrr;mtt;mpp;mrt;mrp;mtp;plane_1_strike;plane_1_dip;plane_1_slip_rake;plane_2_strike;plane_2_dip;plane_2_slip_rake
```

`lat`, `long`, `depth` are the input origin; `c_date`, `c_lat`, `c_longs`, `c_depths` the centroid. These are the solutions of the three earthquakes:

| Event | Mw | M0 (N·m) | Centroid depth (km) | Strike/Dip/Rake (plane 1) | Strike/Dip/Rake (plane 2) | DC (%) | VR (%) | CN |
|---|---|---|---|---|---|---|---|---|
| 21:36:32 | 3.98 | 1.06e15 | 1.8 | 273/31/−64 | 63/62/−105 | 78 | 16 | 6 |
| 21:44:18 | 3.80 | 5.65e14 | 4.3 | 319/42/−78 | 123/50/−101 | 87 | 21 | 2 |
| 21:54:55 | 4.38 | 4.15e15 | 2.8 | 71/62/−108 | 286/32/−59 | 48 | 23 | 3 |

The three earthquakes are **normal faults**, with planes striking E–W to NW–SE and almost horizontal tension (T) axes oriented N–S to NE–SW (trends of 164°, 220° and 174°), as the first motions of Tutorial 8 already suggested. The 21:54 earthquake is the largest, as in the catalogue and in Tutorial 9.

### The figures

Open `tutorial5/mti/26_01_2021_213632/index.html` in a browser: the report shows the solution and all the figures. The most important one is the comparison of the waveforms.

![Screenshot](img/centroid.png)
<!-- IMAGE PLACEHOLDER: seismo_sharey.png of 26_01_2021_213632: observed (black) and synthetic (red) seismograms, Z/N/E of the 10 stations, 0.04-0.08 Hz, same vertical scale for all stations. -->

![Screenshot](img/uncertainty_mech-0-Mw.png)
<!-- IMAGE PLACEHOLDER: uncertainty.png of 26_01_2021_213632: beachball of the solution with the nodal planes sampled from the posterior distribution, and the histograms of DC, CLVD and Mw. -->

![Screenshot](img/map_sum_W-E.png)
<!-- IMAGE PLACEHOLDER: map_sum_top.png of 26_01_2021_213632: beachballs over the horizontal grid of trial centroids, coloured by VR, showing the best solution on the NE corner of the grid. -->

![Screenshot](img/seismo_cova.png)

- In `seismo_sharey.png` all the stations have the same vertical scale: the near stations (EQTA, EGOR, ELGU) dominate the fit. `seismo_cova.png` shows the data after the noise weighting, which is what the inversion really fits.
- `uncertainty.png` shows mechanisms drawn from the posterior probability. If they all look alike, the mechanism is well constrained.
- The maps and slices show how the fit changes over the grid. A well-resolved centroid is a clear maximum **inside** the grid.

---

## Step 8: How good are the solutions?

A beachball always looks convincing. The numbers of the log tell us how much to trust it.

- **The variance reduction is low** (16–23%). The synthetics explain less than a quarter of the energy of the waveforms. As a rule of thumb, for regional moment tensors of this size VR above about 50% is a good fit; 20–40% means that the mechanism may be right, but it should be checked carefully. Look at the waveforms station by station: a single station with a wrong instrument response or a strong 3D effect can spoil the whole fit.
- **The centroid is on the edge of the grid** in the three events, 4–6 km north (and for two of them east) of the input epicentre. A solution on the edge means that the best point **could be outside** the grid: the grid is too small or the input location too far from the true centroid. The fact that the three events move in the same direction suggests a systematic effect: the 1D model, the input epicentres or the station coverage (the northern gap, Step 2).
- **The time is on the edge of the time grid** for 21:36 (1.44 s after the origin, with a maximum of 1.53 s).
- **The condition number** is small (2–6): the 10 stations resolve the moment tensor well.
- **The double-couple percentage** is 78% and 87% for the first two events, and only **48%** for 21:54. A large CLVD in a small tectonic earthquake is rarely real: it usually means noise, a poor Earth model or a poor station distribution. The mechanism of 21:54 is the least reliable of the three.
- **Uncertainties**: the posterior gives a standard deviation of Mw of 0.02 for 21:36 and 0.12 for 21:44. These uncertainties only include the noise; the errors of the Earth model are not in them.

### Comparison with the first motions (Tutorial 8)

The **Kagan angle** ([Kagan, 1991](https://academic.oup.com/gji/article/106/3/709/635473){: target="_blank" rel="noopener noreferrer" }), the smallest rotation between two mechanisms, between the FOCMEC solutions of Tutorial 8 and these moment tensors is 36° for 21:36, 23° for 21:44 and 72° for 21:54. The two methods agree for the two first earthquakes, and disagree for 21:54, the event with the poorest first-motion solution (Tutorial 8, Step 7) **and** the lowest DC percentage here. Two independent methods, the same doubtful event: that is a strong reason to be careful with it.

### Comparison with the magnitudes (Tutorial 9)

| Event | ML (catalogue) | ML (SourceSpec) | Mw (SourceSpec, no mechanism) | Mw (MTI) |
|---|---|---|---|---|
| 21:36:32 | 4.1 | 4.04 | 3.59 | 3.98 |
| 21:44:18 | 4.1 | 4.00 | 3.53 | 3.80 |
| 21:54:55 | 4.3 | 4.23 | 3.75 | 4.38 |

The Mw of the moment tensor is 0.3–0.6 higher than the spectral Mw, and closer to ML. The order is the same for the three methods: 21:54 is the largest. Both Mw are "correct" within their assumptions, but they use different data (long-period waveforms versus high-frequency S spectra), different models and different corrections. For 21:54, with only 48% DC and a doubtful mechanism, the MTI magnitude is also less reliable.

---

## Step 9: Improving the solutions

There are two kinds of changes, and they cost very different amounts of computation.

### Changes that reuse the Green's functions

Removing **stations or components** does not change the Green's functions of the others. Edit the config file of the event, remove the station (or replace `.+` by the good components) and run with `--use_pre_green`:

```bash
cp -r ./tutorial5/mti ./tutorial5/mti_first_run
surfquake mti -i ./tutorial5/metadata/ES_network.xml -p ./tutorial5/project/granada -c ./tutorial5/configs/mti -o ./tutorial5/mti -s --use_pre_green
```

The Green's functions are read from `tutorial5/mti/<event>/green`, so the output folder **must be the same** as in the first run, and the results are overwritten: copy the first run before (`mti_first_run`), to compare.

!!! warning
    With `--use_pre_green` do **not** change the frequencies, the Earth model, the grid (`LOCATION_UNC`, `DEPTH_UNC`, `TIME_UNC`), the origin or the magnitude. The Green's functions depend on all of them, and the inversion would use functions that do not correspond to the config file.

### Changes that need new Green's functions

Everything else needs a new run with `--save_green`, in a **new output folder**. Change one thing at a time, and compare the VR, the centroid and the DC percentage with the first run.

**1. A larger grid.** The centroids are on the edge: let the grid grow, for example `LOCATION_UNC = 6000`, `DEPTH_UNC = 5000` and `TIME_UNC = 2.0`. The step of the grid will be coarser, because the number of points is limited. If the new centroid is **inside** the grid, the problem was the size of the grid; if it is again on the edge, the problem is elsewhere.

**2. A station in the north.** Add E0802 (98 km, azimuth 17°) to close the northern gap. This station has two instruments, a short-period (EH) and a broadband (HH), so write the channels explicitly:

```
[STATIONS_AND_CHANNELS]
...
E0802 = HHZ, HHN, HHE
```

If the centroids move back towards the epicentre, the northern gap was biasing them.

**3. Other frequency bands.** For example 0.03–0.07 Hz or 0.05–0.10 Hz. A mechanism that changes a lot with the band is not robust.

Every test above makes a new set of config files. Keep each set in its own folder (for example `configs/mti_grid6km`) and run each one with its own output folder (`-o ./tutorial5/mti_grid6km`). To change all the events at once, edit the **template** and run `buildmticonfig` again.

!!! tip
    Start with one event: give `-c` a single config file instead of the folder. When a setting works for 21:44, the best-recorded event, apply it to the others.

---

## Step 10: The final catalog

`buildcatalog` can also read the moment tensors. Run it again with `-m`, and the catalog now contains, for every event, the origin, ML and Mw, and the focal mechanism and moment tensor:

```bash
surfquake buildcatalog -e ./tutorial5/location/local_corr/loc -s ./tutorial5/source/mechanism/source_summary.txt -m ./tutorial5/mti/summary_mti.txt -o ./tutorial5/catalog_final
```

The moment tensors are matched to the events by the origin time. That is why it is important to build the MTI config files from the same catalog (Step 5): the origin times are identical. The catalog is written in QuakeML (`catalog`), ready for other programs, and as `catalog_obj.pkl` for the other commands of surfquake ([Manage Catalog](https://projectisp.github.io/surfquaketutorial.github.io/manage_catalog/){: target="_blank" rel="noopener noreferrer" }).

---

## Step 11: Moment tensors from Python

```python linenums="1"
import os
from surfquakecore.project.surf_project import SurfProject
from surfquakecore.utils.manage_catalog import BuildCatalog
from surfquakecore.moment_tensor.mti_parse import BuildMTIConfigs, WriteMTI, read_isola_result
from surfquakecore.moment_tensor.sq_isola_tools.sq_bayesian_isola import BayesianIsolaCore

if __name__ == "__main__":
    base = os.path.abspath("./tutorial5")
    loc_folder = os.path.join(base, "location", "local_corr", "loc")
    source_summary = os.path.join(base, "source", "mechanism", "source_summary.txt")
    inventory = os.path.join(base, "metadata", "ES_network.xml")
    configs = os.path.join(base, "configs", "mti")
    output = os.path.join(base, "mti")

    # 1. Catalog from the locations and the source parameters
    catalog_folder = os.path.join(base, "catalog")
    os.makedirs(catalog_folder, exist_ok=True)
    BuildCatalog(loc_folder=loc_folder, output_path=catalog_folder,
                 source_summary_file=source_summary).build_catalog_loc()

    # 2. One config file per event (ML >= 3)
    os.makedirs(configs, exist_ok=True)
    bmc = BuildMTIConfigs(catalog_file_path=os.path.join(catalog_folder, "catalog_obj.pkl"),
                          mti_config=os.path.join(base, "configs", "mti_template.ini"),
                          output_path=configs)
    bmc.write_mti_ini_file(starttime="26/01/2021, 21:00:00.0", endtime="26/01/2021, 22:30:00.0",
                           lat_min=36.5, lat_max=38.0, lon_min=-4.5, lon_max=-3.0,
                           depth_min=-5.0, depth_max=30.0, mag_min=3.0, mag_max=7.0)

    # 3. Inversion of all the events, saving the Green's functions
    sp = SurfProject.load_project(os.path.join(base, "project", "granada"))
    bic = BayesianIsolaCore(project=sp, inventory_file=inventory, output_directory=output,
                            save_plots=True, save_green=True)
    bic.run_inversion(mti_config=configs)

    # 4. Summary and results of every event
    WriteMTI(output).mti_summary()
    for event in sorted(os.listdir(output)):
        result_file = os.path.join(output, event, "inversion.json")
        if os.path.isfile(result_file):
            result = read_isola_result(result_file)
            print(event, result["scalar"]["mw"], result["centroid"]["vr"],
                  result["scalar"]["plane_1_strike"], result["scalar"]["plane_1_dip"],
                  result["scalar"]["plane_1_slip_rake"])

    # 5. Final catalog with the moment tensors
    final = os.path.join(base, "catalog_final")
    os.makedirs(final, exist_ok=True)
    BuildCatalog(loc_folder=loc_folder, output_path=final, source_summary_file=source_summary,
                 mti_summary_file=os.path.join(output, "summary_mti.txt")).build_catalog_loc()
```

`run_inversion` also accepts a single config file or a `MomentTensorInversionConfig` object ([Moment Tensor Inversion](https://projectisp.github.io/surfquaketutorial.github.io/mti/){: target="_blank" rel="noopener noreferrer" }). To repeat the inversion with the saved Green's functions, create `BayesianIsolaCore` with `use_precalculated_Green=True` and the same output directory.

---

## Step 12: The bash script

The whole event-analysis chain of the Tutorial Book, from the continuous data to the moment tensors, in one [bash script file](https://projectisp.github.io/surfquaketutorial.github.io/bash_script/){: target="_blank" rel="noopener noreferrer" }. Create `run_mti.sh`:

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

# Tutorial 8: focal mechanisms from first motions
surfquake focmec -d $BASE/location/local_corr/loc -a 1 -m 20000 -o $BASE/focmec

# Tutorial 9: source parameters (edit focmec_catalog_good.txt from focmec_catalog.txt first)
surfquake source -i $BASE/metadata/ES_network.xml -p $BASE/project/granada -c $BASE/configs/sspec_config.conf -l $BASE/location/local_corr/loc -m $BASE/configs/earth_model.txt -f $BASE/focmec/focmec_catalog_good.txt -o $BASE/source/mechanism

# Tutorial 10: moment tensors
surfquake buildcatalog -e $BASE/location/local_corr/loc -s $BASE/source/mechanism/source_summary.txt -o $BASE/catalog
surfquake buildmticonfig -c $BASE/catalog/catalog_obj.pkl -t $BASE/configs/mti_template.ini -o $BASE/configs/mti -s "26/01/2021, 21:00:00.0" -e "26/01/2021, 22:30:00.0" -l 36.5 -a 38.0 -d -4.5 -k -3.0 -w -5 -f 30 -g 3.0 -p 7.0
surfquake mti -i $BASE/metadata/ES_network.xml -p $BASE/project/granada -c $BASE/configs/mti -o $BASE/mti -s --save_green
surfquake buildcatalog -e $BASE/location/local_corr/loc -s $BASE/source/mechanism/source_summary.txt -m $BASE/mti/summary_mti.txt -o $BASE/catalog_final
```

```bash
chmod u+x run_mti.sh
./run_mti.sh
```

---

## Discussion

- A **moment tensor inversion** fits the long-period waveforms of regional stations with synthetics computed in a 1D Earth model. It gives the mechanism, the seismic moment and the **centroid**, the average position and time of the rupture.
- Choose **broadband, three-component** stations well distributed around the source, and a **frequency band** where the signal is above the noise and the 1D model is good enough (0.04–0.08 Hz for magnitude 4 at 20–200 km).
- `buildcatalog` and `buildmticonfig` turn the results of the location and the source parameters into one config file per event. A single **template** controls the inversion of all of them.
- The **Green's functions** are the expensive part. Save them with `--save_green`, and use `--use_pre_green` only to remove stations or components.
- Judge every solution: **VR** (fit), **CN** (geometry), **DC percentage**, the **grid-edge warnings** and the **uncertainty** plots. A centroid on the edge of the grid is not a result yet.
- The three Granada earthquakes are **normal faults**, Mw 3.8–4.4, in agreement with the first motions for the two best-recorded events (Kagan angles of 23–36°). The 21:54 earthquake, with 48% DC and a 72° disagreement with the first motions, needs more work: a larger grid, a better station coverage and other frequency bands.
- With the moment tensors, the event-analysis chain of the Tutorial Book is complete: from continuous data to picks, polarities, locations, focal mechanisms, source parameters and moment tensors, all in one catalog.

---

## References

Bouchon, Michel. "A simple method to calculate Green's functions for elastic layered media." Bulletin of the Seismological Society of America 71.4 (1981): 959-971.

Cotton, Fabrice, and Olivier Coutant. "Dynamic stress variations due to shear faults in a plane-layered medium." Geophysical Journal International 128.3 (1997): 676-688.

Hanks, Thomas C., and Hiroo Kanamori. "A moment magnitude scale." Journal of Geophysical Research 84.B5 (1979): 2348-2350.

Jost, M. L., and R. B. Herrmann. "A student's guide to and review of moment tensors." Seismological Research Letters 60.2 (1989): 37-57.

Kagan, Yan Y. "3-D rotation of double-couple earthquake sources." Geophysical Journal International 106.3 (1991): 709-716.

Sokos, Efthimios N., and Jiří Zahradník. "ISOLA a Fortran code and a Matlab GUI to perform multiple-point source inversion of seismic data." Computers & Geosciences 34.8 (2008): 967-977.

Vackář, Jiří, et al. "Bayesian ISOLA: new tool for automated centroid moment tensor inversion." Geophysical Journal International 210.2 (2017): 693-705.
