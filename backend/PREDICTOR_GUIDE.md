# Predictor Integration Guide

## Prediction Contract

`POST /api/v2/predict`는 한 관측 대상의 이력을 받아 **30분 뒤** 예측을 반환합니다. 예측 결과는 3D 통합 화면에서 사용합니다. `GET /api/v1/snapshot`은 C1~C4 합성 재생용이며, 상대 지수·격자·시연 장치 상태를 별도로 제공합니다.

| 구성 | 검증 규칙 |
| --- | --- |
| 관측 대상 | 데이터셋·버전, 농장, 관측 대상, 관측 출처와 단위를 요청과 응답에서 일치시킵니다. 단위는 `ppm` 또는 `relative_index`입니다. |
| 모델 식별 | 요청 ID와 조건·모델 ID·모델 버전이 일치해야 합니다. 저장 파일 공급자는 해당 요청 ID를 응답에 사용합니다. |
| 시각 | 기준 시각과 이력에는 시간대를 포함합니다. 이력은 기준 시각 이하이며, 중복 없이 오름차순이어야 합니다. 대상 시각은 기준 시각 +30분입니다. |
| 관측값과 부가 변수 | NH₃ 관측은 비음수 유한 수 또는 `null`입니다. 부가 변수는 `features`에 담되 파일에서 읽을 때는 단위를 기록합니다. |
| 원본 예측값 | 성공 상태만 유한한 점예측을 포함합니다. 음수 점예측과 구간 경계는 원본값으로 유지합니다. 화면은 표시 정책과 원본값을 별도로 처리합니다. |
| 예측구간 | 하한·상한·목표 포함률·산출법을 모두 제공하거나 모두 `null`로 둡니다. 목표 포함률은 0과 1 사이입니다. 하한이 상한을 넘을 수 없습니다. |
| 생성 시각과 출처 | 생성 시각을 모르면 `generated_at=null`을 사용합니다. 예측 출처에는 `mock`, `synthetic_fixture`, `model_output`을 구분해 기록합니다. |

`422`는 요청 형식 오류, `503`은 공급자 설정 오류, `502`는 공급자 호출 실패나 응답 불일치입니다. 응답 본문의 `insufficient_input`과 `unavailable`도 별도 상태입니다. 실패한 호출을 Mock으로 자동 전환하지 않습니다. [스키마](schemas.py) · [공급자 구현](predictors/providers.py)

## Start the API

통합 실행·종료 방법은 [실행 안내](../RUNBOOK.md)를 따릅니다. 아래 수동 실행은 통합 실행을 중지한 상태에서 저장소 루트의 PowerShell에서 진행합니다.

~~~powershell
$env:PREDICTOR_MODE = 'mock'
.\backend\.venv\Scripts\python.exe -m uvicorn backend.app:app --host 127.0.0.1 --port 8000
~~~

