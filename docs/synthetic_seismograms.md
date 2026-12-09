# **Synthetic Seismograms (Wavenumber Integration)**

SurfQuake computes **complete synthetic seismograms** for a point source in a 1-D layered Earth: body waves, surface waves, head waves, multiples and the near field, all in the same trace. The method is the frequency–wavenumber (f-k) integration of **Computer Programs in Seismology** (CPS, R. B. Herrmann, Saint Louis University). The original Fortran program **hspec96** computes the response, and the other three steps are Python ports of the CPS programs:

| Step | CPS program | SurfQuake command | What it does |
| --- | --- | --- | --- |
| 1 | hprep96 + hspec96 | `surfquake hspec96` | Green's functions in the frequency domain (`hspec96.grn`) |
| 2 | hpulse96 | `surfquake hpulse96` | Green's functions in time, convolved with a source pulse |
| 3 | fmech96 | `surfquake synthetics` | Seismograms of a double couple, moment tensor, explosion or point force |

The Green's functions are computed once for a model, a set of distances and a set of source and receiver depths. Any number of mechanisms can then be synthesized from them in seconds, which is how they are used in waveform modelling and moment tensor inversion.

Models with a **water layer** on top are supported: the receiver can be on the sea floor or in the water column, where the **pressure** is computed too.

References:

- Herrmann, Robert B. "Computer Programs in Seismology: An evolving tool for instruction and research." *Seismological Research Letters* 84.6 (2013): 1081-1088.
- Bouchon, Michel. "A simple method to calculate Green's functions for elastic layered media." *Bulletin of the Seismological Society of America* 71.4 (1981): 959-971.
- Wang, Chien-Ying, and Robert B. Herrmann. "A numerical study of P-, SV-, and SH-wave generation in a plane layered medium." *Bulletin of the Seismological Society of America* 70.4 (1980): 1015-1036.
- Herrmann, Robert B., and Chien-Ying Wang. "A comparison of synthetic seismograms." *Bulletin of the Seismological Society of America* 75.1 (1985): 41-56.


---

# **Workflow**

```
 model96 file  +  distance file  (+ depth files)
             │
   surfquake hspec96   -M model.d -d distances.txt -HS 10 --out ./run
             │
             └──► ./run/hspec96.grn          Green's functions, frequency domain
                         │
               surfquake hpulse96   -t -l 4 -V --grn ./run/hspec96.grn --out ./run/green
                         │
                         └──► ./run/green/*.h5     ZDD RDD ZDS RDS TDS ZSS RSS TSS ZEX REX
                                     │             ZVF RVF ZHF RHF THF  (+ P.. in water)
                         surfquake synthetics   -DC -S 30 -D 60 -R 90 -MW 4.5 -A 45 -B 225
                                     │          --grn "./run/green/*" --out ./run/synth
                                     └──► ./run/synth/*.h5    Z, N, E  (or Z, R, T)
```

Step 1 is the expensive one. Steps 2 and 3 take seconds, so try different pulses and mechanisms on the same `hspec96.grn`.

---

# **Input files**

## Earth model

The model is a CPS **model96** file: a 12-line header and one line per layer, from the surface down. The last layer is the half-space (its thickness is ignored).

```
MODEL.01
Simple crust
ISOTROPIC
KGS
FLAT EARTH
1-D
CONSTANT VELOCITY
LINE08
LINE09
LINE10
LINE11
      H(KM)   VP(KM/S)   VS(KM/S) RHO(GM/CC)         QP         QS       ETAP       ETAS      FREFP      FREFS
     5.0000     5.0000     2.8900     2.5000      0.0         0.0       0.00       0.00       1.00       1.00
    15.0000     6.1000     3.5200     2.7300      0.0         0.0       0.00       0.00       1.00       1.00
    20.0000     6.7000     3.8700     2.9800      0.0         0.0       0.00       0.00       1.00       1.00
     0.0000     8.1500     4.7000     3.3600      0.0         0.0       0.00       0.00       1.00       1.00
```

| Column | Meaning |
| --- | --- |
| `H` | Layer thickness [km]. |
| `VP`, `VS` | P and S velocities [km/s]. `VS = 0` defines a fluid (water) layer, allowed only at the top of the model. |
| `RHO` | Density [g/cm³]. |
| `QP`, `QS` | Quality factors. Values > 1 are read as Q, values ≤ 1 as 1/Q; 0 = no attenuation. |
| `FREFP`, `FREFS` | Reference frequency [Hz] of the causal Q (default 1). |

