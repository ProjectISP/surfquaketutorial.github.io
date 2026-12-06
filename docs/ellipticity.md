# **Rayleigh-wave Ellipticity (DOP-E)**

The **ellipticity** of a Rayleigh wave is the ratio between the horizontal and the vertical amplitude of its elliptical particle motion, **H/V**, measured as a function of frequency. It depends only on the structure beneath the station (mostly the shear-wave velocity of the upper layers), not on the source, so it is a single-station constraint on the local structure. It is very sensitive to strong velocity contrasts such as sediments over bedrock.

SurfQuake measures it with a Python port of **DOP-E** (M. Schimmel, v1.2): the three components are transformed to the time-frequency domain and, at every time and frequency, the polarization of the dominant signal is measured. Only the points where the motion is **stably elliptical in a vertical plane** (high Degree Of Polarization, DOP) are kept as Rayleigh waves, and their H/V values are pooled into one H/V curve per station. It works with earthquake records and with **ambient noise**: long noise records give thousands of independent measurements.

The same Degree Of Polarization is used by the stream process [`dop_filter`](https://projectisp.github.io/surfquaketutorial.github.io/processing_stream_config/#dop-filter){: target="_blank" rel="noopener noreferrer" } to filter three-component data.

References:

```
    Berbellini, A., Schimmel, M., Ferreira, A. M. G., & Morelli, A. (2018). Constraining S-wave
    velocity using Rayleigh wave ellipticity from polarization analysis of seismic noise.
    Geophysical Journal International, 216(3), 1817-1830.

    Schimmel, M., & Gallart, J. (2004). Degree of polarization filter for frequency-dependent
    signal enhancement through noise suppression. Bulletin of the Seismological Society of
    America, 94(3), 1016-1035.

    Schimmel, M., Stutzmann, E., Ardhuin, F., & Gallart, J. (2011). Polarized Earth's ambient
    microseismic noise. Geochemistry, Geophysics, Geosystems, 12(7).
```

---

# **How it works**

For every three-component sensor and every time window (segment):

1. **S-transform** of the three components: a time-frequency transform with a Gaussian window whose width scales with the period. The window contains `cycle` periods in its 2-sigma width (default 3).
2. **Polarization at every time and frequency.** The spectra of `2*nflen+1` neighbouring frequency bins are averaged, the 3x3 spectral matrix $C_{ij} = \langle X_i X_j^* \rangle$ is built and its main eigenvector gives the **ellipse** of the motion: the semi-major axis $\mathbf{a}$, the semi-minor axis $\mathbf{b}$ and the normal to the plane of motion, $\mathbf{p} = \mathbf{a} \times \mathbf{b}$.
3. **Degree Of Polarization (DOP).** The DOP measures how stable the plane of motion stays inside a short time window of `wlen` samples (from 0 = random to 1 = perfectly stable). For Rayleigh waves the plane must also be **vertical**: the DOP is multiplied by $\cos^8$ of the angle between the plane and the vertical, and two angular filters reject planes that are tilted (`zdeg`) or ellipses whose major axis is tilted (`wdeg`).
4. **Selection.** The points with DOP > `dopm` are kept.
5. **H/V** of every kept point, from the ellipse:

    $$
    \frac{H}{V} = \begin{cases}
    \dfrac{|\mathbf{b}_H|}{|\mathbf{a}_Z|}\,\dfrac{|b|}{|a|} & \text{if the major axis is closer to the vertical } (|\mathbf{a}_Z| > 1/\sqrt{2}) \\[2ex]
    \dfrac{|\mathbf{a}_H|}{|\mathbf{b}_Z|}\,\dfrac{|a|}{|b|} & \text{otherwise}
    \end{cases}
    $$

6. **H/V curve.** The H/V values of all segments are pooled per frequency: the curve is the **median**, with the **16 and 84 percentiles** as uncertainty.

The H/V uses the total horizontal amplitude, so it does **not** depend on the orientation of the horizontal components: misoriented sensors (e.g. OBS) give the right H/V. Only the azimuth of the plane of motion needs the true orientation.

!!! note "Peaks, troughs and the sense of motion"
    A theoretical ellipticity curve can go to infinity (**peak**: the vertical motion vanishes) and to zero (**trough**: the horizontal motion vanishes). Between them the particle motion is **prograde** instead of retrograde. For a soft layer over a stiffer half-space the peak is close to the resonance frequency $f_0 \approx V_S / 4h$. In measured curves the peak and the trough are smoothed into a broad maximum or minimum. DOP-E gives |H/V|, so the sense of motion is not in the curve; the azimuth column flips by about 180° where the motion becomes prograde.

---

# **Workflow**

```
 SurfQuake project (+ StationXML)
             │
   surfquake ellipticity  -c ellip_config.ini
             │
             ├──► <id>.hv.txt          H/V curve: freq, n, median, p16, p84
             ├──► <id>.hv.png          plot of the curve
             ├──► <id>_<start>.azi_dopm.asc   every selected point of each segment
             └──► <id>.ellip           all the selected points (pickle)
                         │
               surfquake ellipplot     re-plot with a stricter DOP, a time window,
                                       other axes; merge several runs
```

The usual way of working is:

1. Run `surfquake ellipticity` with a moderate threshold (e.g. `dopm = 0.7`).
2. Look at the curve and at the number of values per frequency (`n` in `hv.txt`).
3. Re-plot the saved `.ellip` file with `surfquake ellipplot` using a stricter threshold or a time window (no need to run the analysis again).

---

# **Ellipticity CLI**

## Usage

```
>> surfquake ellipticity -p [project.pkl] -c [ellip_config.ini] -o [output_folder]
```

## Generate template configuration

```
>> surfquake make_config -c ellip_config -o ./configs
```

## Interactive help

```
>> surfquake ellipticity -h
```

## Key arguments

```
-p, --project_file        [REQUIRED] Path to a saved project file
-o, --output_folder       [REQUIRED] Directory for the results
-c, --config_file         [REQUIRED] Ellipticity configuration (.ini)
-i, --inventory           [OPTIONAL] StationXML: orient Z/1/2 (OBS) sensors to Z/N/E and
                          remove the response ([Preprocess] remove_response)
-n, --net                 [OPTIONAL] Network code filter
-s, --station             [OPTIONAL] Station code filter
-ch, --channel            [OPTIONAL] Channel filter (keep the 3 components, e.g. "HH?")
--min_date                [OPTIONAL] Start date (YYYY-MM-DD HH:MM:SS)
--max_date                [OPTIONAL] End date   (YYYY-MM-DD HH:MM:SS)
--span_seconds            [OPTIONAL] Files read and merged at once (in seconds), DEFAULT 86400.
                          To analyse shorter windows set [Preprocess] segment_length
```

!!! tip "Components"
    Each sensor needs a complete set of three components. Z/N/E, Z/1/2 and Z/Y/X are accepted: with `-i` the horizontals are oriented to true North/East with the azimuth and dip of the inventory, otherwise 1/2 and Y/X are only renamed to N/E (the H/V is right anyway, only the azimuth would be rotated). Already rotated Z/R/T and L/Q/T records are accepted too (L/Q/T needs the inclination in the header to recover the vertical). Use `-ch` to keep only the seismometer channels (e.g. `-ch "HH?"`), so that hydrophones or pressure channels are not read.

## Example configuration

The template contains every key with its default value. Only `[Band]` `f1` and `f2` are required: any other key, or a whole section, can be removed.

```
[Band]
f1 = 0.02
f2 = 0.2
nfreq = 30
flog = True
dopm = 0.7
ell = 1.0
zdeg = 15.0
wdeg = 15.0

[DOP]
cycle = 3.0
nocyc = 0.0
mocyc = 0.0
wlen = auto
wfac = 0.5
wlenf = 0.0
pow = 4.0
nflen = 2
ave = False
med = False
bb = 10.0

[Preprocess]
fmin = 0.0
fmax = 0.0
sampling_rate = 0.0
segment_length = 3600.0
remove_response = False
units = VEL
pre_filt = auto
water_level = 60.0

[Output]
write_azi_dopm = True
hv = True
semi = False
zwout = False
plot = True
plot_x = frequency
plot_xscale = log
plot_yscale = log
log_hv = False
pickle = True
pickle_detail = all
```

### [Band]: frequencies and selection

| Parameter | Description |
| --- | --- |
| `f1`, `f2` | Frequency band [Hz] (required). |
| `nfreq` | Number of centre frequencies (default 50). The centre frequencies are snapped to the frequency bins of the FFT, so DOP-E may change this number slightly. |
| `flog` | `True`: centre frequencies evenly spaced in log10 (needs `f1` > 0). Recommended for bands of more than one octave. |
| `dopm` | DOP threshold: only the points with DOP > `dopm` are used (0-1, default 0.7). Higher = fewer but cleaner values. |
| `ell` | Keep the points with linearity $1 - \lvert b \rvert / \lvert a \rvert$ < `ell` (default 1.0 = no limit). It limits the H/V that can be measured to roughly $1-ell < H/V < 1/(1-ell)$, so keep 1.0 for ellipticity: lower values cut the peaks and troughs of the curve. |
| `zdeg` | Maximum angle [°] between the plane of motion and the vertical (default 15; ≥ 90 disables). |
| `wdeg` | Rejects ellipses whose major axis is tilted more than `wdeg` [°] from both the horizontal and the vertical (default 15; ≥ 90 disables). |

### [DOP]: time-frequency analysis and DOP

| Parameter | Description |
| --- | --- |
| `cycle` | Periods inside the 2-sigma width of the S-transform window (default 3). Larger = better frequency resolution, worse time resolution. |
| `nocyc`, `mocyc` | Alternative to `cycle`: a Gaussian window of fixed width, 2-sigma in seconds (`nocyc`) or in samples (`mocyc`). 0 = off. |
| `wlen` | DOP time window. `auto` (default, recommended): `wfac` x the S-transform window at every frequency, i.e. $wlen(f) = wfac \cdot cycle / (f \cdot dt)$ samples. A number: fixed window in samples (the original DOP-E, whose default is 7). |
| `wfac` | Fraction of the S-transform window used by `wlen = auto` (default 0.5 = 1.5 periods with `cycle` = 3). Larger = stricter test of stability, less time resolution. |
| `wlenf` | Legacy DOP-E frequency-dependent window, $wlen = wlenf \cdot f_2 / f$ samples (0 = off; if > 0 it overrides `wlen`). |
| `pow` | Power of the projection in the DOP (default 4). Larger = the DOP drops faster when the plane of motion changes. |
| `nflen` | `2*nflen+1` neighbouring frequency bins are averaged (default 2). |
| `ave` | `True`: average the spectral matrix instead of the spectra. |
| `med` | `True`: moving median of the linearity instead of the mean. |
| `bb` | Vertical scale factor of DOP-E (default 10). The vertical is amplified for the polarization analysis and the H/V is corrected back; keep the default. |

### [Preprocess]: before the analysis

| Parameter | Description |
| --- | --- |
| `fmin`, `fmax` | Optional band-pass [Hz] before DOP-E (0 = off). Useful to remove strong energy outside the band (e.g. infragravity and tilt noise of OBSs). The plot shades the frequencies outside `fmin`-`fmax`. |
| `sampling_rate` | Optional resampling [Hz] (0 = off), to speed up the analysis. Keep it above 2 x `f2`. |
| `segment_length` | Length [s] of the windows analysed one by one (0 = the whole record). All windows are pooled into one curve. |
| `remove_response` | `True`: remove the instrument response with the inventory (`-i` needed). Needed when the vertical and the horizontals have different responses (OBS, mixed sensors). |
| `units` | Output of the response removal: `DISP`, `VEL`, `ACC` or `DEF`. The H/V does not depend on it. |
| `pre_filt` | Pre-filter of the response removal: `auto` (around `f1`-`f2`), `none`, or four increasing frequencies, e.g. `0.005, 0.01, 0.3, 0.4`. |
| `water_level` | Water level [dB] of the response removal (≤ 0 = off). |

### [Output]

| Parameter | Description |
| --- | --- |
| `write_azi_dopm` | Write the DOP-E file of every segment (`<id>_<start>.azi_dopm.asc`). |
| `hv`, `semi`, `zwout` | Extra columns of the azi_dopm files (see below). |
| `plot` | Write the png of the H/V curve per station. |
| `plot_x` | x axis: `frequency` [Hz] or `period` [s]. |
| `plot_xscale`, `plot_yscale` | `log` or `linear`. |
| `log_hv` | `True`: plot $\log_{10}(H/V)$ (0 = H/V of 1) on a linear y axis; `plot_yscale` is then ignored. |
| `pickle` | Write `<id>.ellip` with every selected point, to re-plot later. |
| `pickle_detail` | `all`: every attribute of each point (azimuth, linearity, angles...); `hv`: time, frequency, DOP and H/V only (about half the size). |

## Output files

One set of files per sensor, named by its id without the component, e.g. `IU.ANMO.00.LH`.

**`<id>.hv.txt`**: the H/V curve.

```
# freq[Hz] n median_HV p16_HV p84_HV
    0.01000000      345     1.006554     0.970111     3.568644
    0.01088398      260     0.844606     0.794401     0.883956
```

`n` is the number of H/V values at that frequency. Frequencies with fewer than 5 values are not plotted.

**`<id>.hv.png`**: every measured H/V value (grey), and the median with the 16-84 % bars. The y axis is fitted to the bars, so isolated outliers do not squash the curve.

**`<id>_<start>.azi_dopm.asc`**: the DOP-E file of each segment, with the same layout as the Fortran program. The first line is the reference time (year, julian day, hour, minute, second, millisecond); then one line per selected point:

| Columns | Content |
| --- | --- |
| always | azimuth [°], frequency [Hz], DOP, time [s from the reference time], linearity |
| `hv = True` | + H/V, $\lvert b \rvert / \lvert a \rvert$ (or $\lvert a \rvert / \lvert b \rvert$) |
| `semi = True` | + semi-major axis (Z, N, E), semi-minor axis (Z, N, E), before the H/V columns |
| `zwout = True` | + measured plane-vertical and major-axis angles [°] (replaces the `semi` columns) |

The azimuth is the direction of the plane of motion assuming retrograde motion: for a Rayleigh wave it points towards the source, i.e. it is the **back-azimuth** (from -180 to 180°). It is geographic for Z/N/E records (or Z/R/T with the back-azimuth in the header); otherwise it is measured from the radial direction.

**`<id>.ellip`**: every selected point of every segment (gzip pickle), to be used with `surfquake ellipplot` or in Python.

## Examples CLI

```
# Generate template config
>> surfquake make_config -c ellip_config -o ./configs

# One station, orient the sensors and remove the response with the inventory
>> surfquake ellipticity -p ./project.pkl -c ./configs/ellip_config.ini -o ./ellip_out \
   -s "UP12" -ch "HH?" -i ./metadata.xml

# One week of a network
>> surfquake ellipticity -p ./project.pkl -c ./configs/ellip_config.ini -o ./ellip_out \
   -n "8J" --min_date "2023-01-01 00:00:00" --max_date "2023-01-08 00:00:00"
```

---

# **Ellipplot CLI**

`surfquake ellipticity` stores every point with DOP > `dopm` in the `.ellip` files. This command draws the curve again from them, optionally with a **stricter DOP threshold**, a **time window** or other axes, and can write the new curve as text. Several files of the same station on the same frequency grid (e.g. different months) are **merged** into one curve.

## Usage

```
>> surfquake ellipplot -f [file.ellip ...]
```

## Key arguments

```
-f, --files        [REQUIRED] One or more .ellip files (merged into one curve)
    --dopm         [OPTIONAL] DOP threshold, stricter than the one of the run
    --tmin, --tmax [OPTIONAL] Time window of the points ('YYYY-MM-DD HH:MM:SS')
    --x            [OPTIONAL] x axis: frequency (default) or period
    --xscale       [OPTIONAL] log (default) or linear
    --yscale       [OPTIONAL] log (default) or linear
    --log_hv       [OPTIONAL] plot log10(H/V) on a linear axis
    --no_cloud     [OPTIONAL] do not draw every H/V value (grey cloud)
    --save_path    [OPTIONAL] folder or file to save the figure (default: show it)
    --extension    [OPTIONAL] figure format when save_path is a folder (png)
    --txt          [OPTIONAL] write the curve (freq n median p16 p84) to this file
    --info         [OPTIONAL] print a summary of the file(s) and exit
```

The threshold can only be made stricter: the points below the `dopm` of the run were not stored.

## Examples CLI

```
# Summary of a result
>> surfquake ellipplot -f ./ellip_out/IU.ANMO.00.LH.ellip --info

# Show the curve
>> surfquake ellipplot -f ./ellip_out/IU.ANMO.00.LH.ellip

# Stricter threshold, period axis, save the figure and the curve
>> surfquake ellipplot -f ./ellip_out/IU.ANMO.00.LH.ellip --dopm 0.85 --x period \
   --save_path ./figs --txt ./figs/ANMO_dop085.hv.txt

# Only the R1 window of an earthquake
>> surfquake ellipplot -f ./ellip_out/IU.ANMO.00.LH.ellip \
   --tmin "2011-03-11 06:25:00" --tmax "2011-03-11 06:38:00"

# Two months of an OBS in one curve, log10(H/V)
>> surfquake ellipplot -f ./jan/8J.UP12..HH.ellip ./feb/8J.UP12..HH.ellip --log_hv
```

---

# **Choosing the parameters**

## Earthquakes

Use teleseismic or regional events with clear surface waves, and periods where the fundamental-mode Rayleigh wave dominates.

- **Cut the window around the Rayleigh wave, with margins.** The S-transform window is long at long periods (with `cycle` = 3, 300 s at 100 s period), so leave about five minutes before and after the Rayleigh train. Keep later arrivals out (e.g. the surface waves of large aftershocks).
- **Remove the instrument response**, or check that the three components have the same response.
- Check the **azimuth** of the selected points: it should cluster around the back-azimuth of the event. Frequencies whose points come from other directions are not fundamental-mode Rayleigh waves.
- Frequencies with a small `n` compared with their neighbours are not reliable, even if their percentiles are narrow.

Example for a large teleseism recorded at 1 Hz (LH channels), periods of 20-100 s:

```
[Band]
f1 = 0.01
f2 = 0.05
nfreq = 20
flog = True
dopm = 0.8

[DOP]
cycle = 3.0
wlen = auto

[Preprocess]
segment_length = 0
remove_response = True

[Output]
plot = True
plot_x = period
```

!!! tip "Tohoku 2011 at IU.ANMO"
    For the 2011 Mw 9.1 Tohoku earthquake recorded at IU.ANMO (83°), the R1 Rayleigh wave arrives between about 06:25 and 06:38 UTC. A window from 06:16 to 06:44 keeps the margins of the S-transform and leaves out the surface waves of the Mw 7.9 (06:15:40) and Mw 7.7 (06:25:50) aftershocks, which reach the station after 06:50. With the window up to 07:16 the curve is visibly contaminated.

## Ambient noise

The polarized part of the noise is dominated by Rayleigh waves in the microseism band, so long records (days) give stable curves.

- Use `segment_length` (e.g. 3600 s): every hour is analysed separately and pooled.
- Resample to a few Hz (`sampling_rate`) to speed up the analysis.
- For **OBSs**: remove the response (vertical and horizontals often have different responses), and use a band-pass (`fmin`, `fmax`) to remove the infragravity / compliance noise on the vertical and the tilt noise on the horizontals at long periods. The orientation of the horizontals does not change the H/V.
- If the curve is still rising at `f2`, extend the band: the peak of the sediments may be above it.

Example for one day of an OBS (microseism band, 2.5-20 s):

```
[Band]
f1 = 0.05
f2 = 0.4
nfreq = 25
flog = True
dopm = 0.8

[DOP]
cycle = 3.0
wlen = auto

[Preprocess]
fmin = 0.03
fmax = 0.8
sampling_rate = 2.0
segment_length = 3600
remove_response = True

[Output]
write_azi_dopm = False
plot = True
log_hv = True
```

!!! note "Cost"
    The analysis solves a 3x3 eigen-problem per sample and centre frequency. One hour at 2 Hz with 25 frequencies is fast; one hour at 100 Hz is 50 times slower. Resample whenever `f2` allows it.

## Quality checks

- Look at `n` per frequency in `hv.txt` and re-plot with a stricter `dopm` (`ellipplot --dopm 0.85`): a robust curve hardly moves.
- Compare co-located sensors (e.g. locations 00 and 10) or different periods of time (`--tmin`, `--tmax`).
- Compare with the ellipticity predicted by a 1-D model of the site.

---

# **Python**

## Classes & Methods

[`Ellipticity`](https://github.com/rcabdia/SurfQuakeCore/blob/main/surfquakecore/polarization/ellipticity.py){: target="_blank" rel="noopener noreferrer" }

```
class Ellipticity:
    def __init__(self, projects: list, config: Union[str, EllipticityConfig], output_folder: str,
                 inventory=None, verbose: bool = True)

        """
        Attributes:
        - projects (list): list of SurfProject objects (e.g. from split_by_time_spans)
        - config (str, EllipticityConfig): path to ellip_config.ini or an EllipticityConfig
        - output_folder (str): folder for the results
        - inventory (Inventory): optional, to orient the sensors and remove the response

        Methods:
        - run(): process all the projects, write the outputs, return the curves (dict per station)
        - results: dict station id -> EllipticityResult, after run()
        """
```

[`EllipticityResult`](https://github.com/rcabdia/SurfQuakeCore/blob/main/surfquakecore/polarization/ellipticity.py){: target="_blank" rel="noopener noreferrer" }: the pooled result of one station (the `.ellip` file).

```
res = EllipticityResult.from_pickle("./ellip_out/IU.ANMO.00.LH.ellip")

res.curve(dopm=None, tmin=None, tmax=None, fmin=None, fmax=None)   # dict(freq, n, median, p16, p84)
res.table(...)            # dict of 1-D arrays, one value per point (time, freq, dop, hv, azimuth ...)
res.values_per_freq(...)  # list of H/V arrays, one per frequency
res.plot(save_path=None, dopm=None, tmin=None, tmax=None, x_axis="frequency",
         xscale="log", yscale="log", log_hv=False, cloud=True)
res.write_txt(path, ...)
res.to_pickle(folder)
EllipticityResult.merge([res1, res2])   # same station, same frequency grid
```

[`dop_e`](https://github.com/rcabdia/SurfQuakeCore/blob/main/surfquakecore/polarization/ellipticity.py){: target="_blank" rel="noopener noreferrer" }: DOP-E on three numpy arrays (vertical, north, east). It returns a `DopResult` with the DOP, the H/V, the azimuth and the ellipse of every time and frequency; `res.hv_curve()` gives the curve and `res.write_azi_dopm()` the DOP-E file.

## Example script: project

```python
import os
from obspy import read_inventory
from surfquakecore.project.surf_project import SurfProject
from surfquakecore.polarization.ellipticity import Ellipticity

if __name__ == '__main__':
    project_file = "./project.pkl"
    config_file = "./ellip_config.ini"
    output_folder = "./ellip_out"

    sp = SurfProject.load_project(os.path.abspath(project_file))
    sp.filter_project_keys(station="UP12", channel="HH?")
    subprojects = sp.split_by_time_spans(span_seconds=86400,
                                         min_date="2023-01-01 00:00:00",
                                         max_date="2023-01-03 00:00:00",
                                         file_selection_mode="overlap_threshold")

    inv = read_inventory("./metadata.xml")
    ell = Ellipticity(subprojects, os.path.abspath(config_file),
                      os.path.abspath(output_folder), inventory=inv)
    curves = ell.run()

    res = ell.results["8J.UP12..HH"]
    res.plot(save_path="./figs", dopm=0.85, x_axis="period")
```

## Example script: one event

For a single event it is quicker to work directly on the waveforms with `dop_e`:

```python
from obspy import read, read_inventory, UTCDateTime
from surfquakecore.polarization.dop import three_component_groups
from surfquakecore.polarization.ellipticity import dop_e

inv = read_inventory("IU.ANMO.xml")
st = read("IU.ANMO.00.LH*")
st.detrend("demean")
st.taper(0.05)
st.remove_response(inv, output="VEL", pre_filt=(0.004, 0.006, 0.1, 0.2))
st.trim(UTCDateTime("2011-03-11T06:16:23"), UTCDateTime("2011-03-11T06:44:00"))

groups, _ = three_component_groups(st, inventory=inv)
for z, n, e in groups:
    res = dop_e(z.data, n.data, e.data, z.stats.delta, reftime=z.stats.starttime,
                f1=0.01, f2=0.05, nfreq=20, flog=True, dopm=0.8, verbose=False)
    c = res.hv_curve()
    for f, nn, med in zip(c["freq"], c["n"], c["median"]):
        print(f"{1 / f:7.1f} s  n={nn:5d}  H/V={med:.3f}")
    res.write_azi_dopm(f"{z.id[:-1]}.azi_dopm.asc", hv=True)
```
