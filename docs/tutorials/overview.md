# <span style="color:darkcyan;"> **Tutorial Book: Overview** </span>

The Tutorial Book is a guided tour of surfquake with real data. Every tutorial uses the command line (and, at the end, Python and a bash script) to solve one problem, step by step, and explains what the results mean and how to judge them. The tutorials build on each other: the first ones teach the tools that all the others use (projects, config files, the interactive plot), and the event-analysis tutorials form a single chain, where the output of one tutorial is the input of the next one.

This page shows how the tutorials fit together, which data each one uses, and which order to follow.

---

## The workflow

surfquake covers the whole path from raw waveforms to the source of an earthquake. The diagram shows the commands of each stage and the tutorial where you learn them.
![surfquake workflow](img/surfquake_workflow.png)

How to read it:

- **Solid arrows** are the main path: the file produced by one command is the input of the next one.
- **Dashed arrows** are alternatives or checks. The coincidence trigger can split the picks into events and send them directly to the location, but the associator does it better (Tutorial 7, Step 8). The focal mechanism from polarities can be compared with the moment tensor.
- **Grey boxes** are the stages whose tutorials are still being written. Their commands are already documented in [Source Parameters](https://projectisp.github.io/surfquaketutorial.github.io/source/){: target="_blank" rel="noopener noreferrer" } and [Moment Tensor Inversion](https://projectisp.github.io/surfquaketutorial.github.io/mti/){: target="_blank" rel="noopener noreferrer" }.

---

## The stages

### 1. Data, metadata and projects

Everything starts with waveform files and their metadata (the station coordinates and the instrument response). `explore` and `info` tell you what is inside the files; `project` indexes them so that the other commands can select stations, channels and dates quickly.

See also: [Seismic Files](https://projectisp.github.io/surfquaketutorial.github.io/seismic_data_files/){: target="_blank" rel="noopener noreferrer" }, [Metadata](https://projectisp.github.io/surfquaketutorial.github.io/metadata/){: target="_blank" rel="noopener noreferrer" } and [Project](https://projectisp.github.io/surfquaketutorial.github.io/project/){: target="_blank" rel="noopener noreferrer" }.

### 2. Signal processing

The processing commands apply a chain of methods (detrend, taper, filter, response removal, resampling, rotation, characteristic functions...) described in a YAML **config file**, and open the result in the **interactive plot**, where you can keep working with the keyboard and the command prompt.

- `quick`: process and plot a few files.
- `processing`: work with a project, either the whole files or windows cut around **events**, with record sections and theoretical arrivals.
- `processing_daily`: process long archives **day by day** and write the results.

### 3. Time-frequency analysis

`specplot` and the interactive tools compute spectra, spectrograms, wavelet scalograms and PPSDs, to see how the energy of a signal is distributed in time and frequency.

### 4. Three-component and array analysis

- **Rotation and polarization**: from ZNE to ZRT and LQT, particle motion and the direction of the incoming wave.
- **Beamforming**: the back-azimuth and the slowness of a plane wave crossing an array.
- **Cross-correlation and coherence**: delays and similarity between pairs of stations.

### 5. Event analysis

This is a single chain, run on the same 90 minutes of the **Granada seismic sequence (26 January 2021)**:

1. `pick`: PhaseNet finds the P and S arrivals at every station.
2. `polarity`: PolarCAP reads the first-motion polarity (up or down) of the vertical P picks.
3. `associate`: REAL groups the picks into earthquakes (and keeps the polarities).
4. `trigg`: the coincidence trigger detects earthquakes directly from the waveforms (an alternative and a check for the association).
5. `locate`: NonLinLoc computes the hypocentres, with their errors and the take-off angles of the rays.
6. `focmec` and `plotmec`: FOCMEC finds the fault planes from the polarities, and writes a catalog of mechanisms.
7. `source`: SourceSpec estimates the moment magnitude, corner frequency and stress drop, using the locations and the focal mechanism catalog. *(tutorial coming soon)*
8. `mti`: the full moment tensor from the waveforms. *(tutorial coming soon)*

---

## The tutorials

| Tutorial | Topic | Main commands | Data |
|---|---|---|---|
| [1, Part 1](sp_part1_tutorial.md) | Basic signal processing | `make_config`, `explore`, `info`, `quick` | Andorra, 1 Feb 2022 |
| [1, Part 2](sp_part2_tutorial.md) | Events and record sections | `project`, `processing` | Andorra, 1 Feb 2022 |
| [1, Part 3](sp_part3_tutorial.md) | Continuous data, instrument response and decimation | `project`, `processing_daily`, `quick` | IU network, 1–3 Jan 2024 |
| [Synthetic](https://projectisp.github.io/surfquaketutorial.github.io/synthetic_tutorial/){: target="_blank" rel="noopener noreferrer" } | Synthetic test signals | `make_config`, `quick`, `specplot` | Synthetic |
| [2](time_frequency_tutorial.md) | Time-frequency analysis | `quick`, `specplot` | Andorra |
| [3](polarization_tutorial.md) | Rotation and polarization | `processing` + interactive commands | Andorra, ML 3.5 |
| [3 (array)](beamforming_tutorial.md) | Beamforming | `explore`, `info`, `quick`, `beamplot` | ILAR array, North Korea test 2017 |
| [4, (array)](xcorr_tutorial.md) | Cross-correlation and coherence | `quick`, `specplot`, `xcorr`, `coh` | ILAR array, North Korea test 2017 |
| [5](picking_tutorial.md) | Phase picking and first-motion polarities | `project`, `pick`, `polarity`, `quick` | Granada, 26 Jan 2021 |
| [6](location_tutorial.md) | Association and location | `associate`, `locate` | Granada, 26 Jan 2021 |
| [7](coincidence_tutorial.md) | CWT characteristic functions and coincidence trigger | `processing`, `trigg` | Granada, 26 Jan 2021 |
| [8](focmec_tutorial.md) | Focal mechanisms from first motions | `focmec`, `plotmec` | Granada, 26 Jan 2021 |
| [8](source_tutorial.md) | Source parameters | `source` | Granada, 26 Jan 2021 |
| [8](mti_tutorial.md) | Moment tensor inversion | `mti` | Granada, 26 Jan 2021 |

All the data are in the [test_surfquake repository](https://github.com/rcabdia/test_surfquake){: target="_blank" rel="noopener noreferrer" }. Each tutorial says which folders to download.

---

## Which order should I follow?

- **New to surfquake?** Start with Tutorials 1 and 1 (Part 2). They introduce the config files, the projects and the interactive plot, which are used everywhere else.
- **Signal processing and continuous data:** Tutorial 1 (Part 3), the synthetic signals and Tutorial 2.
- **Arrays and three-component stations:** Tutorial 3 (polarization), then beamforming, then cross-correlation, which uses the same ILAR data as beamforming.
- **Earthquake analysis:** Tutorials 5 → 6 → 8 in this order, because each one uses the files of the previous one. Tutorial 7 can be read after 5 or after 6: it detects the same earthquakes from another point of view and compares the results with the associator.

The event-analysis tutorials share one folder, `tutorial5`, which grows from tutorial to tutorial:

```
--tutorial5
    --data, metadata, configs, project    (Tutorial 5)
    --picks                               (Tutorial 5: picks and polarities)
    --associate                           (Tutorial 6: events)
    --location                            (Tutorial 6: hypocentres)
    --coincidence                         (Tutorial 7: detections)
    --focmec, focmec_plots                (Tutorial 8: focal mechanisms)
```

---

## Conventions

- All the commands are run from the folder that contains the tutorial folder (`tutorial1`, `tutorial3`, `tutorial5`...).
- Every command has its own help: `surfquake <command> -h`. `surfquake capabilities` lists all the commands.
- Config files are created with `surfquake make_config` and edited by hand. The tutorials show the values used and explain why.
- The figures in the tutorials come from the same commands. Your numbers can differ slightly with another version of surfquake or of its dependencies.
- References follow the style: Lastname, First, et al. "Title." Journal Vol.Num (Year): pages.
