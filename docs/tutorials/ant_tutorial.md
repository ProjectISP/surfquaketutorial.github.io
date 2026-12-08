# <span style="color:darkcyan;"> **Ambient Noise: Empirical Green's Functions, Dispersion Curves and Clock Synchronization Tutorial** </span>

Earthquakes are not the only source of seismic waves. Ocean waves, wind and human activity shake the ground all the time, and every station records this **ambient noise**. At first sight it is just noise, but it hides a lot of information. If we cross-correlate the noise recorded at two stations for a long time and stack the result, the random part cancels and what remains is the wave that travels from one station to the other: the **Empirical Green's Function (EGF)** between the two stations, as if one of them were a source (Shapiro and Campillo, 2004; Bensen et al., 2007). In this tutorial we will use the EGFs for two things: to measure how fast surface waves travel between the stations (**dispersion curves**), and to check whether the **clocks** of the stations are synchronized.

In this tutorial we will:

1. Understand how an EGF is obtained from ambient noise.
2. Build the **data dictionary** of the archive (`ant_create_dict`).
3. Pre-process the noise and compute the **spectral matrices** (`ant_process_matrix`).
4. **Cross-correlate and stack** all the station pairs, and save the daily stacks (`ant_cross_stack`).
5. Look at the **EGFs** and their symmetry.
6. Measure the **group and phase velocity dispersion curves** (`cwt_aftan`).
7. Measure the **clock drift** of every station pair from the daily stacks (`ant_clock`).
8. Run everything from **Python** and from a **bash script**.

We use three stations of the Global Seismographic Network (network **IU**) in the south of the USA:

| Station | Place |
|---|---|
| ANMO | Albuquerque, New Mexico |
| TUC | Tucson, Arizona |
| WVT | Waverly, Tennessee |

The three stations give three pairs: a short one (ANMO–TUC, a few hundred km) and two long ones (ANMO–WVT and TUC–WVT, more than 1500 km). This is a good set to see how the distance controls the periods that we can measure.

<!-- FILL: time span of the data (start and end dates), channel downloaded (LHZ/BHZ...) and sampling rate. -->

All the commands are run from the folder that contains `tutorial_ant`:

```
--tutorial_ant
    --data                         (MiniSEED, one file per day and channel)
    --metadata
        --IU_stations.xml
    --configs
        --process_matrix.json      (new)
        --cross_stack.json         (new)
        --clock.json               (new)
    --project                      (created by surfquake)
        --data_dict.pkl
    --matrices                     (created by surfquake)
    --stacks                       (created by surfquake)
        --stack
            --ZZ
        --stack_daily
            --ZZ
    --dispersion                   (created by surfquake)
    --clock                        (created by surfquake)
```

!!! note
    The noise must be recorded at the **same time** at both stations of a pair: only the common days are correlated. A few weeks give stable EGFs at short periods; several months or years are needed for long periods, and for the clock analysis we need a continuous record of at least a couple of months.

---

## Step 1: From noise to Green's functions

Imagine noise sources all around two stations A and B. A wave from a source that is aligned with A and B arrives first at A and later at B; the delay is exactly the travel time from A to B. A wave coming from the other side arrives first at B. Waves from all the other directions arrive with other delays, but when we stack the correlations of many days these contributions cancel, while the delays of the aligned sources always add up. The result is a cross-correlation with two wave packets:

- the **causal branch** (positive lags): waves going from A to B,
- the **acausal branch** (negative lags): waves going from B to A.

If the noise sources were evenly distributed, both branches would be symmetric. In reality the noise comes mainly from the oceans, so one branch is usually stronger. The arrival time of the packets, $t = \Delta / U$, gives the group velocity $U$ for an inter-station distance $\Delta$.

![Figure 1](img/TANT_scheme.png)

**Figure 1.** <!-- FILL: sketch of two stations, noise sources around them, and the causal and acausal branches of the stacked correlation. -->

The processing in surfquake follows Bensen et al. (2007) and has four commands:

```
ant_create_dict  -->  ant_process_matrix  -->  ant_cross_stack  -->  cwt_aftan  (dispersion)
                                                     |
                                                     +-->  ant_clock  (clock drift, from the daily stacks)
```

