<img src="img/sh-cover.png" width="100%" alt="샴블즈: 종말의 후손들. 2024년 1월부터 12월까지, 7명 팀에서 게임 클라이언트 개발">

[Steam 상점에서 보기](https://store.steampowered.com/app/2289630/) · [공식 티저 영상](https://youtu.be/nS2DFa193OY)

<img src="img/sh-map.png" width="100%" alt="전투, 업적, 메뉴, 기록 네 묶음으로 본 만든 것">

## 1. 전투

### 보스 렉스

<img src="img/sh-boss.png" width="100%" alt="다음 행동을 예고하고 정한 순서대로 행동하는 보스">

약한 렉스와 본모습 렉스, 두 보스를 만들었습니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `Enemy_3029_Lex` | 본모습 렉스. 패턴마다 할 행동을 담아 두고 애니메이션에서 실행 |
| `Enemy_3028_Lex_Weak` | 약한 렉스 |
| `IBattleEnemy` | 모든 적이 따르는 틀. 팀원이 만듦 |

</details>

### 카드와 버프

<img src="img/sh-card.png" width="100%" alt="거친 갑옷 카드가 방어도 피격 이벤트를 듣고 적 모두에게 피해를 주는 흐름">

카드와 버프의 틀은 팀원이 만들었고, 그 위에 카드를 추가했습니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `Card_049_RoughArmor` | 거친 갑옷 카드 |
| `Buff_1049_RoughArmor` | 방어도가 깎이면 적 모두에게 피해 |
| `Card_632_NyanNyanPunch` | 공격한 뒤 「야옹!」 카드를 손에 만듦 |
| `Card_634_FallenSword` | 대상의 상태에 따라 손패의 카드 비용을 낮춤 |

</details>

## 2. 업적

### 업적 시스템

<img src="img/sh-ach.png" width="100%" alt="전투, 선택지, 엔딩에서 같은 호출로 업적을 저장하고 플랫폼에 보내는 구조">

업적을 저장하는 곳부터 도감 화면까지 만들었습니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `AchievementEventManager` | 진행도 올리기와 해금을 한곳에서 처리 |
| `AchievementDao` | 업적 정보와 진행도를 SQLite에서 읽고 저장 |
| `AchievementCollectionObject` | 도감의 업적 한 칸. 스포일러는 눌러야 보임 |

</details>

## 3. 메뉴

### DLC 상태

<img src="img/sh-dlc.png" width="100%" alt="DLC의 세 가지 상태">

옵션 화면에는 해상도, 텍스트 속도, 모바일 소리 전환을 더했습니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `DlcPopupButton` | 상태에 맞게 모양이 바뀌는 버튼 |
| `DlcDescriptionPopup` | DLC 설명 |
| `OptionPopup_PC` | 해상도 선택 |
| `SoundRerouter` | 소리 장치가 바뀌면 다시 연결 |

</details>

## 4. 기록

### 플레이 데이터

<img src="img/sh-data.png" width="100%" alt="지역 선택, 이벤트, 엔딩 기록을 수집 설정을 확인한 뒤 Unity Analytics로 보내는 흐름">

유저가 어디서 그만두는지 알아보는 데 썼습니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `UnityAnalyticsManager` | 이벤트 이름과 값을 정해 전송 |

</details>

## 가져다 쓴 것

동료가 만든 SQLite 관리 코드와 전투 틀을 썼습니다. 플랫폼 연동에는 Steamworks와 STOVE SDK를, 화면 움직임에는 DOTween을 썼습니다.

<sub>회사 소스 코드와 내부 도구 화면은 공개하지 않습니다. 게임 화면은 Steam 상점에 공개된 그림과 직접 찍은 화면이며, 그림 속 적은 설명을 돕는 예시입니다.</sub>
