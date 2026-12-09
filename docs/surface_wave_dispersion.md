# **Forward Modelling of Surface-Wave Dispersion**

SurfQuake computes the **theoretical dispersion curves** of Rayleigh and Love waves for a 1-D layered Earth: the **phase velocity** and the **group velocity** as a function of period, for the fundamental mode and the higher modes. It is the forward problem of surface-wave dispersion, used to:

- compare a velocity model with the dispersion curves measured from earthquakes or ambient noise ([Dispersion Curves Processing](https://projectisp.github.io/surfquaketutorial.github.io/dispersion_curves_processing/){: target="_blank" rel="noopener noreferrer" });
- build a **reference curve for your own region** for `cwt_aftan --ref`, instead of a global ak135 model;
- compute thousands of models inside an **inversion** for the S-velocity structure.

The solver, `surf96`, is a Python port of the dispersion code of **Computer Programs in Seismology** (CPS, R. B. Herrmann), tested against the CPS output. It is compiled with **Numba**, which makes it 150 to 600 times faster than plain Python, and it can compute many models in parallel on all the CPU cores. Models with a **water layer** on top (ocean-bottom settings) are supported.

References:

- Herrmann, Robert B. "Computer Programs in Seismology: An evolving tool for instruction and research." *Seismological Research Letters* 84.6 (2013): 1081-1088.
- Haskell, Norman A. "The dispersion of surface waves on multilayered media." *Bulletin of the Seismological Society of America* 43.1 (1953): 17-34.
- Dunkin, John W. "Computation of modal solutions in layered, elastic media at high frequencies." *Bulletin of the Seismological Society of America* 55.2 (1965): 335-358.
- Schwab, Fred A., and Leon Knopoff. "Fast surface wave and free mode computations." *Methods in Computational Physics* 11 (1972): 87-180.

---

# **How it works**

For every period $T$ (angular frequency $\omega = 2\pi/T$), a surface-wave mode is a phase velocity $c$ for which the layered medium has a solution that satisfies the free surface at the top and decays in the half-space. This is written as a **secular function** $F(\omega, c) = 0$ built layer by layer, from the half-space to the surface:

- **Love waves**: the 2x2 Haskell–Thomson layer matrices of the SH motion.
- **Rayleigh waves**: the 5x5 compound (delta) matrices of Dunkin (1965), which avoid the loss of precision of the Haskell matrices at high frequencies. A fluid layer at the top is added as an acoustic layer.

The roots are found as in CPS:

1. **Bracketing.** Starting just below the lowest velocity of the model, $c$ is increased in steps of 0.005 km/s until $F$ changes sign. The search stops at the largest S velocity of the model.
2. **Refinement** of the root by Neville interpolation and bisection, to a relative precision of $10^{-6}$.
3. **Mode tracking.** Each period starts from the root of the previous one, and each higher mode is searched above the previous mode, so the branches do not jump.
4. **Group velocity** $U$, from the phase velocities $c_A$, $c_B$ at two periods 0.5 % above and below $T$ ($T_A$, $T_B$):

$$
U = \frac{1/T_A - 1/T_B}{1/(T_A c_A) - 1/(T_B c_B)}
$$

**Spherical Earth.** For long periods the model can be transformed into an equivalent flat model (earth-flattening): each layer at radius $r$ goes to depth $z = a \ln(a/r)$ ($a$ = 6371 km), its velocities are multiplied by $a/r$ and its density by $(a/r)^{-2.275}$ for Rayleigh waves or $(a/r)^{-5}$ for Love waves (CPS mapping). It is applied when the model header says `SPHERICAL EARTH`.

!!! note "Modes that do not exist"
    A mode exists only in a range of periods: higher modes have a cut-off period, and a mode whose phase velocity would exceed the largest S velocity of the model is not searched. There the result is `nan`. For example, in a model with a fast lithospheric lid above a slower half-space, the Love phase velocity at long periods rises above the half-space S velocity (the wave is no longer trapped) and stops where it reaches the velocity of the lid. CPS behaves in the same way.

---

# **Workflow**

```
 model96 file  (e.g. DOCTAR-1D.out, a model from an inversion)
          │
   surfquake surfdisp  -M DOCTAR-1D.out --plot
          │
          ├──► DOCTAR-1D_dispersion.csv    period, phase and group velocity of Rayleigh and Love
          └──► DOCTAR-1D_dispersion.pdf    figure
                      │
            surfquake cwt_aftan ... --ref DOCTAR-1D_dispersion.csv     regional reference curve
```

---

# **Surfdisp CLI**

## Usage

```
>> surfquake surfdisp -M [model96 file]
```

## Interactive help

```
>> surfquake surfdisp -h
```

## Key arguments

```
-M, --model         [REQUIRED] Model file (CPS model96)
-o, --out           [OPTIONAL] Output CSV (default: <model name>_dispersion.csv next to the model)
-w, --wave          [OPTIONAL] rayleigh, love or both (default both)
-n, --nmodes        [OPTIONAL] Number of modes, 1 = fundamental only (default 1)
-p, --periods       [OPTIONAL] Periods [s]: a comma list "1,2,5,10" or a file with the periods
                    in the first column. Overrides --pmin/--pmax/--np
--pmin, --pmax      [OPTIONAL] Period range [s] (default 1 to 150)
--np                [OPTIONAL] Number of periods (default 100)
--lin               [OPTIONAL] Linearly spaced periods (default: logarithmic)
--phase-only        [OPTIONAL] Phase velocity only (no group velocity, faster)
--flat | --sph      [OPTIONAL] Flat or spherical Earth (default: from the model header)
--plot              [OPTIONAL] Also save a figure (same name as the CSV, .pdf)
```

## Input model

The model is a CPS **model96** file, the same format used by the synthetic seismograms (see [Synthetic Seismograms](https://projectisp.github.io/surfquaketutorial.github.io/synthetic_seismograms/){: target="_blank" rel="noopener noreferrer" }): a 12-line header and one line per layer, the last one being the half-space. Only the thickness, VP, VS and density are used; Q is ignored. A layer with `VS = 0` is a fluid, allowed only at the top (water column).

```
MODEL.01
Model after   100 iterations
ISOTROPIC
KGS
FLAT EARTH
1-D
CONSTANT VELOCITY
LINE08
LINE09
LINE10
LINE11
      H(KM)   VP(KM/S)   VS(KM/S) RHO(GM/CC)     QP         QS       ETAP       ETAS      FREFP      FREFS
     5.0000     1.5000     0.0000     1.0200  0.118E-02  0.167E-02   0.00       0.00       1.00       1.00
     0.6000     1.9614     1.0951     2.3316  0.174E-02  0.391E-02   0.00       0.00       1.00       1.00
     1.0000     6.1086     3.4363     2.7326  0.118E-02  0.167E-02   0.00       0.00       1.00       1.00
     ...
     0.0000     8.0000     4.5000     3.3100  0.118E-02  0.167E-02   0.00       0.00       1.00       1.00
```

## Output files

**`<model>_dispersion.csv`**: one line per period, velocities in km/s with 5 significant digits.

```
period,phase_velocity_rayleigh,phase_velocity_love,group_velocity_rayleigh,group_velocity_love
1,0.95616,1.2215,0.80599,0.98888
1.0519,0.9662,1.237,0.787,0.97798
...
150,4.1922,nan,4.2536,nan
```

- With `-w rayleigh` or `-w love` only the columns of that wave are written; with `--phase-only`, no group columns.
- Higher modes add columns with the suffix `_mode1`, `_mode2`, ... (the fundamental mode has no suffix).
- `nan` where the mode does not exist at that period. The command prints how many periods each column has.

The columns are the same as in the reference models of `cwt_aftan` (ak135), so the file can be used directly as a reference curve: `--ref ./DOCTAR-1D_dispersion.csv` (the `nan` rows are skipped).

**`<model>_dispersion.pdf`** (`--plot`): phase velocity (left) and group velocity (right) against period, Rayleigh in blue and Love in red; higher modes with dashed lines.

![Dispersion curves of DOCTAR-1D](img/surfdisp_doctar.png)

The screen summary of the run:

```
Model : DOCTAR-1D.out  (Model after   100 iterations; 51 layers incl. halfspace, flat earth, water layer on top)
Periods: 100 from 1 to 150 s; waves: rayleigh, love; modes: 1; phase + group velocity
Written: DOCTAR-1D_dispersion.csv
  note: phase_velocity_love found at 96 of 100 periods (nan elsewhere)
  note: group_velocity_love found at 96 of 100 periods (nan elsewhere)
Figure : DOCTAR-1D_dispersion.pdf
```

## Examples CLI

```
# Rayleigh and Love, fundamental mode, 1-150 s
>> surfquake surfdisp -M ./DOCTAR-1D.out

# Period range and number of periods, output file and figure
>> surfquake surfdisp -M ./model.d -o ./disp.csv --pmin 1 --pmax 150 --np 100 --plot

# Rayleigh fundamental mode and first two overtones, linear periods
>> surfquake surfdisp -M ./model.d -w rayleigh -n 3 --pmin 2 --pmax 40 --np 50 --lin

# Exactly the periods of a measured curve or of a reference file
>> surfquake surfdisp -M ./model.d -p ./ak135_ocean_intermediate_velocity_fundamental_mode.txt

# A few periods, phase velocity only
>> surfquake surfdisp -M ./model.d -p 1,2,5,10,20,50 --phase-only

# Regional reference curve for the dispersion measurements
>> surfquake surfdisp -M ./my_region.d -o ./my_region_ref.csv
>> surfquake cwt_aftan -i ./output/stacks/ -o ./output/dispersion/ --ref ./my_region_ref.csv \
   --wave rayleigh --plot
```

---

# **Performance**

The whole solver (secular functions, root search and mode tracking) is compiled with Numba (`numba` is a SurfQuake requirement). The first run compiles it, which takes about 10 s; the compiled code is cached, so later runs start in about a second.

Times for 40 periods, 3 modes, phase and group velocity, on one core:

| Model | Wave | Python | Numba | Speed-up |
| --- | --- | --- | --- | --- |
| 5 layers (with water) | Rayleigh | 903 ms | 2.3 ms | 385x |
| 5 layers (with water) | Love | 129 ms | 0.8 ms | 157x |
| 60 layers | Rayleigh | 10.9 s | 17.8 ms | 617x |
| 60 layers | Love | 1.56 s | 8.1 ms | 192x |

For many models (an inversion, a grid search, a Monte Carlo exploration) use `dispersion_many` from Python: the models are distributed over the CPU cores, and every model gives exactly the same curve as when it is computed alone.

!!! tip
    Pass a large batch of models in each call (e.g. a whole generation of the inversion), not one model at a time: the cores can only work in parallel when there are enough models to share.

---

# **Python**

## Classes & Methods

[`LayeredModel`](https://github.com/rcabdia/SurfQuakeCore/blob/main/surfquakecore/surf_disp/surf96.py){: target="_blank" rel="noopener noreferrer" }

```
LayeredModel(h, vp, vs, rho)

    """
    - h: thicknesses [km] of the N-1 layers above the half-space
    - vp, vs, rho: N values, the last one is the half-space
      (vs = 0 in the first layer = water layer)
    """
```

[`Surf96Solver`](https://github.com/rcabdia/SurfQuakeCore/blob/main/surfquakecore/surf_disp/surf96.py){: target="_blank" rel="noopener noreferrer" }

```
class Surf96Solver:
    def __init__(self, model: LayeredModel, iflsph: int = 0, backend: str = "auto")

        """
        - iflsph: 0 flat Earth, 1 spherical Earth (earth-flattening)
        - backend: "auto" (Numba if available), "numba" or "python" (reference implementation)

        Methods:
        - dispersion(periods, wave="rayleigh", nmodes=1, return_group=False,
                     ddc=0.005, hfrac=0.005)
          returns dict(periods, phase (nmodes, nper), group (nmodes, nper) or None, state)
        """
```

[`dispersion_many`](https://github.com/rcabdia/SurfQuakeCore/blob/main/surfquakecore/surf_disp/surf96.py){: target="_blank" rel="noopener noreferrer" }: many models in parallel.

```
dispersion_many(models, periods, wave="rayleigh", nmodes=1, return_group=False,
                iflsph=0, backend="auto", n_threads=None)

    """
    - models: list of LayeredModel (they may have different numbers of layers)
    - n_threads: CPU cores to use (default: all)
    returns dict(periods, phase (nmodels, nmodes, nper), group or None, state: list)
    """
```

[`disp_tools`](https://github.com/rcabdia/SurfQuakeCore/blob/main/surfquakecore/surf_disp/disp_tools.py){: target="_blank" rel="noopener noreferrer" }: the functions used by `surfquake surfdisp`.

```
read_model96(path)                    -> (LayeredModel, iflsph, title)
make_periods(pmin, pmax, npts, spacing="log", periods=None)
dispersion_table(model, periods, waves=("rayleigh", "love"), nmodes=1, group=True, iflsph=0)
write_dispersion_csv(table, out)
plot_dispersion(table, out_figure, title="")
```

## Example script

```python
import numpy as np
from surfquakecore.surf_disp.surf96 import LayeredModel, Surf96Solver, dispersion_many
from surfquakecore.surf_disp.disp_tools import (read_model96, make_periods, dispersion_table,
                                                write_dispersion_csv, plot_dispersion)

if __name__ == '__main__':
    # one model, as `surfquake surfdisp`
    model, iflsph, title = read_model96("./DOCTAR-1D.out")
    periods = make_periods(pmin=1, pmax=150, npts=100)                 # log-spaced
    table = dispersion_table(model, periods, waves=("rayleigh", "love"), nmodes=1,
                             group=True, iflsph=iflsph)
    write_dispersion_csv(table, "./DOCTAR-1D_dispersion.csv")
    plot_dispersion(table, "./DOCTAR-1D_dispersion.pdf", title=title)

    # the solver directly: Rayleigh, 3 modes
    out = Surf96Solver(model, iflsph).dispersion(periods, wave="rayleigh", nmodes=3,
                                                 return_group=True)
    print(out["phase"].shape)                                          # (3, 100)

    # many models in parallel (e.g. inside an inversion): perturb the S velocities
    rng = np.random.default_rng(0)
    models = []
    for _ in range(200):
        vs = model.vs * (1 + 0.03 * rng.standard_normal(model.nlayer))
        vs[model.vs == 0] = 0.0                                         # keep the water layer
        models.append(LayeredModel(model.h, model.vp, vs, model.rho))
    res = dispersion_many(models, periods, wave="rayleigh", nmodes=1, return_group=True)
    print(res["phase"].shape)                                          # (200, 1, 100)
```