---

## Step 2: Create the data dictionary

The first command walks through the MiniSEED archive, reads the header of every file and builds a dictionary with all the files of each network, station and channel. It also keeps the time range of each channel and its metadata.

```bash
surfquake ant_create_dict -d ./tutorial_ant/data -i ./tutorial_ant/metadata/IU_stations.xml -s ./tutorial_ant/project/data_dict.pkl -nt IU -ch "LHZ"
```

<!-- FILL: change -ch to the channel you downloaded. -->

- `-d` the root folder of the MiniSEED files (searched recursively).
- `-i` the inventory. It is needed to remove the instrument response.
- `-s` the output pickle.
- `-nt`, `-st`, `-ch` filters for network, station and channel. They accept several values and wildcards, for example `-ch "BH*" "HH?"`. If a filter is not given, everything is kept.
- `-w` number of parallel workers (by default, all the CPUs but one).

In this tutorial we use only the vertical component, so we keep only the Z channel. With the vertical component, the EGFs contain **Rayleigh waves**.

The output of the command is:

```
<!-- FILL: terminal output, number of files and networks found. -->
```

---

## Step 3: Pre-process the noise and compute the spectral matrices

This is the most important step: the quality of the EGFs depends on it. For each station and channel, `ant_process_matrix`:

1. Checks the gaps and merges the daily files.
2. Removes the instrument response (optional).
3. Decimates the data (optional).
4. Cuts the day into windows of `processing_window` seconds.
5. Applies a **time normalization** (optional): earthquakes and other large transients are much stronger than the noise, and one earthquake can dominate the correlation of a whole day. The time normalization reduces their weight.
6. Applies a **spectral whitening** (optional): the noise is much stronger in the microseism band (around 5–20 s) than at other periods. Whitening flattens the spectrum so that all the periods contribute.
7. Computes the Fourier transform of every window and saves the result, the **spectral matrix**, in a pickle file.

The parameters are given in a JSON file. Create the template:

```bash
surfquake ant_process_matrix --generate ./tutorial_ant/configs/process_matrix.json
```

and edit it:

```json
{
    "project_file": "./tutorial_ant/project/data_dict.pkl",
    "inventory_file": "./tutorial_ant/metadata/IU_stations.xml",
    "output_path": "./tutorial_ant/matrices",
    "processing_window": 3600,
    "f1": 0.005,
    "f2": 0.008,
    "f3": 0.4,
    "f4": 0.45,
    "remove_response": true,
    "units": "VEL",
    "waterlevel": 60.0,
    "decimate": true,
    "new_sampling_rate": 1.0,
    "time_norm": true,
    "method": "running avarage",
    "timewindow": 50.0,
    "whiten": true,
    "freqbandwidth": 0.02,
    "prefilter": true,
    "filter_freqmin": 0.008,
    "filter_freqmax": 0.4,
    "filter_corners": 4
}
```

<!-- FILL: adjust the values to the ones you finally used. -->

Why these values?

- **Response removal.** The three stations have different instruments; we remove the response to compare them, with a pre-filter `f1–f4` from 0.005 to 0.45 Hz (periods from about 2 to 200 s).
- **Decimation.** We are interested in periods longer than 5 s, so 1 sample per second is enough and makes everything faster.
- **Processing window.** One hour.
- **Time normalization.** `running avarage` divides the signal by its average amplitude in a moving window of `timewindow` seconds. A common choice is about half of the longest period of interest. The other methods are `1 bit` (keeps only the sign of the signal) and `PCC` (phase cross-correlation).
- **Whitening.** `freqbandwidth` is the width, in Hz, of the moving window used to flatten the spectrum.
- **Pre-filter.** A band-pass before the FFT, with the band of interest.

!!! note
    When both time normalization `1 bit` and whitening are selected, surfquake applies the whitening first and then the 1-bit normalization.

Run it:

```bash
surfquake ant_process_matrix -c ./tutorial_ant/configs/process_matrix.json
```

The output folder `matrices` has one file per station and channel.

```
<!-- FILL: terminal output. -->
```

![Figure 2](img/TANT_preprocessing.png)

