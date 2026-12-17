# Roya

**Self-improving maps of underground infrastructure.**

Roya is developing mobile subsurface surveying and verification tools that connect pre-excavation geophysical measurements with what crews actually uncover. The goal is to help utility engineers and contractors reduce uncertainty, avoid rework, and build better infrastructure records.

## Working technical foundation (October–December 2026)

The first prototype is a radar-equipped mobile robot developed collaboratively at Yale. It demonstrates above-ground radar perception, onboard inference, supervised motion and spatial mapping—not ground-penetrating radar or buried-utility detection.

- TI AWR1843BOOST 77 GHz MIMO radar (3 TX, 4 RX), DCA1000 raw I/Q acquisition, Jetson Orin Nano, ROS 2.
- Range/Doppler/angle processing, classical detection and learned depth inference using an existing ONNX model.
- Wheel/IMU odometry, timestamped transforms, occupancy mapping and guarded motor control.
- Raw acquisition around 20 Hz; learned perception around 4–5 Hz; 5 cm occupancy-grid cells (not a claim of 5 cm measurement accuracy).
- Supervised physical approach, stopping and obstacle avoidance; two mapping runs of 25.2 m / 823 scans and 10.2 m / 518 scans. The final maps use odometry, not SLAM.
- Experimental calibration corrected a measured range bias of approximately 15 cm. Motion artifacts, near-field blind zones and pose drift remain documented limitations.

## Prototype source and evidence

The original technical repository remains the source of record:

- [Radar robotics source](https://github.com/jelsayyid/radar-navigation)
- [Integrated acquisition, perception and control](https://github.com/jelsayyid/radar-navigation/tree/main/radar_navigation)
- [Classical raw-IQ processing](https://github.com/jelsayyid/radar-navigation/tree/main/radar-iq)
- [Learned radar navigation](https://github.com/jelsayyid/radar-navigation/tree/main/mmwave_depth/radar_depth_navigation)
- [Mapping pipeline and quantitative experiments](https://github.com/jelsayyid/radar-navigation/blob/main/mmwave_depth/radar_depth_navigation/docs/MAPPING_PIPELINE.md)
- [Project handoff and reproducibility limits](https://github.com/jelsayyid/radar-navigation/blob/main/docs/PROJECT_HANDOFF.md)
- [Contributor history](https://github.com/jelsayyid/radar-navigation/blob/main/CONTRIBUTORS.md)

## Roya development roadmap

1. Benchmark existing GPR and electromagnetic survey instruments and datasets.
2. Collect paired pre-dig measurements and independently verified as-dug observations under professional supervision.
3. Estimate utility location and uncertainty; validate on held-out sites, including missed detections.
4. Integrate georeferenced evidence with existing GIS/CAD workflows.
5. Prototype repeatable autonomous capture and test field economics with surveying and construction partners.

The 77 GHz prototype does not penetrate soil at utility-survey depths. Subsurface sensing requires suitable GPR and complementary instruments; performance is not yet validated. No excavation-clearance or compliance claim is made.

## Provenance

Joseph Elsayyid, Wenqian Zhang and Tejas Bharadwaj collaborated on the radar robotics foundation. The original source and model artifacts retain their existing ownership, attribution and licensing restrictions. This repository does not grant new rights to that work. Source redistribution and commercial use require appropriate clearance. Roya's commercial direction is being developed separately.
