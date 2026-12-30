<img src="img/tged-cover.png" width="100%" alt="역대급 영지 설계사: 촤라락 디펜스. 2026년 3월부터 8월까지, 8명 팀에서 게임 클라이언트 개발">

[Google Play에서 보기](https://play.google.com/store/apps/details?id=com.detailgames.tged)

<img src="img/tged-map.png" width="100%" alt="도전, 성장, 순위와 보상, 로비, 배포 다섯 묶음으로 본 만든 것">

## 1. 도전

### 도전 탭

<img src="img/tged-tab.png" width="100%" alt="레이드, 대진격, 진지 방어가 같은 인터페이스로 도전 탭에 카드를 넣는 구조">

컨텐츠 하나가 실패해도 나머지 카드는 그대로 보입니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `IChallengeContentHandler` | 카드 만들기, 새로고침 뒤 처리, 시간 갱신, 화면 정리 |
| `RaidHandler` | 레이드 카드와 시즌 영웅, 버프 결정 연출. 팀원과 나눠 만듦 |
| `FortressHandler` | 진지 방어 카드와 점수, 순위, 시즌 연출 |
| `GrandAdvanceHandler` | 대진격 카드 |

</details>

### 진지 방어

<img src="img/tged-fort.png" width="100%" alt="날마다 전장 자리를 새로 놓고 그날은 그대로 두는 모습">

팀 편성과 전투 시작은 팀원이 만들었습니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `FortressPopup` | 지역마다 전장 칸을 배치하고 저장 |
| `FortressBattleSpot` | 전장 칸 하나 |
| `FortressContentPopup` | 고른 전장의 상세 정보 |
| `FortressRewardPopup` | 일일, 시즌 보상 |

</details>

### 게릴라 매치

<img src="img/tged-guer.png" width="100%" alt="상대 목록, 로비 복귀 뒤 결과 판정, 세 가지 마무리 연출">

시작부터 끝날 때까지의 화면과 연출을 맡았습니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `GuerrillaHandler` | 상대와 스테이지 표시, 결과에 따른 연출, 광고 재도전 |
| `GuerrillaHelper` | 진행 정보와 서버 요청 |
| `GuerrillaWinningStreakProductPopup` | 연승 연출 |

</details>

## 2. 성장

### 속성 연구

<img src="img/tged-grow.png" width="100%" alt="긴 연구 목록에서 다음에 배울 칸으로 바로 이동하는 흐름">

속성마다 단계별로 연구하는 화면입니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `ElementalGrowthView` | 목록, 이동, 게이지, 속성별 합계 |
| `ElementalGrowthSlot` | 연구 칸 하나 |
| `GrowthHelper` | 단계와 해금 계산 |
| `GrowthView` | 성장 탭 전환 |

</details>

## 3. 순위와 보상

### 랭킹

<img src="img/tged-rank.png" width="100%" alt="네 가지 순위를 RankSlot 하나로 보여 주는 구조">

대진격은 시즌 결과와 순위 화면 일부를 맡았습니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `ChallengeRankPopup` | 순위 탭과 받은 순위 보관 |
| `RankSlot` | 순위 한 줄. 기록 종류마다 채우는 방법만 다름 |
| `UserFormationInfo` | 그 유저가 편성한 팀 |
| `GrandAdvanceFactionBuffRankPopup` | 대진격 진영 버프 순위 |

</details>

### 보상 설명

<img src="img/tged-goods.png" width="100%" alt="보상 칸을 누르면 설명 말풍선이 화면 안에 뜨는 모습">

여러 창의 보상 칸이 같은 설명 창을 씁니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `GoodsDetailPopup` | 이름과 설명을 불러와 화면 안으로 위치 보정 |
| `ChallengeRewardSlot` | 레이드와 진지 방어의 보상 칸 |
| `ToastObtainBuffPopup` | 얻은 버프 알림 |

</details>

## 4. 로비

### 움직이는 영웅

<img src="img/tged-lobby.png" width="100%" alt="영웅을 누르면 행동 하나를 뽑아 재생하는 흐름">

어떤 행동이 얼마나 자주 나올지는 표에서 정합니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `UserCharacter` | 행동 뽑기, 재생, 멈추기 |
| `CharacterLobbyProduct` | 영웅별 행동 표 |
| `UnitArrangeHelper` | 영웅을 눌렀을 때 행동 시작 |

</details>

## 5. 배포

### CDN

<img src="img/tged-cdn.png" width="100%" alt="게임 리소스를 Addressables 번들로 빌드해 CDN에 올리고 게임이 내려받는 흐름">

2026년 6월부터 맡았고, 게임이 내려받는 코드는 팀원이 만들었습니다.

<details><summary>한 일 보기</summary>

| 일 | 내용 |
|:--|:--|
| 브랜치 | 버전마다 브랜치를 나누고 작업을 모음 |
| 번들 | Addressables 번들을 빌드해 CDN에 올림 |
| 내부 테스트 | Android 빌드를 만들어 Google Play 내부 테스트에 올림 |
| 핫픽스 | 고친 커밋만 옮긴 브랜치로 따로 빌드 |

</details>

## 가져다 쓴 것

동료가 만든 재활용 스크롤 `InfiniteScroll`과 서버 요청 코드를 썼고, 비동기 처리에는 UniTask를 썼습니다.

<sub>회사 소스 코드와 내부 도구 화면은 공개하지 않습니다. 게임 화면은 상점 그림과 직접 찍은 화면입니다.</sub>