**Figure 2.** <!-- FILL: one day of ANMO before and after response removal, time normalization and whitening, in time and frequency. -->

---

## Step 4: Cross-correlate and stack

Now `ant_cross_stack` takes the spectral matrices, finds the common days of every pair, multiplies the spectra of the two stations (one of them conjugated) and goes back to the time domain. The correlations of all the windows are then **stacked**:

- `Linear`: the average.
- `PWS`: phase-weighted stack (Schimmel and Paulssen, 1997). Each sample is weighted by how coherent its phase is among all the windows; incoherent noise is strongly reduced.
- `nrooth`: n-th root stack. The n-th root of the data is stacked and the result is raised to the power n, which also enhances coherent signals.

The parameter `power` is the exponent of PWS and n-root stacks.

Create the template and edit it:

```bash
surfquake ant_cross_stack --generate ./tutorial_ant/configs/cross_stack.json
```

```json
{
    "input_path": "./tutorial_ant/matrices",
    "output_path": "./tutorial_ant/stacks",
    "channels": ["Z"],
    "stations": [],
    "stack": "Linear",
    "power": 2.0,
    "autocorr": false,
    "min_distance": 3000.0,
    "daily_stacks": true,
    "overlap": 75.0,
    "workers": null,
    "rotate": false,
    "rotate_daily": false
}
```

- `channels` the last letter of the channels to correlate: `["Z"]` gives the ZZ correlations.
- `stations` an empty list means all the stations.
- `autocorr` false: we do not want the autocorrelations.
- `min_distance` is, despite its name, the **maximum** distance between two stations, in km. The default is 1000 km, which would leave out the two long pairs of this tutorial, so we raise it to 3000 km.
- `daily_stacks` true: besides the full stack, surfquake saves the stacks of short groups of days. We need them for the clock analysis (Step 7). Each partial stack uses 20 consecutive days, and `overlap` sets the step between them: with 75 %, a new partial stack starts every 5 days. Groups with gaps are skipped.
- `rotate` and `rotate_daily` rotate the horizontal correlations to RR and TT. We only use Z here.

Run it:

```bash
surfquake ant_cross_stack -c ./tutorial_ant/configs/cross_stack.json
```

```
<!-- FILL: terminal output. -->
```

At the end, the files are organized by component in the folder `stacks`:

- `stack/ZZ/IU.ANMO_TUC.ZZ.h5`, ... the full stacks: one HDF5 file per pair. These are the **EGFs**.
- `stack_daily/ZZ/IU.ANMO_TUC.ZZ_daily`, ... the partial stacks of every pair.

<!-- FILL: check and correct the exact file names. -->

!!! tip
    The H5 files are ordinary waveforms for surfquake, with the geometry of the pair (distance, azimuth, back-azimuth) in the header. Try `PWS` and compare: the EGFs of the long pairs are usually cleaner.

---

## Step 5: Look at the EGFs

Open the EGFs with the plotting tool:

```bash
surfquake quick -w "./tutorial_ant/stacks/stack/ZZ/*.h5"
```

![Figure 3](img/TANT_egfs.png)

**Figure 3.** <!-- FILL: the three ZZ EGFs sorted by distance, filtered between e.g. 10 and 50 s, with lines for 2.5 and 4 km/s on both branches. -->

Things to look at:

- **Move-out.** The wave packets arrive later on the longer pairs. Their arrival time divided by the distance gives velocities around 3 km/s, the velocity of Rayleigh waves in the crust and upper mantle.
- **Symmetry.** <!-- FILL: which branch is stronger for each pair, and what that tells about the direction of the noise (coming mainly from the Pacific / the Atlantic / the Gulf of Mexico). -->
- **Dispersion.** Long periods arrive before short periods: the packet is dispersed. This is what we measure in the next step.
- **Signal-to-noise ratio.** <!-- FILL: compare the noise before the packets with the amplitude of the packets for each pair, and the effect of Linear vs PWS. -->

---

## Step 6: Dispersion curves

Surface waves are **dispersive**: each period samples a different depth, and the velocity changes with depth. Long periods feel the faster mantle and travel faster than short periods. The curve of velocity against period, the **dispersion curve**, is what we invert later to get a velocity model of the Earth between the two stations.

