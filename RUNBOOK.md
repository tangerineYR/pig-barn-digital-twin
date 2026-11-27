# Local Runbook

## Install and Start from Source

GitHub에서 복제하거나 소스 ZIP을 내려받습니다. Windows에서 Python 3.12와 Node.js 22를 설치한 뒤 저장소 루트에서 아래 명령을 실행합니다. 소스 저장소에서는 프런트엔드 빌드 결과인 `dist/`를 생성해야 합니다.

~~~powershell
.\setup.cmd
.\start.cmd
~~~

`setup.cmd`는 백엔드 가상환경을 만들고 고정 의존성 목록을 설치한 뒤 프런트엔드를 빌드합니다. `READY`가 나타나면 [화면](http://127.0.0.1:4173)을 엽니다. 화면은 포트 4173, FastAPI는 포트 8000을 사용하며 두 서버 모두 `127.0.0.1`에 열립니다. 시작한 터미널은 실행 중에 열어 둡니다. [API 문서](http://127.0.0.1:8000/docs)

## Verify Each Mode

### Observation and Forecast

1. 상단에서 **관측·예측 3D 통합**을 선택합니다. 첫 화면은 내장 합성 계열 `DEMO-A`의 농장 대표값입니다.
2. **예측 API 연결**을 누릅니다. UTC 00:00 관측 10 ppm으로 UTC 00:30의 현재값 유지 예측 10 ppm이 표시됩니다.
3. 재생 시각을 UTC 00:30으로 옮기고 **시계열 분석**을 엽니다. 00:00에 발행한 행에서 00:30 실제 관측 24 ppm과 절대오차 14 ppm을 확인합니다.

00:30에 카드에 표시되는 현재 관측과 새 점예측은 그 시점의 값입니다. 00:00 발행 예측과의 비교는 시계열 표의 발행·대상 시각으로 찾습니다. 기본 Mock 공급자는 예측구간을 제공하지 않습니다.

### Saved Forecast Evaluation

**예측 결과 파일**에서 **합성 형식 예시 열기**를 누르거나 [평가 예제](examples/replay-example-SYNTHETIC.json)를 선택합니다. **시간순 Replay**에서 대상 시각을 바꾸고, 전체 기간 비교가 필요하면 **전체 사후 평가**를 선택합니다. `DEMO-FARM`에서 `before`, `after`를 함께 선택하면 전체 기간의 공통 표본 10개에서 MAE 0.06과 0.02가 표시됩니다. 예제 단위는 상대 지수입니다.

### Synthetic Scenarios

**브라우저 합성 재생**에서 C1~C4의 시계열·전환 이벤트·비교 지표를 봅니다. **FastAPI 합성 재생**에서는 선택한 시점의 상태와 격자를 서버에서 받습니다. C2는 현재 지수, C3·C4는 현재 지수 또는 30분 모의 예측을 사용합니다. C4의 세정은 배출값에만 적용됩니다. 각 실험은 합성 입력과 시연 기준을 사용합니다.

## Receive Observations

기본 실행 중 새 PowerShell을 열고 프로젝트 루트에서 합성 센서 데이터를 전송합니다.

~~~powershell
.\backend\.venv\Scripts\python.exe scripts\send_observations.py
~~~

**관측·예측 3D 통합 → 관측 데이터 가져오기 · 배치 설정**에서 ID `SENSOR-MOCK`과 버전 `1`을 넣고 **센서 수신 기록 불러오기**를 누릅니다. 필요한 대상을 선택하고 **예측 API 연결**을 다시 누릅니다. 기본 DB는 `.runtime/telemetry.sqlite3`입니다. 수신 기록은 사용자가 조회할 때 갱신됩니다.

CSV는 서버 쪽 송신기로 읽습니다. `observed_at`과 `nh3` 열이 있는 파일과 메타데이터를 준비합니다. CSV에서 빈 NH₃ 값은 결측으로 저장합니다. [CSV 메타데이터 예시](examples/sensor-csv-manifest.json)

~~~powershell
.\backend\.venv\Scripts\python.exe scripts\send_observations.py --csv .\data\observations.csv --manifest .\data\sensor-manifest.json
~~~

## Change the Prediction Provider

기존 세션을 종료합니다. File 모드는 [파일 실행 설정 예시](launcher.file.example.json), HTTP 모드는 [HTTP 실행 설정 예시](launcher.http.example.json)를 `launcher.local.json`에 복사해 편집합니다. 필요한 인증 토큰은 시작 터미널의 `PREDICTOR_TOKEN` 환경변수에 넣습니다. 실행기 설정은 해당 JSON과 터미널의 환경변수를 읽습니다.

~~~powershell
.\stop.cmd
.\start.cmd --config launcher.local.json
~~~

화면의 API 주소는 기본값 `http://127.0.0.1:8000`으로 둡니다. 연결 대상 모델의 주소는 서버 설정에 적고, 화면의 모델 ID·버전·조건과 입력 이력을 실제 연동 규격과 맞춥니다. HTTP 예시의 포트 9000은 별도로 시작한 모델 서버를 가리킵니다. 화면 요청은 최대 8초, 실행기에서 설정하는 모델 API 요청은 최대 6초입니다.

저장 파일 예시는 기본 3D 화면과 데이터 식별자가 다릅니다. File 연결은 [저장 파일 예제의 정확한 요청](backend/PREDICTOR_GUIDE.md#file-provider)으로 확인할 수 있습니다. 예측 파일에 정확히 일치하는 항목이 없으면 오류가 반환됩니다.

## Stop and Troubleshoot

~~~powershell
.\status.cmd
.\stop.cmd
~~~

시작한 터미널에서 `Ctrl+C`로도 종료할 수 있습니다. 실행기는 자신이 시작한 API 프로세스만 종료합니다. 다른 프로그램이 8000 또는 4173을 사용 중이면 시작을 중단합니다.

| 증상 | 확인할 사항 |
| --- | --- |
| Python 환경 또는 `dist/`가 없음 | 소스로 받은 폴더인지 확인하고 `.\setup.cmd`를 실행합니다. |
| 실행 중 포트 충돌 | 이전 시작 터미널과 `.\status.cmd`로 정보를 확인합니다. |
| API 시작 실패 또는 시간 초과 | `Get-Content .runtime\api.log -Tail 40`으로 실행 경로, 마지막 로드 단계와 오류를 확인합니다. 이전 실행 로그는 `.runtime/api.previous.log`에 있습니다. |
| 예측 요청 실패 | 서버 설정, UI의 모델 ID·버전·조건, 요청의 기준 시각과 단위를 확인합니다. |
| 수신 기록이 비어 있음 | 송신 성공 여부와 화면의 데이터셋 ID·버전을 확인합니다. |

API 시작 제한은 기본 90초입니다. `.\start.cmd --startup-timeout 180`처럼 5~600초 범위에서 늘릴 수 있습니다. 약 30초가 지나도 로딩 중이면 API 작업자가 시작 지연을 진단할 Python 호출 스택을 로그에 남깁니다. 실행기를 강제 종료하면 API 프로세스가 남을 수 있으므로 정상 종료 명령을 사용합니다.

## Build and Check a Delivery ZIP

팀에 전달할 빌드는 `npm.cmd ci`와 `npm.cmd run build`를 마친 작업 폴더에서 생성합니다. 패키징 스크립트는 `backend/`, `examples/` 등 지정한 디렉터리의 파일을 폭넓게 수집합니다. 전달본은 깨끗한 소스 복제본에서 만들고, 보내기 전에 ZIP의 경로 목록에 예제와 공개 대상 파일만 들어 있는지 확인합니다.

~~~powershell
.\backend\.venv\Scripts\python.exe -m unittest backend.test_app backend.test_predictors backend.test_telemetry -v
.\backend\.venv\Scripts\python.exe scripts\package_release.py
~~~

생성된 `deliverables/pig-barn-digital-twin-release.zip`에는 `dist/`가 포함됩니다. 압축을 푼 `barn-simulator`에서 아래 명령을 실행합니다. 최초 Python 의존성 설치에는 인터넷이 필요합니다. Node.js는 소스를 다시 빌드할 때 사용합니다.

~~~powershell
py -3.12 -m venv backend\.venv
.\backend\.venv\Scripts\python.exe -m pip install -r backend\requirements-lock.txt
.\start.cmd
~~~

[모델과 수신 데이터 형식](backend/PREDICTOR_GUIDE.md)