별도 PowerShell에서 합성 요청을 전송합니다. 같은 내용을 [Swagger UI](http://127.0.0.1:8000/docs)에서 실행할 수 있습니다.

~~~powershell
$body = Get-Content -Raw -Encoding UTF8 examples/prediction-request-SYNTHETIC.json
Invoke-RestMethod -Method Post -Uri 'http://127.0.0.1:8000/api/v2/predict' -ContentType 'application/json' -Body $body
~~~

[합성 요청](../examples/prediction-request-SYNTHETIC.json)의 00:10 현재값 12 ppm으로 00:40 예측 12 ppm을 반환합니다. [별도 합성 관측](../examples/observations-SYNTHETIC.json)의 00:40 실제값은 18 ppm이며 예측 요청에 포함되지 않습니다. Mock은 기준 시각의 관측이 없거나 결측이면 `insufficient_input`을 반환하며 예측구간은 제공하지 않습니다.

## Provider Configuration

| 모드 | 서버 설정 | 확인할 값 |
| --- | --- | --- |
| Mock | `PREDICTOR_MODE=mock` | `model_id=mock-persistence`, `model_version=1` |
| File | `PREDICTOR_MODE=file`, `PREDICTOR_FILE=파일 경로` | 저장 레코드의 데이터셋·대상·조건·모델·시각·단위 |
| HTTP | `PREDICTOR_MODE=http`, `PREDICTOR_URL=모델 POST 주소` | 모델 응답의 요청 ID와 전체 식별자 |

수동 실행은 현재 터미널의 환경변수를 사용합니다. 상대 파일 경로 기준은 서버가 시작된 폴더입니다. HTTP의 선택값은 `PREDICTOR_TIMEOUT_SECONDS`(기본 5초, 0초 초과 60초 이하)와 `PREDICTOR_TOKEN`(서버가 보내는 Bearer 토큰)입니다. 통합 실행기의 제한은 최대 6초입니다. 브라우저는 FastAPI에 요청하며 외부 모델의 주소와 토큰은 서버 설정에 둡니다.

### File Provider

기존 API를 종료한 뒤 아래와 같이 시작합니다. [저장 예제](../examples/predictions-SYNTHETIC.json)에는 합성 요청과 정확히 일치하는 레코드 하나가 들어 있습니다.

~~~powershell
$env:PREDICTOR_MODE = 'file'
$env:PREDICTOR_FILE = 'examples/predictions-SYNTHETIC.json'
.\backend\.venv\Scripts\python.exe -m uvicorn backend.app:app --host 127.0.0.1 --port 8000
~~~

[합성 요청](../examples/prediction-request-SYNTHETIC.json)을 그대로 보내면 저장된 12 ppm을 반환합니다. `prediction_source`는 파일에서 보존한 `mock`입니다. 실제 3D 화면 연동에는 해당 파일의 식별자와 시각에 맞는 관측·배치 데이터(`twin-1`)가 따로 필요합니다.

### HTTP Provider

모델 서버는 JSON 요청을 받아 `PredictionResult` 형태로 응답해야 합니다. 기존 모델이 다른 형식을 쓰면 모델 쪽 내보내기 또는 어댑터에서 변환합니다. 예측이 농도 변화량이라면 당시 현재값을 기준으로 모델 쪽에서 최종 농도로 변환합니다. 요청 ID, 모델, 단위, 시각 등의 불일치는 공급자 오류로 처리됩니다.

## Data and Evaluation

| 형식 | 입력 경로와 역할 |
| --- | --- |
| `observations-1` | 서버 관측 로더와 수신 API의 단일 대상 이력. 시각의 중복을 거부하고 결측은 `null`로 보존합니다. |
| `twin-1` | 3D 통합 화면에 넣는 관측과 위치·표시 기준. [관측·배치 예제](../examples/twin-SYNTHETIC.json) |
| `prediction-archive-1` | File 공급자가 기준 시각과 식별자로 조회하는 저장 예측. 미래 실제값은 별도 관측으로 제공합니다. |
| `replay-1` | 예측 결과 파일 화면에서 읽는 사후 비교용 결과. 평가용 실제값은 재생 시각이 대상 시각에 도달한 뒤 공개합니다. [파일 예제](../examples/replay-example-SYNTHETIC.json) |

CSV는 서버 쪽에서 시각과 NH₃ 두 열을 매핑해 읽습니다. 부가 변수를 포함하려면 단위가 명시된 JSON을 사용합니다. 수신 API는 `POST /api/v2/telemetry/observations`에 저장한 관측을 `GET /api/v2/telemetry/bundle`의 데이터셋 ID·버전으로 조회합니다. 같은 계열의 메타데이터나 중복 시각의 관측이 충돌하면 `409`를 반환합니다. [수신 시연](../RUNBOOK.md#receive-observations)

평가 기간은 예측 대상 시각 기준으로 양끝을 포함합니다. 선택한 한 농장의 모든 조건에 유효한 예측·관측 쌍이 있는 공통 발행·대상 시각에서 MAE·RMSE·R²를 계산합니다. 표본이 두 개보다 적거나 실제값이 일정하면 R²를 표시하지 않습니다. 구간 포함률과 평균 폭은 모든 조건에 구간도 있는 공통 부분집합에서 계산합니다. 같은 대상·전처리·구간 정책으로 생성한 파일을 비교합니다. [표본 선택과 계산](../src/replayData.js)

`replay-1` 결과를 저장 예측 형식으로 옮길 때는 호출자가 데이터 버전·관측 대상·모델 버전 매핑·관측 출처를 제공합니다. 변환은 예측을 옮기며 기존 `current`와 `actual`은 관측 이력으로 합치지 않습니다. [변환 코드](data_sources/legacy_replay.py)

## Model Handoff

1. 데이터셋과 버전, 농장과 관측 대상, 모델 ID·버전·조건, 단위, 시각별 예측을 준비합니다. 입력 창, 샘플 간격과 전처리 규칙을 모델 명세에 기록합니다.
2. 구간이 있으면 하한·상한·목표 포함률·산출법을 함께 제공합니다. 단일 분위수, 신뢰도 값, 잔차 표준편차만으로 양측 구간을 추정하지 않습니다.
3. `PredictionArchive.model_validate_json`으로 저장 파일을 검사합니다. 같은 시각의 실제 관측은 별도 데이터에 보관합니다.
4. 연동 후 응답의 식별자·단위·원본값과 대상 시각을 확인합니다. 기준 시각 이후의 입력이 없고 대상 시각 전에는 실제값이 표시되지 않는지 확인합니다.
5. 공개되지 않은 데이터와 예측은 저장소 밖 또는 Git에서 제외된 `data/`에 둡니다. 집계 지표만으로는 시각별 결과를 재생할 수 없습니다.

이 저장소의 공개 테스트는 합성 입력과 로컬 HTTP 테스트 서버를 사용합니다. 실제 팀 학습 모델의 성능과 종단 간 연결은 모델 측 자료로 별도 확인합니다.

## Validation

~~~powershell
.\backend\.venv\Scripts\python.exe -m unittest backend.test_app backend.test_predictors backend.test_telemetry -v
npm.cmd test
~~~