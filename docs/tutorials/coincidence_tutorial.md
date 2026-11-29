# <span style="color:darkcyan;"> **Event Analysis: CWT Characteristic Functions and Coincidence Trigger Tutorial 7** </span>

In [Tutorial 5](picking_tutorial.md) PhaseNet picked every station of the Granada network, and in [Tutorial 6](location_tutorial.md) the associator REAL grouped the picks into earthquakes and NonLinLoc located them. In this tutorial we look at the same 90 minutes of data from a different point of view. Instead of starting from the picks, we start from the **waveforms**: we transform every trace into a **characteristic function** (CF) that grows when an earthquake arrives, and we declare an event when the CFs of several stations grow **at the same time**. This is the **coincidence trigger**. At the end, we use the detected events to split the picks of Tutorial 5 into events, as an alternative to the associator.

We will:

1. Understand what a **characteristic function** is.
2. Compute and look at the CWT CF **power_mod**.
3. Compute and look at the CWT CF **kurtosis**.
4. **Combine** both CFs into one.
5. Prepare the **coincidence trigger** config file.
6. Run the coincidence trigger with each CF and compare the detections.
7. Split the **picks** of Tutorial 5 into events, keeping the polarities.
8. Locate the new events with the configuration of Tutorial 6.
9. Run everything from **Python** and from a **bash script**.

We continue in the same folder, `tutorial5`. The data are the Granada sequence of **26 January 2021**, from 21:00 to 22:30 UTC, with the three earthquakes of magnitude around 4 at 21:36:32, 21:44:18 and 21:54:55 UTC. We only add a few config files:

```
--tutorial5
    --data
    --metadata
        --ES_network.xml
    --configs
        --cf_power_mod.yaml        (new)
        --cf_kurtosis.yaml         (new)
        --cf_combined.yaml         (new)
        --coin_config.ini          (new)
        --nll_config.ini           (from Tutorial 6)
    --project
        --granada
    --picks                        (from Tutorial 5)
        --20210126
        --nll_picks.txt
        --nll_picks_polarities.txt
    --coincidence                  (created by surfquake)
    --location                     (from Tutorial 6)
```

!!! note
    All the commands are run from the folder that contains `tutorial5`. Every CF computation takes about one minute for the 18 vertical traces (90 minutes at 100 Hz).

---

## Step 1: What is a characteristic function?

A seismogram is not a good input for a detector: it oscillates around zero, and its amplitude depends on the station, the instrument and the distance. A **characteristic function** transforms the trace into a positive curve that is low and flat during noise and high when a seismic phase arrives. Then a detector only needs a threshold.

