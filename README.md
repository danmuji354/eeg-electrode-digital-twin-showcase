# EEG Electrode Motion Digital Twin

> Portfolio showcase · source and research data intentionally private

![EEG electrode motion digital twin concept cover](artifacts/gallery/hero.png)

A visual showcase of a Unity-based digital twin built to study how scalp EEG electrodes move during prescribed head motion. The project brings together AprilTag motion detection, 10–20 electrode placement, motion replay, contact-response simulation, and experiment comparison in one interactive environment.

## Project in motion

![Looping montage of the Unity EEG digital twin](artifacts/gallery/demo.gif)

## What I built

- A motion-driven human-head simulation with a distributed scalp electrode layout
- Multi-point AprilTag detection for head and frontal-electrode motion
- Repeatable Unity scenes for placement, displacement, and validation studies
- Per-axis comparison between measured motion and simulated response
- A visual analysis workflow that preserves strong and weak results side by side

## Selected validation snapshot

AprilTag tracking reached **0.9994 correlation** in the single-axis reference check. Head replay reached correlations of **0.999 / 0.994 / 0.971** across x, y, and z. Electrode-level agreement remained mixed; the lower correlations and millimetre-scale errors are retained in the result figure rather than hidden.

![Head and frontal-electrode validation summary](artifacts/gallery/validation-results.png)

## AprilTag motion detection

![AprilTag detections and pose overlays on the EEG phantom](artifacts/gallery/apriltag-detection.png)

| Camera check | Tracking validation |
| --- | --- |
| ![Detected checkerboard corners used for camera calibration](artifacts/gallery/camera-calibration.png) | ![AprilTag trajectory compared with the external reference](artifacts/gallery/tracking-validation.png) |

## Gallery

| Electrode layout | Motion replay |
| --- | --- |
| ![Top-down Unity view of scalp electrode placement](artifacts/gallery/simulation-overview.png) | ![Unity view of prescribed head motion replay](artifacts/gallery/motion-replay.png) |

![Four Unity validation scene captures](artifacts/gallery/validation-scenes.png)

## Public scope

This repository contains curated portfolio media and summary metadata only. Source code, Unity project files, raw video, raw trajectories, calibration files, experiment logs, optimisation runs, report drafts, and generator scripts are not published.

The cover is concept artwork based on the project's own Unity renders. Gallery captures and validation graphics are derived from the completed project.
