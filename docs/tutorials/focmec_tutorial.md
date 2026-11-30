# <span style="color:darkcyan;"> **Event Analysis: Focal Mechanisms from First-Motion Polarities Tutorial 8** </span>

This tutorial closes the chain that started in [Tutorial 5](picking_tutorial.md):

```
pick (PhaseNet) -> polarity (PolarCAP) -> associate (REAL) -> locate (NonLinLoc) -> focmec (FOCMEC)
```

In Tutorial 5 we picked the arrivals and PolarCAP gave every vertical P pick a polarity, **U** (up) or **D** (down). In [Tutorial 6](location_tutorial.md) the polarities travelled with the picks through the association and the location, and every `.hyp` file now contains, for each station, the polarity and the direction of the ray when it leaves the hypocentre. That is exactly what we need to find the **focal mechanism**: the orientation of the fault and the direction of slip. We will:

1. Understand how first-motion polarities constrain the fault.
2. Look at the input of FOCMEC that surfquake builds from the `.hyp` files.
3. Run `focmec` without polarity errors.
4. Allow polarity errors and control the search.
5. Read the **focal mechanism catalog**: one preferred solution per event.
6. Plot the mechanisms with `plotmec`.
7. Judge the quality of each mechanism.
8. Use the catalog in the **source parameters** (`surfquake source`).
9. Run everything from **Python** and from a **bash script**.

We use the final locations of Tutorial 6: the Granada sequence of **26 January 2021**, located with the local stations and station corrections. We keep working in the same folder, `tutorial5`:

```
--tutorial5
    --metadata
        --ES_network.xml
    --picks                          (Tutorial 5)
        --nll_picks_polarities.txt
    --location                       (Tutorial 6)
        --local_corr
            --loc
                --location.20210126.213633.grid0.loc.hyp
                --......
    --focmec                         (created by surfquake)
    --focmec_plots                   (created by surfquake)
```

!!! note
    FOCMEC is very fast. With the settings of this tutorial, the four events take about 25 seconds, most of it spent reading thousands of solutions.

---

## Step 1: How do polarities constrain the fault?

The P wave of an earthquake does not leave the source with the same sign in every direction. Imagine a small sphere around the hypocentre, the **focal sphere**. A double-couple source (slip on a plane fault) divides it into four quadrants separated by two perpendicular planes, the **nodal planes**: one is the fault and the other is the **auxiliary plane**. In two opposite quadrants the ground is first **pushed** away from the source (**compression**, the first motion on the vertical component is **up**). In the other two it is **pulled** towards the source (**dilatation**, first motion **down**).

Each station samples one point of the focal sphere: the point where its ray leaves the source. That point is given by two angles that NonLinLoc already computed in Tutorial 6:

- the **azimuth** of the ray (`RAz` in the `.hyp` file), and
- the **take-off angle** (`RDip`), measured from the vertical downwards.

Every polarity says on which side of the nodal planes that point is. With enough stations well distributed on the sphere, only a few pairs of planes separate all the U from all the D. The result is described by:

- **strike, dip, rake** of the two nodal planes (the two are equivalent for the polarities: first motions alone cannot say which one is the fault);
- the **P axis** (pressure) in the middle of the dilatational quadrants, and the **T axis** (tension) in the middle of the compressional quadrants.