`SPHERICAL EARTH` in line 5 applies the earth-flattening transformation (for long distances). Layers with **negative thickness** are above the CPS reference depth (topography): depths are then measured from that reference.

## Distance file

One line per epicentral distance:

```
DIST   DT     NPTS   T0    VRED
30.0   0.25   512    0.0   0.0
60.0   0.25   512    0.0   0.0
```

| Column | Meaning |
| --- | --- |
| `DIST` | Epicentral distance [km]. |
| `DT` | Sample interval [s]. |
| `NPTS` | Number of samples, a **power of 2**. The trace length is `NPTS * DT`. |
| `T0`, `VRED` | Time of the first sample: `T0 + DIST / VRED` (`VRED = 0`: `T0`). With a reduction velocity the trace starts just before the first arrival, so fewer samples are needed at large distances. |

## Depth files (optional)

To compute several source or receiver depths at once, give a file with one depth [km] per line (`-FHS`, `-FHR`). All combinations of distance, source depth and receiver depth are computed in one run. Example of `sources or receivers` starting at 5 km depth in steps of 5 km and ending in 20.0 km.

```
5.0
10.0
15.0
20.0
```

---

# **Hspec96 CLI**

Prepares the run (hprep96) and computes the Green's functions in the frequency domain (hspec96).

## Usage

```
>> surfquake hspec96 -M [model.d] -d [distances.txt] -HS [source depth] --out [folder]
```

## Interactive help

```
>> surfquake hspec96 -h
```

## Key arguments

```
-M  model         [REQUIRED] Earth model (CPS model96)
-d  dfile         [REQUIRED] Distance file (DIST DT NPTS T0 VRED per line)
-HS hs            [OPTIONAL] Source depth [km] (default 0)
-HR hr            [OPTIONAL] Receiver depth [km] (default 0)
-FHS srcdep       [OPTIONAL] File of source depths (overrides -HS)
-FHR recdep       [OPTIONAL] File of receiver depths (overrides -HR)
--out OUT         [OPTIONAL] Output folder (default: current folder). hspec96.dat
                  and hspec96.grn are written there

Boundary conditions
-TF | -TR | -TH   Top: free surface (default), rigid, or half-space
-BH | -BF | -BR   Bottom: half-space (default), free surface, or rigid

Green's functions
-ALL | -EQ | -EX | -SH    All (default), earthquake only, explosion only, SH only

Numerical controls
-ALP ALPHAT       Time-domain damping (default 2.5), see below
-XL xleng         Wavenumber integration length L [km] (default: automatic)
-ML mul           Multiplier of the automatic L (>= 1, default 1)
-XF XFAC          Upper wavenumber limit, k = XFAC 2 pi f / vmin (default 4)
-NDEC NDEC        Decimate the time series (default 1)
-CMIN -C1 -C2 -CMAX   Phase-velocity filter band [km/s] (default: no filter)
-Z | -R           First sample at T0 + |hs - hr| / VRED  or  T0 + sqrt(r² + z²) / VRED
-V                Verbose output
```

## Output

- `hspec96.dat`: the control file written by hprep96.
- `hspec96.grn`: the Green's functions in the frequency domain, for every distance and depth.
- `model96.d`: a copy of the model (hspec96 reads the model from the run folder).

While it runs, hspec96 prints the model, the frequencies being computed and, at the end, the first-arrival times of every distance:

```
     r(km)   t0(sec)    hs(km)    hr(km)    Tp(sec)   Tsv(sec)   Tsh(sec)
   30.0       0.00       10.0       0.00       5.58       9.66       9.66
   60.0       0.00       10.0       0.00       10.4       18.1       18.1
```

!!! note "Damping and wavenumber sampling"
    The integration over frequency and wavenumber is discrete, so the solution is periodic in time and in distance. Two parameters control these artifacts:

    - **α** (`-ALP`): the frequencies are complex, $\omega - i\alpha$, which damps the signal by $e^{-\alpha t}$ during the computation (it is removed afterwards). With $\alpha N \Delta t \approx 2.5$ (the default), arrivals that wrap around the end of the trace are reduced by $e^{2.5}$. If late multiples or slow surface waves leak into the beginning of the trace, use a longer trace (`NPTS`).
    - **L** (`-XL`, `-ML`): the wavenumber sampling is $\Delta k = 2\pi / L$ (Bouchon, 1981). By default L is chosen from the distances and trace length; increase it with `-ML 2` if spurious arrivals appear.