There are two velocities:

- **Group velocity** $U$: the velocity of the energy, of the envelope of the wave packet.
- **Phase velocity** $c$: the velocity of the phase, of each crest of the wave.

`cwt_aftan` measures both with a **Frequency-Time ANalysis** (FTAN; Levshin and Ritzwoller, 2001). The EGF is decomposed with a bank of narrow-band filters, here Complex Morlet wavelets (the Continuous Wavelet Transform). For each period, the time of the maximum of the envelope gives the group velocity $U = \Delta / t$. The map of the envelope against period and velocity is the **FTAN map**, and its ridge is the group-velocity curve. The phase velocity is then measured from the instantaneous phase along the ridge; it has a $2\pi$ ambiguity, which is solved with a reference model.

Run it for all the EGFs of the folder:

```bash
surfquake cwt_aftan -i ./tutorial_ant/stacks/stack/ZZ -o ./tutorial_ant/dispersion --tmin 5 --tmax 100 --vmin 2.0 --vmax 5.0 --branch fold --ref ak135_earth --wave rayleigh --plot
```

- `-i` a folder (all the `*.h5` files are processed) or a single file.
- `--tmin`, `--tmax` the range of periods, in s.
- `--vmin`, `--vmax` the range of group velocities, in km/s.
- `--branch` `fold` averages the causal and the reversed acausal branch; `causal` or `acausal` uses only one of them. Use the stronger branch if the EGF is not symmetric.
- `--ref` reference dispersion curve: it guides the picking of the ridge and is needed for the phase velocity. `ak135_earth` is the AK135 model (Kennett et al., 1995) for continents.
- `--wave` `rayleigh` for ZZ (and RR), `love` for TT.
- `--plot` saves a PDF with the FTAN map and the curves.

Other useful options:

- `--wavelet aftan` uses the Gaussian filters of the original AFTAN code instead of the Morlet wavelets; `--ffact` controls their width.
- `--use_pmf` applies a phase-match filter before the measurement, to isolate the fundamental mode (needs `--ref`).
- `--num_ridges`, `--min_db`, `--ref_tolerance_kms` control the picking of the ridge.
- `--tresh` and `--npoints` control the correction of jumps in the curve.

The output of each pair is:

- `<pair>.grp.disp`: period, group velocity and power.
- `<pair>.phv_auto.disp`: period, wavenumber and phase velocity.
- `<pair>.pdf`: the FTAN map with the curves.

![Figure 4](img/TANT_ftan_short.png)

**Figure 4.** <!-- FILL: FTAN map and dispersion curves of ANMO–TUC. -->

![Figure 5](img/TANT_ftan_long.png)

**Figure 5.** <!-- FILL: FTAN map and dispersion curves of a long pair (ANMO–WVT or TUC–WVT). -->

!!! warning
    A measurement is only reliable if the stations are separated by **at least about three wavelengths**: $\Delta \geq 3\,\lambda = 3\,c\,T$. For a velocity around 3.5 km/s, the longest reliable period is about $T_{max} \approx \Delta / 10$ (with $\Delta$ in km). For the short pair ANMO–TUC this limit is much shorter than for the long pairs. Cut each curve at its own $T_{max}$.

<!-- FILL: compare the three curves and the reference model. Where are they faster or slower than AK135, and why (crust thickness, the Basin and Range in the west vs the stable interior in the east). -->

---

## Step 7: Clock synchronization

The EGF does not change from one month to the next: the Earth between the stations is the same. So if we compare the partial stacks of different dates with the full stack, they should be identical. If the clock of one station drifts, all the correlations of that pair are **shifted** in time by the clock error (Stehly et al., 2007). This is very useful for stations without GPS, such as ocean bottom seismometers, whose clocks can drift by seconds during a deployment.

The shift has a nice property: a clock error moves **both branches in the same direction**, while a change of velocity in the Earth stretches them symmetrically (causal later, acausal earlier, or the opposite). `ant_clock` uses this to separate both effects. For every pair it:

