# Processing Stream Options

Stream methods use **several traces together**: the three components of a station, a reference trace and the others, the stations of an array, or the whole stream. Typical examples are rotating components, cross-correlating, stacking or beamforming.

They are written in the same `Analysis` section as the trace methods:

```yaml
Analysis:
  process_1:
    name: 'rmean'
    method: 'linear'
  process_2:
    name: 'taper'
    method: 'cosine'
    max_percentage: 0.05
  process_3:
    name: 'filter'
    type: 'bandpass'
    fmin: 0.5
    fmax: 8.0
    corners: 4
    zerophase: True
  process_4:
    name: 'stack'
    method: 'pw'
    order: 2
```

!!! note "Order of execution"
    Trace methods and stream methods run as two blocks. By default (`-op trace_first`) all trace methods are applied first, in their order, and then all stream methods, in their order. With `-op stream_first` the stream methods run first. The position of a stream step among the trace steps in the config file does not change this.

!!! tip "General rules"
    - Each `process_N` key must be **unique**. A repeated key silently replaces the earlier step.
    - Times in seconds, frequencies in Hz. Write decimals with a dot (`0.5`, `2.0`).
    - Most stream methods need traces with the **same sampling rate**. Use `resample` first if needed.
    - Some methods only write results to disk and pass the **same traces** to the next step: this is noted as *stream unchanged*.
    - A template with every stream method is available with `surfquake make_config -c stream_config`.

---

## A. Merging, alignment and stacking

### Concatenate

Joins the time-continuous segments of the same channel into a single trace. Data are often split into several segments (daily files, instrument restarts, transmission delays). Internally it uses ObsPy `Stream.merge()` with linear interpolation:

- Overlapping segments are merged into one continuous trace.
- Gaps are filled by linear interpolation between the adjacent samples.
- Traces with different ids or sampling rates are left unmerged.

```yaml
Analysis:
  process_1:
    name: 'concat'
```

Note: concatenation is done automatically by **surfquake processing** and **surfquake processing_daily**, but not by **surfquake quick**, which gives you full control.

---

### Synchronization

Puts all traces on a common time reference, which is needed before stacking or comparing waveforms.

- **`starttime`**: gives all traces the same (dummy) start time. Use it to overlay or stack records that start at a meaningful point but belong to different events or dates, for example traces already cut around the P arrival.
- **`MCCC`** (Multi-Channel Cross-Correlation): measures the relative delays between all **pairs** of traces by cross-correlation, and solves for the set of delays that best fits all pairs in a least-squares sense. Using all pairs together makes the alignment much more robust than correlating each trace with a single reference, which is very effective with noisy data, or when arrivals differ due to path effects or clock drifts.

```yaml
Analysis:
  process_1:
    name: 'synch'
    method: 'MCCC'
```

> **Scientific Reference**:
>
> VanDecar, J. C., & Crosson, R. S. (1990). Determination of teleseismic relative phase arrival times using multi-channel cross-correlation and least squares. *Bulletin of the Seismological Society of America*, 80(1), 150–169.

---

### Shift