## Examples CLI

```
# One source depth, two distances
>> surfquake hspec96 -M ./model.d -d ./distances.txt -HS 10 --out ./run

# Source depths from a file, earthquake Green's functions only
>> surfquake hspec96 -M ./model.d -d ./distances.txt -FHS ./src_depths.txt -EQ --out ./run

# Receiver on the sea floor below 2 km of water
>> surfquake hspec96 -M ./ocean.d -d ./distances.txt -HS 8 -HR 2 --out ./run_obs
```

---

# **Hpulse96 CLI**

Converts `hspec96.grn` to time series, convolved with a source time function, and writes one H5 file per Green's function.

## Usage

```
>> surfquake hpulse96 [pulse] [-l L] [-D | -V | -A] --grn [hspec96.grn] --out [folder]
```

## Key arguments

```
Source pulse (one required)
-t                Triangular pulse, base 2 L dt
-p                Parabolic pulse, base 4 L dt
-o                Ohnaka pulse with parameter -a
-i                Dirac delta
-F RFILE          User pulse file (see below)

-l L              Duration parameter (default 1)
-a ALPHA          Shape parameter of the Ohnaka pulse (default 1)
-D | -V | -A      Displacement, velocity (default) or acceleration
-Z                Zero-phase triangular / parabolic pulse
-STEP             The source is the integral of the pulse, a step-like moment (default)
-IMP              The source is the pulse itself, with unit area
-m XMULT          Amplitude multiplier (default 1)
--grn GRN         Input hspec96.grn (default ./hspec96.grn)
--out OUT         Output folder for the H5 files
--net, --sta      Network and station codes of the traces (default SY, GRN)
--exact-fft       Use the exact FFT of the Fortran code (slower, same result)
```

The pulse duration is set by `-l`: with `dt` the sample interval, a triangle has a base of `2 L dt` and a parabola of `4 L dt`. Choose it longer than a few samples, otherwise the trace rings at the Nyquist frequency.

## User pulse (`-F`)

A text file: the first line is the number of samples and the sample interval, then the samples (any number per line).

```
6 0.25
0.0 0.444 0.888 1.333 0.888 0.444
```

If its sample interval differs from the one of the Green's functions, the pulse is **resampled** keeping its area (a warning is printed).

## Output files

One H5 (MiniSEED-like) file per Green's function and distance, e.g. `SY.GRN.10.ZSS__vel.h5`. The location code is the source depth; files of further distances get a suffix (`__01`, `__02` ...). Each trace keeps all the information in `tr.stats.hpulse96`:

| Key | Content |
| --- | --- |
| `distkm`, `distdg` | Distance [km, degrees] |
| `evdep`, `stelev` | Source and receiver depth [km] |
| `TP`, `TSV`, `TSH` | First-arrival times of P, SV and SH [s] |
| `idva`, `pulse`, `model` | Displacement / velocity / acceleration (0/1/2), pulse type, model |

The Green's functions are the CPS set:

| Name | Source | Component |
| --- | --- | --- |
| `ZDD`, `RDD` | 45° dip-slip | vertical, radial |
| `ZDS`, `RDS`, `TDS` | 90° dip-slip | vertical, radial, transverse |
| `ZSS`, `RSS`, `TSS` | vertical strike-slip | vertical, radial, transverse |
| `ZEX`, `REX` | explosion | vertical, radial |
| `ZVF`, `RVF` | vertical force | vertical, radial |
| `ZHF`, `RHF`, `THF` | horizontal force | vertical, radial, transverse |
| `PEX`, `PDD`, `PDS`, `PSS`, `PVF`, `PHF` | the sources above | **pressure**, only for a receiver in the water |

!!! note "Units"
    For a model in km, km/s and g/cm³, the Green's functions are in cm (`-D`), cm/s (`-V`) or cm/s² (`-A`) for a moment of 10²⁰ dyne-cm or a force of 10¹⁵ dyne. The pressure in a fluid is in Pa for a moment of 10¹⁶ dyne-cm or a force of 10¹⁴ dyne. `surfquake synthetics` applies these scalings, so its output is in the same units for the moment or force you give.

## Examples CLI

```
# Velocity, triangular pulse of 2 x 4 x dt
>> surfquake hpulse96 -t -l 4 -V --grn ./run/hspec96.grn --out ./run/green

# Displacement, parabolic pulse
>> surfquake hpulse96 -p -l 1 -D --grn ./run/hspec96.grn --out ./run/green_disp

# Your own source time function
>> surfquake hpulse96 -F ./stf.txt -V --grn ./run/hspec96.grn --out ./run/green_stf
```

