<img src="img/papa-cover.png" width="100%" alt="We're Here, Papa. 2023년 7월부터 2025년 2월까지, 5명 팀에서 게임 클라이언트 개발">

[Steam 상점에서 보기](https://store.steampowered.com/app/3297360/) · [소개 영상](https://www.youtube.com/watch?v=1xOQ37HIguE)

<img src="img/papa-map.png" width="100%" alt="손, 귀신, 연출, 자막 네 묶음으로 본 만든 것">

## 1. 손

### 잡기와 놓기

<img src="img/papa-grab.png" width="100%" alt="손에 닿은 물건을 찾아 목록에 넣고, 손을 펴면 모두 놓는 흐름">

하나만 기억하던 것을 목록으로 바꿔, 겹쳐 잡은 물건도 모두 떨어집니다.

<details><summary>블루프린트 보기</summary>

| 블루프린트 | 하는 일 |
|:--|:--|
| `Grab Sphere Right` | 손 둘레의 공. 겹친 물건을 찾음 |
| `Grip Object by Interface` | 잡을 수 있는 물건만 손에 붙임 (플러그인 함수) |
| `Grab R` | 오른손이 잡은 물건 목록 |
| `Drop Object by Interface` | 목록을 돌며 하나씩 놓음 (플러그인 함수) |

</details>

### 스마트폰

<img src="img/papa-phone.png" width="100%" alt="스마트폰을 손에 붙이고 카메라 불빛으로 주변을 비추는 모습">

같은 손으로 열쇠를 집어 자물쇠를 여는 장치도 만들었습니다.

## 2. 귀신

### 추적

<img src="img/papa-chase.png" width="100%" alt="할 일을 고르고, 길을 찾고, 추격 애니메이션으로 달려오는 흐름">

이동은 추격 애니메이션의 루트 모션에 맡겨, 이동 명령과 겹치지 않게 했습니다.

## 3. 연출

### 이벤트

<img src="img/papa-event.png" width="100%" alt="플레이어가 정해 둔 상자 안에 들어가면 컷신과 이벤트가 시작되는 흐름">

컷신과 이벤트를 모두 같은 방법으로 시작합니다.

### 부딪히는 소리

<img src="img/papa-sound.png" width="100%" alt="물건이 부딪힌 속도와 재질을 보고 맞는 소리를 재생하는 흐름">

물리 시스템의 충돌 정보를 소리에 연결했습니다.

## 4. 자막

### 13개 언어 자막

<img src="img/papa-sub.png" width="100%" alt="번호로 자막 표에서 문장을 찾아 말하는 인물의 자막 칸에 띄우는 흐름">

출시 뒤 자막 요청을 받고 만들었습니다. 문장은 표만 고치면 바뀝니다.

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
