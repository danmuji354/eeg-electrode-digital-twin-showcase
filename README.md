# EEG Electrode Motion Digital Twin

> Portfolio showcase · source and research data intentionally private

![EEG electrode motion digital twin concept cover](artifacts/gallery/hero.png)

A visual showcase of a Unity-based digital twin built to study how scalp EEG electrodes move during prescribed head motion. The project brings together motion replay, 10–20 electrode placement, contact-response simulation, and experiment comparison in one interactive environment.

## Project in motion

![Looping montage of the Unity EEG digital twin](artifacts/gallery/demo.gif)

## What I built

- A motion-driven human-head simulation with a distributed scalp electrode layout
- Repeatable Unity scenes for placement, displacement, and validation studies
- Per-axis comparison between measured motion and simulated response
- A visual analysis workflow that preserves strong and weak results side by side

## Selected validation snapshot

Head replay reached correlations of **0.991 / 0.955 / 0.953** across x, y, and z. Electrode-level agreement remained mixed; the lower correlations and millimetre-scale errors are retained in the result figure rather than hidden.

![Head and frontal-electrode validation summary](artifacts/gallery/validation-results.png)

## Gallery

| Electrode layout | Motion replay |
| --- | --- |
| ![Top-down Unity view of scalp electrode placement](artifacts/gallery/simulation-overview.png) | ![Unity view of prescribed head motion replay](artifacts/gallery/motion-replay.png) |

![Four Unity validation scene captures](artifacts/gallery/validation-scenes.png)

## Public scope

This repository contains curated portfolio media and summary metadata only. Source code, Unity project files, raw video, trajectories, calibration material, experiment logs, optimisation runs, report drafts, and generator scripts are not published.

The cover is concept artwork based on the project's own Unity renders. Gallery captures and validation graphics are derived from the completed project.

