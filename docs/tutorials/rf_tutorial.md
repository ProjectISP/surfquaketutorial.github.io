# <span style="color:darkcyan;"> **Crustal Structure: Receiver Functions Tutorial 11** </span>

The event-analysis tutorials studied **local** earthquakes: where they are and how they broke. In this tutorial we turn the point of view around and use **distant** earthquakes to look at the Earth **beneath the stations**. When a teleseismic P wave crosses a sharp velocity contrast under a station, such as the Moho, part of its energy is converted into an S wave. The **receiver function** isolates these conversions, and their delay after the direct P tells us at which depth the contrast is.

We will use the passive seismic profile **TRANSCORBE**, a line of broadband stations deployed by the University of Granada across the Eastern Betics and the Iberian Massif, and we will:

1. Understand what a **receiver function** is.
2. **Download** the waveforms, the metadata and a teleseismic catalog.
3. Create a **project**.
4. Draw the **map** of the events and the stations.
5. **Cut** the teleseismic records around the P wave.
6. **Compute** the receiver functions, with automatic quality control.
7. Review them in **record sections** and **stacks**, and reject the bad ones.
8. Estimate the **crustal thickness and Vp/Vs** under each station with **H-k stacking**.
9. Image the profile with **Common Conversion Point (CCP)** stacking.
10. Run everything from **Python** and from a **bash script**.

The working folder is `Rfs_Example`:

```
--Rfs_Example
    --get_data.py                  (download script)
    --inventory_9H.xml             (created by get_data.py)
    --catalog_9H.xml               (created by get_data.py)
    --data_9H                      (created by get_data.py)
    --configs
        --cfg_map.json
        --cfg_cut.json
        --cfg_compute.json
        --cfg_plot.json
        --cfg_hk.json
        --cfg_ccp.json
    --project                      (created by surfquake)
        --rf.pkl
    --events_map                   (created by surfquake)
    --cut                          (created by surfquake)
    --rfs                          (created by surfquake)
        --rf_figures
    --hk                           (created by surfquake)
    --ccp_stacking                 (created by surfquake)
```

