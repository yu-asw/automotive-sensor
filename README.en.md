# Automotive Sensor — Course Materials

Yeungnam University, Department of Automotive Software · 3rd-year major elective · Fall 2026

- **Materials site**: https://yu-asw.github.io/automotive-sensor/ — open the slides right in your browser.
- Download: **Code → Download ZIP** at the top right of this repository, or `git clone https://github.com/yu-asw/automotive-sensor.git`

## What's here

| Path | Description |
|---|---|
| `lectures/NN/slides.en.html` | Slides for each lecture (web, ←/→ keys). Korean version: `slides.html` |
| `lectures/NN/automotive-sensor-LNN-en.pdf` | The same slides as PDF |
| `docs/course-plan.en.md` · `.html` | Course plan — project, milestones, grading |
| `docs/course-plan.en.docx` | Two-page A4 summary |

Materials are updated as the course progresses. Questions: in class, or ask the instructor.

## Automotive LiDAR and radar lectures

The LiDAR lecture uses 61 core English slides plus a 32-slide deep-dive deck; the radar lecture uses 49 English slides. The links below download the files directly.

| Lecture | Related course weeks | Downloads |
|---|---|---|
| Automotive LiDAR (6 hours) | 7–9 | [Slides PDF (61 slides)](lectures/lidar/slides.en.pdf?raw=true) · [Deep-dive PDF (32 slides)](lectures/lidar/slides-deepdive.en.pdf?raw=true) |
| Automotive radar (3 hours) | 10–12 | [Slides PDF (49 slides)](lectures/radar/slides.en.pdf?raw=true) · [Explainer video: slide 24, beat frequency (MP4, 5 min, Korean narration)](lectures/radar/media/beat-frequency-explained.ko.mp4?raw=true) |

Radar lecture outline: Part 0 background knowledge (radio waves, frequency and wavelength, phase, decibels, FFT) · Part 1 concepts and kinds · Part 2 how radar measures (Doppler, chirp, beat frequency, angle) · Part 3 devices and data processing (CFAR, point cloud, tracking) · Part 4 vehicle functions (ACC, AEB, TTC).

## ROS 2 Yocto lab

Download and setup instructions: [labs/ros2-yocto](labs/ros2-yocto/README.md).
The course scripts extend the existing D3 SDK. Complete the prerequisites before running `run-build.sh`.

## ROS 2 on D3-G — Student workshop

[Slides and tutorial](workshops/ros2-camera/README.md) · [Download student kit](downloads/ros2-d3g-student-kit.zip)

## ROS 2 demos — headless D3 over SSH

[워크숍 실습서 / Workshop](workshops/ros2-demos/README.md) · [웹 실습서](workshops/ros2-demos/index.html) · [Offline ZIP](downloads/ros2-demos-workshop.zip)

SSH setup, talker/listener, PC–D3 communication, turtlesim, services/actions, USB camera, and rosbag recording/playback. GUI tools run on the Ubuntu PC.