The classic CF is the STA/LTA (the ratio between the energy in a short and a long window). In this tutorial we use two CFs computed from the **Continuous Wavelet Transform** (CWT) ([Cabieces et al., 2020](https://academic.oup.com/gji/article/223/3/1919/5897366){: target="_blank" rel="noopener noreferrer" }). The CWT decomposes the trace into many frequency bands at once, every band with the time resolution that fits its frequency. surfquake builds the bank of wavelets **once** and convolves all the traces with it, and from the same scalogram it can compute several CFs in one pass.

- **power_mod**. For every time $t$ and every frequency $f$, it compares the energy in a window **after** $t$ (`win_after`) with the background energy in a window **before** $t$ (`win_before`), and it weights the ratio by how much the energy after $t$ rises above the background ([Gibbons et al., 2008](https://academic.oup.com/gji/article/172/1/405/2011452){: target="_blank" rel="noopener noreferrer" }). Roughly,

$$
CF_{pm}(t) \sim \frac{1}{N_f} \sum_f w_f(t)\, \log_{10} \frac{A^{+}_f(t)}{A^{-}_f(t)}
$$

  where $A^{+}_f$ and $A^{-}_f$ are the mean energies after and before $t$, and $w_f$ is the weight. It is a multi-band STA/LTA that prefers **strong, broadband** arrivals: typically the P wave.

- **kurtosis**. For every band, it computes the excess kurtosis of the band-passed signal in a trailing window (`win_kurt`) and averages the bands:

$$
K(t) = \frac{\langle (x - \mu)^4 \rangle}{\sigma^4} - 3
$$

  Gaussian noise has $K \approx 0$; when the signal becomes **impulsive** (a sharp onset), $K$ jumps. Kurtosis sees **weak but sharp** onsets and gives precise times ([Baillard et al., 2014](https://pubs.geoscienceworld.org/ssa/bssa/article/104/1/394/331701){: target="_blank" rel="noopener noreferrer" }), but it also reacts to spikes and glitches, and it does not help with emergent signals.

The two CFs see different things, so it is a good idea to **combine** them.

!!! info
    The CWT module computes six CFs: `power`, `power_win`, `power_mod`, `entropy`, `centroid` and `kurtosis`. In this tutorial we only use `power_mod` and `kurtosis`. See [Characteristic Functions](https://projectisp.github.io/surfquaketutorial.github.io/characteristic_functions_documentation/){: target="_blank" rel="noopener noreferrer" } for all of them.

---

## Step 2: The power_mod characteristic function

Get the template of the characteristic functions:

```bash
surfquake make_config -c ch_functions -o ./tutorial5/configs
```

The template has a pre-processing block and one block for each CF. Copy it to `tutorial5/configs/cf_power_mod.yaml` and keep only this:

```yaml
Analysis:
  process_1:
    name: 'concat'
  process_2:
    name: 'rmean'
    method: 'linear'
  process_3:
    name: 'taper'
    method: 'cosine'
    max_percentage: 0.05
  process_4:
    name: 'filter'
    type: 'bandpass'
    fmin: 0.5
    fmax: 8.0
    corners: 4
    zerophase: True
  process_5:
    name: 'cwt_cf'
    cycles: 6
    fmin: 0.5
    fmax: 8.0
    voices_per_octave: 16
    wavelet_type: 'cm'
    cf_type: 'power_mod'
    lowpass_freq: 1.0
    win_before: 20.0
    win_after: 4.0
    gap: 0.5
    norm: 'tail'
    tail_quantile: 0.99
```

The parameters:

- **fmin, fmax**: the analysis band, 0.5–8 Hz. Local earthquakes of magnitude 2–4 have most of their energy in this band, and it is the same band as the pre-processing filter.
- **cycles = 6**, **wavelet_type = cm** (complex Morlet), **voices_per_octave = 16**: the standard wavelet bank. Four octaves (0.5 → 8 Hz) with 16 voices each.
- **win_after = 4 s**: the signal window. It must contain at least about two periods of `fmin` (2 s at 0.5 Hz).
- **win_before = 20 s**: the background window, 5 times longer.
- **gap = 0.5 s**: the background window ends 0.5 s before $t$, so the first part of an emergent arrival does not contaminate the background.
- **lowpass_freq = 1.0 Hz**: smooths the CF. The window CFs are already smooth, so 0.5–1 Hz is enough.
- **norm = tail**, **tail_quantile = 0.99**: transforms the CF into **sigma units**. The value of the CF that is exceeded only 1% of the time is mapped to 2.33 (the 99% quantile of a Gaussian). After this, a threshold of 4.5 means the same for every station, whatever its noise level.

Now compute the CF of the vertical components and look at it:

```bash
surfquake processing -p ./tutorial5/project/granada -c ./tutorial5/configs/cf_power_mod.yaml -ch "?HZ"
```

The filter `-ch "?HZ"` keeps the 18 vertical channels: 17 stations with `HHZ` and UMV15 with `EHZ`. The command opens the interactive plot with one CF per station. To save the CFs instead, add `-o ./tutorial5/coincidence/cf_power_mod -a`.

![Screenshot](img/T7_power_mod.png)
<!-- IMAGE PLACEHOLDER: CF power_mod of the 18 vertical traces, 21:00-22:30. Ideally a zoom 21:35-21:57 showing the three big earthquakes. -->

The three big earthquakes stand out at every station. This table gives the maximum of the CF (in sigma) in the 90 s after each earthquake, and the maximum in the rest of the 90 minutes, which includes the small aftershocks:

| Station | 21:36 | 21:44 | 21:54 | Rest |
|---|---|---|---|---|
| UMV15 | 5.8 | 5.7 | 4.1 | 4.0 |
| EQTA | 5.3 | 4.8 | 4.1 | 3.7 |
| EBER | 4.6 | 4.1 | 3.9 | 2.6 |
| E0802 | 7.0 | 7.0 | 6.1 | 3.6 |
| EMIJ | 5.4 | 5.3 | 4.6 | 2.9 |
| TLOR | 7.6 | 7.4 | 8.0 | 4.7 |
| EMIN | 4.4 | 4.3 | 3.9 | 2.1 |

power_mod is a **clean** CF: outside the big earthquakes it never goes above 4.7 sigma. But its peaks are moderate (4–8 sigma), and for the earthquake of 21:54 several stations stay below 4.5. That earthquake has a foreshock at 21:54:05, about 50 s before (PhaseNet picked it at 10 stations). Its coda is probably still in the background window when the main shock arrives, so the contrast after/before is smaller.

!!! tip
    power_mod looks **forward** (`win_after`), so it starts to rise up to `win_after` seconds before the arrival. That is fine for detection; for precise onset times use a picker.

---

## Step 3: The kurtosis characteristic function

Copy `cf_power_mod.yaml` to `tutorial5/configs/cf_kurtosis.yaml` and change only the CF block:

```yaml
  process_5:
    name: 'cwt_cf'
    cycles: 6
    fmin: 0.5
    fmax: 8.0
    voices_per_octave: 16
    wavelet_type: 'cm'
    cf_type: 'kurtosis'
    lowpass_freq: 1.0
    win_kurt: 4.0
    norm: 'tail'
    tail_quantile: 0.99
```

- **win_kurt = 4 s**: the trailing window of the kurtosis. Shorter windows give sharper and noisier CFs; use 1–5 s, and at least a few periods of `fmin`.
- `win_before`, `win_after` and `gap` are not used by kurtosis.

```bash
surfquake processing -p ./tutorial5/project/granada -c ./tutorial5/configs/cf_kurtosis.yaml -ch "?HZ"
```

![Screenshot](img/T7_kurtosis.png)
<!-- IMAGE PLACEHOLDER: CF kurtosis of the 18 vertical traces, same time window as T7_power_mod.png. -->

| Station | 21:36 | 21:44 | 21:54 | Rest |
|---|---|---|---|---|
| UMV15 | 6.5 | 6.3 | 4.8 | 6.1 |
| EQTA | 7.9 | 7.7 | 6.4 | 7.4 |
| EBER | 12.2 | 12.1 | 9.8 | 9.6 |
| E0802 | 10.7 | 10.8 | 8.2 | 7.4 |
| EMIJ | 11.7 | 12.0 | 7.5 | 7.7 |
| TLOR | 6.8 | 6.5 | 5.9 | 6.3 |
| EMIN | 16.5 | 16.7 | 12.6 | 11.9 |

Kurtosis is very different:

- The peaks are much higher (up to 17 sigma at EMIN): the P onsets of the Granada earthquakes are impulsive.
- But "the rest" is high too, often as high as the earthquakes. Part of it is the small aftershocks, which kurtosis sees very well. Part of it is noise: glitches, spikes, and the start of the traces.

So power_mod gives **few, clean** detections and kurtosis gives **many, noisy** ones.

---

## Step 4: Combining both characteristic functions

When `cf_type` has several CFs, surfquake computes all of them from the same scalogram and combines them into **one CF per station**. Create `tutorial5/configs/cf_combined.yaml` with this CF block:

```yaml
  process_5:
    name: 'cwt_cf'
    cycles: 6
    fmin: 0.5
    fmax: 8.0
    voices_per_octave: 16
    wavelet_type: 'cm'
    cf_type: 'power_mod,kurtosis'
    lowpass_freq: 1.0
    win_before: 20.0
    win_after: 4.0
    gap: 0.5
    win_kurt: 4.0
    combine: 'stouffer'
    tolerance: 0.5
    norm: 'tail'
    tail_quantile: 0.99
    final_norm: True
```

The new parameters:

- **combine = stouffer**: every CF is first normalised (`norm`), and then they are added and divided by the square root of the sum of their correlations. If both CFs fire together, the result is high; if only one fires, it is moderate; and two CFs that are strongly correlated are not counted twice. The other options are `max` (fires if any CF fires: more detections, more false alarms), `mean` (fires only if both agree) and `gmean` (between both, controlled by `p`).
- **tolerance = 0.5 s**: before combining, each CF is replaced by its running maximum over ±0.5 s, so peaks that are slightly shifted in time still add up.
- **final_norm = True**: the combined CF is normalised again, so the thresholds are in sigma units as before.

```bash
surfquake processing -p ./tutorial5/project/granada -c ./tutorial5/configs/cf_combined.yaml -ch "?HZ"
```

![Screenshot](img/T7_combined.png)
<!-- IMAGE PLACEHOLDER: combined CF (power_mod + kurtosis, stouffer) of the 18 vertical traces, same time window. Optionally, the three CFs of one station (e.g. E0802) one above the other. -->

| Station | 21:36 | 21:44 | 21:54 | Rest |
|---|---|---|---|---|
| UMV15 | 5.5 | 5.4 | 4.0 | 4.5 |
| EQTA | 5.6 | 5.3 | 4.5 | 4.7 |
| EBER | 7.5 | 7.2 | 6.2 | 5.4 |
| E0802 | 9.9 | 9.9 | 8.0 | 5.8 |
| EMIJ | 8.1 | 8.1 | 5.6 | 4.7 |
| TLOR | 7.5 | 7.3 | 7.3 | 5.0 |
| EMIN | 12.2 | 12.3 | 9.6 | 8.1 |

The combined CF keeps the high peaks where kurtosis and power_mod agree (E0802, EMIN), and a peak of kurtosis alone without energy (a glitch) is reduced. The earthquake of 21:54 is now above 4.5 sigma at most stations.

---

## Step 5: The coincidence trigger config file

Each CF alone is a detector for one station. The **coincidence trigger** ([Withers et al., 1998](https://pubs.geoscienceworld.org/ssa/bssa/article/88/1/95/120284){: target="_blank" rel="noopener noreferrer" }) joins the stations:

1. For each station, the trigger switches **ON** when the CF goes above `threshold_on`, and **OFF** when it goes below `threshold_off`.
2. At every moment, the **coincidence sum** is the number of stations that are ON.
3. When the coincidence sum reaches `coincidence`, an event is declared.

A noise burst at one station does not make an event; a real earthquake is seen by many stations within a few seconds.

Get the template and edit it:

```bash
surfquake make_config -c coin_config -o ./tutorial5/configs
```

```
[Cluster]
method_preferred = CWT
centroid_radio = 40.0
coincidence = 3
threshold_on = 4.5
threshold_off = 1.5
fmin = 0.5
fmax = 8.0

[CWT]
cycles = 6
voices_per_octave = 16
wavelet_type = cm
cf_type = power_mod,kurtosis
lowpass_freq = 1.0
win_before = 20.0
win_after = 4.0
gap = 0.5
direction = up
win_kurt = 4.0
combine = stouffer
norm = tail
tail_quantile = 0.99
tolerance = 0.5
final_norm = True

[Kurtosis]
CF_decay_win = 4.0

[STA_LTA]
method = classic
sta_win = 1
lta_win = 40
```

The `[CWT]` section has exactly the same parameters as the CF block of Step 4, and the band is taken from `fmin` and `fmax` of `[Cluster]`. So what you saw with `processing` is what the trigger uses. The other parameters of `[Cluster]`:

- **method_preferred = CWT**: use the CWT CFs. (`SNR` and `Kurtosis` use the classic STA/LTA and the recursive kurtosis, with the sections `[STA_LTA]` and `[Kurtosis]`. Those sections must stay in the file, but they are not used here.)
- **threshold_on = 4.5**, **threshold_off = 1.5**: in sigma units, thanks to `norm`. From the tables of Steps 2–4, 4.5 is above the noise of power_mod and below the peaks of the earthquakes.
- **coincidence = 3**: at least 3 stations ON at the same time. This is also the minimum number of picks per event in Step 7.
- **centroid_radio = 40 s**: three uses. The trigger of each station is extended 40 s after it switches OFF; triggers closer than 40 s are grouped into the same event; and in Step 7 the picks within ±20 s (half of it) of the event time are given to that event.

!!! warning
    `tail_quantile` must be larger than the fraction of time occupied by events. Here the window is 90 minutes with many earthquakes, so 0.99 is a reasonable value. For full days use 0.99–0.999, and for short windows that contain one big event, 0.95.

---

## Step 6: Run the coincidence trigger

```bash
surfquake trigg -p ./tutorial5/project/granada -c ./tutorial5/configs/coin_config.ini -o ./tutorial5/coincidence/combined -ch "?HZ" --picking_file ./tutorial5/picks/nll_picks_polarities.txt --plot
```

- `-p` the project of Tutorial 5.
- `-c` the config file.
- `-o` the output folder (create it first).
- `-ch "?HZ"` only the vertical components.
- `--picking_file` the picks of Tutorial 5 with the polarities. They will be split into events (Step 7).
- `--plot` saves a figure with the traces, the CFs and the detected events in the output folder.

The project is shorter than one day, so it is processed in one piece. For longer projects, `trigg` splits it into pieces of `--span_seconds` (default one day). The output folder contains `coincidence_sum.txt`:

```
date;hour;num_traces;coincidence_sum;duration
2021-01-26;21:36:33.2;18;18.0;49.6
2021-01-26;21:44:18.9;18;18.0;50.2
2021-01-26;21:55:08.8;14;14.0;36.3
2021-01-26;22:00:01.1;13;13.0;43.8
2021-01-26;22:18:30.3;8;8.0;38.9
```

One line per event: the time of the first trigger of the event, the number of stations that triggered, the coincidence sum and the duration of the trigger (s).

!!! warning
    `trigg` **appends** to `coincidence_sum.txt` and `coincidence_pick.txt`. If you run it again with the same output folder, delete them first or use a new folder.

![Screenshot](img/T7_coincidence.png)
<!-- IMAGE PLACEHOLDER: the figure saved by --plot (traces, combined CF and the red dotted lines of the 5 events). -->

To compare the CFs, change `cf_type` in `coin_config.ini` to `power_mod` and then to `kurtosis`, and run `trigg` again with other output folders. These are the three results:

| Event | power_mod | kurtosis | power_mod + kurtosis |
|---|---|---|---|
| start of the data | | 21:00:01.8 (9) | |
| 21:36 earthquake | 21:36:31.2 (16) | 21:36:33.9 (18) | 21:36:33.2 (18) |
| | | 21:40:10.0 (4) | |
| 21:44 earthquake | 21:44:17.1 (15) | 21:44:19.5 (18) | 21:44:18.9 (18) |
| 21:54 earthquake | 21:55:09.5 (10) | 21:53:32.9 (18), 127 s long | 21:55:08.8 (14) |
| | | 21:57:51.2 (8) | |
| aftershock | | 22:00:01.3 (16) | 22:00:01.1 (13) |
| aftershock | | 22:09:21.0 (13) | |
| | | 22:11:21.0 (3) | |
| | | 22:13:24.7 (8) | |
| aftershock | | 22:18:28.1 (14) | 22:18:30.3 (8) |
| | | 22:24:46.1 (3) | |
| **Total** | **3** | **12** | **5** |

The number of stations that triggered is in brackets. Let's discuss them:

- **power_mod** finds only the three big earthquakes. Its trigger for 21:54 comes 13 s late (21:55:09.5, while the first P arrives at UMV15 at 21:54:56) and with only 10 stations, because of the foreshock in the background window (Step 2).
- **kurtosis** finds 12 detections. Most of them have consistent P picks in Tutorial 5 at many stations, so they are real small aftershocks (22:00, 22:09, 22:18...). But it also has problems:
    - a false detection at 21:00:01.8, in the first seconds of the data;
    - the foreshock of 21:54:05 and the main shock are joined into one trigger of 127 s that starts at 21:53:32.9;
    - several detections with only 3–4 stations, which need to be checked.
- **power_mod + kurtosis** finds the three big earthquakes and the two clearest aftershocks, at 22:00 and 22:18, with no false detections.

The combination is the most balanced choice, and it is the one we keep.

!!! tip
    Lowering the threshold gives more events, but be careful. With the combined CF and `threshold_on = 3.5` you get 10 detections: the small aftershock of 22:09 appears, but also the false detection at the start of the data, and the trigger of 21:54 starts with the foreshock (21:54:15) and lasts 90 s. Calibrate the thresholds on a quiet period of your data and look at the CFs (Steps 2–4) before trusting the detections.

---

## Step 7: Splitting the picks into events

Because we gave `--picking_file`, `trigg` also wrote `coincidence_pick.txt`. For every event, it takes the picks of Tutorial 5 within ±`centroid_radio`/2 = ±20 s of the event time, and it writes the events that have at least `coincidence` picks:

```
Event_1
Station_name	Instrument	Component	P_phase_onset	P_phase_descriptor	First_Motion	Date	Hour_min	Seconds	Err	ErrMag	Coda_duration	Amplitude	Period
EADA	?	HHE	?	S	?	20210126	2136	18.02	GAU	0.5	-1.0	2330000.0	-1.0
EADA	?	HHN	?	S	?	20210126	2136	19.85	GAU	0.5	-1.0	1720000.0	-1.0
UMV15	?	EHZ	?	P	U	20210126	2136	33.98	GAU	0.02	-1.0	149000000000.0	-1.0
...
```

It has the same format as the picks of Tutorial 5, with the column `First_Motion`: the **polarities of PolarCAP are kept**.

| Event | Time | Picks | First and last pick |
|---|---|---|---|
| Event_1 | 21:36:33.2 | 32 | 21:36:18.0 – 21:36:51.7 |
| Event_2 | 21:44:18.9 | 33 | 21:44:06.4 – 21:44:37.3 |
| Event_3 | 21:55:08.8 | 62 | 21:54:51.2 – 21:55:28.6 |
| Event_4 | 22:00:01.1 | 37 | 21:59:51.0 – 22:00:19.2 |
| Event_5 | 22:18:30.3 | 40 | 22:18:12.5 – 22:18:49.1 |

Look at the first and last picks of Event_1. The window starts at 21:36:18, **15 seconds before the earthquake**: the two S picks of EADA at 21:36:18 and 21:36:20 are noise. And it ends at 21:36:52, so the S waves of the distant stations (which arrive until 21:37:33 in Tutorial 6) are lost. This is the main difference with the associator:

- the **coincidence trigger** groups the picks only by **time**, in a fixed window around the detection;
- **REAL** (Tutorial 6) checks that every pick is **consistent with a hypocentre and the travel times**, and throws away the picks that are not.

---

## Step 8: Locating the detected events

`coincidence_pick.txt` can be given directly to `locate`. Use the `nll_config.ini` of Tutorial 6 (with `DISTANCE_LIMIT = 150`) and change only the picks:

```
PATH_TO_PICKS = /full/path/to/tutorial5/coincidence/combined/coincidence_pick.txt
```

```bash
surfquake locate -i ./tutorial5/metadata/ES_network.xml -c ./tutorial5/configs/nll_config.ini -o ./tutorial5/location/coincidence -g
```

| Event | Origin time (UTC) | Lat (°) | Lon (°) | Depth (km) | RMS (s) | Phases used |
|---|---|---|---|---|---|---|
| Event_1 | 21:36:22.07 | 37.6986 | -4.2945 | 11.0 | 5.54 | 20 |
| Event_2 | 21:44:18.19 | 37.1741 | -3.7073 | 7.0 | 0.37 | 17 |
| Event_3 | 21:54:54.28 | 37.2242 | -3.7687 | 20.9 | 5.05 | 32 |
| Event_4 | 21:59:59.66 | 37.1704 | -3.6974 | 4.4 | 0.34 | 17 |
| Event_5 | 22:18:26.79 | 37.1937 | -3.6972 | 4.4 | 0.44 | 21 |

- **Event_2, Event_4 and Event_5** are well located (RMS below 0.5 s), in the same place as the sequence of Tutorial 6. Event_4 and Event_5 are **new**: the two aftershocks of 22:00 and 22:18 were not in the REAL catalogue of Tutorial 6.
- **Event_1 and Event_3** have RMS of 5 s and wrong locations: Event_1 is about 80 km to the northwest of the sequence, and Event_3 is 21 km deep. The noise picks of the ±20 s window (like the S picks of EADA before the origin time) pull the location away.

So the two tools are complementary:

- the **coincidence trigger** is a good **detector**: it found events that the associator missed, and it is fast and easy to tune by looking at the CFs;
- the **associator** is a better way to **group the picks**, because it checks them against the travel times.

A practical workflow is to use `trigg` to find the events and check their number, and `associate` to build the pick files for the location. If you locate the output of `trigg`, always look at the RMS and the residuals (Tutorial 6, Step 7) and remove the bad picks.

---

## Step 9: Coincidence trigger from Python

```python linenums="1"
import os
from surfquakecore.project.surf_project import SurfProject
from surfquakecore.coincidence_trigger.coincidence_trigger import CoincidenceTrigger

if __name__ == "__main__":
    base = os.path.abspath("./tutorial5")
    output = os.path.join(base, "coincidence", "combined")
    os.makedirs(output, exist_ok=True)

    # Project of Tutorial 5, only vertical components
    sp = SurfProject.load_project(os.path.join(base, "project", "granada"))
    sp.filter_project_keys(channel="?HZ")
    sp.get_data_files()

    ct = CoincidenceTrigger([sp], os.path.join(base, "configs", "coin_config.ini"),
                            picking_file=os.path.join(base, "picks", "nll_picks_polarities.txt"),
                            output_folder=output, plot=True)
    events = ct.optimized_project_processing()
    print("Detected events:", [str(e) for e in events])
```

The CFs can also be computed directly on an ObsPy Stream, for example to make your own plots:

```python linenums="1"
from obspy import read
from surfquakecore.data_processing.wavelet import cwt_cf_stream, robust_zscore, combine_cf_streams

st = read("./tutorial5/data/*HZ*")
st.merge(method=1, fill_value="interpolate")

cfs = cwt_cf_stream(st, fmin=0.5, fmax=8.0, cycles=6, voices_per_octave=16, wavelet="cm",
                    cf_type=("power_mod", "kurtosis"), lowpass_freq=1.0,
                    win_before=20.0, win_after=4.0, gap=0.5, win_kurt=4.0)

st_pm = robust_zscore(cfs["power_mod"], norm="tail", q=0.99)    # sigma units
st_ku = robust_zscore(cfs["kurtosis"], norm="tail", q=0.99)
st_cf = combine_cf_streams(cfs["power_mod"], cfs["kurtosis"], method="stouffer",
                           norm="tail", q=0.99, tolerance=0.5, final_norm=True)
```

`cwt_cf_stream` returns a dictionary with one Stream per CF type. The CF traces keep the ids of the input traces and are aligned with them in time.

---

## Step 10: The bash script

```bash
#!/bin/bash
# Activate your conda environment
eval "$(conda shell.bash hook)"
conda activate surfquake  # Replace with the name of your environment

BASE=./tutorial5
mkdir -p $BASE/coincidence/combined

# Look at the characteristic functions (interactive)
surfquake processing -p $BASE/project/granada -c $BASE/configs/cf_combined.yaml -ch "?HZ"

# Coincidence trigger and splitting of the picks of Tutorial 5
surfquake trigg -p $BASE/project/granada -c $BASE/configs/coin_config.ini -o $BASE/coincidence/combined -ch "?HZ" --picking_file $BASE/picks/nll_picks_polarities.txt --plot

# Location (PATH_TO_PICKS in nll_config.ini -> coincidence_pick.txt)
surfquake locate -i $BASE/metadata/ES_network.xml -c $BASE/configs/nll_config.ini -o $BASE/location/coincidence -g
```

```bash
chmod u+x run_coincidence.sh
./run_coincidence.sh
```

---

## Discussion

- A **characteristic function** transforms each trace into a curve that grows when a phase arrives. The CWT computes many frequency bands at once and several CFs from the same scalogram.
- **power_mod** compares the energy after and before each moment, weighted by the energy: few and clean detections of strong arrivals. A previous event inside the background window (the foreshock of 21:54) lowers its contrast.
- **kurtosis** reacts to impulsive onsets: it sees small aftershocks, but also glitches and the start of the data, and it can join close events into one long trigger.
- With `norm = tail`, all the CFs are in **sigma units**, so the same threshold works for every station and every CF.
- **Combining** both with `stouffer` keeps the detections where they agree: here the three big earthquakes and two aftershocks, with no false detections.
- The **coincidence trigger** declares an event when at least `coincidence` stations are ON at the same time. Look at the CFs with `processing` before choosing the thresholds.
- With `--picking_file`, `trigg` splits the picks into events and keeps the polarities. The split is only by time (±`centroid_radio`/2), so it can include noise picks and lose late phases. REAL checks the picks against the travel times.
- Use the coincidence trigger to **detect** and the associator to **group the picks** for the location.

---

## References

Baillard, Christian, et al. "An automatic kurtosis-based P- and S-phase picker designed for local seismic networks." Bulletin of the Seismological Society of America 104.1 (2014): 394-409.

Cabieces, Roberto, et al. "Slowness vector estimation over large-aperture sparse arrays with the Continuous Wavelet Transform (CWT): application to Ocean Bottom Seismometers." Geophysical Journal International 223.3 (2020): 1919-1934.

Gibbons, Steven J., Frode Ringdal, and Tormod Kværna. "Detection and characterization of seismic phases using continuous spectral estimation on incoherent and partially coherent arrays." Geophysical Journal International 172.1 (2008): 405-421.

Withers, Mitchell, et al. "A comparison of select trigger algorithms for automated global seismic phase and event detection." Bulletin of the Seismological Society of America 88.1 (1998): 95-106.