!!! note
    All the commands are run from the folder that contains `Rfs_Example`. The receiver-function commands (`rf_cut`, `rf_compute`, `rf_plot`, `rf_hk`, `rf_ccp` and `rf_map`) are documented in [Receiver Functions](https://projectisp.github.io/surfquaketutorial.github.io/receiver_functions/){: target="_blank" rel="noopener noreferrer" }. All of them read a **JSON** config file, and all of them can write a template of it with `--generate`.

---

## Step 1: What is a receiver function?

A teleseismic P wave (from an earthquake 30°–90° away) arrives at the station from below, almost vertically. Under the station it crosses the Moho, where the velocity jumps from crustal to mantle values. There, part of the P energy is **converted into an S wave** (the **Ps** phase). The S wave is slower, so it arrives a few seconds after the direct P. Because the ray is nearly vertical, the direct P is strongest on the vertical component, while the converted S moves the ground mostly in the horizontal plane, along the **radial** direction (the direction from the earthquake to the station).

Inside the crust the waves also bounce between the free surface and the Moho, producing the **multiples** PpPs and PpSs+PsPs, which arrive later.

![Screenshot](img/rf_rays.png)
<!-- IMAGE PLACEHOLDER: sketch of the ray paths of P, Ps, PpPs and PpSs+PsPs in a single layer over a half-space, and a receiver function with the three phases marked. -->

The vertical record contains the earthquake source, the path through the mantle and the response of the instrument, and the radial record contains the same plus the conversions under the station. **Deconvolving** the vertical component from the radial one removes everything they share and leaves only the structure under the station ([Langston, 1979](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/JB084iB09p04749){: target="_blank" rel="noopener noreferrer" }):

$$
RF(t) = R(t) \ast^{-1} Z(t)
$$

In the receiver function, the direct P is a positive pulse at $t = 0$ and the Ps conversion of a velocity increase with depth (like the Moho) is another positive pulse after it. For a layer of thickness $H$, P velocity $V_p$ and ratio $k = V_p/V_s$, the delays of the three phases depend on the **ray parameter** $p$ of the incoming wave:

$$
t_{Ps} = H\left(\sqrt{\tfrac{k^2}{V_p^2} - p^2} - \sqrt{\tfrac{1}{V_p^2} - p^2}\right), \quad
t_{PpPs} = H\left(\sqrt{\tfrac{k^2}{V_p^2} - p^2} + \sqrt{\tfrac{1}{V_p^2} - p^2}\right), \quad
t_{PpSs+PsPs} = 2H\sqrt{\tfrac{k^2}{V_p^2} - p^2}
$$

For a 30 km crust, Ps arrives about 4 s after the direct P and the multiples about 12–16 s after it. One receiver function is noisy, so the method always uses **many earthquakes** from different directions and distances, and stacks them.

!!! info
    surfquake computes receiver functions with the **iterative time-domain deconvolution** ([Ligorría and Ammon, 1999](https://pubs.geoscienceworld.org/ssa/bssa/article/89/5/1395/120454){: target="_blank" rel="noopener noreferrer" }) or the **water-level** deconvolution. The receiver-function module is a port of the toolbox of ISP.

---

## Step 2: Download the data

TRANSCORBE (network code **9H**) was deployed by the University of Granada and the GFZ Potsdam from June 2013 to May 2015: a 170 km long line of broadband and short-period stations, every 3–4 km, crossing the Eastern Betics and the Iberian Massif ([Morales et al., 2013](https://doi.org/10.14470/4U7568470291){: target="_blank" rel="noopener noreferrer" }). The data are open (CC BY 4.0) at the GEOFON data centre.

We do not need the continuous data. We only download a short window around the P wave of each teleseismic earthquake, and only **one station of every three** (one every ~10 km), which is enough for this tutorial. Create the file `Rfs_Example/get_data.py`:

```python linenums="1"
from obspy import UTCDateTime
from obspy.clients.fdsn import Client
from obspy.geodetics import locations2degrees
from obspy.taup import TauPyModel
import os

gfz, usgs = Client("GFZ"), Client("USGS")
inv = gfz.get_stations(network="9H", channel="HH?", level="response")
inv.write("inventory_9H.xml", format="STATIONXML")

stas = [s for net in inv for s in net]
stas = stas[::3]                      # one station of every three (~10 km); remove this line to use all of them
lat0 = sum(s.latitude for s in stas) / len(stas)
lon0 = sum(s.longitude for s in stas) / len(stas)

cat = usgs.get_events(starttime=UTCDateTime("2013-06-01"), endtime=UTCDateTime("2015-06-01"),
                      minmagnitude=5.5, latitude=lat0, longitude=lon0,
                      minradius=30, maxradius=90)
cat.write("catalog_9H.xml", format="QUAKEML")

model = TauPyModel("iasp91")
os.makedirs("data_9H", exist_ok=True)
for ev in cat:
    o = ev.preferred_origin() or ev.origins[0]
    dist = locations2degrees(o.latitude, o.longitude, lat0, lon0)
    tp = o.time + model.get_travel_times(o.depth / 1000, dist, ["P"])[0].time
    for s in stas:
        try:
            st = gfz.get_waveforms("9H", s.code, "*", "HH?", tp - 180, tp + 250)
            st.write(f"data_9H/9H.{s.code}.{o.time.strftime('%Y%m%dT%H%M%S')}.mseed", format="MSEED")
        except Exception as e:
            print(s.code, o.time, e)
```

```bash
cd Rfs_Example
python get_data.py
cd ..
```

The script:

1. Downloads the metadata of the network, **with the instrument response**, from GEOFON (`inventory_9H.xml`).
2. Downloads from the USGS the catalog of the earthquakes of **magnitude 5.5 or larger** between **30° and 90°** from the centre of the profile, during the deployment (`catalog_9H.xml`).
3. For every earthquake, computes the theoretical P arrival at the centre of the profile and downloads the window from 180 s before to 250 s after it, for every selected station (`data_9H`).

The profile is only 170 km long, so the P wave reaches all the stations within a few tens of seconds of each other, and the window is wide enough for all of them. Some stations were not recording during some earthquakes: the script prints the error and continues.

!!! tip
    Remove the line `stas = stas[::3]` to download the whole profile. The CCP image of Step 9 will be denser, at the cost of three times more data.

---

## Step 3: Create a project

As in the previous tutorials, the first step is to index the files in a **project**:

```bash
surfquake project -d ./Rfs_Example/data_9H -s ./Rfs_Example/project -n rf.pkl
```

- `-d`: folder with the waveform files.
- `-s`: folder where the project is saved.
- `-n`: name of the project (the file name).

The project is saved as `./Rfs_Example/project/rf.pkl`. `rf_cut` uses it to find, for every earthquake and station, the files that contain the P wave.

!!! note
    `rf_cut` also accepts directly a folder of waveform files; then it builds the project on the fly. Saving the project first is faster when you cut the data several times with different parameters.

---

## Step 4: The map of the events and the stations

Before computing anything, it is worth looking at the **coverage**: where the earthquakes are seen from the stations. Generate the template and edit it:

```bash
surfquake rf_map --generate ./Rfs_Example/configs/cfg_map.json
```

```json
{
    "inventory_file": "./Rfs_Example/inventory_9H.xml",
    "catalog_file": "./Rfs_Example/catalog_9H.xml",
    "output_file": "./Rfs_Example/events_map/rf_event_map.png",
    "rf_file": null,
    "networks": "*",
    "stations": "*",
    "min_distance": 30.0,
    "max_distance": 90.0,
    "min_magnitude": 5.5,
    "color_by": "depth",
    "projection": "robinson",
    "land_color": "#e8dcc4",
    "ocean_color": "#cfe3f3",
    "resolution": "110m",
    "distance_circles": [30, 90],
    "baz_rose": true,
    "baz_bin": 10.0,
    "title": null,
    "show": true
}
```

```bash
surfquake rf_map -c ./Rfs_Example/configs/cfg_map.json
```

The map uses an **azimuthal equidistant projection** centred on the centroid of the stations: the distance from the centre is the epicentral distance, and the direction is the **back-azimuth**, the direction from which the waves arrive. The shaded ring is the distance range used for receiver functions (30°–90°), the hypocentres are coloured by depth and sized by magnitude, and the rose diagram on the right counts the earthquakes in back-azimuth bins of 10°.

![Screenshot](img/rf_event_map.png)
<!-- IMAGE PLACEHOLDER: rf_event_map.png, azimuthal equidistant map of the 9H catalog with the back-azimuth rose. -->

The coverage is **never uniform**: large earthquakes happen mostly along the plate boundaries, so some back-azimuths have many earthquakes and others almost none. Look at the rose diagram. This matters: a receiver function sees the structure on the side of the station where the waves come from, so the directions without earthquakes are directions we cannot image.

!!! tip
    Try `"projection": "orthographic"` for a globe view centred on the profile, or `"robinson"` for a global map. After Step 6, set `"rf_file"` to `./Rfs_Example/rfs/rfs.h5`: then only the earthquakes with at least one accepted receiver function are coloured, and the rose shows the coverage of the **final** dataset.

---

## Step 5: Cut the teleseismic records

`rf_cut` prepares, for every earthquake and every station, a clean three-component window around the P wave:

1. Computes the P arrival time, the incidence angle and the ray parameter with TauP.
2. Reads the waveforms from the project and merges them.
3. Rejects windows with gaps or incomplete data.
4. Removes the instrument response.
5. Rotates the components to Z, N, E with the orientation in the metadata (needed for components 1/2, as in ocean-bottom seismometers).
6. Resamples the data.
7. Measures the **signal-to-noise ratio** (SNR) on the vertical component and rejects the noisy windows.
8. Writes the Z, N, E windows to an HDF5 file.

```bash
surfquake rf_cut --generate ./Rfs_Example/configs/cfg_cut.json
```

```json
{
    "data": "./Rfs_Example/project/rf.pkl",
    "inventory_file": "./Rfs_Example/inventory_9H.xml",
    "catalog_file": "./Rfs_Example/catalog_9H.xml",
    "fdsn": {
        "client": null,
        "starttime": "2020-01-01T00:00:00",
        "endtime": "2021-01-01T00:00:00",
        "min_magnitude": 5.5
    },
    "output_file": "./Rfs_Example/cut/rf_events.h5",
    "networks": "*",
    "stations": "*",
    "channel_priority": ["HH", "BH", "EH", "SH", "HN"],
    "phase": "P",
    "earth_model": "iasp91",
    "min_distance": 30.0,
    "max_distance": 90.0,
    "min_magnitude": 5.5,
    "max_magnitude": 10.0,
    "min_depth": 0.0,
    "max_depth": 800.0,
    "time_before": 30.0,
    "time_after": 90.0,
    "noise_window": 60.0,
    "noise_gap_before_phase": 10.0,
    "snr_signal_window": 20.0,
    "snr_freqmin": 0.05,
    "snr_freqmax": 2.0,
    "min_snr": 2.0,
    "remove_response": true,
    "units": "VEL",
    "pre_filt": null,
    "water_level": 90.0,
    "sampling_rate": 20.0
}
```

The most important parameters:

- **catalog_file**: the QuakeML catalog. Since we give one, the `fdsn` block is not used (`client` is null).
- **earth_model**: the model for the travel times. `iasp91` is fine for teleseismic P waves.
- **min_distance, max_distance = 30°, 90°**: closer than 30° the P waves are complicated by the triplications of the upper mantle; beyond 90° they diffract along the core.
- **time_before, time_after = 30 s, 90 s**: the window around the P wave. `time_after` must contain the multiples of the Moho, so 60 s is the minimum.
- **noise_window, noise_gap_before_phase, snr_signal_window**: the SNR is the RMS of the vertical component in the 20 s after the P wave divided by the RMS of a 60 s noise window that ends 10 s before the P wave, both filtered between `snr_freqmin` and `snr_freqmax`.
- **min_snr = 2**: windows with a lower SNR are not written.
- **remove_response = true**, **units = VEL**, **water_level = 90**: the instrument response is removed and the data converted to velocity. `pre_filt = null` uses a pre-filter adapted to each sampling rate.
- **sampling_rate = 20 Hz**: receiver functions only use frequencies below 1–2 Hz, so 20 Hz is plenty and makes the next steps faster.

```bash
surfquake rf_cut -c ./Rfs_Example/configs/cfg_cut.json
```

The terminal prints every earthquake and, for every station, `OK` with the distance, back-azimuth and SNR, or the reason why the window was skipped (no data, gaps, low SNR...).

The output, `rf_events.h5`, has one group per station (`9H.TR03`, `9H.TR08`...) and one dataset per earthquake, named by its origin time (for example `20140401T234647`). This **event id** is the name we use later to reject receiver functions by hand.

!!! note
    If you run `rf_cut` again on the same output file, the windows that are cut again are replaced and the others are kept.

---

## Step 6: Compute the receiver functions

`rf_compute` rotates every window to Z, R, T (vertical, radial and transverse) using the back-azimuth, deconvolves the radial and the transverse components by the vertical one, and checks the quality of every receiver function.

```bash
surfquake rf_compute --generate ./Rfs_Example/configs/cfg_compute.json
```

```json
{
    "input_file": "./Rfs_Example/cut/rf_events.h5",
    "output_file": "./Rfs_Example/rfs/rfs.h5",
    "stations": [],
    "rotation": "ZRT",
    "components": null,
    "method": "iterative",
    "gauss": 1.0,
    "w0": 0.0,
    "time_shift": 5.0,
    "water_level": 0.01,
    "max_iterations": 400,
    "min_error_change": 0.001,
    "normalize": "max",
    "taper": 0.05,
    "prefilter": {
        "freqmin": null,
        "freqmax": null,
        "corners": 2
    },
    "qc": {
        "min_snr": 2.0,
        "check_p_peak": true,
        "p_peak_window": 2.0,
        "max_later_amp": 1.0,
        "min_fit": 50.0
    },
    "reject_file": null,
    "plot": true,
    "plot_dir": null,
    "save_individual": true,
    "save_individual_dir": null
}
```

- **rotation = ZRT**, **components = null**: the radial (R) and transverse (T) receiver functions are computed. The radial one is the main one; the transverse one is used to check the results.
- **method = iterative**: the iterative time-domain deconvolution builds the receiver function as a sum of Gaussian pulses, adding one pulse at a time where it best explains the radial component, until the fit stops improving (`min_error_change`) or after `max_iterations` pulses. It is more stable than the water-level method with noisy data.
- **gauss = 1.0 Hz**: the width of the Gaussian pulses. Higher values give sharper pulses and more detail, but also more noise. (The classic parameter *a* = 2.5 of other programs corresponds to `gauss` = 0.56 Hz.)
- **time_shift = 5 s**: the receiver function starts 5 s before the direct P.
- **normalize = max**: every receiver function is divided by the maximum of its radial component, so they can be compared.

The automatic quality control (`qc`) rejects a receiver function when:

- its SNR is below **min_snr**;
- the largest pulse within **p_peak_window** = 2 s of $t = 0$ (the direct P) is **negative** (`check_p_peak`);
- a later pulse is larger than the direct P (**max_later_amp** = 1.0);
- the iterative deconvolution explains less than **min_fit** = 50% of the radial component.

```bash
surfquake rf_compute -c ./Rfs_Example/configs/cfg_compute.json
```

The terminal prints, for every station, how many receiver functions were computed and how many were accepted. The rejected ones are **not deleted**: they stay in `rfs.h5` with the flag `accepted = false` and the reason in `reject_reason`. At the end, one figure per station is written to `./Rfs_Example/rfs/rf_figures`, and every accepted receiver function is also saved as individual H5 files, one per component, in `./Rfs_Example/rfs/rfs_individual` (`save_individual`). Each file carries the `geodetic` header of its earthquake (distance, back-azimuth, event and P arrival), so you can open them with `quick`, for example as a record section sorted by distance:

```bash
surfquake quick -w "./Rfs_Example/rfs/rfs_individual/9H.TR41/*HHR*.h5" --plot_config ./Rfs_Example/configs/plot_record.yaml
```

with `plot_type: record` and `record_option: seconds` in `plot_record.yaml`: every trace starts `time_shift` (5 s) before the direct P, so all the direct P arrivals are aligned at 5 s.

In our run, 375 of the 798 receiver functions of the 13 stations were accepted. The station with the best record, TR41 at the northern end of the profile, kept 68 of 85, while TR03, at the southern end, kept only 9 of 56. Why so many rejections? You can list the reasons with a few lines of Python:

```python linenums="1"
import h5py, collections

reasons = collections.Counter()
with h5py.File("./Rfs_Example/rfs/rfs.h5") as h5:
    for sta in h5:
        for ev in h5[sta]:
            for r in h5[sta][ev].attrs["reject_reason"].split("; "):
                if r:
                    words = r.split(" ")
                    # "fit 42% < 50%" -> "fit"; "later arrivals 1.3 x direct P" -> "later arrivals"
                    key = words[0] if words[0] in ("fit", "snr") else " ".join(words[:2])
                    reasons[key] += 1
print(reasons.most_common())
```

The most common reason, by far, is **later arrivals larger than the direct P** (321 cases), followed by a **poor fit** of the iterative deconvolution (192) and a **negative direct P** (160). A receiver function can fail more than one check. At TR03, TR15 and TR18, the median ratio between the largest later pulse and the direct P is above 1: this is typical of stations on sediments, where strong reverberations in the soft shallow layers follow the P wave. For those stations the default `max_later_amp = 1.0` is too strict. We come back to this in Step 7.

!!! info
    If the receiver functions show a delayed, small or negative direct P at most stations, check the metadata first: a wrong orientation of the horizontal components or a wrong polarity of the vertical one produces exactly these symptoms.

---

## Step 7: Record sections, stacks and the reject file

`rf_compute` already wrote one figure per station. `rf_plot` draws the same figures with other options:

```bash
surfquake rf_plot --generate ./Rfs_Example/configs/cfg_plot.json
```

```json
{
    "input_file": "./Rfs_Example/rfs/rfs.h5",
    "output_dir": "./Rfs_Example/rfs/rf_figures",
    "stations": [],
    "sort_by": "baz",
    "bin_size": 10.0,
    "overlap": 0.0,
    "moveout": true,
    "ref_slowness": 6.4,
    "vp": 6.3,
    "vpvs": 1.73,
    "tmin": -5.0,
    "tmax": 30.0,
    "show_rejected": true,
    "scale": 1.0,
    "format": "png",
    "show": false
}
```

```bash
surfquake rf_plot -c ./Rfs_Example/configs/cfg_plot.json
```

Every figure has three panels:

1. **Left**: all the radial receiver functions, sorted by back-azimuth (`sort_by = baz`). The accepted ones are filled (blue positive, red negative); the rejected ones are drawn in grey.
2. **Centre**: the transverse receiver functions, with the same scale as the radial ones.
3. **Right**: the **stacks** of the accepted receiver functions in back-azimuth bins of 10° (`bin_size`), with the number of receiver functions of each bin, and on top the stack of all of them.

Before stacking, the receiver functions are corrected for **moveout** (`moveout = true`): the delay of Ps grows slightly with the ray parameter (with the distance of the earthquake), so every receiver function is stretched to the delays it would have with a reference ray parameter of 6.4 s/° (`ref_slowness`), using a crust with `vp` = 6.3 km/s and `vpvs` = 1.73.

![Screenshot](img/rf_section_TR41.png)
<!-- IMAGE PLACEHOLDER: rf_9H.TR41.png, record section of TR41 sorted by back-azimuth, transverse RFs and back-azimuth stacks. -->

How to read it:

- The **direct P** is the positive pulse at $t = 0$.
- The **Moho Ps** is a positive pulse, coherent from one receiver function to the next, a few seconds later. Look for it in the full stack on top of the right panel.
- The **multiples** PpPs (positive) and PpSs+PsPs (negative) arrive about 3 and 4 times later than Ps. They are weaker and often hidden in the noise.
- If the structure under the station is flat and isotropic, the transverse receiver functions are small. Large transverse pulses that change polarity with the back-azimuth indicate **dipping interfaces** or **anisotropy**.

To sort the receiver functions by distance instead, change these keys in `cfg_plot.json` and run it again:

```json
"output_dir": "./Rfs_Example/rfs/rf_figures_distance",
"sort_by": "distance",
"bin_size": 5,
"overlap": 2.5
```

With `overlap = 2.5`, every 5° bin is widened by 2.5° at each side, so consecutive bins share receiver functions and the stacks are smoother.

### Rejecting receiver functions by hand

The automatic control never catches everything. When you find a receiver function that is clearly wrong (a glitch, another earthquake inside the window...), write it in a text file, `./Rfs_Example/configs/reject.txt`, with its station and event id. The event ids below are only examples of the format: take the real ones from your figures or from `rfs.h5`.

```
# one receiver function
9H.TR26 20140401T234647

# a whole station
9H.TR32

# one earthquake at every station
20131025T171019
```

Then set `"reject_file": "./Rfs_Example/configs/reject.txt"` in `cfg_compute.json` and run `rf_compute` again. It takes a few seconds: the waveforms are not read again.

!!! tip
    For the stations on sediments (TR03, TR15, TR18), try `"max_later_amp": 1.5` (or `null` to disable this check), `"gauss": 0.5` and a pre-filter `"prefilter": {"freqmin": 0.05, "freqmax": 1.0, "corners": 2}`. Lower frequencies are less sensitive to the reverberations of the shallow layers. Compare the figures before and after.

---

## Step 8: Crustal thickness and Vp/Vs with H-k stacking

The delays of Ps, PpPs and PpSs+PsPs (Step 1) depend on the crustal thickness $H$ and on $k = V_p/V_s$. The **H-k stacking** ([Zhu and Kanamori, 2000](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/1999JB900322){: target="_blank" rel="noopener noreferrer" }) tries every pair $(H, k)$ of a grid: for each pair it computes the three delays of every receiver function and sums the amplitudes at those delays,

$$
s(H,k) = w_1\, r(t_{Ps}) + w_2\, r(t_{PpPs}) - w_3\, r(t_{PpSs+PsPs})
$$

(the last phase is negative, so its amplitude is subtracted). The pair that maximizes $s$ is the solution. Using the three phases removes most of the trade-off between $H$ and $k$ that a single Ps delay would have. surfquake also weights each term by its **semblance** ([Eaton et al., 2006](https://www.sciencedirect.com/science/article/pii/S0040195106001478){: target="_blank" rel="noopener noreferrer" }), which down-weights the delays where the receiver functions disagree.

```bash
surfquake rf_hk --generate ./Rfs_Example/configs/cfg_hk.json
```

```json
{
    "input_file": "./Rfs_Example/rfs/rfs.h5",
    "output_dir": "./Rfs_Example/hk",
    "stations": [],
    "vp": 6.3,
    "H_range": [20.0, 60.0],
    "k_range": [1.6, 1.9],
    "H_points": 200,
    "k_points": 200,
    "weights": [0.5, 0.25, 0.25],
    "semblance_weighting": true,
    "n_bootstrap": 200,
    "min_rfs": 3,
    "plot": true,
    "map": true
}
```

- **vp = 6.3 km/s**: the average P velocity of the crust. It is fixed, and $H$ depends on it: a faster crust gives a thicker $H$. $k$ depends much less on it.
- **H_range, k_range**: the grid, from 20 to 60 km and from 1.6 to 1.9, with 200 × 200 points.
- **weights = [0.5, 0.25, 0.25]**: the weights $w_1, w_2, w_3$ of Ps, PpPs and PpSs+PsPs.
- **n_bootstrap = 200**: the stack is repeated 200 times with random resamples of the receiver functions; the standard deviation of the 200 solutions is the uncertainty.
- **min_rfs = 3**: stations with fewer accepted receiver functions are skipped.

```bash
surfquake rf_hk -c ./Rfs_Example/configs/cfg_hk.json
```

The terminal prints $H$ and $k$ with their uncertainties for every station, and the folder `hk` contains:

- `hk_results.csv`: the table of results (station, coordinates, number of receiver functions, $H$, $k$, the limits of the uncertainty region and the bootstrap standard deviations).
- `hk_9H.TRxx.png`: one figure per station.
- `hk_map.png`: a map of the crustal thickness.

![Screenshot](img/rf_hk_TR41.png)
<!-- IMAGE PLACEHOLDER: hk_9H.TR41.png, RFs with predicted Ps/PpPs/PpSs lines and the H-k surface. -->

On the left of each figure, the receiver functions are drawn with the delays predicted by the solution: Ps (green), PpPs (magenta) and PpSs+PsPs (cyan). If the solution is good, the lines follow the pulses of the receiver functions. On the right, the H-k surface shows the maximum (cross), the uncertainty region (white contour) and the bootstrap solutions (black dots).

How to judge a result:

- A **single, compact maximum** and a small bootstrap cloud: a reliable result.
- An **elongated maximum**, along a line in the H-k plane: the multiples are weak, and $H$ and $k$ trade off. $H$ may still be reasonable, but $k$ is not constrained.
- Several maxima, or a maximum at the **edge of the grid**: the station needs more or better receiver functions, or the crust is not a simple layer (sediments, a gradual Moho, a dipping Moho). Do not interpret it.

![Screenshot](img/rf_hk_map.png)
<!-- IMAGE PLACEHOLDER: hk_map.png, crustal thickness along the profile. -->

<!-- Optional: add here a table with H and Vp/Vs of each station copied from hk_results.csv. -->

---

## Step 9: Imaging the profile with CCP stacking

H-k stacking gives one number per station. Along a dense profile like TRANSCORBE we can do better: **Common Conversion Point** (CCP) stacking ([Dueker and Sheehan, 1997](https://agupubs.onlinelibrary.wiley.com/doi/10.1029/97JB00084){: target="_blank" rel="noopener noreferrer" }) converts every receiver function from time to **depth** along its ray, and places each amplitude at the point where the conversion happened. Every point of a 3D grid then averages the receiver functions of all the rays that cross it.

1. For every receiver function, the ray is followed downwards in a 1D model (`earth_model`), step by step. At each depth, surfquake computes the Ps delay and the horizontal distance from the station to the conversion point, in the direction of the earthquake.
2. The amplitude of the receiver function at that delay is assigned to the conversion point and spread over the grid nodes inside the **Fresnel zone**, of radius $r = \sqrt{z\, V_s\, T}$, which grows with depth.
3. Every node averages its contributions, with Gaussian weights (`weighted mean`).

```bash
surfquake rf_ccp --generate ./Rfs_Example/configs/cfg_ccp.json
```

```json
{
    "input_file": "./Rfs_Example/rfs/rfs.h5",
    "output_file": "./Rfs_Example/ccp_stacking/ccp_stack.h5",
    "stations": [],
    "earth_model": "iasp91",
    "region": null,
    "margin_deg": 0.5,
    "dlon": 0.02,
    "dlat": 0.02,
    "dz": 0.5,
    "max_depth": 70.0,
    "stacking": "weighted mean",
    "fresnel_period": 1.0,
    "min_hits": 10,
    "profiles": [
        {
            "name": "TRANSCORBE",
            "start": [-1.4, 37.53],
            "end": [-2.95, 38.32],
            "npts": 300
        }
    ],
    "depth_slices": [30, 35],
    "plot": true
}
```

- **earth_model = iasp91**: the velocities used to convert time into depth. With a local crustal model the depths are more accurate.
- **region = null**, **margin_deg = 0.5**: the grid covers the stations plus 0.5° on each side.
- **dlon, dlat = 0.02°** (about 2 km) and **dz = 0.5 km**: the grid spacing. The stations of our profile are about 10 km apart, so 2 km is enough.
- **max_depth = 70 km**: enough for the Moho.
- **fresnel_period = 1 s**: the period $T$ of the Fresnel zone. Longer periods give smoother images.
- **min_hits = 10**: nodes crossed by fewer than 10 rays are left blank. Without this, the edges of the image, crossed by only one or two rays, show strong amplitudes that mean nothing.
- **profiles**: the vertical sections to plot. Our profile goes from the south-eastern end (TR03, at −1.52°, 37.59°) to the north-western end (TR41, at −2.83°, 38.26°), a little longer at both ends. The coordinates are **[longitude, latitude]**.
- **depth_slices**: horizontal slices at 30 and 35 km.

```bash
surfquake rf_ccp -c ./Rfs_Example/configs/cfg_ccp.json
```

The volume is saved in `ccp_stack.h5` and the figures in `ccp_stacking/ccp_figures`.

![Screenshot](img/rf_ccp_profile.png)
<!-- IMAGE PLACEHOLDER: ccp_profile_TRANSCORBE.png, CCP section along the profile, stations marked on top. -->

Blue (positive) means a velocity **increase** with depth, like the Moho; red (negative) a decrease. The stations are marked on top. Near the surface every station shows a blue cone: it is the direct P, mapped to the first kilometres. Below it, look for a positive band that is **continuous from one station to the next**: that is the Moho. Isolated blobs, seen by a few rays only, should not be interpreted.

!!! warning
    The coordinates of the profiles are **[longitude, latitude]**. If a profile does not cross the grid, `rf_ccp` prints a warning with the limits of the grid, and the figure is blank.

The CCP volume does not need to be computed again to draw other profiles or slices. Change `profiles` or `depth_slices` and run:

```bash
surfquake rf_ccp -c ./Rfs_Example/configs/cfg_ccp.json --plot_only
```

![Screenshot](img/rf_ccp_slice.png)
<!-- IMAGE PLACEHOLDER: ccp_depth_30km.png, depth slice at 30 km. -->

---

## Step 10: Receiver functions from Python

The same can be done from a Python script, using the library and the same JSON config files. Create a file named `run_rf.py`:

```python linenums="1"
import json
from surfquakecore.receiver_functions.cut import RFCutter
from surfquakecore.receiver_functions.rf_core import RFComputer
from surfquakecore.receiver_functions.rf_plot import plot_from_config
from surfquakecore.receiver_functions.hk import HKRunner, read_hk_results
from surfquakecore.receiver_functions.ccp import CCPRunner
from surfquakecore.receiver_functions.rf_map import plot_event_map
from surfquakecore.receiver_functions.rf_utils import read_rf_file

configs = "./Rfs_Example/configs"

def load(name):
    with open(f"{configs}/{name}") as f:
        return json.load(f)

if __name__ == '__main__':

    plot_event_map(load("cfg_map.json"))          # map of events and stations
    RFCutter(load("cfg_cut.json")).run()          # cut the windows
    RFComputer(load("cfg_compute.json")).run()    # receiver functions + QC
    plot_from_config(load("cfg_plot.json"))       # record sections and stacks

    # The receiver functions can be read directly
    info, stations = read_rf_file("./Rfs_Example/rfs/rfs.h5", accepted_only=True)
    for sta, entry in stations.items():
        print(sta, len(entry["rfs"]), "accepted receiver functions")

    csv_file = HKRunner(load("cfg_hk.json")).run()        # H-k stacking
    for sta, res in read_hk_results(csv_file).items():
        print(f"{sta}: H = {res['H']:.1f} km, Vp/Vs = {res['k']:.2f}")

    CCPRunner(load("cfg_ccp.json")).run()                 # CCP stacking
```

```bash
python run_rf.py
```

Every `RFRecord` returned by `read_rf_file` has the receiver functions (`rf`, `data`), their time axis (`time`) and the attributes of the earthquake (`baz`, `distance`, `ray_param`, `attrs`), so you can make your own figures or analyses.

---

## Step 11: The bash script

Finally, the whole workflow in a [bash script file](https://projectisp.github.io/surfquaketutorial.github.io/bash_script/){: target="_blank" rel="noopener noreferrer" }. Create a file named `run_rf.sh`:

```bash
#!/bin/bash
# Activate your conda environment
eval "$(conda shell.bash hook)"
conda activate surfquake  # Replace with the name of your environment

BASE=./Rfs_Example

surfquake project -d $BASE/data_9H -s $BASE/project -n rf.pkl
surfquake rf_map -c $BASE/configs/cfg_map.json
surfquake rf_cut -c $BASE/configs/cfg_cut.json
surfquake rf_compute -c $BASE/configs/cfg_compute.json
surfquake rf_plot -c $BASE/configs/cfg_plot.json
surfquake rf_hk -c $BASE/configs/cfg_hk.json
surfquake rf_ccp -c $BASE/configs/cfg_ccp.json
```

```bash
chmod u+x run_rf.sh
./run_rf.sh
```

---

## Discussion

- A **receiver function** is the deconvolution of the vertical component from the radial component of a teleseismic P wave. It removes the source and the path, and keeps the **P-to-S conversions** and the **reverberations** under the station.
- The Moho appears as a positive **Ps** pulse a few seconds after the direct P, followed by the multiples **PpPs** (positive) and **PpSs+PsPs** (negative).
- Receiver functions need **many earthquakes** (magnitude ≥ 5.5, 30°–90°), from as many **back-azimuths** as possible. Check the coverage with `rf_map` before interpreting the results.
- `rf_cut` prepares clean windows (response removal, rotation to ZNE, resampling, SNR); `rf_compute` deconvolves and applies an **automatic quality control**, which never deletes anything: rejected receiver functions are kept with their reason.
- Always **look at the record sections**. Stations on **sediments** show strong reverberations after the direct P that the default quality control rejects; relax `max_later_amp` and use lower frequencies for them. Reject the remaining bad receiver functions with the **reject file**.
- The **transverse** receiver functions are a check: if they are large and coherent, the structure is not flat or not isotropic, and a 1D interpretation (H-k) is not valid.
- **H-k stacking** gives the crustal thickness and Vp/Vs under each station. It depends on the assumed **Vp**, and it is reliable only with clear multiples: judge the shape of the maximum and the bootstrap cloud.
- **CCP stacking** turns a dense line of stations into an image of the crust. Blank the nodes crossed by few rays (`min_hits`) and only interpret structures that are **continuous between stations**.
- The depths of the CCP image depend on the velocity model: use a local crustal model when one is available.

---

## References

Dueker, Kenneth G., and Anne F. Sheehan. "Mantle discontinuity structure from midpoint stacks of converted P to S waves across the Yellowstone hotspot track." Journal of Geophysical Research: Solid Earth 102.B4 (1997): 8313-8327.

Eaton, David W., Savka Dineva, and Robert Mereu. "Crustal thickness and VP/VS variations in the Grenville orogen (Ontario, Canada) from analysis of teleseismic receiver functions." Tectonophysics 420.1-2 (2006): 223-238.

Langston, Charles A. "Structure under Mount Rainier, Washington, inferred from teleseismic body waves." Journal of Geophysical Research: Solid Earth 84.B9 (1979): 4749-4762.

Ligorría, Juan Pablo, and Charles J. Ammon. "Iterative deconvolution and receiver-function estimation." Bulletin of the Seismological Society of America 89.5 (1999): 1395-1400.

Morales, José, et al. "Passive seismic profile across the Easter Betic and Iberian Massif (TRANSCORBE)." GFZ Data Services (2013). https://doi.org/10.14470/4U7568470291

Zhu, Lupei, and Hiroo Kanamori. "Moho depth variation in southern California from teleseismic receiver functions." Journal of Geophysical Research: Solid Earth 105.B2 (2000): 2969-2980.