Moves the traces in time. It is used to align waveforms on a phase before stacking, comparing or plotting them. Please review [Trace Header](https://projectisp.github.io/surfquaketutorial.github.io/trace_header_documentation/){: target="_blank" rel="noopener noreferrer" } to fully understand this method. Use **one** of the options:

| Option | Description |
|--------|-------------|
| `phase_theo` | Align on a **theoretical** arrival time, stored in `trace.stats.geodetic['arrivals']` (computed when the traces are processed with an event file). Use it when model-based timing is reliable, e.g. teleseismic body waves. |
| `phase` | Align on an **observed pick**, stored in `trace.stats.picks`. Use it when you trust your picks more than the theoretical times. |
| `time_shifts` | Add a fixed offset (seconds) to the start time of each trace, one value per trace, in stream order. For full manual control. |

With `phase_theo` or `phase`, the samples before the phase are removed and every trace starts at the same time (1970-01-01, i.e. t = 0 at the phase). Traces without that phase are skipped with a warning.

If several options are given, the order of priority is `phase_theo`, then `phase`, then `time_shifts`. If none is valid, the stream is returned unchanged.

```yaml
Analysis:
  process_1:
    name: 'shift'
    time_shifts: [-5.0, 2.0]
```

```yaml
Analysis:
  process_1:
    name: 'shift'
    phase_theo: 'P'
    time_shifts: []
```

ℹ️ The key `time_shifts` must always be present, even when you align by phase. In that case write an empty list.

---

### Cut Stream

Cuts all traces of the stream to the same window. Unlike the trace method `cut`, the traces are **padded with zeros** where they have no data, so all of them end with the same length, which is required by array methods.

| Parameter | Description |
|-----------|-------------|
| `method` | `absolute` (`start`, `end`), `phase` (`phase_name`, `t_before`, `t_after` around each trace's pick) or `reference` (`t_before`, `t_after` around the reference time). |

```yaml
Analysis:
  process_1:
    name: 'cut_stream'
    method: 'absolute'
    start: 2018-08-21T00:27:15
    end: 2018-08-21T00:31:45
```

---

### Stack

Combines all traces into **one** trace (id `NET.STA..STK`). Summing aligned traces reinforces the coherent signal, while the incoherent noise partially cancels: with N traces and random noise, the signal-to-noise ratio improves by about $\sqrt{N}$. The traces must be aligned first (see `shift` and `synch`); they are cut to the shortest length before stacking.

| `method` | Description |
|----------|-------------|
| `linear` | Arithmetic mean of the traces. Preserves amplitudes; the reference method. |
| `pw` | **Phase-weighted stack** (Schimmel & Paulssen, 1997). The linear stack is multiplied by the phase coherence of the traces (computed from their instantaneous phase), raised to the power `order`. Samples where the phases agree are kept; incoherent samples are suppressed. Excellent noise reduction for weak coherent signals, but amplitudes are no longer reliable. |
| `root` | **N-th root stack**: the N-th root of each sample is stacked (keeping its sign) and the result is raised back to the power N. It enhances coherent signals and suppresses incoherent noise, but distorts the waveform. |

| Parameter | Description |
|-----------|-------------|
| `order` | (`pw`, `root`) integer exponent. Higher values give stronger weighting to coherent signals. `pw`: 1–2 are usual. |

```yaml
Analysis:
  process_1:
    name: 'stack'
    method: 'pw'
    order: 2
```

> **Scientific Reference**:
>
> Schimmel, M., & Paulssen, H. (1997). Noise reduction and detection of weak, coherent signals through phase-weighted stacks. *Geophysical Journal International*, 130(2), 497–505.

---

## B. Components: rotation and polarisation

### Rotate Seismograms

The horizontal sensors record in the North and East directions, which are not related to the earthquake. Rotating to the **ray** coordinates separates the wave types: on the **Radial** (R) component, along the great circle from the source, you find P and SV energy and Rayleigh waves; on the **Transverse** (T) component, perpendicular to it, SH energy and Love waves. The 3D rotation **LQT** goes one step further and uses the ray direction itself: L along the P ray, Q (SV) and T (SH) perpendicular to it.

Each station (network, station, location and band code) is rotated on its own, and its components are cut to their common time window.

#### Orientation of the sensors with the metadata

Not every sensor is installed with its horizontals pointing North and East. **Ocean-bottom seismometers** land on the sea floor with an unknown, random azimuth, and are recorded as `1`/`2` or `Y`/`X`; land sensors can also be misoriented by a few degrees. The real orientation of each channel, its **azimuth** (degrees clockwise from North) and its **dip** (degrees down from horizontal), is stored in the metadata.

When the metadata is given (`-i`), the rotations that start from Z/N/E (`->ZNE`, `NE->RT`, `ZNE->LQT`) first rotate every 3-component sensor to the **true** Z, North and East, using the azimuth and dip of each of its channels (SEED convention). Then the requested rotation is applied. This is the right way to process a large network of OBSs: one step corrects every station with its own orientation.

- Stations that are not in the metadata, or have no azimuth/dip, are not oriented: `1`/`2` and `Y`/`X` are only **renamed** to N/E, and a warning is printed. Their horizontals keep the sensor azimuth, so their rotations are only correct if the sensor was installed pointing North.
- Hydrophones have their own band code (e.g. `BDH`) and are never mixed with the seismometer (`BHZ`, `BH1`, `BH2`).
- A vertical with dip +90° (positive down) is flipped to the usual Z up.
- `use_inventory: False` turns the orientation off and keeps the old behaviour (rename only).

!!! tip "Orientation of OBSs"
    The metadata must contain the real azimuth of the horizontals. For OBSs it is usually estimated after the deployment (e.g. from the polarisation of P or Rayleigh waves, or from ambient noise) and written into the station file.

#### Parameters

- **`type`**: the rotation.
    - `->ZNE`: only orients the sensors to true Z, North, East with the metadata (needs `-i`; no `method` or angles).
    - `NE->RT`: North and East to Radial and Transverse.
    - `RT->NE`: Radial and Transverse back to North and East.
    - `ZNE->LQT`: Z, North, East to the ray-based L, Q, T system.
    - `LQT->ZNE`: L, Q, T back to Z, North, East.

- **`method`**: how the angles are obtained (not used by `->ZNE`).
    - `GAC`: Great Arc Circle. The back-azimuth (and the inclination) come from the trace headers, so the event information must be available (e.g. processing with an event file).
    - `FREE`: the angles given by the user.

- **`angle`** (float): back-azimuth from the station to the source, in degrees (`FREE`).
- **`inclination`** (float): inclination of the ray at the station, in degrees (`FREE`). Only used by the LQT rotations; write `0.0` for `NE->RT`.
- **`use_inventory`** (bool, optional, default `True`): orient the sensors with the metadata before rotating. Only used when the metadata is given.

```yaml
Analysis:
  process_1:
    name: 'rotate'
    type: 'NE->RT'
    method: 'FREE'
    angle: 30.0
    inclination: 0.0
```

Rotate a network of OBSs to the great circle of each station, with the orientation of every sensor from the metadata (`-i`) and the back-azimuth of each station from the event file (`-e`):

```bash
surfquake processing -w "./data/*" -i "./metadata/obs_network.xml" -e "./events/event_file.txt" -c "./configs/rotate_config.yaml" -o "./output" -t 300
```

```yaml
Analysis:
  process_1:
    name: 'rotate'
    type: 'NE->RT'
    method: 'GAC'
```

Only orient the sensors to Z/N/E, for example before particle motion or a stack:

```yaml
Analysis:
  process_1:
    name: 'rotate'
    type: '->ZNE'
```

In the interactive plot, the command `rotate` does the same: with metadata loaded it orients the sensors first, `rotate ->ZNE` only orients them, and `--no_inventory` skips the orientation (`help rotate`).

---

### Particle Motion

Analyses the **polarisation** of the ground motion at each station: the 3D path followed by a particle of the ground during the arrival. P waves are linearly polarised along the propagation direction, S waves perpendicular to it, and Rayleigh waves elliptical in the vertical-radial plane. The polarisation gives the back-azimuth and incidence angle of a wave from a single station, and helps to identify phases. *Stream unchanged.*

It needs complete Z-N-E (or Z-1-2, Z-Y-X) sets; the traces are cut to their common window. Please review [Particle Motion](https://projectisp.github.io/surfquaketutorial.github.io/particle_motion_documentation/){: target="_blank" rel="noopener noreferrer" }.

```yaml
Analysis:
  process_1:
    name: 'particle_motion'
    output_path: './particle_motion'
```

---

### DOP Filter

The **Degree Of Polarization (DOP) filter** (Schimmel & Gallart, 2004) enhances the polarized signals of each three-component sensor and attenuates the noise. The three components are transformed to the time-frequency domain (S-transform), the polarization of the dominant signal is measured at every time and frequency, and the transform is weighted by the DOP and inverted back to time:

$$
S_{filt}(t, f) = S(t, f) \cdot DOP(t, f)^{power}
$$

The DOP goes from 0 (random motion) to 1 (the motion keeps the same polarization inside a short time window), so polarized arrivals are kept and the unpolarized noise is removed. The **same weight** is applied to the three components, so the polarization of what survives is preserved. It is the same polarization analysis used to measure the [Rayleigh-wave ellipticity](https://projectisp.github.io/surfquaketutorial.github.io/ellipticity/){: target="_blank" rel="noopener noreferrer" }.

The kind of polarization that is kept is chosen with `mode`:

| `mode` | Keeps | Typical use |
| --- | --- | --- |
| `elliptical` (default) | Any stable elliptical motion, in any plane. | General enhancement of surface waves and polarized noise. |
| `rayleigh` | Elliptical motion in a **vertical** plane (the DOP-E criterion, with the `zdeg` / `wdeg` filters). | Rayleigh waves; removes Love waves and body waves. |
| `linear` | Motion along a stable axis. | Body waves (P, S). |

Components: each sensor needs a complete Z-N-E set (or Z-1-2, Z-Y-X); with metadata (`-i`) the sensors are oriented with the inventory first, otherwise 1/2 and Y/X are renamed to N/E. Already rotated **Z-R-T** and **L-Q-T** sets are filtered as they are and keep their channel codes (`rayleigh` on L-Q-T needs the inclination in the header). Each set is cut to its common time window. Traces that are not part of a complete set pass unchanged (`keep_others`).

| Parameter | Description |
| --- | --- |
| `fmin`, `fmax` | Frequency band [Hz] (required). The **output is band-limited** to `fmin`-`fmax` (with a cosine taper at the edges). |
| `mode` | `elliptical` (default), `rayleigh` or `linear`. |
| `power` | Weight = DOP<sup>power</sup> (default 1). Larger = harder filter (e.g. 2-4). |
| `dop_min` | Weight 0 where DOP < `dop_min` (default 0 = off). |
| `nfreq`, `flog` | Number of centre frequencies where the DOP is measured (default 50) and log10 spacing (`flog: True`, needs `fmin` > 0). The weight is interpolated between them. |
| `cycle` | Periods in the 2-sigma width of the S-transform window (default 3). |
| `wlen` | DOP time window. `'auto'` (default): `wfac` x the S-transform window at every frequency, $wlen(f) = wfac \cdot cycle / (f \cdot dt)$ samples. An integer: fixed window in samples (legacy DOP-E, e.g. 7). |
| `wfac` | Fraction of the S-transform window used by `'auto'` (default 0.5 = 1.5 periods with `cycle` 3). Larger = stricter test, less time resolution. |
| `wlenf` | Legacy window $wlen = wlenf \cdot f_{max} / f$ samples (default 0 = off; if > 0 it overrides `wlen`). |
| `pow` | Power of the projection in the DOP (default 4). |
| `nflen` | `2*nflen+1` frequency bins averaged (default 2). |
| `ave` | `True`: average the spectral matrix instead of the spectra. |
| `ell` | Weight 0 where the linearity is ≥ `ell` (default 1.0 = off). |
| `zdeg`, `wdeg` | `rayleigh` only: maximum angle [°] of the plane of motion from the vertical, and rejection of ellipses with a tilted major axis (default 15; ≥ 90 disables). |
| `BB` | `rayleigh` only: vertical scale factor of DOP-E (default 10). Only used to measure the polarization: the output keeps its true amplitudes. |
| `inverse` | `local` (default): time-local inverse S-transform (Schimmel & Gallart, 2005), the weight at a time acts only at that time. `stockwell`: classic inverse. |
| `taper` | Fraction of the band tapered at each edge (default 0.1). |
| `use_inventory` | `True` (default): orient the sensors with the metadata when it is given. |
| `keep_others` | `True` (default): traces that are not part of a complete set pass unchanged; `False`: they are dropped. |

Rayleigh waves of a teleseism (20-100 s):

```yaml
Analysis:
  process_1:
    name: 'dop_filter'
    fmin: 0.01
    fmax: 0.05
    mode: 'rayleigh'
    nfreq: 30
    flog: True
    cycle: 3.0
    wlen: 'auto'
    wfac: 0.5
    power: 2.0
```

Body waves of a local event:

```yaml
Analysis:
  process_1:
    name: 'dop_filter'
    fmin: 1.0
    fmax: 10.0
    mode: 'linear'
    nfreq: 30
    flog: True
    power: 2.0
    dop_min: 0.3
```

!!! tip "Cost and good practice"
    The filter solves a 3x3 eigen-problem per sample and centre frequency, so the cost grows with the number of samples and `nfreq`. Cut the data around the signal (`cut`) and resample (`resample`) to a few times `fmax` before the filter. Remove the mean and the trend first; the response only needs to be removed when the components have different responses. The parameters used are saved in the header of each trace (`stats.dop_filter`).

    `wlen`, `nfreq` and `nflen` must be integers in the YAML (`7`, not `7.0`); `wlen` can also be `'auto'`.

---

## C. Operations against a reference trace

These methods take one trace of the stream as a reference (the *master* trace) and process every trace of the stream against it: **n traces in, n traces out**. The reference trace is processed with itself (autocorrelation, autodeconvolution).

The reference is set with `reference_idx`, in one of two ways:

- **Index** (int): the position of the trace in the stream, `0` = first trace.
- **Trace id** (str): `'NET.STA.LOC.CHA'`, between quotes, e.g. `'IM.IL02..SHZ'`.

```yaml
    reference_idx: 0                # by index: the first trace of the stream
```

```yaml
    reference_idx: 'IM.IL02..SHZ'   # by id: this trace, wherever it is in the stream
```

!!! tip "Prefer the trace id"
    The order of the traces in the stream depends on the files that are read and on the previous steps, so an index can silently point to a different station. The id always selects the same trace. If the id is not in the stream, the step stops with an error that lists the available ids; if the same id appears more than once (e.g. several segments of one channel), use `concat` first or give an index.

### Cross Correlation & Convolution

**Cross-correlation** measures the similarity of two signals as a function of the time lag between them. The lag of its maximum is the delay between the signals, which is the basis of relative arrival times, template matching, repeating events and ambient noise interferometry (the correlation of the noise at two stations approximates the Green's function between them).

**Convolution** is the same operation with one of the signals reversed in time. It is the response of a linear system: for example, convolving a source time function with a Green's function gives a synthetic seismogram.

- **`name`**: `cross_correlate` or `convolve`.

- **`mode`**: which lags are returned, following the [NumPy `correlate`](https://numpy.org/doc/stable/reference/generated/numpy.correlate.html){: target="_blank" rel="noopener noreferrer" } method:
    - `full`: all lags, including partial overlaps. Best if you want to scan the entire signal.
    - `valid`: only the lags where the signals fully overlap. Safer when you want to avoid edge effects.
    - `same`: output of the same length as the input, centred around zero lag.

- **`normalize`**: how the correlation is normalised (not applied in convolution).
    - `full`: zero-normalised cross-correlation (ZNCC), normalised by the local energy of the signals. The result is a correlation coefficient between −1 and 1, the most statistically meaningful.
    - `naive`: normalised by the global energy of both signals. Faster, but it may be biased if the amplitude changes along the traces.

- **`reference_idx`**: the reference trace, as its index (int) or its trace id (str). See above.
- **`trim`**: if `True`, all traces are first cut to the common time window (latest start, earliest end). Recommended, because then the zero lag means the same time for every pair.

The output traces are named `<ref_station>_<station>` with an `X` in the channel (e.g. `HXZ`).

```yaml
Analysis:
  process_1:
    name: 'cross_correlate'
    mode: 'full'
    normalize: 'full'
    reference_idx: 'IM.IL02..SHZ'
    trim: True
```

---

### Deconvolution

Deconvolution is the inverse of convolution: it **removes the reference signal** from the other traces. Dividing the spectrum of each trace by the spectrum of the reference cancels everything they share (source time function, instrument, common path) and leaves what is specific to each trace.

Typical uses are **receiver functions** (the radial component deconvolved by the vertical, leaving the P-to-S conversions under the station) and **empirical Green's functions** (a large event deconvolved by a small co-located one, leaving the source time function of the large event).

The spectral division is unstable where the reference spectrum is close to zero, so it is stabilised with a **water level** (Clayton & Wiggins, 1976): the reference power spectrum is never allowed below a fraction of its maximum.

| Parameter | Description |
|-----------|-------------|
| `reference_idx` | The reference trace, as its index (int) or its trace id (str). |
| `water_level` | Fraction of the maximum reference power used as floor (float, default 0.001). Typical 0.001–0.1: larger = more stable, but lower resolution. |
| `normalize` | `True`: scale so that the reference deconvolved by itself peaks at 1. |
| `trim` | `True`: cut all traces to the common time window first. |
| `gaussian_filter` | (optional) width *a* of a Gaussian low-pass $G(f) = e^{-(2\pi f)^2 / 4a^2}$ applied to the result, which removes the high-frequency noise amplified by the division. *a* = 2.5 keeps up to about 1 Hz, as in receiver functions. |

```yaml
Analysis:
  process_1:
    name: 'deconv'
    reference_idx: 0
    water_level: 0.0001
    normalize: True
    trim: True
    gaussian_filter: 2.5
```

---

### Cross Spectrum

Compares every trace with the reference trace **in the frequency domain**. *Stream unchanged*: the results are saved in `output_path`.

- **Cross-spectral density**: the spectrum of the cross-correlation. Its phase gives the delay between the traces at each frequency.
- **Coherence**: between 0 and 1, how linearly related the two traces are at each frequency. It shows in which band two stations record the same signal.
- **Transfer function**: the frequency response that turns the reference into the other trace (e.g. site amplification relative to a rock station).

| Parameter | Description |
|-----------|-------------|
| `method` | `welch` (average of overlapping windows) or `multitaper` (several orthogonal tapers, lower variance). |
| `win` | Window length in seconds (`welch`). |
| `overlap_percent` | Overlap between windows, in percent. |
| `reference_idx` | The reference trace, as its index (int) or its trace id (str). |
| `output_path` | Folder for the results. |
| optional | `nw` (multitaper time-bandwidth, default 4.0), `linf` / `lsup` (band limits in Hz), `trim` (default `True`), `compress` (default `True`). |

```yaml
Analysis:
  process_1:
    name: 'cross_spectrum'
    method: 'welch'
    win: 20.0
    overlap_percent: 50.0
    reference_idx: 0
    output_path: './cross_spectrum'
```

---

## D. Array analysis

### Beamforming

Estimates the **back-azimuth** and **apparent slowness** of the waves crossing an array, by testing a grid of slowness vectors, shifting and stacking the traces for each one, and keeping the one with the maximum coherent energy. *Stream unchanged*: the results are saved in `output_folder`. It needs an inventory with the coordinates of every station (`-i`).

Please review [Beamforming](https://projectisp.github.io/surfquaketutorial.github.io/beamforming_documentation/){: target="_blank" rel="noopener noreferrer" } for the description of every parameter.

```yaml
Analysis:
  process_1:
    name: 'beam'
    method: 'FK'
    timewindow: 3.0
    overlap: 0.05
    fmin: 1.0
    fmax: 8.0
    smax: 0.3
    slow_grid: 0.05
    output_folder: './beamforming'
```

---

## E. Arithmetic Operation (algebra)

Computes a new trace from a mathematical expression of the traces of the stream. Some examples of its use in signal processing:

- **Horizontal amplitude**: `sqrt(tr1**2 + tr2**2)` combines N and E into the total horizontal motion.
- **H/V ratios**, differences between co-located sensors (to check their response), sums and differences of components.
- **Energy and power**: `tr1**2`.
- **Instantaneous phase** of an analytic signal: `arctan2(tr2, tr1)`.

```yaml
Analysis:
  process_1:
    name: 'algebra'
    expression: "tr1 + tr2 - tr3"
    trim: True
    fill_gaps: True
```

| Option | Type | Description |
|----------|------|-------------|
| `expression` | `str` | The expression. `tr1` is the first trace of the stream, `tr2` the second, ... |
| `trim` | `bool` | Cut all traces to the common time window `[max(starttimes), min(endtimes)]` before evaluating the expression. Raises an exception if there is no overlap. |
| `fill_gaps` | `bool` | Merge the stream and fill internal gaps or overlaps using linear interpolation. |

All traces are resampled to the highest sampling rate of the stream before evaluating the expression. The output channels are named `ALG`, `ALG1`, ...

- Basic Functions

| Category | Operators | Example |
|-----------|-----------|---------|
| Arithmetic | `+`, `-`, `*`, `/`, `%` | `tr1 + tr2 * 2` |
| Power | `**` | `tr1 ** 2` |
| Floor Division | `//` | `tr1 // 2` |
| Unary | `+`, `-` | `-tr1` |

| Function | Description |
|-----------|-------------|
| `abs(x)` | Absolute value |
| `sqrt(x)` | Square root |
| `exp(x)` | Exponential |
| `log(x)` | Natural logarithm |
| `log2(x)` | Base-2 logarithm |
| `log10(x)` | Base-10 logarithm |
| `power(x, n)` | x to the power n |
| `mod(x, n)` | Remainder of x / n |

- Trigonometric Functions

| Function |
|----------|
| `sin`, `cos`, `tan`, `arcsin`, `arccos`, `arctan`, `arctan2` |
| `sinh`, `cosh`, `tanh` |

- Rounding Functions

| Function | Description |
|-----------|-------------|
| `ceil(x)` | Round up |
| `floor(x)` | Round down |
| `round(x)` | Round to nearest value |

- Signal Processing Helpers

| Function | Description |
|-----------|-------------|
| `sign(x)` | Sign of the signal |
| `diff(x)` | First difference (the output is one sample shorter) |
| `cumsum(x)` | Cumulative sum |
| `gradient(x)` | Numerical gradient |

- Complex Number Helpers

| Function | Description |
|-----------|-------------|
| `real(x)` | Real component |
| `imag(x)` | Imaginary component |

- Constants

| Constant | Value |
|-----------|-------|
| `pi` | π |
| `e` | Euler's number |

- Usage examples

| Goal | Expression |
|------|------------|
| Simple sum of two traces | `tr1 + tr2 * 1e-3` |
| Horizontal amplitude | `sqrt(tr1**2 + tr2**2)` |
| Complex math pipeline | `exp(tr1) + sin(tr2) * sqrt(abs(tr3))` |
| Multi-output (sum and difference) | `tr1 + tr2, tr1 - tr2` |
| Negate a trace | `-tr1` |
| Cumulative integral proxy | `cumsum(tr1)` |
| Numerical derivative | `gradient(tr1)` |
| Signal power | `tr1 ** 2` |
| Normalized ratio | `tr1 / (abs(tr2) + 1e-12)` |
| Phase extraction | `arctan2(tr2, tr1)` |

---

## F. Characteristic functions

A **characteristic function** (CF) transforms a waveform into a curve that rises when a seismic arrival starts. It is the core of automatic detection and picking. They are stream methods: n traces in, n CF traces out, with the same ids.

| Name | Idea |
|------|------|
| `snr` | STA/LTA: ratio of short-term to long-term average energy. The classic detector. |
| `envelope` | Instantaneous amplitude from the Hilbert transform. |
| `kurtosis` | Fourth-order statistics: high when the signal becomes impulsive. Sharp onsets. |
| `entropy` | Spectral entropy: drops when energy concentrates in a few frequencies. |
| `cwt_cf` | Wavelet-based CFs (energy, spectral ratio, entropy, centroid, kurtosis), optionally combined. |

Please review [Characteristic Functions](https://projectisp.github.io/surfquaketutorial.github.io/characteristic_functions_documentation/){: target="_blank" rel="noopener noreferrer" } and the template `surfquake make_config -c ch_functions`.

---

## G. Export

### Chop continuous data

Cuts continuous data into **clock-aligned** files of fixed length (e.g. one MiniSEED file per hour starting at hh:00:00). It is the usual way to prepare continuous archives for ambient noise, PPSD or detection workflows. *Stream unchanged.*

| Parameter | Description |
|-----------|-------------|
| `chunk_length` | Length of each output file, in seconds (e.g. 3600 = 1 h). |
| `min_length` | Minimum amount of **real** recorded data a file must contain, in seconds. Files with less data are not written. |
| `overlap` | Overlap between consecutive files, in seconds (0 = contiguous). |
| `output_dir` | Folder for the MiniSEED files. |
| `max_interpolation_gap` | (optional, default 2) largest gap that is interpolated, in seconds. |

```yaml
Analysis:
  process_1:
    name: 'chop'
    chunk_length: 1800.0
    min_length: 1760.0
    overlap: 0.0
    output_dir: './chop_data'
```
