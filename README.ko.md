<picture>
  <source media="(max-width: 560px)" srcset="./assets/header-small.svg">
  <img src="./assets/header.svg" width="100%" alt="Min Jae Lee · 이민재 — EEG foundation models and medical time series">
</picture>

<p align="center">
  <a href="https://scholar.google.com/citations?user=YLG3oh4AAAAJ"><img height="27" src="./assets/scholar.svg" alt="Google Scholar"></a>&nbsp;
  <a href="https://sites.google.com/view/khu-aims/home/"><img height="27" src="./assets/lab.svg" alt="AIMS Lab"></a>&nbsp;
  <a href="https://github.com/leeminjae007"><img height="27" src="./assets/en.svg" alt="English"></a>
</p>

**경희대학교 인공지능학과** 석사과정에서 이원희 교수님의 지도를 받으며 뇌파 파운데이션 모델을 연구하고 있습니다. **NYU Langone Health** [Oermann Lab](https://www.nyuolab.org/)에서 방문연구원으로 일하며 **DualBrain** 연구를 시작했습니다. 전극 배치와 분석 과제가 달라져도 적은 연산량으로 뇌파를 분석할 수 있는 모델을 설계했습니다.

## 주요 연구 및 논문

<table>
  <tr>
    <td align="center" width="20%"><a href="https://openreview.net/forum?id=1nCeO53bQq"><img src="./assets/dualbrain.svg" width="156" alt="ICLR 2027"></a></td>
    <td width="80%">
      <sub><b>ICLR 2027</b> &nbsp;·&nbsp; <a href="https://openreview.net/forum?id=1nCeO53bQq">OpenReview</a> · <a href="https://github.com/leeminjae007/DualBrain">코드</a></sub><br>
      <strong>DualBrain: Modeling Bidirectional Spatiotemporal Dependencies in EEG Foundation Models</strong><br>
      <sub><b>Minjae Lee</b>, Hyeonsu Kim, Xujin Chris Liu, Eric Karl Oermann, Won Hee Lee</sub>
      <p>시간축과 전극축을 서로 다른 순서로 처리하는 두 경로를 결합했습니다. 633만 개의 파라미터로 7개 과제, 11개 데이터셋에서 평균 균형 정확도 73.68%를 기록했습니다.</p>
    </td>
  </tr>
  <tr>
    <td align="center" width="20%"><a href="https://doi.org/10.3389/fnhum.2026.1777965"><img src="./assets/resilience.svg" width="156" alt="Frontiers in Human Neuroscience · 2026"></a></td>
    <td width="80%">
      <sub><b>Frontiers in Human Neuroscience · 2026</b> &nbsp;·&nbsp; <a href="https://doi.org/10.3389/fnhum.2026.1777965">논문</a></sub><br>
      <strong>Topological resilience of EEG-based functional networks during virtual reality-induced emotional states</strong><br>
      <sub><b>Min Jae Lee</b>, Gang Wang, Won Hee Lee</sub>
      <p>핵심 노드를 제거하는 모의실험에서 긍정·부정 감정 상태의 알파 대역 네트워크가 중립 상태보다 연결성을 더 잘 유지했습니다.</p>
    </td>
  </tr>
  <tr>
    <td align="center" width="20%"><a href="https://doi.org/10.1038/s41598-025-23573-z"><img src="./assets/connectivity.svg" width="156" alt="Scientific Reports · 2025"></a></td>
    <td width="80%">
      <sub><b>Scientific Reports · 2025</b> &nbsp;·&nbsp; <a href="https://doi.org/10.1038/s41598-025-23573-z">논문</a> · <a href="https://github.com/khu-aims/VR-EEG-code">코드</a></sub><br>
      <strong>Graph-theoretical analysis of EEG-based functional connectivity during emotional experience in virtual reality for emotion recognition</strong><br>
      <sub>Hye Jeong Jo, <b>Min Jae Lee</b>, Won Hee Lee</sub>
      <p>전극 간 연결성과 뇌 네트워크의 그래프 지표를 결합해 가상현실에서 경험한 긍정·부정 감정을 분류했습니다.</p>
    </td>
  </tr>
  <tr>
    <td align="center" width="20%"><a href="https://doi.org/10.1109/ICCE-Asia67487.2025.11263542"><img src="./assets/survey.svg" width="156" alt="IEEE/IEIE ICCE-Asia · 2025"></a></td>
    <td width="80%">
      <sub><b>IEEE/IEIE ICCE-Asia · 2025</b> &nbsp;·&nbsp; <a href="https://doi.org/10.1109/ICCE-Asia67487.2025.11263542">논문</a> · <a href="https://github.com/dusdnKR/dusdnKR/blob/main/poster/%5BICCE-Asia%202025%5D%20EEG-Informed%20Adaptive%20User%20Experience%20Questionnaire%20Generation%20with%20Multi-Agent%20Large%20Language%20Models.pdf">포스터</a></sub><br>
      <strong>EEG-Informed Adaptive User Experience Questionnaire Generation with Multi-Agent Large Language Models</strong><br>
      <sub>Yeonwoo Kim, <b>Min Jae Lee</b>, Won Hee Lee</sub>
      <p>여러 언어 모델이 참여자별 뇌파 패턴을 해석하고 사용자 경험에 맞춰 설문 문항을 생성하는 4단계 시스템을 설계했습니다.</p>
    </td>
  </tr>
</table>

## 다른 프로젝트

- **[EEG-JEPA](https://github.com/leeminjae007/EEG-JEPA)** – 전극의 실제 위치와 시간을 기준으로 뇌파 일부를 가리고 나머지 신호에서 가려진 구간의 잠재 표현을 예측하는 자기지도학습 모델입니다.
- **[생체신호 전처리](https://github.com/leeminjae007/Bio-signal-preprocessing)** – 심전도(ECG)와 근전도(EMG)를 전처리하고 분석하는 데 사용한 도구와 예제를 정리했습니다.

**연구 도구** &nbsp; <code>Python</code> <code>PyTorch</code> <code>MATLAB</code> <code>EEGLAB</code> <code>FreeSurfer</code>

## 경력 및 학력

| 기간 | 소속 및 주요 활동 |
| :--- | :--- |
| 2025–현재 | **경희대학교** · 인공지능학과 석사과정, [AIMS Lab](https://sites.google.com/view/khu-aims/home/) |
| 2025 | **NYU Langone Health** · 신경외과 [Oermann Lab](https://www.nyuolab.org/) 방문연구원 |
| 2024 | **APMetalabs** · 식품 X선 영상에서 이물질을 검출하는 AI 프로토타입 개발 |
| 2023–2024 | **봄숲** · React 기반 데이터 라벨링·검수 도구 개선 |
| 2018–2024 | **인천대학교** · 산업경영공학과 학사 |
