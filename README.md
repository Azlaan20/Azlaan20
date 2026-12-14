<div align="center">

# Azlaan Ranjha

**M.Sc. Electrical Engineering (Smart Information Processing) · University of Stuttgart**

Signal Processing · State Estimation · Automotive Sensing · Machine Learning

<a href="https://www.linkedin.com/in/azlaan-ranjha/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="https://azlaan20.github.io/headstarterai.github.io/">
  <img src="https://img.shields.io/badge/Portfolio-181717?style=flat-square&logo=github&logoColor=white" alt="Portfolio"/>
</a>
<a href="https://arxiv.org/abs/2310.13965">
  <img src="https://img.shields.io/badge/arXiv-2310.13965-B31B1B?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv"/>
</a>

</div>

---

I'm an M.Sc. Electrical Engineering student at the University of Stuttgart and a member of **Rennteam Stuttgart (Autonomous)**,
where I work on offline simulation and vehicle-data analysis with Python and ROS 2.
Before Stuttgart I worked as a graduate engineering trainee on ~67 MW of utilities and protection systems at
**Engro Polymer & Chemicals** and as a SIPGA research intern at **A\*STAR Bioinformatics Institute, Singapore**.

**Looking for:** Werkstudent, HiWi or internship roles in the Stuttgart region from **January 2027** in
signal processing, sensor data, state estimation, testing and validation, or applied ML.

## Featured projects

### [FMCW MIMO Radar Pipeline](https://github.com/Azlaan20/fmcw-radar-pipeline)
77 GHz TDM-MIMO radar from raw ADC data to object tracks: range-Doppler FFT, CA/OS-CFAR, angle estimation with
TDM Doppler compensation, DBSCAN clustering and a Doppler-aided EKF tracker scored with OSPA. CFAR Pd/Pfa match theory,
and the TDM compensation cuts the angle error from 7.2° to 0.1°.

`Python` `NumPy/SciPy` `Radar DSP` `CFAR` `Kalman filtering` `pytest` `CI`

### [Vehicle State & Road-Friction Estimation](https://github.com/Azlaan20/vehicle-state-estimation)
EKF vs. UKF on a single-track model with Pacejka tyres for a Formula Student car. The filters jointly estimate
sideslip, gyro bias and road friction μ from IMU, wheel speeds and GNSS. Sideslip error is 0.1° RMS across a dry-to-wet
transition (a fixed-μ filter reaches 1.4°), and Monte Carlo NEES confirms the filters are consistent.

`Python` `Vehicle dynamics` `EKF/UKF` `Sensor fusion` `Monte Carlo validation`

### [Li-ion SOC Estimation](https://github.com/Azlaan20/battery-soc-estimation)
2RC model identification from a simulated HPPC test, then SOC estimation on a 5 h EV drive cycle. An adaptive EKF
tracks resistance growth (estimated 1.52× vs. true 1.50×) and keeps the SOC error at 0.25 % on an aged cell,
where a standard EKF reaches 1.3 %.

`Python` `Battery modelling` `Parameter identification` `Kalman filtering`

### [Real-Time Pose Estimation & Gesture Recognition](https://github.com/Azlaan20/Computer_Vision_Project)
Webcam pipeline with MediaPipe keypoints, MiDaS monocular depth and SIFT benchmarking, plus a rule-based gesture engine and UI.

`Python` `OpenCV` `MediaPipe` `PyTorch` `MiDaS`

### Wireless Holter Monitor · [first-author preprint](https://arxiv.org/abs/2310.13965)
Low-cost ECG acquisition on an ESP32 with analogue front-end, denoising, R-peak detection, HRV and real-time visualisation.

`ESP32` `ECG DSP` `PyQt` `Embedded systems`

### [EEG Signal Filtering & Analysis](https://github.com/Azlaan20/DSP_Semester_Project)
MATLAB notch, high-, low- and band-pass filtering with time- and frequency-domain analysis of EEG bands.

`MATLAB` `DSP` `Biomedical signals`

## Toolbox

**Languages & tools:** Python (NumPy, SciPy, pandas, scikit-learn), MATLAB/Simulink, C/C++ (working knowledge), Git, Linux, Docker, ROS 2
**Methods:** digital signal processing, Kalman filtering (EKF/UKF), system identification, computer vision, ML
**Engineering:** vehicle dynamics, battery modelling, industrial automation (ABB 800xA, PLC/SCADA/DCS), power systems

---

<div align="center">

[LinkedIn](https://www.linkedin.com/in/azlaan-ranjha/) ·
[Portfolio](https://azlaan20.github.io/headstarterai.github.io/) ·
[Publication](https://arxiv.org/abs/2310.13965)

</div>
