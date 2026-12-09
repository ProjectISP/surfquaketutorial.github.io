# <span style="color:darkcyan;"> **Welcome to** </span>
![Screenshot](img/logo.png)

Surfquake has been designed to processing seismic traces and to streamline the workflow of estimating seismic source parameters. 
The signal processing toolbox is extended with a lage variety of numerical methods while the comprehensive set of workflow toolboxes automates the determination of arrival times, event locations, event magnitudes , attenuation, and moment tensor inversion. The software is programmed in <span style="color:#5DADE2;">*Python 3*</span> and offers the users the possibility of three programming levels for flexibility and customization.

- The **Core Library**  allows users to integrate the core of surfQuake into their preexisting scripts, giving advanced users full control.

- The **Command Line Interface**  gives users access to an upper layer that simplifies the use of the core, enabling task execution through simple commands.

- The **Graphical User Interface (GUI)**: Now SurfQuake user-friendly interface is fully included in [Integrated Seismic Program](https://projectisp.github.io/ISP_tutorial.github.io/){: target="_blank" rel="noopener noreferrer" }, making it accessible to users who prefer visual interaction. 

---


## <span style="color:darkcyan;"> **Cite surfQuake** </span>


- [<span style="color:#5DADE2">*Seismological Research Letters paper*</span>](https://pubs.geoscienceworld.org/ssa/srl/article-abstract/doi/10.1785/0220240186/654285/surfQuake-A-New-Python-Toolbox-for-the-Workflow?redirectedFrom=fulltext)

---

## <span style="color:darkcyan;"> **Case of Study and Supporting Materials** </span>
First: [<span style="color:#5DADE2;">Case of study</span>](https://github.com/rcabdia/test_surfquake), contains a full example of using surfQuake with core Library Python scripts, Core Library bash script and expected results. Of course you can try to run the example using the GUI.

Second: [<span style="color:#5DADE2;">Earth Velocity models examples</span>](https://github.com/rcabdia/ProjectISP_3Dmodels). Event Location format and MTI format.

---


## <span style="color:darkcyan;"> **Keeping Updated** </span>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Links Grid</title>
    <style>
        .links-container {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            max-width: 800px;
            margin: auto;
            background: white;
            padding: 20px;
            border-radius: 8px;
        }

        .link-item {
            text-decoration: none;
            display: flex;
            align-items: center;
            background: #f8f8f8;
            padding: 10px;
            border-radius: 8px;
        }

        .link-item img {
            width: 40px;
            height: auto;
            margin-right: 10px;
        }

        .link-item span {
            font-size: 16px;
            color: black;
            font-weight: bold;
        }

        .link-item:hover {
            background: #eaeaea;
        }

        @media (max-width: 600px) {
            .links-container {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <div class="links-container">
        <a href="https://github.com/rcabdia/SurfQuakeCore"
           target="_blank" rel="noopener noreferrer" class="link-item">
            <img src="img/github.png" alt="GitHub">
            <span>Open-source code</span>
        </a>

        <a href="https://twitter.com/ProgramSeismic"
           target="_blank" rel="noopener noreferrer" class="link-item">
            <img src="img/twitter.png" alt="Twitter">
            <span>Twitter</span>
        </a>

        <a href="https://github.com/ProjectISP/ISP/issues"
           target="_blank" rel="noopener noreferrer" class="link-item">
            <img src="img/questions.png" alt="Questions and Issues">
            <span>Questions and Issues</span>
        </a>
    </div>
</body>
</html>

---


## <span style="color:darkcyan;"> **ToolBoxes** </span>
<div class="sq-tree">
  <div class="sq-root"><span>surfQuake</span></div>
  <ul class="sq-branches">
    <li class="sq-branch sq-branch--start"><span class="sq-node">Getting Started</span>
      <ul class="sq-leaves">
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/seismic_data_files/">Seismic Files</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/metadata/">Metadata</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/project/">Project</a></li>
      </ul></li>
    <li class="sq-branch sq-branch--tutorial"><span class="sq-node">Tutorial Book</span>
      <ul class="sq-leaves">
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/tutorials/overview/">Overview</a></li>
      </ul></li>
    <li class="sq-branch sq-branch--signal"><span class="sq-node">Signal Processing</span>
      <ul class="sq-leaves">
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/processing_overview/">Overview</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/trace_header_documentation/">Trace Header</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/explore_data/">Data Availability</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/scripts/">My Scripts</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/processing_config/">Processing Traces</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/processing_stream_config/">Processing Stream</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/beamforming_documentation/">Beamforming</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/particle_motion_documentation/">Particle Motion</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/spectral_analysis_documentation/">Time-Frequency Analysis</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/characteristic_functions_documentation/">Characteris&shy;tic Functions</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/plotting_interaction_documentation/">Plotting Interaction</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/synthetic_tutorial/">Generate Test Signals</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/bash_script/">Bash Script Interaction</a></li>
      </ul></li>
    <li class="sq-branch sq-branch--event"><span class="sq-node">Event Analysis</span>
      <ul class="sq-leaves">
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/picker/">Phase Picker</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/xcorr_picker/">Xcorr Picker</a></li>
        <li class="sq-group"><span>Event Associator</span>
          <ul class="sq-leaves">
            <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/associate/">Clustering Associate</a></li>
            <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/coincidence/">Coincidence Trigger</a></li>
          </ul></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/locate/">Event Location</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/source/">Source Parameters</a></li>
        <li class="sq-group"><span>Focal Mechanism</span>
          <ul class="sq-leaves">
            <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/focmec/">First Motion Polarity</a></li>
            <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/mti/">Moment Tensor Inversion</a></li>
          </ul></li>
      </ul></li>
    <li class="sq-branch sq-branch--noise"><span class="sq-node">Noise Processing</span>
      <ul class="sq-leaves">
        <li class="sq-group"><span>PPSD</span>
          <ul class="sq-leaves">
            <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/ppsd_DB/">Database</a></li>
            <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/ppsd_plot/">Plotting &amp; Statistics</a></li>
          </ul></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/ambient_noise/">Ambient Noise Processing</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/dispersion_curves_processing/">Dispersion Curves Processing</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/ellipticity/">Rayleigh-wave Ellipticity</a></li>
      </ul></li>
    <li class="sq-branch sq-branch--rf"><span class="sq-node">Receiver Functions</span>
      <ul class="sq-leaves">
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/receiver_functions/">Receiver Functions</a></li>
      </ul></li>
    <li class="sq-branch sq-branch--forward"><span class="sq-node">Forward Modelling</span>
      <ul class="sq-leaves">
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/synthetic_seismograms/">Synthetic Seismograms</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/surface_wave_dispersion/">Surface-Wave Dispersion</a></li>
      </ul></li>
    <li class="sq-branch sq-branch--utils"><span class="sq-node">Utilities</span>
      <ul class="sq-leaves">
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/create_metadata/">Create Metadata</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/build_mti/">Build MTI Config</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/manage_catalog/">Manage Catalog</a></li>
        <li><a class="sq-leaf" href="https://projectisp.github.io/surfquaketutorial.github.io/seismicity_plots/">Map &amp; Statistics</a></li>
      </ul></li>
  </ul>
</div>



---