---

# **Synthetics CLI**

Combines the Green's functions into three-component seismograms for a given source and azimuth (the CPS program fmech96).

## Usage

```
>> surfquake synthetics [source] --grn "[folder/*]" --out [folder]
```

## Key arguments

```
Source (one required)
-DC               Double couple: -S strike -D dip -R rake [degrees]
-MT               Moment tensor: -XX -YY -ZZ -XY -XZ -YZ [dyne-cm]
-E                Explosion
-PF               Point force: -FX (north) -FY (east) -FZ (down) [dyne]

-M0 M0 | -MW MW   Scalar moment [dyne-cm] or moment magnitude (default M0 = 1e20)
-A AZ             Azimuth source -> station [degrees] (default 0)
-B BAZ            Back-azimuth station -> source [degrees] (needed for Z, N, E)
-ROT              Output Z, R, T instead of Z, N, E
--grn PATTERN     [REQUIRED] Green's function files, with wildcards: "./run/green/*"
--out DIR         Output folder (default synthetic_output)
```

- Coordinates are **x = north, y = east, z = down**, as in CPS and Aki & Richards.
- `-MW` uses $M_0 = 10^{1.5 M_w + 16.1}$ dyne-cm. With `-MT` the tensor elements are absolute values in dyne-cm.
- The Green's functions of **all the distances and depths** in the folder are used: one set of seismograms is written for each.
- For a receiver in the water the **pressure** trace (`P`, in Pa) is written too.

## Output files

One H5 file per component, distance and depth, e.g. `SY.GRN.10.Z__r30.000km__hs10.000km__hr0.000km.h5`, with the same `tr.stats.hpulse96` header as the Green's functions. Open them with SurfQuake as any other waveform:

```
>> surfquake quick -w "./run/synth/*.h5"
```

## Examples CLI

```
# Mw 4.5 thrust, Z N E at azimuth 45 deg
>> surfquake synthetics -DC -S 30 -D 60 -R 90 -MW 4.5 -A 45 -B 225 \
   --grn "./run/green/*" --out ./run/synth

# Same source, Z R T
>> surfquake synthetics -DC -S 30 -D 60 -R 90 -MW 4.5 -A 45 -ROT \
   --grn "./run/green/*" --out ./run/synth_zrt

# Explosion of M0 = 1e21 dyne-cm
>> surfquake synthetics -E -M0 1e21 -A 0 -ROT --grn "./run/green/*" --out ./run/expl

# Full moment tensor
>> surfquake synthetics -MT -XX 1e22 -YY -1e22 -ZZ 0 -XY 0 -XZ 0 -YZ 0 -A 120 -B 300 \
   --grn "./run/green/*" --out ./run/mt
```

---

# **Choosing the parameters**

- **Sample interval and frequencies.** The highest frequency is the Nyquist, `1 / (2 DT)`. The run time grows with the number of frequencies (`NPTS / 2`) and with the distance, so do not use a smaller `DT` than you need.
- **Trace length.** `NPTS * DT` must contain the latest arrival you want (often the surface waves) plus the pulse and some margin. Otherwise the end of the signal wraps around to the beginning of the trace. Use `VRED` (e.g. 8 km/s) to start each trace just before the P wave at large distances.
- **Pulse.** Keep the pulse several samples long (`-l 2` or more with `-t`) to avoid ringing at the Nyquist frequency, or low-pass the seismograms afterwards.
- **Depths.** Compute all the source depths you need in one run (`-FHS`). The cost grows almost linearly with the number of depths, but one run is a little faster than separate runs and keeps all the Green's functions together.
- **Water layer.** For ocean-bottom seismometers put the receiver at the depth of the sea floor (`-HR` = water thickness). Inside the water the components are the motion of the fluid and the pressure is written as well. There are no SH waves in a fluid: the small transverse components there are only the near-field part of the P-SV motion, which decays with distance.

!!! tip "Check the arrivals"
    The first-arrival times printed by hspec96 (and stored as `TP`, `TSV`, `TSH` in every trace) are computed by ray tracing in the same model. Nothing should arrive before `TP`; if it does, the trace is too short or the wavenumber sampling too coarse (`-ML 2`).

---

# **Python**

## Classes & Methods

