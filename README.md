# FAST-LIEO2

**The code and dataset are currently being organized and will be released upon completion.**

FAST-LIEO2 is a fast and tightly-coupled state estimator that fuses measurements of LiDAR, IMU, and event camera, with optional support for a standard RGB camera. It supports two odometry modes: **LIEO** (LiDAR-IMU-Event Odometry) and **LIEVO** (LiDAR-IMU-Event-Visual Odometry).

## ECMD Benchmark

<p align="center"><img src="./fig/exp_ecmd.jpg" alt="ECMD results" width="98%" /></p>

<p align="center"><em>Mapping results of FAST-LIEO2 and FAST-LIO2 on the ECMD Urban day e b sequence. The blue lines are the estimated path.</em></p>

## Self-collected Dataset

<p align="center"><img src="./fig/setup.jpg" alt="Handheld platform" width="55%" /></p>

<p align="center"><em>Self-collected dataset setup: (a) handheld platform; (b) loop sequence with coincident start/end poses.</em></p>

### HDR Scenario

<p align="center"><img src="./fig/exp_hdr.jpg" alt="HDR scenario results" width="98%" /></p>

<p align="center"><em>Results in LiDAR-degenerate scenes: (a) outdoor degenerate scene; (b) and (c) compare FAST-LIEO2 and FAST-LIO2 in (a); (d) and (e)compare FAST-LIEO2 and FAST-LIO2 in an indoor degenerate scene.</em></p>

### Degeneration Scenario

<p align="center"><img src="./fig/exp_deg.jpg" alt="Degeneration scenario results" width="98%" /></p>

<p align="center"><em>FAST-LIEO2 mapping under challenging illumination: (a) coe-5f-loop, (b) coe-ioi-loop; (a1)–(a3) and (b1)–(b3) show lighting conditions.</em></p>

### Outdoor Scenario

<p align="center"><img src="./fig/exp_outdoor.jpg" alt="Outdoor sequences results" width="98%" /></p>

<p align="center"><em>Large-scale experiments: (a) satellite-view trajectories of cn2-loop, trb-loop, and coe-loop; (b)–(d) FAST-LIEVO2 colored point clouds.</em></p>

---
