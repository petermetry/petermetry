# Peter Metry

Aerospace engineer and roboticist (ex-CERN), studying for a Master's in Space and Astronautical Engineering at Sapienza University of Rome. I work on Robotics, Earth Observation, Remote Sensing, Airborne and Satellite Payloads. In my prototypes, I feed sensor measurements back into reinforcement learning and other machine-learning models, which refine the next control signal the microcontroller sends to the actuator. I also build reproducible pipelines that go from raw sensor data to validated results.

**Based in Italy (CET), open to remote work** · [LinkedIn](https://it.linkedin.com/in/petermetry) · [ORCID](https://orcid.org/0000-0003-3980-7613)

## Background

- **CERN, Beams Department:** robotics intern, and the first Coventry University student to join one of CERN's technical departments
- **Valeo, Volkswagen, The Knowledge Hub Universities and The American University in Cairo:** additive and destructive manufacturing, linear control theory and numerical simulation (CFD, circuit analysis, FEM)
- **Coventry University:** Bachelor's in Mechanical Engineering, specialising in propulsion, aerodynamics and control systems
- **AVIOMAR Flight Academy:** Training for an EASA Private Pilot Licence (PPL(A), single-engine piston)

## Projects

### Robotics

- [rl-trajectory-tracker](https://github.com/petermetry/rl-trajectory-tracker): a Franka Panda arm tracking a moving 3D path, trained with reinforcement learning (PPO)
- [Microcontroller-Data-Acquisition](https://github.com/petermetry/Microcontroller-Data-Acquisition): serial data acquisition and live plotting for microcontrollers
- in-orbit-capture-docking (private, available on request): a 4-DOF robotic manipulator in space capturing and docking a 5 kg target, with the spacecraft held fixed and free-floating (generalized Jacobian control)

### Machine Learning

- [robot-soccer-perception](https://github.com/petermetry/robot-soccer-perception): robot soccer perception on HSLVision, with CNN object classification, box regression and auto-labelling for humanoid robots
- behaviour-cloning-mujoco (private, available on request): push and walk policies learned from demonstrations in MuJoCo, then chained to solve Sokoban and maze navigation
- [linear-to-learned-representations](https://github.com/petermetry/linear-to-learned-representations): Logistic Regression, a linear SVM and a one-hidden-layer ReLU network written in NumPy and compared on linear, XOR and circles data
- [ml-cfd-surrogate](https://github.com/petermetry/ml-cfd-surrogate): EinB2025 conference paper with Michael Magdy Wahba and Shenouda Mekhael ([doi:10.5281/zenodo.17639577](https://doi.org/10.5281/zenodo.17639577)): six models, from linear regression to a neural network, trained on 628 Ansys Fluent simulations to predict room temperature in milliseconds

### GNSS

- [campi-flegrei-gnss](https://github.com/petermetry/campi-flegrei-gnss): GNSS deformation of the Campi Flegrei caldera and a Mogi source inversion
- [italy-ground-motion](https://github.com/petermetry/italy-ground-motion): a national vertical-land-motion map of Italy from GNSS and EGMS InSAR
- [gnss-positioning-engine](https://github.com/petermetry/gnss-positioning-engine): GNSS positioning from scratch, from single-point to RTK with LAMBDA

### Earth Observation and Remote Sensing

- [sar-focusing-autofocus](https://github.com/petermetry/sar-focusing-autofocus): Airborne SAR focusing and autofocus; Range-Doppler processing, range cell migration correction, depth of focus and velocity estimation, in Python
- [emilia-romagna-flood](https://github.com/petermetry/emilia-romagna-flood): the May 2023 Emilia-Romagna flood mapped from Sentinel-2, with a design-based accuracy assessment
- [Ship-Detection-using-SAR-Imagery](https://github.com/petermetry/Ship-Detection-using-SAR-Imagery): ship traffic in the Strait of Hormuz and the Kharg Island oil spill from Sentinel-1
- valencia-flood-sar (private, available on request): the October 2024 Valencia flood mapped with Sentinel-1 SAR change detection, with a threshold-sensitivity check
- venezuela-earthquake-insar (private, available on request): a coseismic Sentinel-1 interferogram of the June 2026 Venezuela earthquakes, checked against NISAR
- etna-lava-sentinel2 (private, available on request): Etna's August 2026 lava flows mapped from Sentinel-2 SWIR, and why post-event change detection missed them

### Open data

- [geo-open-source-reports](https://github.com/petermetry/geo-open-source-reports): data-quality and metadata problems found in public GNSS and Sentinel-2 products, each with a reproduction
