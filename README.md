[//]: # (Created by Kaiqiang Wang)

<a name="toc"></a>

# Resources for Computational Neuromorphic Imaging

Computational neuromorphic imaging (CNI) uses neuromorphic sensors as quantitative optical detectors. An optical forward model links their measurements to quantities such as intensity, phase, depth, wavefront, spectrum, polarization, flow, and quantum resonance. Contrast-triggered cameras report pixel-wise threshold crossings in log intensity. Optics, illumination, or sample motion can encode otherwise unobserved quantities into those changes.

The index covers pooled event-count observables, spatial event representations, and event-timing inference. Use the [table of contents](#toc) to find papers or public resources for a measurement task.

****

## Table of contents:

- [Contributing](#contributing)
- [People and groups](#groups)
- [Companies, platforms, and sensors](#companies)
- [Workshops, courses, and tutorials](#workshops)
- [Software and tools](#software)
- [Datasets](#datasets)
- [Simulators and synthetic data generators](#simulators)
- [Research papers](#papers)
  - [Foundations and sensor models](#foundations-papers)
  - [Computational neuromorphic imaging paradigm](#paradigm-papers)
  - [Physical models and inverse problems](#inverse-papers)
  - [Pooled event-count observables](#count-papers)
    - [Autofocus](#count-autofocus-papers)
    - [Quantum sensing](#count-quantum-papers)
    - [Noise-enabled imaging](#count-noise-papers)
  - [Spatially resolved event representations](#accumulation-papers)
    - [Laser speckle analysis](#accumulation-speckle-papers)
    - [Single-molecule localization microscopy](#accumulation-smlm-papers)
    - [Light-field imaging, microscopy, and refocusing](#accumulation-lfm-papers)
    - [Ultrafast biological microscopy](#accumulation-biomicroscopy-papers)
    - [Structured light and surface metrology](#accumulation-surface-papers)
    - [Flow, Schlieren, and velocimetry](#accumulation-flow-papers)
    - [Neuromorphic holography](#accumulation-holography-papers)
  - [Event-timing inference](#raw-event-papers)
    - [White-light interferometry](#raw-wli-papers)
    - [Wavefront sensing](#raw-wavefront-papers)
    - [Polarization, spectral, and photometric imaging](#raw-spectral-papers)
    - [Surface profile and defect inspection](#raw-surface-papers)
    - [Higher-dimensional event imaging](#raw-highdim-papers)
  - [Hardware, multimodal sensing, and future directions](#future-papers)
- [Review / Tutorial papers](#review)
- [Books](#books)
- [Dissertations and thesis](#thesis)

****

<a name="contributing"></a>

# Contributing

Use [repository issues](https://github.com/kqwang/computational-neuromorphic-imaging/issues) or pull requests to propose additions and corrections. The maintainers review submissions, and updates are recorded in the repository history.

Please use the following guidelines:

- Edit the raw file with [Markdown Syntax](https://www.markdownguide.org/basic-syntax/).
- Check for an existing entry before adding a paper. Use the official DOI or proceedings link when available; identify preprints and simulation-only studies.
- Keep the existing format and chronological order within each technical category. For hybrid methods, indicate which measurements are required at inference and which serve as training or validation references.
- Prefer resources tied to optical imaging, physical measurement, or inverse problems. Third-party data and software remain subject to their providers' access and licensing terms.

[Back to Top](#toc)

****

<a name="groups"></a>

# People and groups
**(Notice something missing? We'd love your help keeping this updated.)**

(Focused on event cameras in optical image formation, computational photography, microscopy, physical measurement, and closely related image reconstruction; in alphabetical order by group lead or first listed researcher.)

## Asia
- [Adrian Stern](https://in.bgu.ac.il/en/engn/electrop/Pages/ResearchersAndResearchAreas.aspx) (Ben-Gurion University of the Negev). Keywords: single-camera stereo multiplexing, diffractive optical encoding, holography.
- [Boxin Shi / Camera Intelligence Lab](https://camera.pku.edu.cn/) (Peking University). Keywords: coded focal stacks, aperture-modulated event video reconstruction, active hyperspectral imaging.
- [Chetan Singh Thakur](https://eecs.iisc.ac.in/people/chetan-singh-thakur/) (Indian Institute of Science). Keywords: neuromorphic engineering, event-based sensing, neuromorphic localization microscopy.
- [Edmund Y. Lam / Imaging Systems Laboratory](https://isl.eee.hku.hk/) (The University of Hong Kong). Keywords: neuromorphic holography, transport-induced differential sensing, quantum sensing, speckle imaging, wavefront sensing.
- [Kaushik Mitra / Computational Imaging Lab](https://www.ee.iitm.ac.in/comp_photolab/) (Indian Institute of Technology Madras). Keywords: event-assisted image and 3D reconstruction, light-field imaging, lensless imaging, computational photography.
- [Keita Takahashi / Fujii Laboratory](https://www.fujii.nuee.nagoya-u.ac.jp/Research/EventLF/) (Nagoya University). Keywords: coded-aperture light fields, frame-event fusion, event-only light-field recovery.
- [OpenImagingLab](https://openimaginglab.github.io/) (Shanghai AI Laboratory). Keywords: event-assisted HDR photography, RGB-event fusion, camera-system design.
- [Qian Zheng / State Key Laboratory of Brain-Machine Intelligence](https://q-zh.github.io/) (Zhejiang University). Keywords: event-assisted HDR radiance fields, event-based scene reconstruction, image synthesis.
- [Yasuhiro Mukaigawa / Optical Media Interface Lab](https://omilab.naist.jp/intro/en.html) (Nara Institute of Science and Technology). Keywords: event-camera light-field measurement, computational photography, optical sensing.
- [Yoshimitsu Aoki / Aoki Media Sensing Lab](https://aoki-medialab.jp/research-en/) (Keio University). Keywords: event-based Schlieren imaging, flow visualization, event-camera optical measurement.
- [Yong Ju Jung / CVIP Lab](https://sites.google.com/site/gachoncvip/) (Gachon University). Keywords: event-stereo depth reconstruction, event-assisted deblurring, computational photography.
- [You Zhou / Pho-FreeU Lab](https://zhouyou-nju.github.io/) (Nanjing University). Keywords: event-camera fluorescence microscopy, inter-event-interval intensity reconstruction, computational microscopy.
- [Zhiwei Xiong and Yueyi Zhang / VIDAR](https://vidar-ustc.github.io/3D-event/event.html) (University of Science and Technology of China). Keywords: event-based structured light, high-speed 3D reconstruction, spatiotemporal depth coding.

## Americas
- [Adithya Pediredla / Rendering and Imaging Science Lab](https://risclab-dartmouth.org/) (Dartmouth College). Keywords: angular and spatial event-light-field encoding, shutter modulation, multiview turbulence restoration.
- [Arto Nurmikko / N3 Lab](https://nurmikko.engin.brown.edu/publications/) (Brown University). Keywords: event-camera optical imaging through scattering media, motion-silhouette reconstruction, neuromorphic sensing.
- [Christopher Metzler / Intelligent Sensing Lab](https://intelligent-sensing.github.io/) (University of Maryland). Keywords: event-light-field imaging through turbulence, shutter-modulated event imaging, computational photography.
- [Florian Willomitzer / Computational 3D Imaging and Measurement Lab](https://3dim.optics.arizona.edu/) (University of Arizona). Keywords: event-based 3D shape measurement, optical metrology, computational imaging.
- [Giovanni Beltrame / MIST Lab](https://mistlab.ca/) (Polytechnique Montreal). Keywords: event-camera RGB-D sensing, active structured light, colour and depth reconstruction.
- [Ioannis Gkioulekas / Computational Imaging Group](https://imaging.cs.cmu.edu/igkioule/) (Carnegie Mellon University). Keywords: acousto-optic structured light with event cameras, high-speed 3D scanning, computational imaging.
- [Laura Waller / Computational Imaging Lab](https://www.laurawaller.com/) (University of California, Berkeley). Keywords: computational imaging, event-camera image reconstruction, noise-enabled imaging.
- [Lei Tian / Computational Imaging Systems Lab](https://sites.bu.edu/tianlab/research/) (Boston University). Keywords: event-based Fourier light-field microscopy, dual-channel fluorescence microscopy, extended-depth-of-field optics.
- [Oliver Cossairt / Computational Photography Lab](https://compphotolab.northwestern.edu/) (Northwestern University). Keywords: computational photography, 3D scanning, event-camera 3D shape measurement, computational imaging.
- [Sanjeev Koppal / FOCUS Lab](https://focus.ece.ufl.edu/research/2023/event-dual-photo/) (University of Florida). Keywords: event-based dual photography, transparent-scene 3D reconstruction, active optical sensing.
- [Visual Computing and Augmented Intelligence Lab](https://www.visualcomputing.ai/publications/event-fields-capturing-light-fields-at-high-speed-resolution-and-dynamic-range) (University of North Carolina at Chapel Hill). Keywords: event-based light-field capture, high-dynamic-range imaging, computational optics.

## Europe
- [Christian Cierpka / Engineering Thermodynamics Group](https://www.tu-ilmenau.de/ebi) (Technische Universitat Ilmenau). Keywords: event-based particle tracking velocimetry, optical flow measurement.
- [Christian Willert / Engine Measurement Techniques](https://www.dlr.de/de/at/ueber-uns/abteilungen/triebwerksmesstechnik) (German Aerospace Center). Keywords: event-based imaging velocimetry, laser-illuminated particle imaging, flow-field measurement.
- [Davide Scaramuzza / Robotics and Perception Group](https://rpg.ifi.uzh.ch/) (University of Zurich). Keywords: event-based reconstruction, structured light, shape from polarization.
- [Guillermo Gallego](https://sites.google.com/view/guillermogallego/research/event-based-vision?authuser=0) (Technische Universitat Berlin). Keywords: event-based vision, event representations, contrast maximization, structured light.
- [Ignacio Izeddin / Single-Molecule Biophotonics](https://www.institut-langevin.espci.fr/ignacio_izeddin) (Institut Langevin, ESPCI Paris–PSL). Keywords: event-sensor single-molecule localization microscopy, super-resolution fluorescence imaging.
- [Peter Eisert / Vision and Imaging Technologies](https://iphome.hhi.de/eisert/index.htm) (Fraunhofer HHI and Humboldt University of Berlin). Keywords: event-based structured light, spatial augmented reality, 3D acquisition, computational imaging.
- [Stefano Discetti / Experimental Aerodynamics and Propulsion Lab](https://aero.uc3m.es/eap-lab/) (Universidad Carlos III de Madrid). Keywords: event-based imaging velocimetry, optical flow diagnostics, real-time flow-field measurement.
- [Suliana Manley / Laboratory of Experimental Biophysics](https://www.epfl.ch/labs/leb/) (EPFL). Keywords: microscopy, event-driven acquisition, single-molecule localization microscopy.
- [Tobi Delbruck / INI Sensors Group](https://sensors.ini.ch/) (University of Zurich and ETH Zurich). Keywords: dynamic vision sensors, DAVIS and PDAVIS, event-to-polarization reconstruction, event simulation.

## Oceania
- [Kishan Dholakia / Centre of Light for Life](https://researchers.adelaide.edu.au/profile/kishan.dholakia) (Adelaide University). Keywords: event-camera brightfield microscopy, particle and cell-motion tracking, optical imaging.
- [Robert Mahony / Systems Theory and Robotics Group](https://anu-str.github.io/) (Australian National University). Keywords: event-camera image reconstruction, asynchronous event processing, event-frame fusion, robotic vision.

[Back to Top](#toc)

****

<a name="companies"></a>

# Companies, platforms, and sensors

For optical experiments, check the device's noise and contrast response at the intended illumination, sustained event rate, timestamping, and trigger support. [iniVation's hardware FAQ](https://docs.inivation.com/help/faq.html) describes model-specific timing and readout behavior.

## Event-sensor and silicon developers

- [iniVation AG](https://inivation.com/): commercial event-based neuromorphic vision company spun out of the Institute of Neuroinformatics ecosystem.
- [iniLabs AG](https://inilabs.com/): neuromorphic technologies and research-oriented hardware/software support.
- [Prophesee](https://www.prophesee.ai/): event-based vision sensor and software company.
- [Sony Semiconductor Solutions](https://www.sony-semicon.com/en/products/is/industry/evs.html): image-sensor manufacturer developing event-based vision sensors with Prophesee.
- [CelePixel](https://www.celepixel.com/): developer of CeleX dynamic vision sensor platforms; status and product availability should be verified.
- [Samsung](https://www.samsung.com/): developer of dynamic vision sensor prototypes and event-based vision technologies reported in the literature; status and product availability should be verified.
- [Insightness AG](http://www.insightness.com/): developer of Silicon Eye event-sensor technology; status and product availability should be verified.

## Camera platforms and evaluation kits

- [iniVation event cameras](https://inivation.com/solutions/cameras/): DAVIS, DVXplorer, and related event-camera platforms used widely in event-based vision experiments.
- [Prophesee evaluation kits](https://www.prophesee.ai/event-based-evaluation-kits/): packaged event-camera evaluation kits and software for Prophesee sensor generations.
- [Sony IMX636 event-based vision sensor](https://www.sony-semicon.com/en/products/is/industry/evs.html): stacked event-based vision sensor developed with Prophesee.
- [CenturyArks SilkyEvCam](https://centuryarks.com/en/about-evcam/): event-camera products and modules based on Prophesee sensor technology.
- [IDS uEye EVS cameras](https://en.ids-imaging.com/ueye-evs-cameras.html): industrial event-based cameras using Sony/Prophesee event-based vision sensors.
- [PDAVIS](https://doi.org/10.1109/CVPRW59228.2023.00412): research prototype combining four linear-polarizer orientations with event and intensity readout.

## Industrial and research deployment organizations

- [AIT Austrian Institute of Technology](https://www.ait.ac.at/en/research-fields/new-sensor-technologies/): optical sensor systems and industrial neuromorphic sensing applications.

[Back to Top](#toc)

****

<a name="workshops"></a>

# Workshops, courses, and tutorials

- [Optica Imaging Congress](https://www.optica.org/events/congress/imaging_and_applied_optics_congress/): includes topical meetings such as [Computational Optical Sensing and Imaging (COSI)](https://www.optica.org/events/congress/imaging_and_applied_optics_congress/program/computational_optical_sensing_and_imaging), Digital Holography and Three-Dimensional Imaging (DH), 3D Imaging, Imaging Systems, and related applied-optics programs.
- [CVPR Workshop on Event-based Vision](https://tub-rip.github.io/eventvision2025/): useful background for event-camera models, representations, algorithms, datasets, and challenges.
- [NEVI Workshop on Neuromorphic Event-Based Vision at ECCV 2024](https://research.universityofgalway.ie/en/activities/nevi-workshop-on-neuromorphic-event-based-vision-eccv-2024): related workshop on neuromorphic event-based vision, sensing, hardware, and bio-inspired AI.
- [OSA / Optica Imaging and Applied Optics Congress archive](https://optica-org-web-afd-f9abf4byhbacgfgk.z02.azurefd.net/optica/media/osa.media/meetings/archives/2018/2018_imaging_program.pdf?t=636663965651293431): historical source for COSI, DH, 3D imaging, wavefront sensing, spectral imaging, high-speed imaging, and computational microscopy sessions.
- [Event Vision School](https://edpr.iit.it/events/2026-evs): recurring educational content on event cameras and event-based vision.
- [Event-based Robot Vision at TU Berlin](https://sites.google.com/view/guillermogallego/teaching/event-based-robot-vision): course material by Guillermo Gallego.
- [How To Calibrate Your Event Camera](https://openaccess.thecvf.com/content/CVPR2021W/EventVision/papers/Muglikar_How_To_Calibrate_Your_Event_Camera_CVPRW_2021_paper.pdf): geometric calibration methods using active patterns or event-based intensity reconstruction.
- [Calibrate an Event Camera with DV](https://docs.inivation.com/software/dv/gui/calibrate-event-camera.html): practical mono and stereo geometric calibration for supported cameras.

[Back to Top](#toc)

****

<a name="software"></a>

# Software and tools

General-purpose tools support acquisition, event preprocessing, and reconstruction. Preserve timestamp units, sensor settings, and trigger alignment when converting recordings. Domain-specific code is linked next to the corresponding paper when available.

## SDKs and camera drivers

- [OpenEB](https://github.com/prophesee-ai/openeb): open-source modules associated with the [Metavision SDK](https://docs.prophesee.ai/stable/installation/index.html).
- [dv-processing](https://docs.inivation.com/software/dv-processing.html): C++ and Python library for recording, filtering, and accumulating events. See [trigger and clock synchronization](https://docs.inivation.com/hardware/hardware-advanced-usage/external-camera-sync.html) for supported devices.
- [libcaer](https://gitlab.com/inivation/dv/libcaer): legacy C library for accessing and streaming data from compatible event sensors.
- [jAER](http://jaerproject.org/): Java Address-Event Representation project for event processing.

## File I/O and conversion

- [AEDAT Tools](https://github.com/simbamford/AedatTools/): MATLAB and Python tools for working with AEDAT files.
- [Loris](https://github.com/neuromorphic-paris/loris): Python package for reading neuromorphic camera files.
- [expelliarmus](https://github.com/fabhertz95/expelliarmus): Python library for decoding Prophesee DAT, EVT2, and EVT3 event files into NumPy arrays.

## Streaming and real-time pipelines

- [AEStream](https://github.com/norse/aestream/): streaming tools for address-event representations from iniVation and Prophesee cameras.
- [Faery](https://aestream.github.io/faery/): event-stream file conversion, inspection, visualization, and streaming utilities.

## Dataset and machine-learning utilities

- [Tonic](https://github.com/neuromorphs/tonic): event dataset and transformation library.
- [Event Camera Utility Library](https://timostoff.github.io/ecul): PyTorch-oriented utilities for event-camera data loading, representations, and augmentation.

[Back to Top](#toc)

****

<a name="datasets"></a>

# Datasets

This section highlights public datasets that are closely related to CNI. General event-vision datasets are useful background resources, but priority is given here to datasets tied to optical measurement, physical reconstruction, microscopy, structured light, flow visualization, and polarization imaging.

## Structured light and depth

- [ESL: Event-based Structured Light dataset](http://rpg.ifi.uzh.ch/esl.html): event-camera structured-light data for depth and 3D reconstruction.

## Schlieren and flow

- [Event-based Background-Oriented Schlieren dataset](https://doi.org/10.14279/depositonce-19492): event-camera data for Schlieren-style flow visualization and refractive-index-gradient measurement. [Code](https://github.com/tub-rip/event_based_bos)

## Microscopy

- [Neuromorphic Localisation Microscopy example data](https://github.com/neuromorphicmicroscopy/Neuromorphic-Localisation-Microscopy): event-camera microscopy data and analysis code for nanoscale localization microscopy.
- [Dual-channel event microscopy dataset](https://zenodo.org/records/18863736): author-deposited companion data for dual-channel fluorescence imaging with extended-depth-of-field optics.

## Polarization imaging

- [Events-to-Polarization Dataset](https://github.com/SensorsINI/e2p): PDAVIS event data and code for polarization reconstruction.
- [ESfP: Event-based Shape from Polarization dataset](https://rpg.ifi.uzh.ch/esfp.html): event-camera polarization data for surface-normal and shape reconstruction.

[Back to Top](#toc)

****

<a name="simulators"></a>

# Simulators and synthetic data generators

Simulators support optical forward-model tests and ablations. Record the input sampling, threshold model, sensor non-idealities, and optical encoding used. Report simulated, frame-derived, and native sensor events separately when comparing methods.

- [ESIM: an Open Event Camera Simulator](https://github.com/uzh-rpg/rpg_esim): event-camera simulator for generating asynchronous events from rendered image streams.
- [The Event-Camera Dataset and Simulator](https://rpg.ifi.uzh.ch/davis_data.html): University of Zurich event-camera data and simulator resources for event-based vision.
- [rpg_vid2e](https://github.com/uzh-rpg/rpg_vid2e): tool for converting video datasets into synthetic event-camera datasets.
- [v2e](https://github.com/SensorsINI/v2e): video-to-events simulator with configurable contrast thresholds, photoreceptor bandwidth, and noise.
- [DVS-Voltmeter](https://github.com/Lynn0306/DVS-Voltmeter): stochastic process-based event simulator for modeling dynamic vision sensor behavior.

[Back to Top](#toc)

****

<a name="papers"></a>

# Research papers

The three inference routes describe the information used by an estimator: **P** pools regional event counts, rates, or polarity statistics; **S** uses spatial maps, time surfaces, or event tensors; **T** uses individual timestamps, intervals, or trajectories directly. **T→S** indicates timing-based preprocessing followed by spatial reconstruction, and **S/T** indicates coupled processing. **I** denotes an auxiliary intensity measurement required at inference; **R** denotes frame data used for training or validation. Labels apply to individual branches. Papers with several branches are listed once, under the most relevant topic.

<a name="foundations-papers"></a>

## Foundations and sensor models

- P. Lichtsteiner, C. Posch, and T. Delbruck, [A 128 x 128 120 dB 15 microsecond latency asynchronous temporal contrast vision sensor](https://doi.org/10.1109/JSSC.2007.914337), IEEE Journal of Solid-State Circuits, 2008.
- C. Posch, D. Matolin, and R. Wohlgenannt, [A QVGA 143 dB dynamic range frame-free PWM image sensor with lossless pixel-level video compression and time-domain CDS](https://doi.org/10.1109/JSSC.2010.2085952), IEEE Journal of Solid-State Circuits, 2011.
- C. Brandli et al., [A 240 x 180 130 dB 3 microsecond latency global shutter spatiotemporal vision sensor](https://doi.org/10.1109/JSSC.2014.2342715), IEEE Journal of Solid-State Circuits, 2014.
- X. Lagorce et al., [HOTS: A hierarchy of event-based time-surfaces for pattern recognition](https://doi.org/10.1109/TPAMI.2016.2574707), IEEE Transactions on Pattern Analysis and Machine Intelligence, 2017.
- S. Chen and M. Guo, [Live demonstration: CeleX-V: A 1M pixel multi-mode event-based sensor](https://doi.org/10.1109/CVPRW.2019.00214), CVPR Workshops, 2019.
- T. Huang et al., [1000x faster camera and machine vision with ordinary devices](https://doi.org/10.1016/j.eng.2022.01.012), Engineering, 2023.
- G. Haessig et al., [PDAVIS: Bio-inspired polarization event camera](https://doi.org/10.1109/CVPRW59228.2023.00412), CVPR Workshops, 2023. Four analyzer orientations support event filtering, intensity fusion, and spatial reconstruction of linear polarization.

[Back to Top](#toc)

<a name="paradigm-papers"></a>

## Computational neuromorphic imaging paradigm

- S. Zhu et al., [Computational neuromorphic imaging: principles and applications](https://doi.org/10.1117/12.3012192), Computational Optical Imaging and Artificial Intelligence in Biomedical Sciences, 2024.
- N. Kruger et al., [Optical linear systems framework for event sensing and computational neuromorphic imaging](https://doi.org/10.3389/fnins.2026.1831543), Frontiers in Neuroscience, 2026.

[Back to Top](#toc)

<a name="inverse-papers"></a>

## Physical models and inverse problems

Threshold-crossing models account for each pixel's stored reference and its update after a crossing. Derivative approximations depend on the signal, timing, and sensor response. For intensity recovery, calibrated modulation, auxiliary intensity, or sensor-response information can constrain the unknown baseline.

- A. Z. Zhu et al., [Unsupervised event-based learning of optical flow, depth, and egomotion](https://doi.org/10.1109/CVPR.2019.00108), CVPR, 2019.
- C. Scheerlinck et al., [Fast image reconstruction with an event camera](https://doi.org/10.1109/WACV45572.2020.9093366), WACV, 2020.
- H. Rebecq et al., [High speed and high dynamic range video with an event camera](https://doi.org/10.1109/TPAMI.2019.2963386), IEEE Transactions on Pattern Analysis and Machine Intelligence, 2021.
- P. Zhang et al., [Neuromorphic imaging with density-based spatiotemporal denoising](https://doi.org/10.1109/TCI.2023.3281202), IEEE TCI, 2023.
- P. Zhang et al., [Neuromorphic imaging with joint image deblurring and event denoising](https://doi.org/10.1109/TIP.2024.3374074), IEEE TIP, 2024.
- P. Zhang, C. Wang, and E. Y. Lam, [Neuromorphic imaging and classification with graph learning](https://doi.org/10.1016/j.neucom.2023.127010), Neurocomputing, 2024.
- P. Zhang et al., [Neuromorphic imaging with super-resolution](https://doi.org/10.1109/TCSVT.2024.3482436), IEEE TCSVT, 2025.

[Back to Top](#toc)

<a name="count-papers"></a>

## Pooled event-count observables

Regional statistics act as scalar readouts for tasks such as focal-plane localization and resonance-frequency estimation.
<a name="count-autofocus-papers"></a>

### Autofocus

- S. Lin et al., [Autofocus for event cameras](https://doi.org/10.1109/CVPR52688.2022.01586), CVPR, 2022.
- Z. Ge et al., [Millisecond autofocusing microscopy using neuromorphic event sensing](https://doi.org/10.1016/j.optlaseng.2022.107247), Optics and Lasers in Engineering, 2023.
- Y. Bao et al., [Improving fast auto-focus with event polarity](https://doi.org/10.1364/OE.489717), Optics Express, 2023.
- X. Qu et al., [A robust autofocusing method for microscopic imaging based on an event camera](https://doi.org/10.1016/j.optlaseng.2024.108025), Optics and Lasers in Engineering, 2024.

<a name="count-quantum-papers"></a>

### Quantum sensing

- Z. Du et al., [Widefield diamond quantum sensing with neuromorphic vision sensors](https://doi.org/10.1002/advs.202304355), Advanced Science, 2024.
- C. Wang et al., [Intelligent quantum sensing with computational neuromorphic imaging](https://opg.optica.org/abstract.cfm?URI=COSI-2024-CM2B.1), Optica Imaging Congress, 2024.

<a name="count-noise-papers"></a>

### Noise-enabled imaging

- S. Zhu et al., [Harnessing noise for materials differentiation in computational neuromorphic imaging](https://doi.org/10.1109/OGC62429.2024.10738780), Optoelectronics Global Conference, 2024. The material-classification branch uses regional event rates under fluctuating illumination (P).

For image recovery from per-pixel count maps, see Noise2Image under [spatial representations](#accumulation-papers).

[Back to Top](#toc)

<a name="accumulation-papers"></a>

## Spatially resolved event representations

Spatial maps and tensors retain pixel layout and can retain timing information. Representative examples of count-map inversion and linear-polarization reconstruction:

- H. Mei et al., [Deep polarization reconstruction with PDAVIS events](https://doi.org/10.1109/CVPR52729.2023.02121), CVPR, 2023. Event voxels support recurrent estimation of intensity, angle, and degree of linear polarization, S (R). [Code](https://github.com/SensorsINI/e2p)
- M. Muglikar, L. Bauersfeld, D. P. Moeys, and D. Scaramuzza, [Event-based shape from polarization](https://doi.org/10.1109/CVPR52729.2023.00155), CVPR, 2023. Analyzer-angle calibration and spatial inference recover surface normals; the learning branch takes cumulative event voxels, S (R). [Project, code, and dataset](https://rpg.ifi.uzh.ch/esfp.html)
- R. Cao et al., [Noise2Image: noise-enabled static scene recovery for event cameras](https://doi.org/10.1364/OPTICA.538916), Optica, 2025. Spatial ON/OFF count maps support static-image reconstruction (S).

<a name="accumulation-speckle-papers"></a>

### Laser speckle analysis

- Z. Ge, T. Zeng, and E. Y. Lam, [Lensless sensing using the event sensor](https://doi.org/10.1364/ISA.2021.ITu6B.5), OSA Imaging and Applied Optics Congress, 2021.
- Z. Ge et al., [Dynamic laser speckle analysis using the event sensor](https://doi.org/10.1364/AO.412601), Applied Optics, 2021.
- Z. Ge et al., [Event-based laser speckle correlation for micro motion estimation](https://doi.org/10.1364/OL.430419), Optics Letters, 2021.
- Z. Ge et al., [Lens-free motion analysis via neuromorphic laser speckle imaging](https://doi.org/10.1364/OE.444948), Optics Express, 2022.
- S. Zhu et al., [Efficient non-line-of-sight tracking with computational neuromorphic imaging](https://doi.org/10.1364/OL.530066), Optics Letters, 2024.
- S. Zhu et al., [Neuromorphic encryption: combining speckle correlography and event data for enhanced security](https://doi.org/10.1117/1.APN.3.5.056002), Advanced Photonics Nexus, 2024. Accumulated speckle events and autocorrelation support object-image recovery (S).
- Y. Cao, S. Zhu, and E. Y. Lam, [Neuromorphic dynamic speckle pattern synthesis for imaging through scattering media](https://doi.org/10.1117/12.3073637), Advanced Optical Imaging Technologies VIII, 2025.
- Z. Gao et al., [Quantitative laser speckle blood flow imaging using event cameras](https://doi.org/10.1007/s11431-025-3143-8), Science China Technological Sciences, 2026. Spatial count maps visualize flow; quantitative velocity estimation uses gray-level correlations.
- I. Lihacova et al., [Event-based laser speckle imaging for real-time monitoring of fungal activity under chemical stress](https://doi.org/10.1364/BOE.590363), Biomedical Optics Express, 2026. Pooled regional rates estimate fungal activity (P); spatial count maps support region selection and visualization.

<a name="accumulation-smlm-papers"></a>

### Single-molecule localization microscopy

- D. Mahecic et al., [Event-driven acquisition for content-enriched microscopy](https://doi.org/10.1038/s41592-022-01589-x), Nature Methods, 2022. Related content-triggered frame acquisition.
- R. Mangalwedhekar et al., [Achieving nanoscale precision using neuromorphic localization microscopy](https://doi.org/10.1038/s41565-022-01291-1), Nature Nanotechnology, 2023.
- C. Cabriel et al., [Event-based vision sensor for fast and dense single-molecule localization microscopy](https://doi.org/10.1038/s41566-023-01308-8), Nature Photonics, 2023.
- J. Basumatary et al., [Event-based single molecule localization microscopy for high spatio-temporal super-resolution imaging](https://doi.org/10.1101/2023.12.30.573392), bioRxiv, 2024.

<a name="accumulation-lfm-papers"></a>

### Light-field imaging, microscopy, and refocusing

- H. Lou, M. Teng, Y. Yang, and B. Shi, [All-in-focus imaging from event focal stack](https://openaccess.thecvf.com/content/CVPR2023/html/Lou_All-in-Focus_Imaging_From_Event_Focal_Stack_CVPR_2023_paper.html), CVPR, 2023.
- R. Guo et al., [EventLFM: Event camera integrated Fourier light field microscopy for ultrafast 3D imaging](https://doi.org/10.1038/s41377-024-01502-5), Light: Science & Applications, 2024. Time surfaces support volumetric reconstruction, including 3D tracking of GFP-labeled neurons in freely moving C. elegans (S).
- S. Habuchi et al., [Time-efficient light-field acquisition using coded aperture and events](https://doi.org/10.1109/CVPR52733.2024.02354), CVPR, 2024. One integrated intensity frame and event stacks from aperture-code transitions jointly constrain the light field (S+I). [Project](https://www.fujii.nuee.nagoya-u.ac.jp/Research/EventLF/)
- Z. Qu et al., [Event Fields: Capturing light fields at high speed, resolution, and dynamic range](https://doi.org/10.1109/CVPR52734.2025.02506), CVPR, 2025. Spatial multiplexing supports frame-event refocusing (S+I); calibrated angular scanning supports event-to-image reconstruction and refocusing (T→S).
- T. Tsuchida et al., [Coded-E2LF: Coded aperture light field imaging from events](https://openaccess.thecvf.com/content/CVPR2026/papers/Tsuchida_Coded-E2LF_Coded_Aperture_Light_Field_Imaging_from_Events_CVPR_2026_paper.pdf), CVPR, 2026. RecNet reconstructs the multiview light field from event images accumulated between aperture codes (S). [Project](https://www.fujii.nuee.nagoya-u.ac.jp/Research/EventLF/)
- M. Teng et al., [Coded event focal stack for continuous refocusing in dynamic scene](https://doi.org/10.1109/TPAMI.2026.3664082), IEEE TPAMI, 2026. Focus sweeps, event representations, and two boundary intensity frames support post-capture refocusing (S+I).
- Y.-H. Huang et al., [High-speed imaging through turbulence with event-based light fields](https://doi.org/10.1007/978-3-032-37718-0_36), ECCV, 2026. Multiview event voxels support image restoration through turbulence, S (R).

<a name="accumulation-biomicroscopy-papers"></a>

### Ultrafast biological microscopy

- I. Tsilikas et al., [Photonic neuromorphic accelerators for event-based imaging flow cytometry](https://doi.org/10.1038/s41598-024-75667-9), Scientific Reports, 2024.
- W. He et al., [Neuromorphic-enabled video-activated cell sorting](https://doi.org/10.1038/s41467-024-55094-0), Nature Communications, 2024.
- E. Dotan et al., [Rare cell classification using label-free imaging flow cytometry via motion-sensitive-triggered interferometry](https://doi.org/10.1039/D5LC00634A), Lab on a Chip, 2025. Event-based screening triggers interferogram acquisition.
- G. Moustakas et al., [Neuromorphic imaging flow cytometry combined with adaptive recurrent spiking neural networks](https://doi.org/10.1364/OE.564050), Optics Express, 2025.
- R. Guo et al., [Dual-channel event microscopy for ultrafast biological imaging](https://doi.org/10.1073/pnas.2531386123), Proceedings of the National Academy of Sciences, 2026. Time-multiplexed excitation and extended-depth-of-field optics yield channel-specific event images (S). [Dataset](https://zenodo.org/records/18863736)
- J. Yoon et al., [Event-based optical imaging and reconstruction of in vivo neuronal and vascular dynamics](https://doi.org/10.1186/s43074-026-00240-8), PhotoniX, 2026.
- Q. Zhou et al., [Event2Flow: Scalable imaging of peripheral and cerebral hemodynamics with event-based vision sensors](https://doi.org/10.64898/2026.02.17.706291), bioRxiv preprint, 2026.

For fluorescence intensity estimated from individual event intervals, see [inter-event interval microscopy](#raw-spectral-papers).

<a name="accumulation-surface-papers"></a>

### Structured light and surface metrology

- C. Brandli et al., [Adaptive pulsed laser line extraction for terrain reconstruction using a dynamic vision sensor](https://doi.org/10.3389/fnins.2013.00275), Frontiers in Neuroscience, 2014.
- N. Matsuda, O. Cossairt, and M. Gupta, [MC3D: Motion contrast 3D scanning](https://doi.org/10.1109/ICCPHOT.2015.7168370), ICCP, 2015. [Project](http://compphotolab.northwestern.edu/project/mc3d-motion-contrast-3d-laser-scanner/)
- X. Huang, Y. Zhang, and Z. Xiong, [High-speed structured light based 3D scanning using an event camera](https://doi.org/10.1364/OE.437944), Optics Express, 2021.
- M. Muglikar, G. Gallego, and D. Scaramuzza, [ESL: Event-based structured light](https://doi.org/10.1109/3DV53792.2021.00124), 3DV, 2021. [Project and dataset](http://rpg.ifi.uzh.ch/esl.html), [Code](https://github.com/uzh-rpg/ESL)
- M. Muglikar, D. P. Moeys, and D. Scaramuzza, [Event guided depth sensing](https://doi.org/10.1109/3DV53792.2021.00048), 3DV, 2021.
- H. Wang et al., [Enhancing event-based structured light imaging with a single frame](https://doi.org/10.1109/MFI55806.2022.9913845), MFI, 2022.
- Y. Li et al., [Robust 3D measurement based on neuromorphic event-driven Fourier transform profilometry](https://doi.org/10.2139/ssrn.4204360), SSRN preprint, 2022.
- J. Fu et al., [Fast 3D reconstruction via event-based structured light with spatio-temporal coding](https://doi.org/10.1364/OE.507688), Optics Express, 2023. Coupled spatial and temporal processing (S/T).
- W. Morgenstern et al., [X-maps: Direct depth lookup for event-based structured light systems](https://openaccess.thecvf.com/content/CVPR2023W/EventVision/papers/Morgenstern_X-Maps_Direct_Depth_Lookup_for_Event-Based_Structured_Light_Systems_CVPRW_2023_paper.pdf), CVPR Workshops, 2023. [Project and code](https://fraunhoferhhi.github.io/X-maps/)
- X. Lu et al., [SGE: structured light system based on Gray code with an event camera](https://doi.org/10.1364/OE.538396), Optics Express, 2024.
- Y. Li et al., [Event-driven fringe projection structured light 3-D reconstruction based on time-frequency analysis](https://doi.org/10.1109/JSEN.2024.3349432), IEEE Sensors Journal, 2024. Timing-based processing precedes spatial reconstruction (T→S).
- Z. Cao et al., [Event-based structured light 3D reconstruction driven by spiking neural networks](https://doi.org/10.1016/j.optlastec.2025.113682), Optics & Laser Technology, 2025.
- J. Fu et al., [Boosting event-based structured light via cyclic spatial coding](https://doi.org/10.1364/OL.575121), Optics Letters, 2025.

<a name="accumulation-flow-papers"></a>

### Flow, Schlieren, and velocimetry

- J. Howell et al., [High-speed particle detection and tracking in microfluidic devices using event-based sensing](https://doi.org/10.1039/D0LC00556H), Lab on a Chip, 2020.
- C. E. Willert and J. Klinner, [Event-based imaging velocimetry: an assessment of event-based cameras for the measurement of fluid flows](https://doi.org/10.1007/s00348-022-03441-6), Experiments in Fluids, 2022.
- Y. Ren et al., [Event-based imaging of levitated microparticles](https://doi.org/10.1063/5.0106111), Applied Physics Letters, 2022.
- S. Shiba, F. Hamann, Y. Aoki, and G. Gallego, [Event-based background-oriented Schlieren](https://doi.org/10.1109/TPAMI.2023.3328188), IEEE Transactions on Pattern Analysis and Machine Intelligence, 2023. [Project and code](https://github.com/tub-rip/event_based_bos)
- C. E. Willert, [Event-based imaging velocimetry using pulsed illumination](https://doi.org/10.1007/s00348-023-03641-8), Experiments in Fluids, 2023.
- L. Maya et al., [An evaluation of event-based cameras for particle image velocimetry](https://doi.org/10.1007/s00348-025-04127-5), Experiments in Fluids, 2025.
- C. Willert, [Event-based particle image velocimetry for high-speed flows](https://doi.org/10.1088/1361-6501/ade27a), Measurement Science and Technology, 2025.

<a name="accumulation-holography-papers"></a>

### Neuromorphic holography

- Z. Ge et al., [Event-driven neuromorphic holography for dynamic particle imaging](https://doi.org/10.1364/OL.548088), Optics Letters, 2025.
- C. Wang et al., [Motion-resolved event-based holography](https://doi.org/10.1117/12.3078671), Advanced Optical Imaging Technologies VIII, 2025.
- C. Wang et al., [Differentiable event-based holography](https://doi.org/10.1364/DH.2025.DTu2C.3), Optica Imaging Congress, 2025.
- D. Huang et al., [Event-guided microfluidic hologram deblurring via spatial-frequency learning](https://doi.org/10.1364/OE.581633), Optics Express, 2025.
- I. Uchiyama et al., [Events meet phase-shifting digital holography: practical acquisition, theory, and algorithms](https://doi.org/10.1364/OE.584341), Optics Express, 2026.
- C. Wang et al., [Neuromorphic high-throughput imaging via transport-induced differential sensing](https://doi.org/10.21203/rs.3.rs-9045382/v1), Research Square preprint, version 1, 2026. A low-rate intensity anchor complements event-derived gradients in fixed-motion (S+I) and joint timing-dependent (T+I) reconstruction.

[Back to Top](#toc)

<a name="raw-event-papers"></a>

## Event-timing inference

Individual event times, intervals, or trajectories can directly constrain the optical estimate. The topical lists below also link related spatial and hybrid methods; branch labels identify the input used for each estimate.

<a name="raw-wli-papers"></a>

### White-light interferometry

- C. Schober et al., [Event based coherence scanning interferometry](https://doi.org/10.1364/OL.437489), Optics Letters, 2021.

<a name="raw-wavefront-papers"></a>

### Wavefront sensing

- F. Kong et al., [Shack-Hartmann wavefront sensing using spatial-temporal data from an event-based image sensor](https://doi.org/10.1364/OE.409682), Optics Express, 2020.
- C. Wang et al., [Tracking the Shack-Hartmann spots using neuromorphic motion compensation](https://doi.org/10.1364/COSI.2023.CTu2B.5), Optica Imaging Congress, 2023.
- M. Grose, J. D. Schmidt, and K. Hirakawa, [Convolutional neural network for improved event-based Shack-Hartmann wavefront reconstruction](https://doi.org/10.1364/AO.520652), Applied Optics, 2024. EBWFNet estimates centroids from time-ordered recent-event tensors and pixel-coordinate maps, S (R).
- C. Wang et al., [Angle-based neuromorphic wave normal sensing](https://doi.org/10.1002/lpor.202400647), Laser & Photonics Reviews, 2025. NeuroSH estimates wave normals through timestamp-dependent event warping and contrast maximization (T).
- M. Grose and K. Hirakawa, [Highly accurate centroid tracking for real-time event-based Shack-Hartmann wavefront sensing](https://doi.org/10.1364/AO.599577), Applied Optics, 2026. SHEBRNN updates the centroid estimate from individual subaperture events, T (R).

<a name="raw-spectral-papers"></a>

### Polarization, spectral, and photometric imaging

Known illumination, wavelength, or analyzer sequences can encode radiance, spectral response, or polarization into event timing. See also [spatial polarization reconstruction](#accumulation-papers).

- T. Takatani et al., [Event-based bispectral photometry using temporally modulated illumination](https://openaccess.thecvf.com/content/CVPR2021/papers/Takatani_Event-Based_Bispectral_Photometry_Using_Temporally_Modulated_Illumination_CVPR_2021_paper.pdf), CVPR, 2021. [Project](https://cigl.iit.tsukuba.ac.jp/portfolio/event-based-bispectral-photometry)
- J. Han et al., [High-fidelity event-radiance recovery via transient event frequency](https://doi.org/10.1109/CVPR52729.2023.01975), CVPR, 2023. Calibrated event intervals during illumination onset estimate relative radiance (T).
- Y. Wu et al., [Event-based asynchronous HDR imaging by temporal incident light modulation](https://doi.org/10.1364/OE.520808), Optics Express, 2024. Mixing modulated scene and reference light encodes irradiance into event timing (T).
- R. G. Baird, A. Majumder, and R. Menon, [Dynamic spectral fluorescence microscopy via event-based and CMOS image-sensor fusion](https://doi.org/10.1364/OE.545667), Optics Express, 2025. Event timing localizes moving fluorescent objects; CMOS diffractograms support spectral classification (S/T+I).
- B. Yu et al., [Active hyperspectral imaging using an event camera](https://doi.org/10.1109/CVPR52734.2025.00095), CVPR, 2025. Event times constrain the spectrum through a calibrated wavelength sweep; constant reference light constrains the scale (T).
- R. Maeda, Y. Moon, and S.-H. Baek, [Event Ellipsometer: Event-based Mueller-matrix video imaging](https://doi.org/10.1109/CVPR52734.2025.02031), CVPR, 2025. Polarity and inter-event intervals under rotating retarders constrain a normalized Mueller matrix (T).
- C. Su et al., [Inter-event interval microscopy for event cameras](https://doi.org/10.1364/PRJ.562782), Photonics Research, 2025. Interval-to-intensity reconstruction under pulsed fluorescence excitation (T).
- R. Chen et al., [Self-calibrated neuromorphic hyperspectral derivative imaging](https://doi.org/10.1364/OPTICA.585766), Optica, 2026. OpenHI uses scan compensation and wavelength-mapped event slices to recover spectral derivatives (T→S).
- C. Bai et al., [AE2VID: Event-based video reconstruction via aperture modulation](https://openaccess.thecvf.com/content/CVPR2026/html/Bai_AE2VID_Event-based_Video_Reconstruction_via_Aperture_Modulation_CVPR_2026_paper.html), CVPR, 2026. First-event timing initializes intensity before event-assisted spatial reconstruction (T→S). [Code](https://github.com/a1henu/AE2VID)
- Y. Bao et al., [Asynchronous temporal mapping for high-dynamic-range video and hardware-level privacy with event cameras](https://doi.org/10.1038/s44172-026-00687-4), Communications Engineering, 2026. Staggered optical modulation provides first-event delays for radiometric initialization (T→S).
- J. M. Teixeira et al., [High-speed widefield hyperspectral imaging](https://arxiv.org/abs/2611.26097), arXiv preprint, 2026. Position-binned interferometric events support Fourier reconstruction of normalized spectral profiles (T→S).

<a name="raw-surface-papers"></a>

### Surface profile and defect inspection

- A. R. Mangalore, C. S. Seelamantula, and C. S. Thakur, [Neuromorphic fringe projection profilometry](https://doi.org/10.1109/LSP.2020.3016251), IEEE Signal Processing Letters, 2020. Relative event timing constrains fringe phase and depth (T). [Code](https://github.com/ashishrao7/NFPP)
- S. Zhu et al., [Ultrafast dynamic defect inspection with computational neuromorphic imaging](https://doi.org/10.1002/advs.202510338), Advanced Science, 2025.
- A. Dashpute et al., [Accurate and fast event-based shape measurement of mixed reflectance scenes](https://doi.org/10.1038/s41467-026-72254-6), Nature Communications, 2026.

<a name="raw-highdim-papers"></a>

### Higher-dimensional event imaging

- R. Ilani and A. Stern, [4D event imaging with a single neuromorphic camera](https://doi.org/10.1117/1.APN.5.1.016001), Advanced Photonics Nexus, 2026. Optically multiplexed stereo event streams support demultiplexing and triangulation (T).
- G. Biton and A. Stern, [DOE-based spatial encoding for stereo event imaging using a single static event camera](https://doi.org/10.1364/3D.2026.DF3E.4), Optica ImageSense Congress, 2026. Simulated stereo-view encoding and event demultiplexing.

For light-field reconstruction from coded event images, see [light-field imaging and refocusing](#accumulation-lfm-papers).

[Back to Top](#toc)

<a name="future-papers"></a>

## Hardware, multimodal sensing, and future directions

High-speed frames, compressive cameras, and photon-counting arrays occupy different operating regimes. Compare acquisition duration, throughput, reconstruction time, and measurement fidelity separately, with matched illumination and sampling when possible.

- L. Gao et al., [Single-shot compressed ultrafast photography at one hundred billion frames per second](https://doi.org/10.1038/nature14005), Nature, 2014. Complementary single-shot transient imaging.
- S. Afshar et al., [Event-based processing of single photon avalanche diode sensors](https://doi.org/10.1109/JSEN.2020.2979761), IEEE Sensors Journal, 2020.
- K. Morimoto et al., [Megapixel time-gated SPAD image sensor for 2D and 3D imaging applications](https://doi.org/10.1364/OPTICA.386574), Optica, 2020. Complementary time-gated photon-counting architecture.
- M. Jaklin et al., [HDR 4T-APS pixel for event generation by frame differencing](https://doi.org/10.1109/MWSCAS47672.2021.9531723), MWSCAS, 2021.
- V. Vidyapin et al., [Characterisation of a single photon event camera for quantum imaging](https://doi.org/10.1038/s41598-023-27842-7), Scientific Reports, 2023. Detector characterization for photon-limited measurements.
- D. Yao et al., [Bayesian neuromorphic imaging for single-photon LiDAR](https://doi.org/10.1364/OE.525058), Optics Express, 2024.
- S. Esfahani, M. Cotrufo, and A. Alu, [Tailoring space-time nonlocality for event-based image processing metasurfaces](https://doi.org/10.1103/PhysRevLett.133.063801), Physical Review Letters, 2024.
- B. Zhang, J. Suo, and Q. Dai, [Event-enhanced snapshot compressive videography at 10K FPS](https://doi.org/10.1109/TPAMI.2024.3496788), IEEE TPAMI, 2025. Combines coded intensity exposures and event timing.
- Y. Yokoyama et al., [Compressive event camera](https://doi.org/10.1364/OE.580891), Optics Express, 2025. Numerical study of point-spread-function encoding and inversion with event and no-event constraints.
- X. Zhu et al., [Event camera system based on a liquid crystal microlens array for high dynamic range imaging in static scenes](https://doi.org/10.1364/OE.593238), Optics Express, 2026. Optical modulation and frame-derived events from successive intensity frames.

[Back to Top](#toc)

****

<a name="review"></a>

# Review / Tutorial papers

## Event cameras and neuromorphic vision

- D. Kong and Z. Fang, Review of event-based vision sensors and their applications, Information and Control, 2021.
- G. Gallego et al., [Event-based vision: A survey](https://doi.org/10.1109/TPAMI.2020.3008413), IEEE Transactions on Pattern Analysis and Machine Intelligence, 2022.
- D. Cazzato and F. Bono, [An application-driven survey on event-based neuromorphic computer vision](https://doi.org/10.3390/info15080472), Information, 2024.
- H. AliAkbarpour et al., [Emerging trends and applications of neuromorphic dynamic vision sensors: A survey](https://doi.org/10.1109/SR.2024.3513952), IEEE Sensors Reviews, 2024.
- X. Zheng et al., Deep learning for event-based vision: A comprehensive survey and benchmarks, arXiv:2302.08890v3, 2024.
- B. Chakravarthi et al., [Recent event camera innovations: A survey](https://doi.org/10.1007/978-3-031-92460-6_21), ECCV Workshops, 2025.

## Application-adjacent reviews

- J. Park et al., [Review of bio-optical imaging systems with a high space-bandwidth product](https://doi.org/10.1117/1.AP.3.4.044001), Advanced Photonics, 2021.
- X. Yuan, D. J. Brady, and A. K. Katsaggelos, [Snapshot compressive imaging: Theory, algorithms, and applications](https://doi.org/10.1109/MSP.2020.3023869), IEEE Signal Processing Magazine, 2021.
- J. Dong et al., [Phase retrieval: From computational imaging to machine learning: A tutorial](https://doi.org/10.1109/MSP.2022.3219240), IEEE Signal Processing Magazine, 2023.
- V. Kilic et al., [Compressed sensing in photonics: tutorial](https://doi.org/10.1364/JOSAB.469865), Journal of the Optical Society of America B, 2023.
- J. Huang et al., [Computational flow visualization to reveal hidden properties of complex flow with optical and computational methods](https://doi.org/10.1016/j.xcrp.2024.102282), Cell Reports Physical Science, 2024.
- W. Tang et al., [Review of bio-inspired image sensors for efficient machine vision](https://doi.org/10.1117/1.AP.6.2.024001), Advanced Photonics, 2024.
- Z. Wang et al., [Computational optical imaging: on the convergence of physical and digital layers](https://doi.org/10.1364/OPTICA.544943), Optica, 2025.

[Back to Top](#toc)

****

<a name="books"></a>

# Books

- S.-C. Liu, T. Delbruck, G. Indiveri, A. Whatley, and R. Douglas, [Event-Based Neuromorphic Systems](https://www.wiley-vch.de/en/areas-interest/engineering/event-based-neuromorphic-systems-978-0-470-01849-1), Wiley, 2015.
- D. J. Brady, [Computational Optical Imaging](https://doi.org/10.1117/3.100351), SPIE, 2025. Background on optical measurement design and computational reconstruction. See Chapter 11 (Design Examples), which includes a section on event capture.

[Back to Top](#toc)

****

<a name="thesis"></a>

# Dissertations and thesis

These dissertations provide background on sensor design, event representations, and optical reconstruction. The studies on laser speckle, autofocusing, and motion calibration offer additional context for the corresponding application sections above.

- M. Mahowald, VLSI analogs of neuronal visual processing: a synthesis of form and function, Ph.D. thesis, California Institute of Technology, 1992.
- P. Lichtsteiner, [An AER temporal contrast vision sensor](https://www.research-collection.ethz.ch/handle/20.500.11850/149539), doctoral thesis, ETH Zurich, 2006.
- C. P. Brandli, [Event-Based Machine Vision](https://www.research-collection.ethz.ch/bitstreams/15b3c34e-bb2e-4e3f-b804-3353fb835fad/download), doctoral thesis, ETH Zurich, 2015.
- H. Rebecq, [Event Cameras: From SLAM to High Speed Video](https://rpg.ifi.uzh.ch/docs/PhD19_Rebecq.pdf), Ph.D. thesis, University of Zurich, 2019.
- C. Scheerlinck, [How to See with an Event Camera](https://openresearch-repository.anu.edu.au/items/7e2d4237-5e41-4f22-8b7f-171c1b07a4a4), Ph.D. thesis, Australian National University, 2021.
- L. Cordone, [Performance des reseaux de neurones a spikes sur des donnees evenementielles pour des applications automobiles embarquees](https://theses.hal.science/tel-04026653v1), Ph.D. thesis, Universite Cote d'Azur, 2022.
- Z. Ge, [Neuromorphic event sensing for laser speckle imaging and autofocusing microscopy](https://hub.hku.hk/handle/10722/318404), Ph.D. thesis, The University of Hong Kong, 2022.
- R. Cao, [Unknown Motion Calibration and Dynamic Imaging Reconstruction](https://escholarship.org/content/qt2xt6f11b/qt2xt6f11b_noSplash_06a2511dd7ab320755889fd55500602b.pdf), Ph.D. dissertation, University of California, Berkeley and University of California, San Francisco, 2024.
- P. Zhang, [Synergy of dynamic perception and static vision in neuromorphic imaging](https://hub.hku.hk/handle/10722/355614), Ph.D. thesis, The University of Hong Kong, 2025.

[Back to Top](#toc)
