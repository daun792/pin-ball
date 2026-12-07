# Battle Bounce

핀볼 발사로 유닛을 소환하고 합성·성장시켜 웨이브 전투를 진행하는 Unity 게임입니다.

[🎮 웹에서 플레이](https://ssafy-nhn.github.io/pin-ball/) · [팀 원본 저장소](https://github.com/SSAFY-NHN/pin-ball) · [작업 커밋](https://github.com/SSAFY-NHN/pin-ball/commits/main/?author=daun792)

## 프로젝트 소개

| 항목 | 내용 |
| --- | --- |
| 엔진 / 언어 | Unity 6000.0.79f1 / C# |
| 플레이 | WebGL |
| 핵심 흐름 | 공 발사 → 유닛 소환 → 합성·성장 → 웨이브 전투 |
| 주요 작업 | 유닛 진화와 합성, 첫 플레이 튜토리얼, WebGL 빌드 |

골인 지점에 따라 다른 유닛을 소환하고, 자석으로 공의 궤적을 조절합니다. 모은 유닛을 합성하고 아이템을 준비해 전투에 들어갑니다.

![궁수 캐릭터 공격 미리보기](previews/Cat1_archer_Tiny32_Attack.gif)

## 주요 기능

- 발사와 자석을 이용한 핀볼 플레이, 골인 지점별 유닛 소환
- 아군 유닛 합성과 직업 계열별 성장
- 아이템 상점과 웨이브 전투
- 첫 플레이 시 소환·합성·아이템 사용 순서를 안내하는 튜토리얼

## 담당한 구현

### 첫 플레이 튜토리얼

게임을 처음 실행한 플레이어가 골인 지점과 자석의 역할을 이해하고, 유닛 두 개를 소환해 합성한 다음 포션 구매와 웨이브 시작까지 경험하도록 안내합니다.

튜토리얼 순서는 `TutorialProgress`에서 상태로 관리하고, `TutorialManager`는 유닛 소환·합성·구매·탭 변경 이벤트를 받아 다음 안내로 진행합니다. 건너뛰기와 최대 진행 시간, 완료 기록을 두어 안내에서 빠져나올 수 있게 했습니다. 에디터에서는 완료 기록을 지우도록 되어 있으므로 일반 실행과 동작이 다를 수 있습니다.

[진행 상태 코드](pin-ball/Assets/02.%20Scripts/Tutorial/TutorialProgress.cs) · [튜토리얼 매니저](pin-ball/Assets/02.%20Scripts/Tutorial/TutorialManager.cs) · [구현 커밋](https://github.com/SSAFY-NHN/pin-ball/commit/4bce7c1fff03a5506e2bd23a093c811b8925bad0)

### 아군 합성과 진화

동일 계열 유닛의 합성에서 직업이 달라도 계열을 확인하고, 더 높은 단계의 직업 또는 대상 직업을 결과에 반영하도록 합성 판단을 수정했습니다. 합성 시 유닛을 예약하고, 다음 직업 후보를 데이터에서 조회합니다. 직업 단계에 따른 결과를 확인하는 테스트도 함께 변경했습니다.

[합성 서비스](pin-ball/Assets/02.%20Scripts/Battle/Units/UnitMergeService.cs) · [관련 변경과 테스트](https://github.com/SSAFY-NHN/pin-ball/commit/6641fd9a734ab231ecfb0c1156bfa76cef0c31cd) · [2단계 진화 작업](https://github.com/SSAFY-NHN/pin-ball/commit/a9b3d07e847243570bda60a1c27fca75d7756808)

### 빌드와 개선

WebGL 빌드 갱신, 전투 배치 범위와 적 생성 거리 수정, 진화 애니메이션 연결 등에 참여했습니다. 전체 변경은 위 작업 커밋에서 확인할 수 있습니다.

## 실행 방법

- 설치 없이 확인: [WebGL 플레이 페이지](https://ssafy-nhn.github.io/pin-ball/)
- 편집: Unity Hub에서 저장소 안의 `pin-ball` 폴더를 프로젝트로 열고 Unity **6000.0.79f1**을 사용합니다.

이 README를 작성하며 게임을 직접 실행하거나 Unity 테스트를 다시 수행하지는 않았습니다. [튜토리얼 작업 기록](pin-ball/docs/2026-08-10-first-run-tutorial-ai-usage.md)에는 당시 AI 활용과 검증 범위가 기록되어 있습니다.
