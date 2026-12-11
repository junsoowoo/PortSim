# PortSim

부산항 신항 7부두(DGT)를 참고해 컨테이너 하역·운반·적재를 재현하는 **Unreal Engine 5.6 기반 항만 자동화 시뮬레이터**입니다. 웹 관제에서 장비 상태를 조회하고, 시뮬레이션에 고장을 발생시켜 작업 보류부터 복구까지 확인할 수 있습니다.

[![Unreal Engine에서 실행한 PortSim 항만 전경](Document/Planning/Presentations/terminal-overview.jpg)](Document/Planning/Presentations/KakaoTalk_20261117_202227457.mp4)

[정상 운송 시연](Document/Planning/Presentations/KakaoTalk_20261117_202227457.mp4) · [웹 관제 시연](Document/Planning/Presentations/KakaoTalk_20261117_202229038.mp4) · [기술 문서](Document/README.md)

## 주요 기능

| 기능 | 확인할 수 있는 동작 |
| --- | --- |
| 항만 물류 | 안벽 크레인(STS)이 선박에서 컨테이너를 내려 무인운반차(AGV)에 인계하고, 야드 크레인(RMG)이 지정 슬롯에 적재합니다. 선적은 역방향으로 진행합니다. |
| 장비·환경 시뮬레이션 | 가상 센서로 정렬·잠금·하중을 확인합니다. 바람·파랑·강수 등 환경 설정이 장비와 화물의 움직임에 반영됩니다. |
| 웹 관제와 복구 | Node.js 기반 대시보드에서 엔진의 장비·화물 상태를 조회하고, 장비 고장과 복구 시나리오를 실행합니다. |

## 개인 기여 — 한준수 (`junsoowoo`)

- [돌발상황 제어와 자동 복구](https://github.com/junsoowoo/PortSim/commit/66a6414)에서 웹 명령과 엔진 상태를 연결하고, 오류 해제·작업 재개·후속 완료가 각각 기록되도록 구현했습니다. [통합 시험 코드](https://github.com/junsoowoo/PortSim/commit/309f13c)도 추가했습니다.
- [AGV 도로 통제 해제 후 운행 재개](https://github.com/junsoowoo/PortSim/commit/a730a1ff89a35b18cc5f9106b98334041c1dc9f6)에서 해제된 구역에 연결된 대기 차량과 후속 대기열만 즉시 재계획하도록 수정했습니다. 별도 차단 구역이나 물리적으로 가로막힌 차량에는 기존 정지 조건을 유지합니다.

## Windows에서 실행

저장소를 받은 뒤 **Unreal Engine 5.6**과 **Node.js**를 준비합니다. UE C++ 빌드 도구가 필요한 경우 [빌드 스크립트](PortSim/Scripts/BuildPortSim.ps1)를 참고하세요.

| 실행 파일 | 동작 |
| --- | --- |
| `StartPortSim.cmd` | UE 에디터와 로컬 관제 서버를 엽니다. 에디터에서 **Play**를 눌러 시뮬레이션을 시작합니다. |
| `StartDashboard.cmd` | 관제 서버만 엽니다. 기본 주소는 `http://127.0.0.1:4173`입니다. 실시간 상태를 보려면 엔진을 함께 실행하세요. |

UE나 Node.js 설치 경로를 직접 지정해야 할 경우 [실행 스크립트](PortSim/Scripts/LaunchPortSim.ps1)와 [대시보드 실행 안내](Dashboard/README.md#실행)를 참고하세요.

## 테스트와 구현 범위

```powershell
npm --prefix Dashboard test
./PortSim/Scripts/TestSTS.ps1 -Mode Faults
```

- **AGV 재개 회귀 시험** — UE 자동화에서 `PortSim.Traffic.RoadReopeningResumesWaitingAGVs`를 실행합니다. 도로 해제 뒤 영향받은 대기열의 재계획, 독립된 차단 구역의 유지, 물리 장애물 제거 후 주행 재개를 검사합니다. [시험 코드](PortSim/Source/PortSim/AGVRoadRecoveryTests.cpp)
- **검증 범위** — 장비·센서 입력은 시뮬레이션에서 생성합니다. 공개 장비 사양과 모델 가정은 기술 문서에 적었으며, 테스트 결과는 해당 시나리오와 설정에 해당합니다.

[현재 구현](Document/Planning/ImplementationStatus.md) · [향후 계획](Document/Planning/ImplementationRoadmap.md) · [항만 배치 기준](Document/STS/LegacyDGTLayout.md) · [STS 모델과 가정](Document/STS/DynamicsModel.md) · [돌발상황 검증](Document/Safety/LiveIncidentManagement.md) · [기상 운전 조건](Document/Environment/WeatherOperations.md) · [돌풍·파랑 모델 코드](PortSim/Source/PortSim/PortEnvironmentComponent.cpp)
