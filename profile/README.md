<div align="center">

# 🌿 FocuStation

<img width="400" height="400" alt="thumbnail" src="https://github.com/user-attachments/assets/2732bf25-d7ac-4a77-bab7-7b47c08997c9" />


### Study Space Fit, Measured by Data

FocuStation은 사용자의 선호, 실제 공간의 소음·조도·진동, 세션 후 피드백을 연결해  
**나에게 맞는 학습 공간 적합도**를 계산하는 Android 기반 학습 환경 분석 서비스입니다.
<br />
<br />
</div>

---

## ✨ Why FocuStation?

카페, 도서관, 스터디룸을 고를 때 우리는 보통 별점과 리뷰를 봅니다.  
하지만 공부할 공간에서 더 중요한 것은 그 장소가 유명한지가 아니라, **나에게 맞는지**입니다.

조용함, 밝기, 흔들림, 체류감처럼 집중을 좌우하는 요소는 사람마다 다르게 느껴집니다.

FocuStation은 실제 세션에서 수집한 소음·조도·진동 데이터와 사용자 선호를 함께 분석해, 그 공간이 나에게 얼마나 적합한지 보여줍니다.



---

## 🎬 Demo


### 🌱 온보딩 & 선호 수집


https://github.com/user-attachments/assets/c0a67bdf-dacc-40b8-8830-f819ed9b2cc8

### 🗺️ 지도 기반 장소 탐색




https://github.com/user-attachments/assets/61d41ce4-ec6d-4e27-99ab-927fd508e31b





### 📡 소음·조도·진동 측정



https://github.com/user-attachments/assets/e24b4767-611d-4b2f-a1d8-3f2c50b0f9ea





### ⏱️ 집중 세션 & 피드백

<table>
  <tr>
    <td width="50%" align="center">
      <video src="https://github.com/user-attachments/assets/34f7a74e-2d5e-48bc-9361-31152b01c172" controls width="100%"></video>
    </td>
    <td width="50%" align="center">
      <video src="https://github.com/user-attachments/assets/3be66dce-36ea-4c81-a69e-0f28c3e6c22c" controls width="100%"></video>
    </td>
  </tr>
</table>



### 📊 결과 리포트 & 공간 기록


<table>
  <tr>
    <td width="50%" align="center">
      <video src="https://github.com/user-attachments/assets/ba7aeb82-7e69-48f5-8f77-6254533a720e" controls width="100%"></video>
    </td>
    <td width="50%" align="center">
      <video src="https://github.com/user-attachments/assets/0b956de7-2d6a-44c4-878b-4f3ebe81a5c6" controls width="100%"></video>
    </td>
  </tr>
</table>





---

## 🧠 Sensor-to-Score Pipeline & User Flow

```mermaid
flowchart LR
    A["🌱 선호 입력"] --> B["🗺️ 장소 선택"]
    B --> C["📡 Sensor Capture"]
    C --> D["🧮 Feature Engineering"]
    D --> E["🤖 ML Inference"]
    E --> F["📊 Suitability Score"]
    F --> G["📍 Report & Map Record"]
    G --> B
```
<img width="2060" height="484" alt="image" src="https://github.com/user-attachments/assets/3dae6886-227f-459e-b2ef-45f7d62d7523" />


FocuStation은 한 번의 공부 세션을 분석 가능한 데이터 단위로 만듭니다.  
소음, 조도, 진동의 raw signal은 평균, 분산, 분위수, spike count 같은 feature로 요약되고, 사용자 선호와 장소 맥락이 결합되어 점수로 변환됩니다.

<img width="2046" height="330" alt="image" src="https://github.com/user-attachments/assets/cf314a45-92e9-4570-ab57-ffd939af8480" />


---

## 🔍 Core Features

| Feature | Description |
|---|---|
| 🌱 Preference Profiling | 조용함, 채광, 콘센트, 거리, 쾌적함 등 개인별 학습 환경 기준을 수집합니다. |
| 🗺️ Context-aware Place Search | Naver Map 기반으로 주변 장소를 탐색하고 위치·장소 맥락을 함께 기록합니다. |
| 📡 Sensor Capture | AudioRecord와 Android SensorManager로 소음, 조도, 진동 데이터를 수집합니다. |
| 🧮 Feature Engineering | raw sensor signal을 세션 단위 summary feature로 변환합니다. |
| 🤖 ML Scoring | 선호·장소·센서·피드백 feature를 바탕으로 학습 공간 적합도를 계산합니다. |
| 📊 Focus Report | 점수, 환경 요약, 공간 기록을 리포트로 제공해 다음 장소 선택에 활용합니다. |

---

## ⚙️ Architecture Highlights

| Layer | Role |
|---|---|
| Android Client | 세션 진행, 센서 수집, 지도 탐색, 리포트 UI를 담당합니다. |
| Firebase Layer | 인증, Firestore 저장, HTTPS Functions 기반 API gateway 역할을 수행합니다. |
| ML Server | FastAPI endpoint에서 feature payload를 받아 Ridge Regression 모델로 점수를 추론합니다. |
| Data Loop | 세션 결과와 피드백을 다시 공간 기록으로 축적해 다음 탐색에 연결합니다. |

---

## 🛠️ Tech

| Part | Stack |
|---|---|
| App | Kotlin, Jetpack Compose, Material 3 |
| Data | Firebase Authentication, Cloud Firestore, HTTPS Functions |
| Map | Naver Map SDK, Naver Local Search API |
| Sensor | Android SensorManager, AudioRecord |
| ML | Python, FastAPI, scikit-learn, Ridge Regression |
| Infra | Docker, AWS EC2, Nginx, Terraform |

---

## 👥 Team

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/ii2001">
        <img src="https://avatars.githubusercontent.com/u/74256335?v=4" width="120" height="120" alt="김예찬" />
        <br />
        <strong>김예찬</strong>
      </a>
      <br />
      <a href="https://github.com/ii2001">@ii2001</a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/summersurf0452">
        <img src="https://avatars.githubusercontent.com/u/213717810?v=4" width="120" height="120" alt="김민지" />
        <br />
        <strong>김민지</strong>
      </a>
      <br />
      <a href="https://github.com/summersurf0452">@summersurf0452</a>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/EpicFn">
        <img src="https://avatars.githubusercontent.com/u/71928299?v=4" width="120" height="120" alt="김혁진" />
        <br />
        <strong>김혁진</strong>
      </a>
      <br />
      <a href="https://github.com/EpicFn">@EpicFn</a>
    </td>
  </tr>
</table>
---

## 🚀 Repositories

| Repository | Description |
|---|---|
| [Android-side](https://github.com/2026-capstone-project-focustation/Android-side) | FocuStation Android app |
| [ML-server](https://github.com/2026-capstone-project-focustation/ML-server) | ML scoring API server |