1. Filters each partial stack (`freqmin`–`freqmax`) and, optionally, keeps only the surface-wave window between `vmin` and `vmax`.
2. Builds a reference: the mean of all the partial stacks (`reference: "mean"`), aligned and stacked again `ref_iterations` times, or one partial stack chosen by its index.
3. Measures the time shift of each partial stack against the reference with sub-sample precision. With `mode: "branches"`, the clock shift is half the difference between the shift of the causal branch and the shift of the reversed acausal branch, which cancels symmetric velocity changes. `mode: "full"` uses the whole trace.
4. Keeps the partial stacks whose correlation with the reference is at least `min_cc` and fits polynomials of degree `deg_min` to `deg_max`. The degree with the lowest BIC (Bayesian Information Criterion) is chosen, so a higher degree is used only if it really improves the fit. The fit is done twice: the first pass finds outliers (residual larger than `outlier_k` robust standard deviations), and the second pass fits only the inliers.

A positive shift means that the partial stack arrives **late** with respect to the reference. Note that a pair only gives the **relative** error between the clocks of its two stations.

Create the template and edit it:

```bash
surfquake ant_clock --generate ./tutorial_ant/configs/clock.json
```

```json
{
    "input_path": "./tutorial_ant/stacks/stack_daily",
    "output_path": "./tutorial_ant/clock",
    "channels": ["ZZ"],
    "stations": [],
    "metadata": null,
    "freqmin": 0.05,
    "freqmax": 0.2,
    "corners": 4,
    "reference": "mean",
    "ref_iterations": 1,
    "max_lag": 5.0,
    "mode": "branches",
    "vmin": 2.0,
    "vmax": 4.5,
    "min_cc": 0.5,
    "deg_min": 1,
    "deg_max": 4,
    "outlier_k": 3.0,
    "weighted": true,
    "plot": true
}
```

- `input_path` the folder of the partial stacks. Sub-folders are searched too.
- `freqmin`, `freqmax` the microseism band (5–20 s), where the noise is strongest and the partial stacks are most stable.
- `max_lag` the largest shift searched, in s.
- `vmin`, `vmax` the window of the surface waves, in km/s.
- `weighted` weights each point of the fit by its correlation coefficient.
- `metadata` an inventory with the known clock skews of OBS, written in the description of the station as in ISP. Not needed here.

Run it:

```bash
surfquake ant_clock -c ./tutorial_ant/configs/clock.json
```

```
<!-- FILL: terminal output: one line per pair with the degree, R2, std and outliers. -->
```

The output folder has, for each pair, a pickle with the results (the same keys that ISP uses), a PNG with the shifts and the polynomial, and the file `clock_summary.txt` with one line per pair: degree, $R^2$, standard error, number of inliers and outliers, and the coefficients of the polynomial in ascending order ($c_0, c_1, \dots$).

![Figure 6](img/TANT_clock.png)

**Figure 6.** <!-- FILL: shifts of the partial stacks of the three pairs against time, with the chosen polynomial and the outliers. -->

The three stations of this tutorial have GPS clocks, so the shifts should be close to zero and the best polynomial a flat line. <!-- FILL: values obtained (std in ms) — this is the precision of the method with these data. -->

!!! tip
    <!-- FILL (optional): an exercise with an artificial drift, e.g. shift the data of WVT by a linear drift, run Steps 3, 4 and 7 again, and check that ant_clock recovers it in the two pairs with WVT but not in ANMO–TUC. -->

---

## Step 8: Run everything from Python and from a bash script

### Python

