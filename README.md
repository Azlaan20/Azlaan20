# Azlaan Ranjha

M.Sc. Electrical Engineering (Smart Information Processing) at the University of Stuttgart.
I turn noisy measurements into reliable estimates: signal processing, state estimation and sensor data.

**Looking for:** technical Werkstudent or HiWi roles in the Stuttgart region, up to 20 h a week, from January 2027.

[Portfolio](https://azlaan20.github.io/headstarterai.github.io/) · [LinkedIn](https://www.linkedin.com/in/azlaan-ranjha/) · [Résumé](https://azlaan20.github.io/headstarterai.github.io/resume/) · [Contact](https://azlaan20.github.io/headstarterai.github.io/contact/)

## Selected projects

The three estimation projects are tested in simulation and on public recordings. Limits were fixed before the held-out data was scored once, and missed limits are reported.

| Project | What it does | Result on held-out data |
|---|---|---|
| [**FMCW MIMO radar**](https://github.com/Azlaan20/fmcw-radar-pipeline) | 77 GHz raw ADC data to object tracks: range-Doppler FFT, CFAR, angle estimation, EKF tracking | Finds 81 % of moving road users within 2 m (limit 80 %). Tracking accuracy 0.598, limit 0.60, missed |
| [**Vehicle state estimation**](https://github.com/Azlaan20/vehicle-state-estimation) | Sideslip, yaw rate and road friction from standard sensors, EKF against UKF | Sideslip error 0.15° RMS on 115 s of race-car driving (limit 0.30°) |
| [**Battery state of charge**](https://github.com/Azlaan20/battery-soc-estimation) | 2RC cell model from pulse tests, then EKF, UKF and adaptive EKF | Mean error 1.2 percentage points with the adaptive EKF. The standard EKF reaches 2.3, limit 1.5, missed |
| [**Industrial incident triage**](https://github.com/Azlaan20/industrial-ai-ops-validation) | Sorts shop-floor reports, quotes the matching manual passage and waits for a person to approve. [Live demo](https://azlaan20.github.io/industrial-ai-ops-validation/) | Synthetic data only: macro-F1 0.849 (target 0.85, missed), 14 of 15 safety cases escalated (target: all, missed) |

These four are independent projects developed with AI-assisted programming tools. They have not been independently reviewed yet. For the triage project I provided the brief, the safety limits and the starter project.

**Team coursework at NUST:** [pose and gesture recognition](https://github.com/Azlaan20/Computer_Vision_Project) · [EEG filtering in MATLAB](https://github.com/Azlaan20/DSP_Semester_Project) · [line-following robot](https://github.com/Azlaan20/Arduino_Self_Driving_Car) · [Holter monitor case study](https://azlaan20.github.io/headstarterai.github.io/projects/holter-monitor/)

## Experience

- **Rennteam Uni Stuttgart, Formula Student Driverless** (since 10/2026): developing a C++ learning algorithm that estimates how much acceleration, braking and cornering the car can use, with ROS 2 safeguards. Evaluated in simulation so far; the code stays internal.
- **Engro Polymer & Chemicals** (2025 to 2026): graduate engineering trainee in electrical utilities and protection, with commissioning support.
- **A\*STAR Bioinformatics Institute, Singapore** (2024): SIPGA research attachment on brain-age estimation from MRI.
- **Yokogawa, Oman** (2023): internship in industrial automation with DCS, PLC and SCADA.

First author of a 2023 preprint on a wireless Holter monitor with ECG classification: [arXiv:2310.13965](https://arxiv.org/abs/2310.13965).

## Tools

- **Daily use:** Python (NumPy, SciPy, pandas, pytest), MATLAB/Simulink, Git, Linux
- **Working knowledge:** C++, ROS 2, Docker, PyTorch
- **Methods:** Kalman filtering, detection theory, system identification, radar processing, validation on held-out data
