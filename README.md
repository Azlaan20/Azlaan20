# Azlaan Ranjha

I study electrical engineering (M.Sc.) at the University of Stuttgart. Most of my projects are about signals: radar, ECG, batteries, vehicle sensors, and getting the filters to run on a microcontroller.

**Looking for a Werkstudent or HiWi role in the Stuttgart region from January 2027**, up to 20 hours a week: software, embedded software, testing, signal processing, data analysis, electrical or automation engineering.

[Portfolio](https://azlaan20.github.io/headstarterai.github.io/) · [LinkedIn](https://www.linkedin.com/in/azlaan-ranjha/) · [Contact](https://azlaan20.github.io/headstarterai.github.io/contact/)

## What I'm working on

In the Formula Student Driverless team at Rennteam Uni Stuttgart I develop a C++ algorithm that learns, lap by lap, how much grip our race car can use. It is tested in simulation so far, and the team's code stays private.

## Projects

[![Incident triage dashboard: a reported pump leak with quoted manual passages and buttons to write a work order, correct or reject](assets/incident-triage.png)](https://azlaan20.github.io/industrial-ai-ops-validation/)

| Project | What it does | Tested result | Stack |
|---|---|---|---|
| [**Incident triage**](https://github.com/Azlaan20/industrial-ai-ops-validation) ([demo](https://azlaan20.github.io/industrial-ai-ops-validation/)) | Sorts incident reports, quotes the manual, lets a person decide | Macro-F1 0.878 on 103 new synthetic tickets, keywords reach 0.383 | FastAPI, ONNX, n8n |
| [**Embedded filters**](https://github.com/Azlaan20/embedded-dsp-engine) ([demo](https://azlaan20.github.io/embedded-dsp-engine/)) | Filters sensor signals on a microcontroller | Error below 0.005 % for 500 random filters, on an emulated chip | C++, fixed point |
| [**Line follower firmware**](https://github.com/Azlaan20/line-follower-firmware) ([demo](https://azlaan20.github.io/line-follower-firmware/)) | Steers a small robot and stops it when something breaks | 100 % of 1,400 simulated tracks completed without a fault, no real robot yet | C++, Arduino |
| [**Hand gestures**](https://github.com/Azlaan20/Computer_Vision_Project) ([demo](https://azlaan20.github.io/Computer_Vision_Project/)) | Recognises gestures from a camera image | 91 % of single video frames right, on people it had never seen | MediaPipe, OpenCV |
| [**Car radar**](https://github.com/Azlaan20/fmcw-radar-pipeline) | Turns raw 77 GHz radar data into tracked objects | Finds 92 % of moving objects in public recordings | NumPy, SciPy |
| [**Battery state of charge**](https://github.com/Azlaan20/battery-soc-estimation) | Estimates how full a battery is | 1.1 and 1.2 percentage points error on two unseen real cells, weaker in the cold | Kalman filters |
| [**Vehicle state**](https://github.com/Azlaan20/vehicle-state-estimation) | Estimates how much a car slides | 0.58° error on real race-car drives, 0.39° with GNSS, target 0.30° missed | Kalman filters |
| [**ECG heartbeat detection**](https://github.com/Azlaan20/ecg-signal-validation) ([demo](https://azlaan20.github.io/ecg-signal-validation/)) | Cleans ECG signals and finds the heartbeats | 99.9 % of 53,617 beats found, a simple detector is as good or better in strong noise | NumPy, SciPy |

More: [Process control and fault detection](https://github.com/Azlaan20/industrial-process-validation) · [EEG filters in MATLAB](https://github.com/Azlaan20/DSP_Semester_Project)

The 2026 projects were built with AI-assisted programming tools and have not been reviewed by anyone else. In the latest tests the limits were set beforehand, and each repo also lists the ones it missed.

## Tools I use

- **Languages:** Python, C++, MATLAB, JavaScript
- **AI and data:** TensorFlow, scikit-learn, OpenCV, MediaPipe, NumPy, SciPy
- **Embedded and engineering:** ESP32, Arduino, fixed-point filters, ROS 2, Simulink, PLC and SCADA
- **Testing and tools:** pytest, Playwright, CMake, Git, GitHub Actions, Docker, Linux

## Before

Research on brain-age estimation from MRI at A*STAR in Singapore, eight months in a petrochemical plant, and a first-author [preprint](https://arxiv.org/abs/2310.13965) on ECG classification with neural networks.