[`HSpec96`](https://github.com/rcabdia/SurfQuakeCore/blob/main/fk-synthetics/src/fk_synthetics/runner.py){: target="_blank" rel="noopener noreferrer" }

```
class HSpec96:
    def __init__(self, workdir="./run", keep_workdir=True)

        """
        Methods:
        - prepare(model_file, distances, src_depth_km=0.0, rec_depth_km=0.0, alp=2.5,
                  top="TF", bottom="BH", greens="ALL", xl=None, xf=None, ml=None, ndec=1,
                  src_depth=None, rec_depth=None): write hspec96.dat (hprep96)
        - run_hspec(hankel=False, A=None, K=False, N=False, extra_args=None,
                    isolated=True, timeout=None): run hspec96, return the path of hspec96.grn
        """
```

`distances` is a list of `DistanceSpec(dist_km, dt_s, npts, t0_s=0.0, vred_km_s=0.0)`; `make_distances(r_ini, r_end, r_step, dt, npts, t0, vred)` builds a regular list. Several depths are given as `SourceDepths(h_ini, h_end, h_res)` and `ReceiverDepths(...)`. `run_hspec` runs the Fortran code in a separate process: if hspec96 stops on a bad input, an `HSpec96Error` with its messages is raised instead of closing Python. `fk_synthetics.HAS_HSPEC96` tells whether the Fortran kernel is installed.

[`HPulse96`](https://github.com/rcabdia/SurfQuakeCore/blob/main/fk-synthetics/src/fk_synthetics/hpulse96.py){: target="_blank" rel="noopener noreferrer" }

```
class HPulse96:
    def __init__(self, pulse_type="triangular", ntau=1, alpha=1.0, idva=1, xmult=1.0,
                 rfile=None, dozero=False, dostep=True, network="SY", station="GRN21",
                 outputdir=None)

        """
        - pulse_type: "triangular", "parabolic", "ohnaka", "dirac" or "user" (needs rfile)
        - ntau: duration parameter (-l);  idva: 0 displacement, 1 velocity, 2 acceleration
        - run(grn): Green's functions in time (obspy Stream); grn = read_hspec96_grn(path)
        """
```

[`GreensToSeismogram`](https://github.com/rcabdia/SurfQuakeCore/blob/main/fk-synthetics/src/fk_synthetics/synthetic.py){: target="_blank" rel="noopener noreferrer" }

```
GreensToSeismogram().synthesize(st_gf, strike_deg=None, dip_deg=None, rake_deg=None,
                                explosion=False, M0=None, Mw=None,
                                azimuth_deg=0.0, back_azimuth_deg=None, output="ZNE",
                                fx=None, fy=None, fz=None,
                                Mxx=None, Myy=None, Mzz=None, Mxy=None, Mxz=None, Myz=None,
                                return_type="list")
```

Give **one** source family: `strike_deg/dip_deg/rake_deg`, `Mxx...Myz`, `explosion=True` or `fx/fy/fz`. With `return_type="nested_dict"` the result is `syn[source depth][receiver depth][distance] -> Stream`.

## Example script

```python
from fk_synthetics.runner import HSpec96, SourceDepths, make_distances
from fk_synthetics.hpulse96 import HPulse96, read_hspec96_grn
from fk_synthetics.synthetic import GreensToSeismogram

if __name__ == '__main__':
    # 1. Green's functions in the frequency domain (hprep96 + hspec96)
    hs = HSpec96(workdir="./run")
    distances = make_distances(20.0, 100.0, 20.0, dt=0.1, npts=1024)   # 20, 40, ... 100 km
    hs.prepare("./model.d", distances,
               src_depth=[SourceDepths(5.0, 15.0, 5.0)],             # 5, 10, 15 km
               rec_depth_km=0.0)
    grn_file = hs.run_hspec()

    # 2. Green's functions in time: velocity, triangular pulse
    grn = read_hspec96_grn(grn_file)
    gf = HPulse96(pulse_type="triangular", ntau=4, idva=1).run(grn)

    # 3. Seismograms of a Mw 4.5 normal fault at azimuth 45 deg
    syn = GreensToSeismogram().synthesize(gf, strike_deg=30, dip_deg=60, rake_deg=-90,
                                          Mw=4.5, azimuth_deg=45, back_azimuth_deg=225,
                                          output="ZNE", return_type="nested_dict")
    st = syn[10.0][0.0][60.0]          # source depth 10 km, receiver 0 km, 60 km
    print(st)
    st.plot()
```