```python linenums="1"
import json
import os
import pickle
from obspy import read_inventory
from surfquakecore.ant.dbstorage import NoiseOrganize
from surfquakecore.ant.process_ant import process_ant
from surfquakecore.ant.crossstack import noisestack
from surfquakecore.ant.clock_drift import ClockDrift, ClockDriftConfig

base = "./tutorial_ant"
inventory = read_inventory(os.path.join(base, "metadata", "IU_stations.xml"))

# Step 2: data dictionary
organizer = NoiseOrganize(os.path.join(base, "data"), inventory, max_workers=4)
data_map, size, info = organizer.create_dict(net_list=["IU"], sta_list=[], chn_list=["LHZ"])

# Step 3: spectral matrices
param_dict = {
    "processing_window": 3600, "f1": 0.005, "f2": 0.008, "f3": 0.4, "f4": 0.45,
    "waterlevel": 60.0, "units": "VEL", "factor": 1.0, "method": "running avarage",
    "timewindow": 50.0, "freqbandwidth": 0.02, "remove_responseCB": True, "decimationCB": True,
    "time_normalizationCB": True, "whitheningCB": True, "prefilter": True,
    "filter_freqmin": 0.008, "filter_freqmax": 0.4, "filter_corners": 4,
}
matrices = os.path.join(base, "matrices")
os.makedirs(matrices, exist_ok=True)
processor = process_ant(matrices, param_dict, inventory)
processor.create_all_dict_matrix(processor.get_all_values(data_map["nets"]), info)

# Step 4: cross-correlation and stack
stacker = noisestack(input_files_path=matrices, output_files_path=os.path.join(base, "stacks"),
                     stations=[], channels=["Z"], stack="Linear", power=2.0, autocorr=False,
                     min_distance=3000.0, dailyStacks=True, overlap=75.0, cpu_count=None)
stacker.run_cross_stack()
stacker.organize_outputs()

# Step 7: clock drift
cfg = ClockDriftConfig(freqmin=0.05, freqmax=0.2, max_lag=5.0, mode="branches",
                       vmin=2.0, vmax=4.5, min_cc=0.5, deg_min=1, deg_max=4)
ClockDrift(cfg).run(os.path.join(base, "stacks", "stack_daily"), os.path.join(base, "clock"),
                    channels=["ZZ"], stations=None)
```

<!-- FILL: check the channel name in chn_list. The dispersion curves (Step 6) are measured with the command line. -->

### Bash script

```bash
#!/bin/bash
BASE=./tutorial_ant

surfquake ant_create_dict -d $BASE/data -i $BASE/metadata/IU_stations.xml -s $BASE/project/data_dict.pkl -nt IU -ch "LHZ"
surfquake ant_process_matrix -c $BASE/configs/process_matrix.json
surfquake ant_cross_stack -c $BASE/configs/cross_stack.json
surfquake cwt_aftan -i $BASE/stacks/stack/ZZ -o $BASE/dispersion --tmin 5 --tmax 100 --vmin 2.0 --vmax 5.0 --branch fold --ref ak135_earth --wave rayleigh --plot
surfquake ant_clock -c $BASE/configs/clock.json
```

---

## Summary

- Long stacks of noise correlations give the **EGF** between two stations: the surface waves that travel from one to the other.
- The pre-processing (response, time normalization, whitening) is what makes the EGFs clean.
- `cwt_aftan` measures the **group and phase velocity** of the surface waves; each pair is reliable only up to periods of about one tenth of its distance in km.
- The **partial stacks** of the same pair must not change with time; a time shift that is the same on both branches is a **clock error**, and `ant_clock` fits it with a polynomial.

<!-- FILL: next steps — e.g. more stations and tomography, horizontal components (RR, TT, Love waves), OBS clocks. -->

---

## References

- Bensen, G. D., et al. "Processing seismic ambient noise data to obtain reliable broad-band surface wave dispersion measurements." *Geophysical Journal International* 169.3 (2007): 1239–1260.
- Kennett, B. L. N., E. R. Engdahl, and R. Buland. "Constraints on seismic velocities in the Earth from traveltimes." *Geophysical Journal International* 122.1 (1995): 108–124.
- Levshin, A. L., and M. H. Ritzwoller. "Automated detection, extraction, and measurement of regional surface waves." *Pure and Applied Geophysics* 158.8 (2001): 1531–1545.
- Schimmel, Martin, and Hans Paulssen. "Noise reduction and detection of weak, coherent signals through phase-weighted stacks." *Geophysical Journal International* 130.2 (1997): 497–505.
- Shapiro, Nikolai M., and Michel Campillo. "Emergence of broadband Rayleigh waves from correlations of the ambient seismic noise." *Geophysical Research Letters* 31.7 (2004): L07614.
- Stehly, L., M. Campillo, and N. M. Shapiro. "Traveltime measurements from noise correlation: stability and detection of instrumental time-shifts." *Geophysical Journal International* 171.1 (2007): 223–230.
