
# <span style="color:darkcyan;">**Event Location**</span>

!!! info Reference
    The Event Location toolbox uses [<span style="color:#5DADE2;">NonLinLoc (Lomax et al., 2009)</span>](http://alomax.free.fr/nlloc/){: target="_blank" rel="noopener noreferrer" } to locate seismic events: a non-linear, global-search method that computes the probability of every possible hypocentre.

!!! tip "Tutorial"
    A complete example with real data, from the picks to the locations, is in the [Association and Location Tutorial](https://projectisp.github.io/surfquaketutorial.github.io/tutorials/location_tutorial/){: target="_blank" rel="noopener noreferrer" }.

---

## <span style="color:darkcyan;">**Event Location from CLI**</span>

```
    Key Arguments:
        -i, --inventory_file_path   [REQUIRED] Station metadata (StationXML, dataless)
        -c, --config_file_path      [REQUIRED] Path to the NonLinLoc .ini configuration
        -o, --out_dir_path          [REQUIRED] Output folder for the location results
        -g, --generate_grid         [OPTIONAL] Compute the velocity and travel-time grids before locating
                                               (needed the first time, and after changing the grid,
                                               the model or DISTANCE_LIMIT)
        -s, --stations_corrections  [OPTIONAL] Iterate the locations applying station corrections
        -n, --number_iterations     [OPTIONAL] Number of iterations with station corrections (int, default 5)
```

```bash
# Interactive help
>> surfquake locate -h

# First run: compute the grids and locate
>> surfquake locate -i ./metadata/inventory.xml -c ./configs/nll_config.ini -o ./location -g

# Locate again with 5 iterations of station corrections
>> surfquake locate -i ./metadata/inventory.xml -c ./configs/nll_config.ini -o ./location -g -s -n 5
```

The output folder contains:

```
--location
    --catalog.txt     one line per event, sorted by origin time
    --loc             NonLinLoc files of every event (*.hyp, *.hdr, *.scat) and last.stat_totcorr
    --model           velocity grids
    --time            travel-time and take-off angle grids of every station
    --stations        stations used
    --temp            NonLinLoc control files (useful to check the parameters)
```

!!! warning
    The folder `loc` is emptied at the beginning of every run. Use a different output folder for each test that you want to keep.

The columns of `catalog.txt` (separated by `;`) are: origin time, RMS (s), latitude, longitude, depth (km), depth uncertainty (km, 90%), maximum and minimum horizontal errors (km), azimuth of the error ellipse, number of phases, azimuthal gap (°), and maximum and minimum distance to the stations (°).

---

## <span style="color:darkcyan;">**Further Details**</span>

These are the files that you need to prepare before locating.

### The Picking File

The picking file must be in the [<span style="color:#5DADE2;">NonLinLoc Phase file format</span>](http://alomax.free.fr/nlloc/){: target="_blank" rel="noopener noreferrer" }. surfquake writes it automatically:

- `nll_input.txt`, from the associator (`surfquake associate`);
- `coincidence_pick.txt`, from the coincidence trigger (`surfquake trigg --picking_file`);
- the file of your manual picks, from the interactive plot.

You can also write it yourself. Each event is a block of picks, and the events are separated by a blank line. All the events of the file are located. This is one event:

```
Station_name    Instrument  Component   P_phase_onset   P_phase_descriptor  First_Motion    Date    Hourmin Seconds GAU Err Coda_duration   Amplitude   Period
ARBS    ?   ?   ?   P   ?   20220126    0200    14.700  GAU 2.50E-03    -1.00E+00   85600000.0  -1.00E+00
ARBS    ?   ?   ?   S   ?   20220126    0200    16.320  GAU 7.50E-03    -1.00E+00   85600000.0  -1.00E+00
CORG    ?   ?   ?   P   ?   20220126    0200    18.210  GAU 2.50E-03    -1.00E+00   17000000.0  -1.00E+00
CORG    ?   ?   ?   S   ?   20220126    0200    23.020  GAU 7.50E-03    -1.00E+00   17000000.0  -1.00E+00
PAND    ?   ?   ?   P   ?   20220126    0200    14.200  GAU 2.50E-03    -1.00E+00   132000000000.0  -1.00E+00
PAND    ?   ?   ?   S   ?   20220126    0200    15.550  GAU 2.50E-03    -1.00E+00   132000000000.0  -1.00E+00
CSOR    ?   ?   ?   P   ?   20220126    0200    17.510  GAU 2.50E-03    -1.00E+00   45200000.0  -1.00E+00
CSOR    ?   ?   ?   S   ?   20220126    0200    21.330  GAU 5.00E-03    -1.00E+00   99900000.0  -1.00E+00
CEST    ?   ?   ?   P   ?   20220126    0200    15.570  GAU 2.50E-03    -1.00E+00   74500000.0  -1.00E+00
CEST    ?   ?   ?   S   ?   20220126    0200    17.660  GAU 2.50E-03    -1.00E+00   90000000.0  -1.00E+00
SALF    ?   ?   ?   P   ?   20220126    0200    18.080  GAU 5.00E-03    -1.00E+00   7240000000.0    -1.00E+00
SALF    ?   ?   ?   S   ?   20220126    0200    21.930  GAU 7.50E-03    -1.00E+00   24900000000.0   -1.00E+00
GENF    ?   ?   ?   P   ?   20220126    0200    18.470  GAU 2.50E-03    -1.00E+00   20100000.0  -1.00E+00
GENF    ?   ?   ?   S   ?   20220126    0200    22.730  GAU 5.00E-03    -1.00E+00   43900000.0  -1.00E+00
CARF    ?   ?   ?   P   ?   20220126    0200    22.230  GAU 2.50E-03    -1.00E+00   1750000000.0    -1.00E+00
CARF    ?   ?   ?   S   ?   20220126    0200    29.370  GAU 7.50E-03    -1.00E+00   2870000000.0    -1.00E+00
```

- **Err** (after `GAU`) is the uncertainty of the pick in seconds. NonLinLoc uses it to weight the picks.
- **First_Motion** is the polarity of the P wave (`U`, `D` or `?`). It is not used for the location, but it is copied to the `.hyp` files, where the focal mechanism toolbox (`surfquake focmec`) reads it.

### Earth Model Settings

We have created a repository with an example of a [<span style="color:#5DADE2">1D and a 3D model</span>](https://github.com/rcabdia/ProjectISP_3Dmodels){: target="_blank" rel="noopener noreferrer" } of the SW Iberian Peninsula, based on [<span style="color:#5DADE2">Grandin et al., 2007</span>](https://academic.oup.com/gji/article/171/2/807/658273){: target="_blank" rel="noopener noreferrer" }. See also [<span style="color:#5DADE2">Cabieces et al., 2020</span>](https://link.springer.com/article/10.1007/s00024-020-02475-3#Sec15){: target="_blank" rel="noopener noreferrer" } to visualize the model.

**1D model.** In the folder set in `PATH_TO_1D_MODEL`, create two files called `modelP` and `modelS`. Both files have exactly the same content: NonLinLoc takes Vp from `modelP` and Vs from `modelS`. Each line is a layer:

LAYER depth VpTop VpGrad VsTop VsGrad rhoTop rhoGrad

- **depth** (float): depth to the top of the layer, in km (use negative values for layers above sea level).
- **VpTop VsTop rhoTop**: P and S velocity (km/s) and density (kg/m³) at the top of the layer.
- **VpGrad VsGrad rhoGrad**: linear gradients of the P and S velocity (km/s/km) and of the density (kg/m³/km), increasing downwards from the top of the layer.

For the hungry users: copy these lines into `modelP` and `modelS`.

```
LAYER   0.0  6.1 0.0    3.49  0.0  2.7 0.0
LAYER  11.0  6.4 0.0    3.66  0.0  2.7 0.0
LAYER  24.0  6.9 0.0    3.94  0.0  2.7 0.0
LAYER  31.0  8.0 0.0    4.57  0.0  2.7 0.0
LAYER    45.63   8.0412  0.000118   4.4737  0.000353
LAYER    56.25   8.0425  0.000118   4.4775  0.000353
LAYER    66.88   8.0437  0.000118   4.4813  0.000353
LAYER    77.50   8.0450  0.000118   4.4850  0.000353
LAYER    88.13   8.0463  0.000118   4.4887  0.000353
LAYER    98.75   8.0475  0.000118   4.4925  0.000353
LAYER   109.38   8.0488  0.000120   4.4962  0.000353
LAYER   120.00   8.0500  0.002775   4.5000  0.000200
```

With a 1D model, surfquake computes the travel times of every station on a 2D grid (distance and depth). Its length is set automatically, long enough to reach the whole location grid from every station within `DISTANCE_LIMIT`.

**3D model.** In the folder set in `PATH_TO_3D_MODEL`, every depth layer is a file. For example, for the layer at 5 km depth:

<pre>
    <code>
For the P wave --> layer.P.mod5.mod
For the S wave --> layer.S.mod5.mod
    </code>
</pre>

There must be one file per node in depth, starting at `DEPTH_KM` and every `DZ` km. Each file is a matrix with the Vp (or Vs) of every node of the layer: `Y` rows and `X` columns. The first row is the **southern** edge of the grid (rows go S → N), and the first column is the **western** edge (columns go W → E). For example, the file of the layer at 5 km, `layer.P.mod5.mod`, could be:

<pre>
    <code>
4.5759 4.5735 ...... 4.5707 4.5677
4.5760 4.5755 ...... 4.5766 4.5670
...... ...... ...... ...... ......
4.6800 4.6500 ...... 4.6730 4.5678
    </code>
</pre>

where, with cells of 0.5° × 0.5°, the values correspond to these geographic points (longitude, latitude):

<pre>
    <code>
(-10.0,34.0) (-9.5,34.0) ...... (-9.0,34.0) (-8.5,34.0)
(-10.0,34.5) (-9.5,34.5) ...... (-9.0,34.5) (-8.5,34.5)
....... ..... ..... .... ...... .... ...... ...........
(-10.0,40.0) (-9.5,40.0) ...... (-9.0,40.0) (-8.5,40.0)
    </code>
</pre>

!!! warning
    The cells of a 3D model must be cubes, `DX = DY = DZ`, for a correct interpretation.

---

## <span style="color:darkcyan;">**Grid Definition**</span>

![Screenshot](img/grid_definition.png)

The most important part of the configuration is the geographic frame. The figure shows the configuration of the [Location Tutorial](https://projectisp.github.io/surfquaketutorial.github.io/tutorials/location_tutorial/){: target="_blank" rel="noopener noreferrer" } (Granada, 2021): the stations of the network (triangles), the location grid (shaded rectangle), the epicentres (red circles), the area used by `DISTANCE_LIMIT` (dashed circle) and, below, a depth section of the same grid.

**Horizontal grid** (`GEO_TRANSFORMATION = SIMPLE`, for 1D and 3D models):

- `LATITUDE` and `LONGITUDE` are the coordinates of the **south-west corner** of the grid, $(X_0, Y_0)$.
- `X`, `Y` and `Z` are the **number of nodes** along each axis, and `DX`, `DY` and `DZ` the distance between nodes, in km. The size of the grid is $X_L = DX\,(X-1)$ from west to east and $Y_L = DY\,(Y-1)$ from south to north.
- The **centre of the grid** is at $(X_0 + X_L/2,\ Y_0 + Y_L/2)$. Place the grid so that the earthquakes you want to locate are well inside it.
- The axes are positive W → E, S → N and downwards in depth.

**Stations.** Only the stations closer than `DISTANCE_LIMIT` (km) to the **centre** of the grid are used. They can be inside or outside the grid. Use this parameter to keep the stations where your velocity model works: for local earthquakes and a simple 1D model, the stations at a few hundred kilometres often have large residuals (see Step 7 of the Location Tutorial).

**Depth.** The grid starts at `DEPTH_KM` and goes down to $DEPTH\_KM + DZ\,(Z-1)$. Depths are measured from sea level, so `DEPTH_KM` must be **negative** if there are stations above sea level (for example, `-3.0` for stations up to 3000 m of altitude).

**Search area.** NonLinLoc searches the hypocentre in a grid slightly smaller than the one you define: it starts about $0.01 \cdot X \cdot DX + 1$ km inside each edge (dashed rectangle in the figure). An earthquake at the very edge of the frame cannot be located correctly. An event stuck at the border of the search area is always a warning: enlarge the grid or check the picks and the model.

**GLOBAL.** With `GEO_TRANSFORMATION = GLOBAL`, surfquake uses the global model ak135 for regional and teleseismic events. `LATITUDE`, `LONGITUDE`, the grid and the 1D model are not used, and all the stations of the inventory are used.

---

## <span style="color:darkcyan;">**Config File**</span>

The event location tool is configured with a `.ini` file. This is a typical configuration to locate local or regional events with a 1D model.

### Create a template config file
```
Key Arguments:
            -c, --config_type    [REQUIRED]         Config type
            -o, --output_folder  [REQUIRED]         Output folder for saving the configuration
```

```bash
>> surfquake make_config -c nll_config -o ./configs
```

### Config file description
```
[GRID_CONFIGURATION]
LATITUDE = 41.0000
LONGITUDE = 0.0000
DEPTH_KM = -3.0
X = 400
Y = 400
Z = 50
DX = 1
DY = 1
DZ = 1
GEO_TRANSFORMATION = SIMPLE
GRID_TYPE = SLOW_LEN
PATH_TO_PICKS = /full/path/to/nll_input.txt
PATH_TO_1D_MODEL = /full/path/to/model1D
PATH_TO_3D_MODEL = NONE
MODEL = 1D
P_WAVE_TYPE = TRUE
S_WAVE_TYPE = TRUE
#
[TRAVEL_TIMES_CONFIGURATION]
DISTANCE_LIMIT = 500
GRID = 1D

#
[LOCATION_PARAMETERS]
SEARCH = OCT-TREE
METHOD = GAU_ANALYTIC
```

- **GRID_CONFIGURATION**:
    - `LATITUDE`, `LONGITUDE`: south-west corner of the grid (not used with `GLOBAL`). See [Grid Definition](#grid-definition).
    - `DEPTH_KM`: depth of the top of the grid, in km. Use negative values if there are stations above sea level.
    - `X`, `Y`, `Z`: number of nodes along each axis. `DX`, `DY`, `DZ`: distance between nodes, in km. The size of the grid along the W–E axis is `DX*(X-1)`.
    - `GEO_TRANSFORMATION`: `SIMPLE` (local and regional grid in km) or `GLOBAL` (ak135 global model).
    - `GRID_TYPE`: `SLOW_LEN` (default).
    - `PATH_TO_PICKS`: the picking file, for example `nll_input.txt` from the associator.
    - `PATH_TO_1D_MODEL`, `PATH_TO_3D_MODEL`: the folder of your 1D or 3D model.
    - `MODEL`: `1D` or `3D`.
    - `P_WAVE_TYPE`, `S_WAVE_TYPE` (bool): compute the grids for P and for S waves.
- **TRAVEL_TIMES_CONFIGURATION**:
    - `DISTANCE_LIMIT`: maximum distance (km) between a station and the **centre of the grid**. Farther stations are not used.
    - `GRID`: `1D` (2D travel-time grids, for 1D models) or `3D` (3D travel-time grids, for 3D models).
- **LOCATION_PARAMETERS**:
    - `SEARCH`: search algorithm. Only **OCT-TREE** is available (oct-tree importance sampling).
    - `METHOD`: likelihood function.
        - **GAU_ANALYTIC**: the inversion approach of Tarantola and Valette (1982), with an L2-RMS likelihood function. This is the recommended option.
        - **EDT_OT_WT**: Equal Differential Time likelihood, with the EDT-sum probabilities weighted by the variance of the origin-time estimates over all the pairs of readings. This reduces the probability at points with inconsistent origin times and gives more compact location PDFs. It is less sensitive to outlier picks.

!!! warning
    Write **full paths** in `PATH_TO_PICKS`, `PATH_TO_1D_MODEL` and `PATH_TO_3D_MODEL`. NonLinLoc runs inside the output folder, so a relative path would point to the wrong place.

---

## <span style="color:darkcyan;">**Event Location from Library**</span>
### Classes

[`NllManager`](https://github.com/rcabdia/SurfQuakeCore/blob/main/surfquakecore/earthquake_location/run_nll.py){: target="_blank" rel="noopener noreferrer" }

```python
class NllManager:

    def __init__(self, nll_config: Union[str, NLLConfig], metadata_path, working_directory):
        """
        Manage NonLinLoc program to locate seismic events.
        :param nll_config: Path to nll_config.ini file or to NLLConfig object.
        :param metadata_path: Path to metadata file.
        :param working_directory: Root path to folder to establish the working and output structure.
        """
```

### Methods

[`clean_output_folder`](https://github.com/rcabdia/SurfQuakeCore/blob/main/surfquakecore/earthquake_location/run_nll.py){: target="_blank" rel="noopener noreferrer" }
```python
# instance method
def clean_output_folder(self):
    """
    Empties the folder loc (the locations of a previous run).
    """
```

[`vel_to_grid`](https://github.com/rcabdia/SurfQuakeCore/blob/main/surfquakecore/earthquake_location/run_nll.py){: target="_blank" rel="noopener noreferrer" }
```python
# instance method
def vel_to_grid(self):
    """
    # Method to generate the velocity grid #
    :return: Extracts the velocity grid as layer*.buf and layer*.hdr inside working_dir/model
    template file temp.txt in working_dir/temp.txt
    """
```

[`grid_to_time`](https://github.com/rcabdia/SurfQuakeCore/blob/main/surfquakecore/earthquake_location/run_nll.py){: target="_blank" rel="noopener noreferrer" }
```python
# instance method
def grid_to_time(self):
    """
    # Method to generate the travel-time tables file #
    Selects the stations closer than DISTANCE_LIMIT to the centre of the grid.
    :return: Extracts the travel-times per wave type as
    [layer.P.STA.angle.buf, layer.P.STA.time.buf, layer.P.STA.time.hdr]
    inside ./working_dir/time
    template file at ./work_dir/temp/G2T_temp.txt
    """
```

[`run_nlloc`](https://github.com/rcabdia/SurfQuakeCore/blob/main/surfquakecore/earthquake_location/run_nll.py){: target="_blank" rel="noopener noreferrer" }
```python
# instance method
def run_nlloc(self, num_iter=1):
    """
    # Method to run the event locations from the picking file and config_file.ini #
    From the second iteration (num_iter > 1), the station corrections of the previous
    iteration (loc/last.stat_totcorr) are applied.
    :return: locations files *hyp inside ./working_dir/loc
    template file at ./work_dir/temp/run_temp.txt
    """
```

[`Nllcatalog`](https://github.com/rcabdia/SurfQuakeCore/blob/main/surfquakecore/earthquake_location/run_nll.py){: target="_blank" rel="noopener noreferrer" }
```python
nll_catalog = Nllcatalog(working_directory)
nll_catalog.run_catalog(working_directory)   # writes working_directory/catalog.txt
```

### Example using library
```python linenums="1"
import os
from surfquakecore.earthquake_location.run_nll import Nllcatalog, NllManager

if __name__ == "__main__":
    cwd = os.path.dirname(os.path.abspath(__file__))
    # Basic input: working_directory, inventory file path and config_file input
    working_directory = os.path.join(cwd, "earthquake_locate")
    inventory_path = os.path.join(working_directory, "inventories", "inv_surfquakecore.xml")
    path_to_configfiles = os.path.join(working_directory, "config", "nll_config.ini")

    nll_manager = NllManager(path_to_configfiles, inventory_path, working_directory)
    nll_manager.clean_output_folder()
    nll_manager.vel_to_grid()      # velocity grids
    nll_manager.grid_to_time()     # travel-time grids

    # 5 iterations: the first one without station corrections,
    # the next ones with the corrections of the previous iteration
    for i in range(5):
        print("Location iteration", i + 1)
        nll_manager.run_nlloc(num_iter=i + 1)

    # Summary of all the events
    nll_catalog = Nllcatalog(working_directory)
    nll_catalog.run_catalog(working_directory)
```

To locate without station corrections, call `nll_manager.run_nlloc()` only once.

---

## <span style="color:darkcyan;">**References**</span>

Lomax, Anthony, Alberto Michelini, and Andrew Curtis. "Earthquake location, direct, global-search methods." Encyclopedia of Complexity and Systems Science. Springer, New York (2009): 2449-2473.

Tarantola, Albert, and Bernard Valette. "Inverse problems = quest for information." Journal of Geophysics 50.1 (1982): 159-170.