**FOCMEC** ([Snoke, 2003](https://seiscode.iris.washington.edu/projects/focmec){: target="_blank" rel="noopener noreferrer" }) does a **grid search**. It describes each mechanism by the orientation of its **B axis** (the intersection of the two nodal planes: trend and plunge) and an angle around it, every 5°. That is $72 \times 19 \times 36 = 49\,248$ mechanisms. It checks the polarities for each one and keeps all the mechanisms with an acceptable number of errors.

!!! info
    The mechanisms are plotted on the **lower hemisphere** of the focal sphere. A ray that leaves the source upwards (a station close to the epicentre of a deep event, `RDip > 90°`) is moved to the lower hemisphere through the centre of the sphere: azimuth + 180° and take-off angle 180° − `RDip`. surfquake does this automatically.

---

## Step 2: The input of FOCMEC

`surfquake focmec` reads every `.hyp` file of the folder, takes the P picks with polarity that were **used in the location** (stations with weight 0 have no take-off angle and are skipped), and writes the input of FOCMEC. For the first earthquake (21:36:32.93, 4.1 km deep):

```
26/01/2021, 21:36:32.929264 -3.701078 37.180219 4.058594
UMV1  121.20   57.80U
EQTA  263.20   77.20U
ELGU  348.60   81.70U
EGOR   77.80   81.10U
E080  196.30   86.70U
EMIJ  234.20   84.00U
EADA  324.70   72.50D
ENIJ   99.90   72.50D
```

The first line is the origin (date, time, longitude, latitude, depth). Then one line per station: name, azimuth, take-off angle and polarity. Compare it with the table of Tutorial 6, Step 10: UMV15 had `RAz` 301.2° and `RDip` 122.2° (an upgoing ray), and here it appears at 121.2° and 57.8°, its point on the lower hemisphere.

There are **8 polarities**: 6 U and 2 D. Notice also that all the take-off angles are between 58° and 87°. Our stations are at 7–135 km from a shallow earthquake, so the rays leave the source almost horizontally and we only sample a ring of the focal sphere around its equator. We will come back to this in Step 7.

!!! note
    FOCMEC uses only the first 4 characters of the station name (`UMV15` → `UMV1`, `E0802` → `E080`). This is not a problem here, but be careful with networks where two stations share the first 4 characters.

---

## Step 3: First run, no polarity errors

```bash
surfquake focmec -d ./tutorial5/location/local_corr/loc -a 0 -m 20000 -o ./tutorial5/focmec
```

- `-d` the folder with the `.hyp` files of Tutorial 6.
- `-a` the allowed polarity errors. With `0` every polarity must be honoured.
- `-s` the maximum number of acceptable solutions (Step 4).
- `-o` the output folder. **Its content is deleted** at the beginning of every run.

| Event | Polarities | Accepted solutions |
|---|---|---|
| 21:36:32 | 8 | 32 |
| 21:44:18 | 8 | 14 |
| 21:54:55 | 8 | 0 |
| 22:03:45 | 4 | 1173 |

The fifth event of Tutorial 6 (22:29) is skipped: PolarCAP gave no polarity above the threshold for its P picks (`?`), so there is nothing to invert.

- The two first earthquakes have a few tens of mechanisms that explain all their polarities. That is a well-constrained problem.
- No mechanism explains all the polarities of the earthquake of 21:54: at least one polarity is wrong, or the sampling of the sphere is not good enough.
- The weak event of 22:03 has only 4 polarities: more than a thousand mechanisms fit them. Without errors this does not mean "well determined": it means "almost unconstrained".

---

## Step 4: Allowing polarity errors

Some polarities are always wrong: a noisy onset, an emergent arrival, a station very close to a nodal plane where the P wave is tiny. Run again allowing one error:

```bash
surfquake focmec -d ./tutorial5/location/local_corr/loc -a 1 -m 20000 -o ./tutorial5/focmec
```

surfquake runs FOCMEC with **relative weighting**: an error at a station close to a nodal plane (where the amplitude of P is small and the polarity is uncertain) counts less than an error at a station in the middle of a quadrant. So `-a 1` allows a **weighted sum of errors** up to 1.0, which can be one clear error or several errors close to the nodal planes. For example, one of the solutions of the first earthquake has two errors, at UMV15 and EADA, with weights 0.55 and 0.39 (total 0.94).

| Event | Accepted solutions with `-a 1` |
|---|---|
| 21:36:32 | 6487 |
| 21:44:18 | 6838 |
| 21:54:55 | 7627 |
| 22:03:45 | 19926 |

Now the earthquake of 21:54 has solutions, and the number of solutions grows a lot for all the events.

### The maximum number of solutions

FOCMEC stops searching when it reaches `-m` acceptable solutions (default 5000). Because it searches in order of the B axis trend (0°, 5°, 10°...), stopping early means that part of the possible mechanisms is **never tested**. surfquake tells you when that happens:

```
[WARNING] FOCMEC reached the maximum of 5000 solutions: the search is not complete. Increase the maximum number of solutions (-s) or reduce the allowed errors (-a).
```

With the default 5000 and `-a 1`, the four events print this warning. With `-m 20000` the search is complete for all of them (the event of 22:03 is just below, 19926). Larger values give larger output files (the `.lst` of 22:03 is about 10 MB), but the search time is still a few seconds.

!!! warning
    Never ignore this warning. A preferred solution computed from an incomplete search can be completely different from the real best one.

---

## Step 5: The focal mechanism catalog

The output folder contains, for each event, the files of FOCMEC named by origin time, plus a catalog:

```
--focmec
    --26-01-2021_21_36_32.929264.inp    input (Step 2)
    --26-01-2021_21_36_32.929264.lst    all the accepted solutions, with details
    --26-01-2021_21_36_32.929264.out    all the accepted solutions, short format
    --26-01-2021_21_36_32.929264.txt    log of FOCMEC
    --......
    --focmec_catalog.txt                one line per event
```

FOCMEC gives thousands of acceptable solutions but does not say which one is the best. surfquake chooses a **preferred solution** for each event:

1. it keeps the solutions with the **minimum misfit** (the smallest fraction of wrong polarities);
2. among them, it takes the **most central one**: the solution whose P and T axes are closest to the mean P and T axes of the group.

The catalog `focmec_catalog.txt` has one line per event, separated by `;`. These are the main columns:

| date_id | Strike/Dip/Rake (plane 1) | Strike/Dip/Rake (plane 2) | P axis (trend/plunge) | T axis (trend/plunge) | Misfit | Polarities | Gap (°) | Best solutions | Spread (°) |
|---|---|---|---|---|---|---|---|---|---|
| 2021-01-26 21:36:32.929264 | 318/25/−52 | 97/71/−106 | 344/61 | 200/24 | 0.000 | 8 | 89 | 32 | 8 |
| 2021-01-26 21:44:18.350516 | 336/56/−53 | 103/48/−132 | 304/60 | 41/4 | 0.000 | 8 | 118 | 14 | 16 |
| 2021-01-26 21:54:55.531814 | 358/50/−57 | 132/50/−123 | 335/65 | 245/0 | 0.125 | 8 | 88 | 470 | 22 |
| 2021-01-26 22:03:45.108801 | 143/86/60 | 45/30/171 | 258/34 | 24/42 | 0.000 | 4 | 204 | 1173 | 33 |

The complete list of columns is:

```
date_id;latitude;longitude;depth_km;plane_1_strike;plane_1_dip;plane_1_slip_rake;plane_2_strike;plane_2_dip;plane_2_slip_rake;P_axis_trend;P_axis_plunge;T_axis_trend;T_axis_plunge;misfit;number_of_polarities;azimuthal_gap;number_of_solutions;number_of_best_solutions;axes_spread
```

- **misfit**: fraction of wrong polarities of the preferred solution (1 of 8 = 0.125).
- **azimuthal_gap**: largest azimuthal gap between the polarities on the focal sphere.
- **number_of_solutions**: all the accepted solutions.
- **number_of_best_solutions**: how many solutions share the minimum misfit. The preferred solution is chosen among them.
- **axes_spread**: mean angle between the P and T axes of those solutions and those of the preferred one. Small means a well-constrained mechanism.

Compare the runs of Steps 3 and 4: the preferred solutions of 21:36, 21:44 and 22:03 are **identical**. Allowing one error adds thousands of solutions with one error, but the minimum misfit is still 0 and the group of best solutions is the same. Allowing errors only changes the result where it is needed, here the earthquake of 21:54.

---

## Step 6: Plotting the mechanisms

```bash
surfquake plotmec -d ./tutorial5/focmec -o ./tutorial5/focmec_plots -p -m png
```

- `-d` the folder with the `.lst` files (or `-f` for one file).
- `-p` plots the polarities on the beachball.
- `-m` the format of the figures (pdf by default).
- `-a` would also plot the nodal planes of **all** the accepted solutions. With thousands of solutions this is slow; use it on a run with few solutions, for example `focmec -a 0` (Step 3).

For every event it prints a summary and saves a figure with the nodal planes, the P and T axes and the polarities. The plotted solution is the same as in the catalog:

```
######
First Polarity Results: 26/01/2021,21:44:18.350516
Latitude 37.185721, Longitude -3.697399, Depth (km) 6.445312
Strike: 336.310
Dip: 56.170
Rake: -53.000
P axis trend & plunge: 303.6 59.6
T axis trend & plunge: 41.0 4.3
Misfit: 0.000
GAP: 118.300
Number of polarities: 8
```

![Screenshot](img/T8_beachballs.png)
<!-- IMAGE PLACEHOLDER: the four beachballs of plotmec -p (21:36, 21:44, 21:54, 22:03) side by side, with the polarities. -->

![Screenshot](img/T8_all_solutions.png)
<!-- IMAGE PLACEHOLDER (optional): plotmec -a -p for the earthquake of 21:36 run with -a 0 (only the 32 solutions without errors), to show the family of acceptable planes. -->

The three earthquakes of magnitude 4 are **normal faults**: the P axis is steep (60–65° of plunge) and the T axis is shallow (0–24° of plunge). The crust is being stretched, in agreement with the extensional faults of the Granada basin.

---

## Step 7: How good is each mechanism?

A beachball always looks convincing. The columns of the catalog tell us how much to trust it.

- **21:36:32** — 8 polarities, no errors, 32 best solutions within 8°. The best constrained event.
- **21:44:18** — 8 polarities, no errors, 14 best solutions, spread 16°. Good.
- **21:54:55** — one wrong polarity is needed and 470 solutions fit equally well, with a spread of 22°. Look at its input: this event is located at only **1.3 km** depth (Tutorial 6), so all its take-off angles are between 75° and 88°. All the stations sample the same narrow ring around the equator of the focal sphere, and many mechanisms can separate the U from the D on that ring. In 442 of the 470 best solutions the wrong polarity is ENIJ, the most distant station.
- **22:03:45** — only 4 polarities and a gap of 204°. 1173 solutions without errors and a spread of 33°: this mechanism should **not** be used.

As a check, the same three big earthquakes have solutions from **moment tensor inversion** of the waveforms (Mw 4.0, 3.8 and 4.4), all normal faults: 273/31/−64, 319/42/−78 and 71/62/−108. The **Kagan angle** ([Kagan, 1991](https://academic.oup.com/gji/article/106/3/709/635473){: target="_blank" rel="noopener noreferrer" }), the smallest rotation between two mechanisms, between our preferred solutions and the moment tensors is 36° for 21:36, 23° for 21:44 and 72° for 21:54. Two mechanisms are usually considered similar below about 30–40°. The two earthquakes with good polarity coverage agree with the waveforms; the poorly constrained one does not.

!!! tip
    To improve the mechanisms, add polarities, not tricks. The stations beyond 150 km were removed from the location in Tutorial 6 and their 10 polarities were lost. Polarities from more stations, and a better depth (which controls the take-off angles), constrain the mechanism much more than tuning FOCMEC. You can also check and correct the automatic polarities in the plot, with the keys of Tutorial 5 (Step 7).

---

## Step 8: Using the catalog in the source parameters

`focmec_catalog.txt` has the columns `date_id`, `plane_1_strike`, `plane_1_dip` and `plane_1_slip_rake` that `surfquake source` expects for the focal mechanisms. Every hypocentre takes the mechanism whose `date_id` is closest to its origin time (within `--mech_tolerance`, 2 s by default), and SourceSpec computes the **radiation pattern** of P and S from that mechanism instead of using a constant average. The other columns are ignored.

Before using it, remove the events whose mechanism you don't trust (here, 22:03 and probably 21:54). The event without a mechanism keeps the average radiation pattern of the config file.

```bash
surfquake source -i ./tutorial5/metadata/ES_network.xml -p ./tutorial5/project/granada -c ./tutorial5/configs/sspec_config.conf -l ./tutorial5/location/local_corr/loc -f ./tutorial5/focmec/focmec_catalog.txt -o ./tutorial5/source
```

The origin times of the catalog come from the same `.hyp` files that we give with `-l`, so they match exactly. See [Source Parameters](https://projectisp.github.io/surfquaketutorial.github.io/source/){: target="_blank" rel="noopener noreferrer" } for the SourceSpec config file.

---

## Step 9: Focal mechanisms from Python

```python linenums="1"
import os
from surfquakecore.first_polarity.first_polarity import FirstPolarity

if __name__ == "__main__":
    hyp_folder = os.path.abspath("./tutorial5/location/local_corr/loc")
    output_folder = os.path.abspath("./tutorial5/focmec")
    os.makedirs(output_folder, exist_ok=True)

    lst_files = []
    for hyp in FirstPolarity.find_hyp_files(hyp_folder):
        header = FirstPolarity.set_head(hyp)
        file_input = FirstPolarity().create_input(hyp, header)     # FOCMEC input from the .hyp
        if FirstPolarity.check_no_empty(file_input):               # events with polarities
            out = FirstPolarity().run_focmec(file_input, 1.0, output_folder, max_solutions=20000)
            lst_files.append(str(out["lst"]))

    # One line per event with the preferred solution
    catalog = FirstPolarity().write_catalog(lst_files, os.path.join(output_folder, "focmec_catalog.txt"))
    print(catalog[["date_id", "plane_1_strike", "plane_1_dip", "plane_1_slip_rake",
                   "number_of_polarities", "axes_spread"]])
```

`FirstPolarity().solution_summary(lst_file)` returns the same information for one `.lst` file as a dictionary, and `preferred_solution(solutions)` the preferred solution of a list of ObsPy focal mechanisms.

---

## Step 10: The bash script

The complete workflow of Tutorials 5, 6 and 8 in one [bash script file](https://projectisp.github.io/surfquaketutorial.github.io/bash_script/){: target="_blank" rel="noopener noreferrer" }. Create `run_focmec.sh`:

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
surfquake plotmec -d $BASE/focmec -o $BASE/focmec_plots -p -m png
```

```bash
chmod u+x run_focmec.sh
./run_focmec.sh
```

---

## Discussion

- The **polarities** of PolarCAP, the **azimuths** and the **take-off angles** of NonLinLoc are all that FOCMEC needs. surfquake builds the input from the `.hyp` files and moves upgoing rays to the lower hemisphere.
- FOCMEC searches 49 248 mechanisms and keeps all those with an acceptable (weighted) number of polarity errors (`-a`). Errors close to the nodal planes count less.
- If FOCMEC reaches the maximum number of solutions (`-s`), the search is incomplete. Raise `-s` until the warning disappears.
- FOCMEC gives no best solution. surfquake chooses the **most central** of the minimum-misfit solutions and writes it in `focmec_catalog.txt`, with the number of best solutions and their **spread** as measures of quality.
- The three Granada earthquakes of magnitude 4 are **normal faults**, in agreement with the extensional tectonics of the basin and, for the two best constrained ones, with the moment tensors (Kagan angles of 23–36°).
- The **depth** controls the take-off angles. A very shallow event seen by distant stations samples only the equator of the focal sphere, and its mechanism is poorly constrained.
- Few polarities (4) and a large gap (204°) give "solutions" that fit perfectly and mean nothing. Check `number_of_polarities`, `azimuthal_gap` and `axes_spread` before using a mechanism.
- `focmec_catalog.txt` can be given directly to `surfquake source` to compute the radiation pattern from the mechanism.

---

## References

Chakraborty, Megha, et al. "PolarCAP – A deep learning approach for first motion polarity classification of earthquake waveforms." Artificial Intelligence in Geosciences 3 (2022): 46-52.

Kagan, Yan Y. "3-D rotation of double-couple earthquake sources." Geophysical Journal International 106.3 (1991): 709-716.

Snoke, John A. "FOCMEC: FOCal MEChanism determinations." International Handbook of Earthquake and Engineering Seismology 85 (2003): 1629-1630.
