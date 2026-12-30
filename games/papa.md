<img src="img/papa-cover.png" width="100%" alt="We're Here, Papa. 2023년 7월부터 2025년 2월까지, 5명 팀에서 게임 클라이언트 개발">

[Steam 상점에서 보기](https://store.steampowered.com/app/3297360/)

<img src="img/papa-map.png" width="100%" alt="손, 귀신, 연출, 자막 네 묶음으로 본 만든 것">

## 1. 손

### 물건 잡기

VR 컨트롤러로 물건을 집고 놓는 기능입니다. 손 둘레의 공 모양 영역이 닿은 물건을 찾고, 잡은 물건을 배열에 담아 여러 개를 함께 잡고 놓을 수 있습니다.

<img src="img/papa-grab.png" width="100%" alt="손에 닿은 물건을 찾아 목록에 넣고, 손을 펴면 모두 놓는 흐름">

<details><summary>블루프린트 보기</summary>

| 블루프린트 | 하는 일 |
|:--|:--|
| `Grab Sphere Right` | 손 둘레의 공. 겹친 물건을 찾음 |
| `Grip Object by Interface` | 잡을 수 있는 물건만 손에 붙임 (플러그인 함수) |
| `Grab R` | 오른손이 잡은 물건 목록 |
| `Drop Object by Interface` | 목록을 돌며 하나씩 놓음 (플러그인 함수) |

</details>

### 스마트폰

게임 속 스마트폰을 손에 쥐고 카메라 불빛으로 어두운 하수도를 비춥니다.

<img src="img/papa-phone.png" width="100%" alt="스마트폰을 손에 붙이고 카메라 불빛으로 주변을 비추는 모습">

열쇠를 집어 자물쇠를 여는 장치도 만들었습니다.


## 2. 귀신

### 추적

플레이어를 찾아 쫓아오는 귀신입니다. 언리얼의 Behavior Tree로 다음 행동을 고르고, NavMesh로 플레이어까지 가는 길을 찾게 했습니다.

<img src="img/papa-chase.png" width="100%" alt="할 일을 고르고, 길을 찾고, 추격 애니메이션으로 달려오는 흐름">

이동 명령과 애니메이션이 겹치지 않도록, 실제 이동은 추격 애니메이션(루트 모션)에 맡겼습니다.


## 3. 연출

### 이벤트

플레이어가 정해 둔 자리에 들어서면 컷신이나 이벤트가 시작됩니다.

<img src="img/papa-event.png" width="100%" alt="플레이어가 정해 둔 상자 안에 들어가면 컷신과 이벤트가 시작되는 흐름">


### 부딪히는 소리

물건이 부딪힌 속도와 재질에 따라 다른 소리가 납니다. 언리얼 물리 기능이 알려 주는 충돌 정보를 받아 소리를 고릅니다.

<img src="img/papa-sound.png" width="100%" alt="물건이 부딪힌 속도와 재질을 보고 맞는 소리를 재생하는 흐름">


## 4. 자막

### 13개 언어 자막

자막 문장을 데이터 테이블에 모아 두고, 유저가 고른 언어의 문장을 찾아 목소리와 함께 보여 줍니다.

<img src="img/papa-sub.png" width="100%" alt="번호로 자막 표에서 문장을 찾아 말하는 인물의 자막 칸에 띄우는 흐름">

번역은 테이블만 고치면 바뀝니다.

<details><summary>블루프린트 보기</summary>

| 블루프린트 | 하는 일 |
|:--|:--|
| `Set Subtitle` | 시간, 인물, 번호, 목소리를 받아 자막 한 줄을 띄움 |
| `Get Data Table Column as String` | 지금 언어의 열을 읽음 (엔진 함수) |
| `SubTitleState` | 플레이어, 911, 귀신, 임무로 자막 칸을 나눔 |
| `Play Voice` | 자막에 맞는 목소리 재생 |

</details>

## 가져다 쓴 것

VR 손 동작의 바탕은 VR Expansion Plugin과 Oculus SDK입니다. 모델, 애니메이션, 배경은 그래픽 팀원 3명이 맡았습니다.

<sub>당시 작업 기록과 블루프린트 화면을 보고 정리했습니다. 참여 기간에는 입사 전후의 팀 활동이 들어 있습니다. 게임 화면은 Steam 상점과 작업 화면이며, 잘 보이게 밝게 했습니다. 귀신의 길, 물건 목록, 자막 문장은 설명을 위한 예시입니다.</sub>
