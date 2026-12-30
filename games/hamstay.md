<img src="img/hamstay-cover.png" width="100%" alt="쪼꼬미즈 : 햄스테이. 1인 개발, 진행 중, Unity">

[브라우저에서 바로 해 보기](https://madongchan.github.io/hamster-house/) · [유튜브에서 크게 보기](https://youtu.be/gCIdtwZozxU)

https://github.com/user-attachments/assets/0d75eed1-43b5-487f-a3e9-fcc0d2c40825

<img src="img/hamstay-all.png" width="100%" alt="만든 것: 하숙집, 가게 놀이, 저장, 개발 도구">

## 1. 하숙집

### 하숙생 행동

<img src="img/hamstay-mind.png" width="100%" alt="쌓인 마음에 점수를 매겨 다음 할 일을 고르고 가구로 가서 쓰는 흐름">

주인공과 이웃이 같은 식을 쓰고 값만 다릅니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `RoomMind` | 마음, 시각, 최근, 성격, 거리, 상대를 곱해 다음 할 일을 고름 |
| `RoomErrands` | 고를 수 있는 가구를 모아 넘기고, 가구 앞까지 가는 길을 담음 |
| `Performer` | 가구에 올라앉아 그 가구에서 할 일을 보여 줌 |
| `FurnitureTraits` | 가구마다 쓰는 자세를 표 한 줄로 정함 |

</details>

### 방 돌리기

<img src="img/hamstay-turn.png" width="100%" alt="멈춘 방, 돌아가는 방, 다음 방향에서 멈춘 방">

멈추면 원래 도트 그림과 같게 보입니다.

<details><summary>클래스 보기</summary>

| 클래스, 파일 | 하는 일 |
|:--|:--|
| `HouseRoom` | 방을 90도씩 돌림 |
| `FurnitureTurner` | 도는 동안 가구를 입체로 바꾸고 뒤의 면부터 그림 |
| `turn_furniture.py` | 입체에 입힐 조각 그림과 자리를 만듦 |

</details>

## 2. 가게 놀이

### 놀이의 공통 틀

<img src="img/hamstay-cafe.png" width="100%" alt="손님 흐름, 갈아 끼우는 놀이, 마무리로 이어지는 구조">

새 놀이는 `CafeGame`을 이어받아 만듭니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `CafeFlow` | 손님이 오고 놀이를 거쳐 번 돈(톨)을 저장하기까지 진행 |
| `CafeGame` | 놀이가 채워야 하는 시작, 입력, 진행, 그리기 |
| `CafeTask` | 지금 할 손동작을 같은 자리의 팻말로 알림 |
| `CafeStage` | 놀이가 함께 쓰는 도트 그리기 판 |

</details>

### 재료 쌓기

<img src="img/hamstay-pile.png" width="100%" alt="재료를 놓으면 부딪히고 구르며 그릇에 쌓이는 흐름">

볼록한 조각을 이어 붙여 오목한 재료도 모양대로 쌓입니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `PileWorld` | 구르고 미끄러지고 기대는 계산 |
| `PileBody` | 볼록한 조각으로 이루어진 물건 하나 |
| `PileBowl` | 그릇에 재료를 떨어뜨리고 결과를 판단 |
| `PileGame` | 끌어 놓는 조작과 화면 |

</details>

## 3. 저장

### 저장 보호와 기기 변경

<img src="img/hamstay-save.png" width="100%" alt="저장이 망가졌을 때, 더 새 버전일 때, 읽지 못했을 때 뜨는 창">

서버 없이, 저장을 글자로 복사해 다른 휴대폰에 붙여 넣을 수도 있습니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `GameSaves` | 저장을 여는 한 곳. 결과에 따라 덮어쓰기를 막음 |
| `SaveAlert` | 까닭을 알리는 창 |
| `SaveCode` | 저장 파일을 글자로 바꾸고 되돌림 |
| `SaveMoveWindow` | 바꾸기 전에 어떤 저장인지 보여 주고 물음 |

</details>

## 4. 개발 도구

### 규칙과 화면 나누기

<img src="img/hamstay-rules.png" width="100%" alt="Unity 쪽 코드가 규칙을 부르고, 규칙은 EditMode 시험으로 확인하는 구조">

화면이 없어도 규칙을 확인할 수 있게 어셈블리를 나눴습니다.

<details><summary>클래스 보기</summary>

| 파일, 클래스 | 하는 일 |
|:--|:--|
| `JjokkomizHamstay.Rules.asmdef` | 규칙 어셈블리에서 Unity 엔진 참조를 끔 |
| `HouseTests`, `RoomMindTests` | 가구 놓기와 행동 고르기 확인 |
| `PileTests`, `SaveCodeTests` | 쌓기 계산과 저장 글자 확인 |

</details>

### 그림 검사

<img src="img/hamstay-art.png" width="100%" alt="도트 그림의 테두리, 눈, 투명도, 구멍과 크기를 재고 벗어난 그림을 알리는 흐름">

새 그림을 넣기 전에 돌리는 검사입니다.

<details><summary>파일 보기</summary>

| 파일 | 하는 일 |
|:--|:--|
| `art_check.py` | 테두리 색, 눈의 흰 빛, 반투명 도트를 재고 아래 두 검사를 함께 돌림 |
| `pinholes.py` | 테두리의 구멍 |
| `furniture_size.py` | 가구 크기 |

</details>

## 가져다 쓴 것

- [UniCore](https://github.com/madongchan/UniCore): 직접 만들어 공개한 공용 라이브러리. 저장 읽기와 쓰기에 씁니다.
- Unity (URP, Input System, In-App Purchasing), Google Mobile Ads
- 글꼴 Jua (SIL Open Font License)
- 일부 그림은 그림 생성 AI로 그린 뒤 도구로 다듬었습니다.

<sub>게임 코드는 비공개입니다. 그림의 화면은 개발 중에 찍은 것이라 지금 화면이나 웹 체험판과 다를 수 있습니다.</sub>
