# <span style="color:darkcyan;"> **Event Analysis: Source Parameters Tutorial 9** </span>

At the end of [Tutorial 8](focmec_tutorial.md) we had, for the Granada sequence of **26 January 2021**, the hypocentres of five earthquakes ([Tutorial 6](location_tutorial.md)) and a catalog of focal mechanisms. We know **where** and **how** the faults slipped. In this tutorial we answer **how big** the earthquakes were and **how** they broke: the seismic moment and the moment magnitude, the size of the rupture, the stress drop, the radiated energy and the attenuation along the paths. We use the command `source`, which runs **SourceSpec** ([Satriano, 2023](https://doi.org/10.5281/zenodo.3688587){: target="_blank" rel="noopener noreferrer" }) on the waveforms of every located event. We will:

1. Understand how the **displacement spectrum** of the S waves gives the source parameters.
2. Prepare the **inputs**: the locations, the waveforms, the metadata and an Earth model.
3. Prepare the SourceSpec **config file**.
4. Run `source` and read the **summary** of all the events.
5. Look at the results of **one event**, station by station.
6. Add the **focal mechanisms** of Tutorial 8 to compute the radiation pattern.
7. Judge the results: magnitudes, stress drops and weak events.
8. Run everything from **Python** and from a **bash script**.

We keep working in the same folder, `tutorial5`:

```
--tutorial5
    --data
    --metadata
        --ES_network.xml
    --configs
        --sspec_config.conf         (new)
        --earth_model.txt           (new)
    --project
        --granada                   (Tutorial 5)
    --location
        --local_corr
            --loc                   (Tutorial 6: .hyp files)
    --focmec
        --focmec_catalog.txt        (Tutorial 8)
        --focmec_catalog_good.txt   (new: only the trusted mechanisms)
    --source                        (created by surfquake)
```

!!! note
    With the fast inversion algorithm of this tutorial (`TNC`), the five events take about 2 minutes, most of it spent making the figures.

---

## Step 1: From spectra to source parameters

Far from the source, the **displacement spectrum** of an S wave has a simple shape (the **Brune model**, [Brune, 1970](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/JB075i026p04997){: target="_blank" rel="noopener noreferrer" }):

$$
\Omega(f) = \frac{\Omega_0 \, e^{-\pi f t^*}}{1 + (f/f_c)^2}
$$

- At low frequencies the spectrum is flat, with level $\Omega_0$. This **plateau** is proportional to the **seismic moment** $M_0$, the size of the earthquake.
- Above the **corner frequency** $f_c$ the spectrum decays as $f^{-2}$. Small earthquakes have high corner frequencies; large ones have low corner frequencies.
- The term $e^{-\pi f t^*}$ is the **attenuation** along the path: $t^* = T / Q$, the travel time divided by the quality factor $Q$ of the rocks.

SourceSpec computes the spectrum of the S wave at every station, removes the instrument response, corrects it for the geometrical spreading, and fits this model to find $\Omega_0$, $f_c$ and $t^*$. From them:

$$
M_0 = \frac{4 \pi \rho \beta^3 \, r \, \Omega_0}{F \, R_{\theta\phi}}, \qquad M_w = \frac{2}{3}\left(\log_{10} M_0 - 9.1\right)
$$

where $\rho$ and $\beta$ are the density and the S velocity at the source, $r$ the hypocentral distance (for a geometrical spreading $1/r$), $F = 2$ the amplification of the free surface and $R_{\theta\phi}$ the **radiation pattern**: how much S energy the fault sends towards that station. Without a focal mechanism, SourceSpec uses an average value (0.62 for S waves).

The corner frequency gives the **radius** of the rupture, $a = k \beta / f_c$ (with $k = 0.3724$ for S waves, [Madariaga, 1976](https://pubs.geoscienceworld.org/ssa/bssa/article/66/3/639/117482){: target="_blank" rel="noopener noreferrer" }), and the radius and the moment give the **static stress drop**:

$$
\Delta\sigma = \frac{7}{16} \frac{M_0}{a^3}
$$

The **radiated energy** $E_r$ is computed by integrating the squared velocity spectrum. And, as a bonus, SourceSpec measures the maximum amplitude on simulated Wood-Anderson seismograms and gives the **local magnitude** $M_L$.

Every station gives one estimate. The values of the event are a (weighted) average of the stations.

---

## Step 2: The inputs

`surfquake source` needs:

- the **project** (`-p`), to read the waveforms: `tutorial5/project/granada`;
- the **metadata** (`-i`), to remove the instrument response: `ES_network.xml`;
- the **locations** (`-l`): the folder with the `.hyp` files of Tutorial 6. surfquake reads every event, its picks and the take-off angles of the rays. The summary files of NonLinLoc (`last.hyp`, `location.sum.grid0.loc.hyp`) are skipped;
- the **config file** of SourceSpec (`-c`);
- optionally, an **Earth model** (`-m`) and the **focal mechanisms** (`-f`).

### The Earth model

SourceSpec needs the velocities and the density **at the source**, because $M_0$ depends on $\rho \beta^3$. Instead of a single value in the config file, we give surfquake the same 1D model that we used for the location in Tutorial 6, as a table. Create `tutorial5/configs/earth_model.txt`:

```
top_depth_km;vp;vs;rho
0.0;6.1;3.49;2700
11.0;6.4;3.66;2700
24.0;6.9;3.94;2700
31.0;8.0;4.57;3300
```

The columns are the depth of the top of each layer (km), Vp and Vs (km/s) and the density (kg/m³). Every event takes the values of the layer that contains its hypocentre: our earthquakes (1–6 km deep) are in the first layer, with $V_s$ = 3.49 km/s and $\rho$ = 2700 kg/m³.

---

## Step 3: The config file

```bash
surfquake make_config -c sspec_config -o ./tutorial5/configs
```

The SourceSpec config file is long, and every parameter is explained in it ([SourceSpec documentation](https://sourcespec.readthedocs.io/en/stable/){: target="_blank" rel="noopener noreferrer" }). We keep the default values except one, and these are the ones that matter most:

```
# Waves and windows
wave_type = S
noise_pre_time = 6.0
win_length = 5.0

# Geometrical spreading
geom_spread_model = r_power_n
geom_spread_n_exponent = 1.0

# Radiation pattern (used when there is no focal mechanism)
rpp = 0.52
rps = 0.62

# Inversion
weighting = noise
inv_algorithm = TNC
t_star_0 = 0.045
t_star_min_max = 0.001, 0.25

# Local magnitude
compute_local_magnitude = True
a = 1.0
b = 0.00301
c = 3.0

# Output
plot_save = True
plot_save_format = png
html_report = True
```

- **wave_type = S**: the source parameters are estimated from the S waves, which carry most of the energy. The window starts 1 s before the S arrival (`signal_pre_time`) and is 5 s long; the noise window is taken 6 s before the P arrival, to compute the signal-to-noise ratio.
- **geom_spread_model = r_power_n** with **n = 1**: body waves spreading as $1/r$.
- **inv_algorithm = TNC**: the truncated Newton algorithm, a local optimisation with bounds. It is **very fast**. The default `GS` (grid search) and `IS` (importance sampling) explore the whole parameter space and give better uncertainties, but they are much slower. TNC is a good choice to explore data and to tune the config; for the final results you can switch to `GS` or `IS`.
- **weighting = noise**: frequencies with a better signal-to-noise ratio have more weight in the fit.
- **t_star_0** and **t_star_min_max**: the starting value and the limits of $t^*$.
- **a, b, c**: the coefficients of the local magnitude, $M_L = \log_{10} A + a \log_{10}(R/100) + b (R - 100) + c$ (the default values of California).

So the only change is:

```
inv_algorithm = TNC
```

!!! note
    `vp_source`, `vs_source`, `rho_source` and `layer_top_depths` are not used: the Earth model of Step 2 replaces them.

---

## Step 4: Run it

```bash
surfquake source -i ./tutorial5/metadata/ES_network.xml -p ./tutorial5/project/granada -c ./tutorial5/configs/sspec_config.conf -l ./tutorial5/location/local_corr/loc -m ./tutorial5/configs/earth_model.txt -o ./tutorial5/source/no_mechanism
```

- `-i` the metadata.
- `-p` the project.
- `-c` the SourceSpec config file.
- `-l` the folder with the `.hyp` files.
- `-m` the Earth model.
- `-o` the output folder.

The output folder contains one folder per event and a summary:

```
--source/no_mechanism
    --20210126_213633
        --....ssp.out              results of every station
        --....ssp.yaml             all the results, machine readable
        --....ssp.00.png           spectra and fits
        --....traces.00.png        the waveforms and the windows
        --....boxplot.png          the spread of the station estimates
        --....stacked_spectra.png  all the spectra together
        --index.html               HTML report of the event
        --source_spec.conf         the config used
    --20210126_214419
    --......
    --source_summary.txt           one line per event
```

### The summary

`source_summary.txt` has one line per event, separated by `;`. These are the main columns:

| Event | Mw | ML | $M_0$ (N·m) | $f_c$ (Hz) | Radius (m) | $\Delta\sigma$ (MPa) | $t^*$ (s) | $Q_0$ | $E_r$ (J) | Stations |
|---|---|---|---|---|---|---|---|---|---|---|
| 21:36:32 | 3.59 ± 0.23 | 4.04 | 3.0e14 | 2.17 | 443 | 1.49 | 0.052 | 607 | 2.3e9 | 19 |
| 21:44:18 | 3.53 ± 0.24 | 4.00 | 2.4e14 | 2.03 | 527 | 0.60 | 0.052 | 588 | 1.5e9 | 19 |
| 21:54:55 | 3.75 ± 0.26 | 4.23 | 3.1e14 | 1.92 | 553 | 1.40 | 0.053 | 511 | 7.5e9 | 19 |
| 22:03:45 | 1.68 ± 0.43 | 2.16 | 4.2e11 | 6.64 | 199 | 0.01 | 0.020 | 993 | 6.0e5 | 5 |
| 22:29:33 | 1.72 | 1.05 | 4.8e11 | 7.14 | 182 | 0.03 | 0.028 | 84 | 1.3e5 | 1 |

The complete list of columns is:

```
date_id;lats;longs;depths;Mw;Mw_error;ML;ML_error;Mo;Mo_std;radius;radius_std;Er;Er_std;ssd;ssd_std;fc;fc_std;t_star;t_star_std;Qo;Qo_std;sigma_a;sigma_a_std
```

What do we learn?

- The **local magnitudes** of the three big earthquakes, 4.04, 4.00 and 4.23, are very close to the catalogue values of the sequence (ML 4.1, 4.1 and 4.3, Tutorial 5).
- Their **moment magnitudes** are smaller, 3.5–3.75. For moderate earthquakes it is common that $M_w$ and $M_L$ differ by a few tenths, because they measure different things: $M_L$ is the peak amplitude of a short-period (Wood-Anderson) seismogram, $M_w$ the low-frequency plateau of the spectrum.
- The corner frequencies, about 2 Hz, give ruptures of **450–550 m** of radius and stress drops of **0.6–1.5 MPa**, typical values for shallow crustal earthquakes.
- The 21:54 earthquake is the largest of the three, as in the catalogue.
- $t^* \approx 0.05$ s and $Q_0 \approx 500$–$600$ describe the attenuation along the paths.

---

## Step 5: One event, station by station

Open `tutorial5/source/no_mechanism/20210126_213633/index.html` in a browser: it is a report with all the figures of the first earthquake. The file `.ssp.out` lists the results of every station. These are some of them:

```
  ES.E0802..HHH broadb   Mw  3.571   fc  4.115   t_star  0.048   Qo   597.4   Mo 2.861e+14   ssd 3.973e+00   ra  315.807   hyp_dist  98.266   az  16.926   Er 9.189e+09
  ES.EBER..HHH broadb    Mw  3.548   fc  2.311   t_star  0.072   Qo   325.6   Mo 2.641e+14   ssd 6.496e-01   ra  562.407   hyp_dist  78.909   az 113.215   Er 1.401e+09
  ES.EGOR..HHH broadb    Mw  3.890   fc  3.502   t_star  0.058   Qo   195.5   Mo 8.602e+14   ssd 7.363e+00   ra  371.125   hyp_dist  37.515   az 258.022  *Er 5.566e+10
  ES.ELGU..HHH broadb    Mw  3.793   fc  4.357   t_star  0.042   Qo   268.4   Mo 6.156e+14   ssd 1.015e+01   ra  298.273   hyp_dist  35.629   az 169.156   Er 4.742e+10
  ES.EMIN..HHH broadb    Mw  3.222   fc  3.048   t_star  0.059   Qo  1211.8   Mo 8.560e+13   ssd 4.831e-01   ra  426.392   hyp_dist 270.814   az 284.829   Er 3.125e+08
  ES.ELOR.00.HHH broadb  Mw  3.892   fc  0.836   t_star  0.031  *Qo  1769.4   Mo 8.677e+14   ssd 1.011e-01  *ra 1554.403   hyp_dist 180.536   az  73.016   Er 1.025e+09
```

- `HHH` means the two horizontal components combined: the S wave is mostly horizontal.
- The station estimates of $M_w$ go from 3.2 to 3.9. This spread is normal: the radiation pattern, the site effects and the paths are different for every station.
- An asterisk (`*`) marks an **outlier**: a value far from the others, which is not used in the average. ELOR gives a corner frequency of only 0.8 Hz and a radius of 1.5 km; it is rejected.
- The near stations (EGOR, ELGU) give higher corner frequencies than the distant ones (EMIN, ELOR): at large distances the attenuation removes the high frequencies, and a poorly corrected attenuation can be confused with a lower corner frequency. This is the classic trade-off between $f_c$ and $t^*$.

![Screenshot](img/T9_spectra.png)
<!-- IMAGE PLACEHOLDER: ...ssp.00.png of 20210126_213633: displacement spectra of some stations with the noise spectrum and the Brune fit, showing Omega_0, fc and the f^-2 decay. -->

![Screenshot](img/T9_boxplot.png)
<!-- IMAGE PLACEHOLDER: ...boxplot.png of 20210126_213633: spread of Mw, fc, t_star, ssd... over the stations, with the outliers. -->

!!! info
    The summary uses the **weighted mean** of the stations (`reference_statistics = weighted_mean`), where the stations with smaller uncertainties have more weight. For the 21:36 earthquake, the simple mean of $M_w$ is 3.72 and the weighted mean 3.59. Both are stored in the `.ssp.yaml` file, together with the percentiles.

---

## Step 6: Adding the focal mechanisms

With the average radiation pattern (0.62), SourceSpec assumes that every station receives the same fraction of the S energy. With a focal mechanism, it can compute the real radiation pattern for every station, from the strike, dip and rake and the take-off angle of the ray (from the `.hyp` file).

In Tutorial 8 we decided that only the mechanisms of 21:36 and 21:44 are reliable. Make a copy of the catalog with only those two lines, `tutorial5/focmec/focmec_catalog_good.txt`:

```
date_id;latitude;longitude;depth_km;plane_1_strike;plane_1_dip;plane_1_slip_rake;...
2021-01-26 21:36:32.929264;37.180219;-3.701078;4.058594;318.27;24.81;-51.92;...
2021-01-26 21:44:18.350516;37.185721;-3.697399;6.445312;336.31;56.17;-53.0;...
```

and run again with `-f`:

```bash
surfquake source -i ./tutorial5/metadata/ES_network.xml -p ./tutorial5/project/granada -c ./tutorial5/configs/sspec_config.conf -l ./tutorial5/location/local_corr/loc -m ./tutorial5/configs/earth_model.txt -f ./tutorial5/focmec/focmec_catalog_good.txt -o ./tutorial5/source/mechanism
```

Every hypocentre takes the mechanism whose `date_id` is closest to its origin time, within `--mech_tolerance` (2 s by default). The other events keep the average radiation pattern. The output starts with:

```
Focal mechanisms: 2 of 5 events matched (tolerance 2 s)
20210126_213633 2021-01-26T21:36:32.929264Z 37.180219 -3.701078 4.058594  mechanism strike/dip/rake 318.3/24.8/-51.9
  takeoff angles for the radiation pattern: NonLinLoc hyp (RDip, 17 station/phase values)
```

and for every station:

```
ES.E0802..HHE: S radiation pattern from focal mechanism: 0.66
ES.EADA..HHE: S radiation pattern from focal mechanism: 0.72
ES.EALB..HHE: S radiation pattern from focal mechanism: 0.80
ES.EBER..HHE: S radiation pattern from focal mechanism: 0.33
ES.ECAB..HHE: S radiation pattern from focal mechanism: 0.47
ES.EGOR..HHE: S radiation pattern from focal mechanism: 0.39
```

The radiation pattern now goes from 0.33 (EBER, close to a nodal direction of S) to 0.80 (EALB), instead of 0.62 everywhere. A station with a small radiation pattern receives less energy, so its spectrum is corrected upwards, and the other way round.

| Event | Mw (no mechanism) | Mw (mechanism) | $f_c$ (Hz) | $\Delta\sigma$ (MPa) | $E_r$ (J) |
|---|---|---|---|---|---|
| 21:36:32 | 3.59 | 3.57 | 2.17 → 2.21 | 1.49 → 1.43 | 2.3e9 → 3.5e9 |
| 21:44:18 | 3.53 | 3.54 | 2.03 → 1.92 | 0.60 → 0.58 | 1.5e9 → 2.6e9 |

The magnitudes change by only 0.01–0.02. With 19 stations well distributed around the source, the radiation patterns above and below 0.62 compensate each other, and the average 0.62 is a good approximation. The radiated energy changes more (up to 70%), because it depends on the high frequencies of each station. The focal mechanism matters more when there are **few stations**, or when they are all on the same side of the source.

---

## Step 7: How reliable are the results?

- **The three big earthquakes** (19 stations each) are well determined: the uncertainty of $M_w$ is about 0.25, and $M_L$ agrees with the catalogue.
- **The event of 22:03** was recorded by only 5 stations with enough signal: $M_w$ 1.7 ± 0.4. It is a small aftershock, but with so few stations and such a large uncertainty its corner frequency and stress drop (0.01 MPa) are only indicative.
- **The event of 22:29** has only **one station** (UMV15): there is no uncertainty, $Q_0$ = 84 and $M_L$ = 1.05 differs from $M_w$ = 1.72. Do not use it.

Compare also with the **moment tensor inversion** of the same earthquakes (next tutorial), which gives $M_w$ 4.0, 3.8 and 4.4. The spectral $M_w$ is 0.3–0.6 lower. Both methods are correct within their assumptions, but they use different data (the S spectra of local stations or the long-period waveforms), different models and different frequency bands. The differences tell us how uncertain a magnitude really is.

!!! tip
    The results depend on the choices of the config file. For example, with `geom_spread_model = boatwright` (geometrical spreading $1/r$ up to 50 km and $1/\sqrt{r}$ beyond, for regional distances where S, Lg and surface waves mix), $M_w$ goes down by 0.05–0.08 and the stress drops by about 30%. Change one parameter at a time and compare: with `TNC` every test takes only two minutes.

---

## Step 8: Source parameters from Python

```python linenums="1"
import os
from surfquakecore.project.surf_project import SurfProject
from surfquakecore.magnitudes.run_magnitudes import Automag
from surfquakecore.magnitudes.source_tools import ReadSource

if __name__ == "__main__":
    base = os.path.abspath("./tutorial5")
    output = os.path.join(base, "source", "mechanism")

    sp = SurfProject.load_project(os.path.join(base, "project", "granada"))

    mg = Automag(sp,
                 os.path.join(base, "location", "local_corr", "loc"),        # .hyp files
                 os.path.join(base, "metadata", "ES_network.xml"),
                 os.path.join(base, "configs", "sspec_config.conf"),
                 output, scale="regional",
                 earth_model_file=os.path.join(base, "configs", "earth_model.txt"),
                 mechanisms_file=os.path.join(base, "focmec", "focmec_catalog_good.txt"),
                 mechanism_tolerance=2.0)
    mg.estimate_source_parameters()

    # One line per event
    rs = ReadSource(output)
    summary = rs.generate_source_summary()
    rs.write_summary(summary, os.path.join(output, "source_summary.txt"))
```

`ReadSource(output).read_file(yaml_file)` returns the complete results of one event as a Python dictionary, with all the statistics and the values of every station.

---

## Step 9: The bash script

The whole event-analysis workflow, from the picks to the source parameters, in one [bash script file](https://projectisp.github.io/surfquaketutorial.github.io/bash_script/){: target="_blank" rel="noopener noreferrer" }. Create `run_source.sh`:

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

# Tutorial 8: focal mechanisms
surfquake focmec -d $BASE/location/local_corr/loc -a 1 -m 20000 -o $BASE/focmec

# Tutorial 9: source parameters (edit focmec_catalog_good.txt from focmec_catalog.txt first)
surfquake source -i $BASE/metadata/ES_network.xml -p $BASE/project/granada -c $BASE/configs/sspec_config.conf -l $BASE/location/local_corr/loc -m $BASE/configs/earth_model.txt -f $BASE/focmec/focmec_catalog_good.txt -o $BASE/source/mechanism
```

```bash
chmod u+x run_source.sh
./run_source.sh
```

---

## Discussion

- The **displacement spectrum** of the S waves has a flat plateau (the seismic moment), a **corner frequency** (the size of the rupture) and a decay controlled by the **attenuation** $t^*$. SourceSpec fits the Brune model at every station and averages the results.
- `surfquake source` uses the `.hyp` files of the location, the project and the metadata. An **Earth model** gives the velocities and the density at the depth of each source, and the **focal mechanism catalog** gives the radiation pattern station by station.
- The **TNC** algorithm is very fast and ideal to explore the data and tune the config. Use a global search (`GS`, `IS`) for the final results.
- The three Granada earthquakes have $M_L$ 4.0–4.2, in agreement with the catalogue, and $M_w$ 3.5–3.75, with ruptures of about 500 m of radius and stress drops of 0.6–1.5 MPa.
- With many well-distributed stations, the focal mechanism barely changes $M_w$; it matters with few stations and for the radiated energy.
- Check the number of stations and the outliers before trusting an event: one or a few stations do not give reliable source parameters.
- Different methods and models give magnitudes that differ by a few tenths. That is the real uncertainty of a magnitude.

---

## References

Boatwright, John, Gail L. Choy, and Linda C. Seekins. "Regional estimates of radiated seismic energy." Bulletin of the Seismological Society of America 92.4 (2002): 1241-1255.

Brune, James N. "Tectonic stress and the spectra of seismic shear waves from earthquakes." Journal of Geophysical Research 75.26 (1970): 4997-5009.

Madariaga, Raul. "Dynamics of an expanding circular fault." Bulletin of the Seismological Society of America 66.3 (1976): 639-666.

Satriano, Claudio. "SourceSpec – Earthquake source parameters from P- or S-wave displacement spectra." Zenodo (2023). https://doi.org/10.5281/zenodo.3688587
