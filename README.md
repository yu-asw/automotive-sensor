# 자동차센서 — 강의 자료

영남대학교 자동차소프트웨어학과 · 3학년 2학기 전공선택 · 2026학년도 2학기

- **강의 자료 페이지**: https://yu-asw.github.io/automotive-sensor/ — 슬라이드를 브라우저에서 바로 볼 수 있습니다.
- 내려받기: 이 저장소 오른쪽 위 **Code → Download ZIP**, 또는 `git clone https://github.com/yu-asw/automotive-sensor.git`

## 내용

| 경로 | 설명 |
|---|---|
| `lectures/NN/slides.html` | 회차별 슬라이드 (웹, ←/→ 키) |
| `lectures/NN/automotive-sensor-LNN.pdf` | 같은 슬라이드의 PDF |
| `docs/운영계획.md` · `.html` | 과정 운영 계획 (프로젝트, 마일스톤, 평가) |
| `docs/수업진행계획.docx` | A4 2쪽 요약본 |

자료는 수업 진행에 따라 갱신됩니다. 질문은 수업 시간 또는 담당 교수에게.

## 자동차용 라이다·레이더 강의

라이다 강의는 영어 슬라이드 본문 61장과 심화 부록 32장, 레이더 강의는 영어 슬라이드 49장입니다. 아래 링크를 누르면 파일을 바로 내려받습니다.

| 강의 | 수업계획 연계 | 내려받기 |
|---|---|---|
| 자동차용 라이다 센서 (6시간) | 7–9주 | [슬라이드 PDF (61장)](lectures/lidar/slides.en.pdf?raw=true) · [심화 부록 PDF (32장)](lectures/lidar/slides-deepdive.en.pdf?raw=true) |
| 자동차용 레이더 센서 (3시간) | 10–12주 | [슬라이드 PDF (49장)](lectures/radar/slides.en.pdf?raw=true) · [설명 동영상: 24번 슬라이드 비트 주파수 (MP4, 5분, 한국어)](lectures/radar/media/beat-frequency-explained.ko.mp4?raw=true) |

레이더 강의 구성: 0부 기반 지식(전파, 주파수와 파장, 위상, 데시벨, FFT) · 1부 개념과 종류 · 2부 측정 원리(도플러, 처프, 비트 주파수, 각도) · 3부 장치와 데이터 처리(CFAR, 포인트클라우드, 추적) · 4부 차량 기능(ACC, AEB, TTC).

## ROS 2 Yocto lab

Download and setup instructions: [labs/ros2-yocto](labs/ros2-yocto/README.md).
The course scripts extend the existing D3 SDK. Complete the prerequisites before running `run-build.sh`.

## ROS 2 on D3-G — Student workshop

[Slides and tutorial](workshops/ros2-camera/README.md) · [Download student kit](downloads/ros2-d3g-student-kit.zip)

## ROS 2 demos — headless D3 over SSH

[워크숍 실습서 / Workshop](workshops/ros2-demos/README.md) · [웹 실습서](workshops/ros2-demos/index.html) · [Offline ZIP](downloads/ros2-demos-workshop.zip)

SSH setup, talker/listener, PC–D3 communication, turtlesim, services/actions, USB camera, and rosbag recording/playback. GUI tools run on the Ubuntu PC.
