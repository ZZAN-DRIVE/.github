# 짠드라이브 (ZZAN DRIVE)

[![Platform](https://img.shields.io/badge/Pleos_Connect-Android_Automotive_OS-002C5F?style=flat-square&logo=android&logoColor=white)](#tech-stack)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.0_%C2%B7_Pure_JVM_Core-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](#problem--architecture)
[![Unit Tests](https://img.shields.io/badge/Unit_Tests-140_Cases_(491_STT_Patterns)-059669?style=flat-square)](#verified-results)
[![E2E Verified](https://img.shields.io/badge/Real_SDK_E2E-12%2F12_%C2%B7_SDK_Checks_11%2F11-2563EB?style=flat-square)](#verified-results)
[![Release APK](https://img.shields.io/badge/Release_APK-98.9_MB_(%3C100_MB_AGSL_Opt)-007FA8?style=flat-square)](#verified-results)

> **"이동에 드는 돈 전체를 계산해 가장 이득인 선택을 캐릭터 음성으로 알려 주고, 차가 직접 확인한 절약액만큼 짠돌이·짠순이를 키우는 차량용 앱"**

**ZZAN-DRIVE**는 내연기관차·전기차 운전자의 주유비, 충전비, 우회 이동비, 통행료, 시간 가치까지 통합 계산해 음성으로 제안하고, **차량 데이터가 직접 검증한 실제 절약액**만 확정 정산해 캐릭터를 성장시키는 **Pleos Connect (Android Automotive OS)** 인포테인먼트 앱을 개발합니다.

---

## Problem & Architecture

기존 내비게이션과 유가·충전 앱은 단가 나열에 그쳐 우회 주행비·시간 가치를 반영한 실질 손익 판단, 주행 중 핸즈프리 UX, 그리고 실제 절약 여부 검증이 빠져 있습니다. 짠드라이브는 **5계층 분리 아키텍처**와 **실차 검증 기반 멱등 정산 원장**으로 이를 해결합니다.

![ZZAN DRIVE Architecture & Verified Savings Pipeline](https://raw.githubusercontent.com/ZZAN-DRIVE/.github/main/profile/assets/zzandrive_architecture.png)

### 핵심 설계 원칙

1. **예상과 확정의 엄격한 분리 (`R-01`)**: `Recommendation` 계층은 `Settlement`/`Character`를 직접 호출하지 않습니다. 차가 실제 주유·충전량(L/kWh)과 방문 장소(반경 300 m)를 확인한 뒤에만 추천 시점 스냅샷 기준으로 확정 정산합니다.
2. **Real SDK / Mock 교체형 5모듈 구조**: 순수 Kotlin JVM 모듈 `:core`는 Android·Pleos SDK에 의존하지 않아 수 초 내 140개 단위 테스트를 실행할 수 있으며, `:data:source-api` 뒤에서 `:data:source-pleos`(실차)와 `:data:source-mock`(시연)을 교체합니다. 모든 값에 `DataOrigin` 출처를 태깅해 UI에 표시합니다.
3. **주행 중 안전 우선 (`Application` 런타임)**: 핵심 런타임을 `ZzanApp`(`Application`)에 배치해 주행 중 시스템(`CarUxRestrictions`)이 화면을 가려도 감지·정산·On-Device 음성 대화가 중단되지 않습니다.

---

## Key Features

| 영역 | 핵심 기능 | 상세 구현 및 안전 규칙 |
|---|---|---|
| **실질 손익 계산** | 주유·충전 실질 비용 & 경로 총비용 비교 | 왕복 우회비·통행료 반영, 도로 5 km 후보 필터링. 목적지 도달 불가 시 경유 경로 총 지출 비교(2026년 최저시급 **10,320원/h** 시간가치 반영) |
| **핸즈프리 음성 UX** | 캐릭터별 On-Device TTS & 5초 STT | 짠돌이(`sanghyeok`)·짠순이(`haeun`) 화자 분리, 오디오 포커스 준수. 음성 답 예문 **491개** 규칙 해석, 명시적 `"응"` 동의 시에만 `NaviHelper` 경로 전달 (`R-20`) |
| **실차 검증 & 정산** | 충전·주유 자동 감지 & 기회비용 차감 | 정차 + 충전구/스위치 + 배터리 Wh 증가(≥ 1.0 kWh) 자동 감지, 반경 300 m 매칭. 승인 후 미방문 통과(300 m→500 m) 시 기회비용 차감. 로컬 JSONL 원장 멱등성 보장 (`R-08`) |
| **캐릭터 성장 & GPU 연출** | 11단계(Lv.0~10) 성장 & AGSL 셰이더 | 빈 지갑(0원) → 킹크랩(250,000원), 레벨 하락 금지, 정차 중(Gear P) 연출. 720×720 투명 WebP + **AGSL `RuntimeShader`** 실시간 번개/헤일로 게이지 |
| **운전 습관 패널티** | 급출발·급가속·공회전·과속 정산 *(시연)* | 공회전 >180s · 과속 >1.1×제한 · 급가속 주행 종료 시 1회 정산. 안전을 위해 **급제동은 차감 제외 (`R-31`)** |

---

## Verified Results

macOS (Apple Silicon) · **Pleos Connect Emulator 2.1.0 (`arm64-v8a`, 전기차 77.4 kWh)** 환경에서 자동화 스크립트로 재현 검증했습니다.

| 검증 항목 | 검증 방식 | 확인된 결과 |
|---|---|---|
| **핵심 도메인 단위 테스트** | `./gradlew :core:test` (JUnit 5, 순수 JVM) | **140개 테스트 통과** (산식·정산·감지·레벨·음성 해석 예문 **491개** 등) |
| **Pleos SDK 연동 자동 검사** | `./scripts/bootstrap.sh` (`verify-app.sh`) | **11/11 항목 통과** (Vehicle SOC 왕복, NaviHelper, On-Device TTS/STT, Location, UX 제한) |
| **실제 차량 데이터 E2E 검증** | `./scripts/e2e-scenario-b.sh` | **12/12 체크 통과** (배터리 25% → 추천·승인·내비 → +40 kWh 감지 → **2,323원** 확정 → Lv.2→3 → 재실행 멱등성) |
| **자동 시연 시나리오** | `./scripts/demo.sh` | **10개 시나리오** 로그 자동 검증 (충전·주유·원거리·건너뛰기·기회비용·운전습관·주행중 음성·레벨업) |
| **APK 경량화 & 셰이더 정밀도** | AGSL `RuntimeShader` + 12fps 재인코딩 | 132클립 **684 MB** → **Release APK 98.9 MB** (<100 MB 제한 충족, v2/v3 서명). 번개 경계 오차 **0~1 px** |
| **차량 UI 시인성·색각 검증** | 현대 CI 글래스모피즘 팔레트 계산 | 가장 진한 배경 기준 **글자 4.5:1+ · 그래프 3:1+**, 적·녹 색각 이상 **OKLab ΔE 11+** |

> **데이터 출처 투명성**: 배터리·충전구·충전 스위치·기어·위치·TTS·STT·NaviHelper는 Pleos SDK 실측으로 동작합니다. 유가·충전 단가, 도로 거리, 출발 전 경로, 연료 잔량(시연 A · 전기차 에뮬레이터 미지원), 운전 습관 속도/제한속도(시연 C)는 Mock/예시 데이터로 구현되어 있으며 UI 상단 바에 출처를 명시합니다.

---

## Tech Stack

`Kotlin 2.0.0` · `Pleos Connect (Android Automotive OS)` · `Pleos SDK (Vehicle 2.3.2 · NaviHelper 3.0.5 · On-Device TTS/STT 3.3.1 · FusedLocation 1.1.3)` · `AGSL RuntimeShader (RenderEffect)` · `JUnit 5` · `Local JSONL Ledger`

---

## Repository & Team

- **[`ZZAN-DRIVE/zzan-drive-pleos`](https://github.com/ZZAN-DRIVE/zzan-drive-pleos)** — 앱 전체 소스(`:app`, `:core`, `:data:source-api/pleos/mock`), 구현 명세(`spec.md`), 자동 검증 스크립트, Release APK
- **Team**: **ZzanFamily** (`ZZAN-DRIVE`) — 현대자동차그룹 차량용 앱 개발 공모전 출품 팀
