<div align="center">

# Pig Barn Digital Twin 🐷

### 30-Minute NH₃ Forecast Integration and Replay

**돈사 관측을 시간순으로 재생하고, 30분 뒤 예측값과 예측구간을 3D 화면에서 확인합니다. 저장된 모델 결과는 같은 시각의 관측을 기준으로 비교합니다.**

[![Test and Build](https://github.com/tangerineYR/pig-barn-digital-twin/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/tangerineYR/pig-barn-digital-twin/actions/workflows/ci.yml)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-React_Three_Fiber-000000?style=flat-square&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Prediction_API-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Pydantic](https://img.shields.io/badge/Pydantic-Contract_Validation-AD2351?style=flat-square)](backend/schemas.py)
[![SQLite](https://img.shields.io/badge/SQLite-Telemetry-003B57?style=flat-square&logo=sqlite&logoColor=white)](backend/telemetry.py)
[![Forecast](https://img.shields.io/badge/Forecast_Horizon-%2B30_min-444444?style=flat-square)](backend/PREDICTOR_GUIDE.md#prediction-contract)

[실행 안내](RUNBOOK.md) · [예측 API와 파일 형식](backend/PREDICTOR_GUIDE.md) · [팀 저장소](https://github.com/aiot-little-pig/pig-barn-digital-twin)

</div>

## Contents

[Overview](#overview) · [Key Results](#key-results) · [Architecture](#architecture) · [Engineering Decisions](#engineering-decisions) · [Quick Start](#quick-start) · [Tests & CI](#tests--ci) · [Scope & Limitations](#scope--limitations)

## Overview

**아기데지**는 2026 IoT & AI Innovation Challenge에 참여한 4인 팀 프로젝트입니다. 팀은 돈사 IoT 관측으로 30분 뒤 NH₃ 농도를 예측하고 불확실성과 고농도 대응 조건을 검토했습니다. 이 포크에서 제가 담당한 범위는 **3D 화면, 예측 요청·응답 계약, 관측 수신, 시간 재생과 평가 UI**입니다. 학습·실험은 팀원의 별도 모델 구성요소에서 진행했습니다. [팀 시뮬레이터 저장소](https://github.com/aiot-little-pig/pig-barn-digital-twin)

| 화면 | 확인할 수 있는 내용 |
| --- | --- |
| **관측·예측 3D 통합** | 내장 관측·배치 JSON·수신 기록에서 대상을 골라 관측, 예측값과 구간을 확인합니다. 합성 관측과 현재값 유지 기준선으로 시작하며, 화면에서 **예측 API 연결**을 눌러 조회합니다. |
| **예측 결과 파일** | 저장된 `replay-1` 파일을 브라우저에서 재생하고, **전이 조건 · 예측 신뢰도 비교** 영역에서 농장·조건·기간을 선택해 비교합니다. |
| **브라우저 합성 재생** | 동일한 초기 상태와 발생량에서 C1~C4를 실행하고 상대 지수와 배출 누적값을 비교합니다. |
| **FastAPI 합성 재생** | C1~C4의 선택 시점 상태와 격자를 `/api/v1/snapshot`에서 가져옵니다. |

## Key Results

| 검증 예제 | 재현 결과 | 해석 범위 |
| --- | --- | --- |
| 기본 3D 재생 | `DEMO-A`의 UTC 00:00 관측 10 ppm을 Mock 공급자가 00:30 예측값으로 반환합니다. 00:30에 관측 24 ppm이 공개되고 절대오차 14 ppm을 계산합니다. | 합성 관측과 현재값 유지 기준선 |
| 저장 파일 평가 | `DEMO-FARM`의 합성 `before`와 `after`는 전체 기간의 공통 표본 10개에서 MAE가 각각 0.06, 0.02입니다. | 예제 상대 지수로 표본 교집합과 계산을 확인 |
| 가상 환기 실험 | 기본 매개변수에서 C2는 모의 41분, C3는 11분에 처음 환기 강화 상태에 들어갑니다. C3와 C4의 실내 지수는 같으며 배출측 세정 가정은 C4의 배출량 계산에만 적용됩니다. | 120분 합성 시뮬레이션 |

[기본 관측과 시각 처리](src/twinData.js) · [합성 평가 파일](examples/replay-example-SYNTHETIC.json) · [시나리오 계산](src/simulation.js)

## Architecture

~~~mermaid
flowchart TD
    A["내장 관측 · 관측 JSON · SQLite 수신 기록"] --> B["선택한 대상과 재생 시각"]
    B --> C["기준 시각까지의 관측으로 예측 요청"]
    C --> D["FastAPI · Mock / File / HTTP"]
    D --> E["측정 시각 · 예측값 · 구간 표시"]
    F["저장된 replay-1 평가 파일"] --> G["시간 재생 · 공통 표본 평가"]
~~~

3D 통합 화면에서는 공급자와 무관하게 같은 요청·응답 형식을 사용합니다. 예측값은 요청 시점의 이력으로 구하고, 대상 시각에 도달했을 때 정확히 같은 시각의 관측과 비교합니다. 저장 파일 평가와 C1~C4 실험은 각 화면의 데이터와 계산 규칙을 사용합니다. [예측 계약](backend/PREDICTOR_GUIDE.md) · [데이터와 평가 형식](backend/PREDICTOR_GUIDE.md#data-and-evaluation)

## Engineering Decisions

| 문제 | 설계 결정 | 코드 |
| --- | --- | --- |
| 다른 농장·시점·모델의 결과가 연결될 수 있음 | 데이터셋·농장·대상·조건·모델·버전·단위·시각을 검증하며 대상 시각은 기준 시각에서 30분 뒤로 고정합니다. | [요청과 응답 스키마](backend/schemas.py) |
| 미래 관측이 예측 입력이나 재생 평가에 들어갈 수 있음 | 예측 이력은 기준 시각 이하로 자르고, 재생 모드에서 실제값은 대상 시각 이후에 표시합니다. 저장 파일의 **전체 사후 평가**에서는 전체 관측을 열어 평가할 수 있습니다. | [요청 이력](src/twinData.js) · [재생 시각](src/replayClock.js) |
| 비교 조건마다 관측이나 예측이 빠진 구간이 다름 | 공통 시각에서 MAE·RMSE·R²를 계산하고, 모든 비교 조건에 구간도 있는 표본에서 실제 포함률과 평균 폭을 계산합니다. | [평가 계산](src/replayData.js) |
| 모델 값과 화면의 위험 표시 범위가 다름 | 음수 점예측과 음수 구간 경계도 유한한 원본값으로 보존합니다. 화면은 음수 점예측에 원본 확인 상태를 표시하고 색상 범위만 제한합니다. | [응답 검증](backend/schemas.py) · [표시 정책](src/twinData.js) |
| 수신기가 같은 시각의 관측을 여러 번 보냄 | 같은 값의 재전송을 중복으로 저장하지 않고, 같은 시각의 값이나 계열 메타데이터가 충돌하면 수신을 거부합니다. | [SQLite 수신 처리](backend/telemetry.py) |

## Tech Stack

| 영역 | 기술 | 역할 |
| --- | --- | --- |
| 화면 | React 19, Vite | 재생, 조건 선택과 지표 표시 |
| 3D | React Three Fiber, Three.js, Drei | 돈사 모형, 관측 위치, 시점 조작 |
| 서버 | FastAPI, Pydantic, httpx | 예측 요청·응답 검증과 외부 공급자 연동 |
| 관측 수신 | SQLite, JSON, CSV | 시각별 관측과 배치 저장 및 조회 |
| 검증 | Node 테스트 러너, Python `unittest`, GitHub Actions | 공급자·재생·평가·수신 회귀 검사와 프런트엔드 빌드 |

## Quick Start

Windows에서 Python **3.12**와 Node.js **22**를 설치한 뒤 PowerShell에서 실행합니다.

~~~powershell
git clone https://github.com/tangerineYR/pig-barn-digital-twin.git
cd pig-barn-digital-twin
.\setup.cmd
.\start.cmd
~~~

`READY`가 나타나면 [로컬 화면](http://127.0.0.1:4173)을 열고 **예측 API 연결**을 누릅니다. 화면 모드, SQLite 수신 예제, 종료와 로그 확인은 [실행 안내](RUNBOOK.md)를 참고하세요.

## Tests & CI

~~~powershell
npm.cmd test
.\backend\.venv\Scripts\python.exe -m unittest backend.test_app backend.test_predictors backend.test_telemetry -v
npm.cmd run build
.\backend\.venv\Scripts\python.exe scripts\check_docs.py
~~~

기준 커밋에는 Node 테스트 55개와 Python 테스트 21개가 있습니다. CI는 Windows에서 Python 3.12와 Node.js 22를 사용해 두 테스트, 빌드와 문서 링크 검사를 실행합니다. [CI 워크플로](.github/workflows/ci.yml)

## Scope & Limitations

- 공개 예제는 합성 데이터입니다. File·HTTP 연동 규격과 테스트는 공개되어 있으며, 팀 학습 모델의 실제 결과물과 이 앱의 종단 간 연결은 별도 검증 범위입니다.
- 3D 공간의 치수와 예제 센서 위치는 시연 가정입니다. 농장 대표값은 바닥 전체에 같은 색으로, 센서값은 지정된 지점으로 표시합니다. CFD와 실제 공기 흐름은 계산 범위에 포함되지 않습니다.
- 관측 수신은 로컬 SQLite에 저장하고 화면에서 다시 불러오는 방식입니다. 가상 대응과 C1~C4는 검토·시연용이며 실제 장치 명령을 보내지 않습니다.
- 사건 단위 지표인 Peak Recall, False Alarm/day, Lead Time은 경보와 사건의 정의를 확정한 뒤 평가할 항목입니다.

공개 저장소에는 별도의 `LICENSE` 파일이 포함되어 있지 않습니다.