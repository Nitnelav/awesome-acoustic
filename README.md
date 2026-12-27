[![Awesome Acoustics](images/logo_1280x640.png)](https://nitnelav.github.io/awesome-acoustic/)

A list of awesome open-source Acoustic packages and resources.

Read the detailed scope of this list in [SCOPE.md](SCOPE.md).

> [!IMPORTANT]
> Contributions are more than welcome
- [Databases](#databases)
- [General Tools](#general-tools)
- [Signal Processing](#signal-processing)
- [Room Acoustics](#room-acoustics)
- [Environment](#environment)
- [FEM, Materials, Vibrations](#fem-materials-vibrations)
- [Soundscape](#soundscape)
- [Bioacoustics](#bioacoustics)
- [Music](#music)
- [Health, Ultrasound](#health-ultrasound)
- [Education](#education)
- [AeroAcoustics](#aeroacoustics)
- [AI, Machine Learning](#ai-machine-learning)
- [Books](#books)
- [Hardware](#hardware)
- [Seismology](#seismology)
- [Underwater Acoustics](#underwater-acoustics)


## Databases

| Package | Description | Language |
|---------|-------------|----------|
| [RoomTreat Absorption Coefficients](https://roomtreat.com/data/absorption-coefficients/) | 60 building & acoustic materials — octave-band sound absorption coefficients + NRC, sourced, CSV, CC BY 4.0 |  |
| [Soundata](https://github.com/soundata/soundata) | Python library for downloading, loading & working with sound datasets | Python |
| [DCASE](https://github.com/DCASE-REPO/dcase_datalist) | Collection of DCASE related datasets | HTML |
| [xeno-canto](https://xeno-canto.org/) | A community-driven site for sharing and discovering bird sounds |  |
| [The International Soundscape Database](https://zenodo.org/records/10672568) | The International Soundscape Database contains the results of a series of soundscape assessment campaigns carried out across Europe and China. |  |
| [room-impulse-responses](https://github.com/RoyJames/room-impulse-responses) | A list of publicly available room impulse response datasets and scripts to download them.  | Shell |
| [BirdSet](https://github.com/DBD-research-group/BirdSet) | A benchmark dataset collection for bird sound classification | Jupyter Notebook |
| [Underwater-Acoustic-Synthetic-Dataset](https://huggingface.co/datasets/suniltyagi/underwater-acoustic-synthetic-dataset) | 12,000 synthetic 5-second clips at 16 kHz across four vessel classes and ambient ocean noise, generated from first-principle acoustic models, CC BY 4.0, DOI 10.57967/hf/11191 |  |


## General Tools

| Package | Description | Language |
|---------|-------------|----------|
| [Acoustic Toolbox](https://github.com/Universite-Gustave-Eiffel/acoustic-toolbox) | A Python library for acousticians. | Python |
| [MoSQITo](https://github.com/Eomys/MoSQITo) | MoSQITo is a unified and modular development framework of key sound quality metrics favoring reproducible science and efficient shared scripting among engineers, teachers and researchers community. | Python |
| [Pyfar](https://github.com/pyfar/pyfar) | python package for acoustics research | Python |
| [PyTTA](https://github.com/PyTTaMaster/PyTTa) | Python in Technical Acoustics and Vibration | Python |
| [friture](https://github.com/tlecomte/friture) | Real-time audio visualizations (spectrum, spectrogram, etc.) | Python |
| [AudioLens](https://github.com/SimZhou/vscode-audiolens) | Audio inspection & analysis extension for Visual Studio Code | TypeScript |
| [ITA Toolbox](https://www.ita-toolbox.org/) | An open source MATLAB toolbox for acoustics developed by the Institute of Technical Acoustics of the RWTH Aachen University | Matlab |
| [k-Wave](https://github.com/ucl-bug/k-wave) | A MATLAB toolbox for the time-domain simulation of acoustic wave fields | MATLAB |
| [k-Wave-python](https://github.com/waltsims/k-wave-python) | A Python interface to k-Wave GPU accelerated binaries | Python |
| [Mesh2HRTF](https://github.com/Any2HRTF/Mesh2HRTF) | Open software for the numerical calculation of head-related transfer functions | C++ |
| [SQAT](https://github.com/ggrecow/SQAT) | SQAT: a sound quality analysis toolbox for MATLAB. Open-source implementations of key psychoacoustic models and a sound level meter, validated against standards and published data, with ready-to-run examples. | AGS Script |
| [SpheroidalWaves.jl](https://github.com/brandynlucca/SpheroidalWaves.jl) | Arbitrary-precision prolate and oblate spheroidal wave functions. | Julia |
| [spectacoular](https://github.com/acoular/spectacoular) | Extension for in-browser GUI applications with Acoular at minimal programming effort | Python |
| [j-Wave](https://github.com/ucl-bug/jwave) | A JAX-based research framework for differentiable and parallelizable acoustic simulations, on CPU, GPUs and TPUs | Python |
| [stl2bem](https://github.com/Kwon-Junhyeong/stl2bem) | Compute microphone array transfer functions and HRTFs from closed STL meshes with rigid or impedance boundaries using the boundary element method (BEM) on a CPU or NVIDIA GPU. | Python |


## Signal Processing

| Package | Description | Language |
|---------|-------------|----------|
| [phonometry](https://github.com/jmrplens/phonometry) | Standards-conformant acoustics library for Python: measurement and metrology, building, environmental and room acoustics, psychoacoustics, electroacoustics, vibration, underwater and aircraft/rotorcraft noise. Every method is implemented from the standard and validated against reference data, with teaching-style docs (formerly PyOctaveBand). | Python |
| [Acoular](https://github.com/acoular/acoular) | Acoustic testing and source mapping software | Python |
| [SoundMap](https://github.com/nazeeh111/SoundMap) | Map sound sources from microphone-array measurements with beamforming and optional camera overlays. | Python |
| [CleanTiPy](https://github.com/Universite-Gustave-Eiffel/CleanTiPy) | An open-source implementation of CLEAN-T acoustic imaging technique | Python |
| [paderwasn](https://github.com/fgnt/paderwasn) | Paderwasn is a collection of methods for acoustic signal processing in wireless acoustic sensor networks (WASNs). | Python |
| [pyDMD](https://github.com/PyDMD/PyDMD) | Python Dynamic Mode Decomposition | Python |
| [AcouPipe](https://github.com/adku1173/acoupipe) | A library for large-scale microphone array data simulation to solve deep learning tasks | Python |
| [BRTLibrary](https://github.com/GrupoDiana/BRTLibrary) | The Binaural Rendering Toolbox (BRT) is a set of software libraries, applications, and definitions aimed as a virtual laboratory for psychoacoustic experimentation. The BRT is developed in the framework of the SONICOM project and includes the algorithms developed in the 3D Tune-In Toolkit in a new open, extensible architecture. | C++ |


## Room Acoustics

| Package | Description | Language |
|---------|-------------|----------|
| [Pyroomacoustics](https://github.com/LCAV/pyroomacoustics) | Pyroomacoustics is a package for audio signal processing for indoor applications. It was developed as a fast prototyping platform for beamforming algorithms in indoor scenarios. | Python |
| [DEISM](https://github.com/audiolabs/DEISM) | Diffraction Enhanced Image Source Method (Python) | C++ |
| [Virtual Acoustics](https://www.virtualacoustics.org/) | creates audible sound from a purely virtual situation | C++ |
| [I-Simpa](https://github.com/Universite-Gustave-Eiffel/I-Simpa) | An Open Source software for 3D sound propagation modelling | C++ |
| [auralis](https://github.com/frenchmarcel/auralis) | Hybrid auralization engine for room and outdoor acoustics. | Python |
| [edg-acoustics](https://github.com/Building-acoustics-TU-Eindhoven/edg-acoustics) | Wave-based room acoustic modeling package with the DG method | Python |
| [CHORAS](https://github.com/Building-acoustics-TU-Eindhoven/CHORAS) | The Community Hub for Open-source Room Acoustics Software (CHORAS) | Batchfile |
| [Diffusion](https://github.com/Building-acoustics-TU-Eindhoven/Diffusion) | This is a diffusion equation model for room acoustics predictions, developed in Python. | Python |
| [EAVR-v2](https://github.com/Building-acoustics-TU-Eindhoven/EAVR-v2) | The Eindhoven Acoustic Virtual Reality (EAVR) Toolkit, interactively teach students principles in the field of acoustics, by changing various aspects of the VR environment | C# |
| [Chalmers Auralization Toolbox](https://github.com/AppliedAcousticsChalmers/auralization-toolbox) | The Chalmers Auralization Toolbox | MATLAB |
| [pyrato](https://github.com/pyfar/pyrato) | Python Room Acoustics Tools | Python |
| [PyRoomStudio](https://github.com/PyRoomStudio/PyRoomStudio) | An open-source application for 3D acoustic simulation | C++ |
| [pachyderm](https://www.orase.org/pachyderm) | A plugin for Rhinoceros 3D that provides a collection of numerical and geometrical simulation techniques | C# |
| [GSound-SIR](https://github.com/yongyizang/GSound-SIR) | A Python Room Spatial Impulse Response Ray-Tracing Toolkit | C++ |
| [PPFFDTD](https://github.com/Burhanuddin98/PPFFDTD) | Python wrapper for PFFDTD with a non-intrusive reduced order model for CHORAS | Python |
| [MoD-ART](https://github.com/IoSR-Surrey/MoD-ART) | Build acoustic radiance transfer (ART) models, and analyze them using modal decomposition of acoustic radiance transfer (MoD-ART). | Jupyter Notebook |
| [misuka](https://github.com/misuka-renderer/misuka) | misuka: A differentiable room acoustic renderer | C++ |
| [DeepONet for Acoustic Wave Propagation](https://github.com/dtu-act/deeponet-acoustic-wave-prop) | Code for training and inferring acoustic wave propagation in 3D | Python |
| [shroom](https://github.com/Yhonatangayer/shroom) | Spherical Harmonics ROOM, an open-source Python library for room acoustics simulation using Ambisonics, https://arxiv.org/abs/2603.27342, installable via {pip install pyshroom}. | Python |
| [Diffuser Generator](https://github.com/Chronosauros/diffuser-generator) | Browser generator of printable acoustic diffuser tiles (QRD) by Soundblooms | HTML |
| [diffractroom](https://github.com/Kwon-Junhyeong/diffractroom) | Multichannel room impulse responses with edge diffraction on 2D floor plans | Python |


## Environment

| Package | Description | Language |
|---------|-------------|----------|
| [NoiseModelling](https://github.com/Universite-Gustave-Eiffel/NoiseModelling) | An open-source model for calculating noise maps.  | Java |
| [NoiseCapture](https://github.com/Universite-Gustave-Eiffel/NoiseCapture) | Android App dedicated to the measurement of environmental noise. | Java |
| [Code_Tympan](https://gitlab.com/tympan/code_tympan) | Code_TYMPAN is a software developed by EDF R&D to simulate noise in industrial sites. | C++ |
| [HRISK](https://gitlab.com/jtagusari/hrisk-noisemodelling) | This is a QGIS plugin, which implements NoiseModelling and helps estimate the health risks posed by (road traffic) noise. | Python |
| [Ono Sensor](https://github.com/Universite-Gustave-Eiffel/Rail4Earth) | OnoSensor (Open Noise Sensor) empowering communities through complete noise monitoring — From acquisition to distributed networked storage and visualization. | JavaScript |
| [Sparrowpy](https://github.com/sparrow-acoustics/sparrowpy) | Sound Propagation with Acoustic Radiosity for Realistic Outdoor Worlds | Python |
| [auralization_master](https://github.com/ggrecow/auralization_master) | Auralization framework for aircraft noise  | MATLAB |


## FEM, Materials, Vibrations

| Package | Description | Language |
|---------|-------------|----------|
| [OURS](https://github.com/rivm-syso/OURS) | Dutch calculation method for railway vibrations | Pascal |
| [Code_Aster](https://gitlab.com/codeaster/src) | Code_Aster is a general-purpose finite element software package for numerical simulation in structural mechanics, heat transfer, and fluid dynamics. | Python |
| [FEniCS](https://github.com/FEniCS/dolfinx) | Next generation FEniCS problem solving environment for solving finite element problems | C++ |
| [pyOMA2](https://github.com/dagghe/pyOMA2) | Python module for conducting operational modal analysis | Python |
| [bempp-cl](https://github.com/bempp/bempp-cl) | A fast Python based just-in-time compiling boundary element library | Python |
| [VIBRA](https://github.com/MOPT-UFSC/VIBRA) | Vibroacoustic Analysis using the Finite Element Method | Assembly |
| [pyva](https://github.com/minipief/pyva) | Python toolbox for vibroacoustics | Python |
| [optimus](https://github.com/optimuslib/optimus) | The official repository of OptimUS: a Python library for solving 3D acoustic wave propagation. | Jupyter Notebook |
| [openTorsion](https://github.com/Aalto-Arotor/openTorsion) | Open source library for creating torsional finite element models | Jupyter Notebook |
| [Rolland](https://github.com/mantelmax/rolland) | Time-domain simulation framework for coupled wave propagation in railway tracks | Python |
| [ROSS](https://github.com/petrobras/ross) | ROSS is a library written in Python for rotordynamic analysis. | Python |
| [TMM](https://github.com/rinaldipp/tmm) | Transfer Matrix Method for design and prediction of multilayered acoustic treatments. | Python |


## Soundscape

| Package | Description | Language |
|---------|-------------|----------|
| [Soundscapy](https://github.com/MitchellAcoustics/Soundscapy) | A python library for soundscape assessments | Python |
| [scikit-maad](https://github.com/scikit-maad/scikit-maad) | Open-source and modular toolbox for quantitative soundscape analysis in Python | Python |
| [sottek-hearing-model](https://github.com/mlotinga/sottek-hearing-model) | An implementation of the Sottek Hearing Model psychoacoustic sound quality metrics defined in ECMA-418-2. | Python |


## Bioacoustics

| Package | Description | Language |
|---------|-------------|----------|
| [BirdNET](https://github.com/kahst/BirdNET-Analyzer) | BirdNET analyzer for scientific audio data processing. | Python |
| [BirdNET-Pi](https://github.com/Nachtzuster/BirdNET-Pi) | A realtime acoustic bird classification system for the Raspberry Pi 5, 4B 3B+ 0W2 and more. Built on the TFLite version of BirdNET. | PHP |
| [PAMGuard](https://github.com/PAMGuard/PAMGuard) | Detection, Classification, and Localisation of marine mammal and other bioacoustic signals | Java |
| [AudioMoth](https://github.com/OpenAcousticDevices/AudioMoth-Project) | A minimal project on which all AudioMoth firmware can be built. | C |
| [vak](https://github.com/vocalpy/vak) | A neural network framework for researchers studying acoustic communication | Python |
| [warbleR](https://github.com/maRce10/warbleR) | streamline acoustic analysis in R | R |
| [Acoupi](https://github.com/acoupi/acoupi) | Python toolkit to implement bioacoustics classifier on embedded systems. | Python |
| [Crowsetta](https://github.com/vocalpy/crowsetta) | A tool to work with any format for annotating animal sounds | Python |
| [opensoundscape](https://github.com/kitzeslab/opensoundscape) | Open source, scalable software for the analysis of bioacoustic recordings | Python |
| [bacpipe](https://github.com/bioacoustic-ai/bacpipe) | bacpipe (BioAcoustic Pipeline) makes deep learning models in bioacoustics accessible | Jupyter Notebook |
| [gibbonNetR](https://github.com/DenaJGibbon/gibbonNetR) | R package to use 'torch for R' for automated detection using convolutional neural nets in passive acoustic monitoring (PAM) data | HTML |
| [HawkEars](https://github.com/jhuus/HawkEars) | Scan audio recordings and identify birds, amphibians and other classes. | Python |
| [bioacoustics-model-zoo](https://github.com/kitzeslab/bioacoustics-model-zoo) | Pre-trained models for bioacoustic classification tasks | Python |
| [Chirpity](https://github.com/Mattk70/Chirpity-Electron) | AI powered audio analyser for bird call visualisation, detection and cataloguing | JavaScript |
| [Rthoptera](https://github.com/naturewaves/Rthoptera) | Standardized insect bioacoustics in R | R |


## Music

| Package | Description | Language |
|---------|-------------|----------|
| [librosa](https://github.com/librosa/librosa) | Python library for audio and music analysis | Python |
| [pyAudioAnalysis](https://github.com/tyiannak/pyAudioAnalysis) | Python Audio Analysis Library: Feature Extraction, Classification, Segmentation and Applications | Python |
| [madmom](https://github.com/CPJKU/madmom) | Python audio and music signal processing library | Python |
| [audioFlux](https://github.com/libAudioFlux/audioFlux) | A library for audio and music analysis, feature extraction. | C |


## Health, Ultrasound

| Package | Description | Language |
|---------|-------------|----------|
| [tascar](https://github.com/gisogrimm/tascar/) | toolbox for acoustic scene creation and rendering | C++ |
| [openMHA](https://github.com/HoerTech-gGmbH/openMHA) | The open Master Hearing Aid (openMHA) | C |
| [Cape4all](https://github.com/HoerTech-gGmbH/Cape4all) | Open Hardware Multichannel Sound Interface for Hearing Aid Research on Beaglebone Black | None |
| [PyMUST](https://github.com/creatis-ULTIM/PyMUST) | Python reimplementation of the MUST ultrasound toolbox for synthetic ultrasound image simulation and reconstruction (transducers, delays, B-mode and Doppler beamforming) | Jupyter Notebook |
| [AcousTools](https://github.com/JoshuaMukherjee/AcousTools) | A Python based library for working with acoustic fields for holography | Python |
| [Fullwave 2.5](https://github.com/pinton-lab/fullwave25) | Fullwave 2.5: Ultrasound wave propagation simulation with heterogeneous power law attenuation modelling capabilities | Python |
| [zea](https://github.com/tue-bmd/zea) | zea: A Toolbox for Cognitive Ultrasound Imaging | Python |
| [EchoSight](https://github.com/nazeeh111/EchoSight) | Reconstruct published ultrasound measurements into volumes; a separate pipeline studies acoustic room mapping. | Python |


## Education

| Package | Description | Language |
|---------|-------------|----------|
| [Acoucou](https://acoucou.org/) | A platform for learning about acoustics | HTML |
| [SoftwareProfesionalAcustica](https://github.com/maprieto/SoftwareProfesionalAcustica) | Jupyter notebooks from the course: Software in Acoustics, Master in Industrial Mathematics (M2i) | Jupyter Notebook |
| [AcousticsML](https://github.com/RAMshades/AcousticsML) | Tutorial on using machine learning for acoustics. This tutorial covers a wide range of machine learning approaches for acoustic applications. | Jupyter Notebook |
| [Structure-Borne Sound Lecture](https://github.com/acoular/structure-borne-sound-lecture) | Interactive jupyter lecture notes for structure-borne sound lecture at TU Berlin | Jupyter Notebook |
| [echopype-examples](https://github.com/echostack-org/echopype-examples) | Echopype example notebooks | Jupyter Notebook |
| [Re-identifying vessels from radiated noise](https://suniltyagi.in/notes/vessel-re-identification/) | Explanatory note on embeddings, galleries and enrolling new ships without retraining, with a runnable NumPy example | Python |


## AeroAcoustics

| Package | Description | Language |
|---------|-------------|----------|
| [AeroAcoustics.jl](https://github.com/1oly/AeroAcoustics.jl) | A Julia package for Aeroacoustics | Julia |
| [WAPE](https://github.com/Universite-Gustave-Eiffel/WAPE) | Wide Angle Parabolic Equation model with arbitrary Mach number | MATLAB |
| [FLOWUnsteady](https://github.com/byuflowlab/FLOWUnsteady) | An interactional aerodynamics and acoustics solver for multirotor aircraft and wind energy | Julia |


## AI, Machine Learning

| Package | Description | Language |
|---------|-------------|----------|
| [PANN](https://github.com/qiuqiangkong/audioset_tagging_cnn) | Pretrained audio neural networks (PANNs) for audio pattern recognition | Python |
| [YamNet](https://github.com/antonyharfield/tflite-models-audioset-yamnet) | A TFLite-compatible fork of YAMNet from tensorflow/models | Jupyter Notebook |
| [CLAP](https://github.com/microsoft/CLAP) | Learning audio concepts from natural language supervision | Python |
| [PANN with 1/3 octaves](https://github.com/modantailleur/paperSoundscapeSourceClassification) | PANN with 1/3 octaves for soundscape source classification | HTML |
| [BEATs](https://github.com/microsoft/unilm/tree/master/beats) | Large-scale Self-supervised Pre-training Across Tasks, Languages, and Modalities | Python |


## Books

| Package | Description | Language |
|---------|-------------|----------|
| [Understanding Acoustics](https://library.oapen.org/handle/20.500.12657/42912) | An Experimentalist’s View of Sound and Vibration | book |
| [Nonlinear Acoustics](https://link.springer.com/book/10.1007/978-3-031-58963-8) | Introductory text on the theory of nonlinear acoustics authored by experts on their respective topics | book |
| [Aviation Noise Impact Management](https://link.springer.com/book/10.1007/978-3-030-91194-2) | A view into the state-of-the-art research on aviation noise and related annoyance | book |
| [Exploring Animal Behavior Through Sound: Volume 1](https://link.springer.com/book/10.1007/978-3-030-97540-1) | Introduces standard terminology, procedures, equipment, and analysis tools for animal bioacoustic studies. | book |
| [Exploring Animal Behavior Through Sound: Volume 2](https://link.springer.com/book/10.1007/978-3-031-83460-8) | Organized into nine chapters by taxonomy — invertebrates, insects, amphibians, reptiles, fishes, birds, and mammals (subterranean, terrestrial, and marine) — it delves into sound production, sound reception, sound function, and the impacts of noise on these creatures. | book |
| [Marine Mammal Acoustics in a Noisy Ocean](https://link.springer.com/book/10.1007/978-3-031-77022-7) | Explores the fundamentals of ocean acoustics, revealing the intricate sources of underwater noise that challenge marine life | book |
| [Beginning DYNA[mics] with code_aster](https://www.jean-pierre-aubry.ouvaton.org/files/Beginning_DYNAmics_with_code_aster1.1.2-20230119.pdf) | A practical introduction to mechanical DYNAmic [misc]ellaneous using code_aster | book |


## Hardware

| Package | Description | Language |
|---------|-------------|----------|
| [acoustic-camera](https://github.com/rabeaifeanyi/acoustic-camera) | This project uses Acoular to implement an acoustic camera for the miniDSP UMA-16 microphone array, with optional integration of a transformer model. | Python |
| [Sesenta: Open Source Acoustic Camera](https://github.com/Iari-Lab/fpga_acoustic) | Sesenta is an open-source project for building a tileable acoustic camera using FPGA technology | C++ |
| [QSpeakers](https://github.com/be1/qspeakers) | loudspeaker enclosure designer | C++ |


## Seismology

| Package | Description | Language |
|---------|-------------|----------|
| [ObsPy](https://github.com/obspy/obspy) | ObsPy: A Python Toolbox for seismology/seismological observatories. | Python |
| [Pyrocko](https://github.com/pyrocko/pyrocko) | An official read-only mirror of https://git.pyrocko.org/pyrocko/pyrocko. A seismology toolkit for Python. | Python |
| [Infrapy](https://github.com/LANL-Seismoacoustics/infrapy) | An infrasound array processing toolkit | Jupyter Notebook |


## Underwater Acoustics

| Package | Description | Language |
|---------|-------------|----------|
| [acousticTS](https://github.com/brandynlucca/acousticTS) | Physics-based models and approximations estimating acoustic target strength (TS) of underwater targets | R |
| [AcousticScattering.jl](https://github.com/brandynlucca/AcousticScattering.jl) | A Julia package for acoustic scattering and target strength calculations using modal-series, Kirchhoff, boundary-element, finite-element, and fundamental-solution methods. | Julia |
| [echoSMs](https://github.com/ices-tools-dev/echosms) | Making acoustic scattering models available to fisheries and plankton scientists via the world wide web | Python |
| [echopype](https://github.com/echostack-org/echopype) | Enabling interoperability and scalability in ocean sonar data analysis | Python |
| [uacpy](https://github.com/ErVuL/uacpy) | A unified Python API for major underwater acoustic propagation models and more. | Python |
| [Triton](https://github.com/MarineBioAcousticsRC/Triton) | :whale: Scripps Whale Acoustics Lab   :earth_americas: Scripps Acoustic Ecology Lab - Triton with remoras in development | MATLAB |
| [UnderwaterAcoustics.jl](https://github.com/org-arl/UnderwaterAcoustics.jl) | Julia toolbox for underwater acoustic modeling | Julia |
| [OSEkit](https://github.com/Project-OSmOSE/OSEkit) | OSEkit is an open source suite of tools written in python and dedicated to the management and analysis of data in underwater passive acoustics. | Python |
| [Underwater Acoustic Channel Library](https://uwa-channels.github.io/) | Library of underwater acoustic communication channel impulse responses recorded during at-sea experiments, with accompanying noise models and tools to apply them to signals |  |
