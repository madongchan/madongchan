<img src="img/nametag-cover.png" width="100%" alt="이름표는 멈추지 않아! 2021년 9월부터 2022년 11월까지, 6명 팀의 팀장 겸 클라이언트 개발">

[유튜브에서 크게 보기](https://youtu.be/8IWXUfZWquc) · [저장소 보기](https://github.com/madongchan/NameTagGame)

https://github.com/user-attachments/assets/a431430f-ae83-446f-8cd3-02086379cda3

<img src="img/nametag-map.png" width="100%" alt="만든 것 세 묶음: 변신, 에어컨 보스, 청소기 보스">

## 1. 변신

### 네 가지 형태

<img src="img/nametag-mode.png" width="100%" alt="변신해도 같은 자리에서 이어 움직이는 흐름">

형태마다 이동과 공격이 달라 게임 오브젝트를 따로 두었습니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `MDC_PlayerModToggle` | 형태 하나만 켜고, 위치와 크기를 나머지에 복사 |
| `MDC_WaterGunPlayerMove`, `MDC_WaterGunAttack`, `MDC_WaterBullet` | 물총 이동, 물방울 발사 |
| `MDC_FanPlayerMove`, `MDC_FanAttack`, `MDC_FanJumpAttack`, `MDC_Wind` | 부채 이동, 바람, 점프 공격 |
| `MDC_ScissorsPlayerMove`, `MDC_ScissorsAttack`, `MDC_Cut` | 가위 이동, 자르기 판정 |

</details>

### 색칠

<img src="img/nametag-color.png" width="100%" alt="연필 색을 바꿔 같은 색 늪을 건너는 흐름">

늪의 색은 시작할 때 무작위로 정해지고, 같은 색 벽에는 붙을 수 있습니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `MDC_ColorChage` | 빨강, 초록, 파랑을 차례로 바꿈 |
| `MDC_ColorPlayerMove` | 늪과 벽의 색을 비교해 이동, 점프, 벽 붙기를 결정 |
| `MDC_Swape` | 늪의 색을 무작위로 정함 |

</details>

## 2. 에어컨 보스

### 바람과 지침

<img src="img/nametag-wind.png" width="100%" alt="에어컨 보스가 약풍이나 강풍을 뿜고 지치는 흐름">

지친 보스를 기절시키는 처리는 팀 코드입니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `MDC_WindBoss` | 약풍, 강풍, 지침을 애니메이션에 맞춰 반복 |
| `MDC_WindBarrier` | 바람이 부는 동안 장애물 생성 |
| `MDC_WindBarriersMove` | 바람 세기에 맞춘 속도. 먼지와 사탕 껍질은 물방울에 맞으면 튕겨 나감 |
| `MDC_WindBackGround` | 바람 세기에 맞춰 배경 바람 재생 |

</details>

## 3. 청소기 보스

### 색 맞추기

<img src="img/nametag-boss.png" width="100%" alt="보스와 같은 색 종이는 체력을 줄이고, 다른 색 종이는 탄막을 부르는 규칙">

돌아설 때 일정 확률로 색깔 벽이 내려옵니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `MDC_3StageBossMove` | 바닥 끝에서 방향과 색을 바꾸고, 맞은 종이의 색을 판정 |
| `MDC_MakerColor` | 보스의 현재 색을 화면 표식으로 알림 |
| `MDC_CliptPatten`, `MDC_ColorWallChageColor` | 색깔 벽과 클립이 나오는 패턴 |
| `MDC_BounceDustMove` | 보스가 던지는 먼지의 움직임 |

</details>

### 종이 장치

<img src="img/nametag-paper.png" width="100%" alt="물총으로 종이를 뽑아 거미줄에 모으고 부채 바람으로 발판을 뒤집는 흐름">

빨강, 초록, 파랑 장치가 따로 있습니다. 아래 표는 빨강 쪽 이름입니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `MDC_RedPaperdropping` | 물방울이 꼭지에 맞으면 종이를 떨어뜨림 |
| `MDC_RedGlueweb`, `MDC_RedPaperBunchSpowner` | 거미줄에 닿은 종이로 뭉치 생성 |
| `MDC_redPaperPiece` | 뭉치를 키우고, 다 큰 뭉치를 아래로 보냄 |
| `MDC_RedRotationPlatform` | 바람을 맞으면 발판을 뒤집음 |

</details>

### 탄막

<img src="img/nametag-bullet.png" width="100%" alt="발사할 때마다 시작 각도가 바뀌어 회전하는 탄막">

다른 색 종이를 맞히면 6.5초 동안 쏩니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `MDC_FireBullets` | 여러 방향으로 발사하고 시작 각도를 옮김 |
| `MDC_BulletPool` | 비활성 총알을 다시 쓰고, 없으면 생성 |
| `MDC_BossBullet` | 총알의 이동과 회전 |

</details>

## 가져다 쓴 것

- 그림: 그래픽 팀원 3명이 만든 게임 그림
- 코드: 클라이언트 팀원 2명의 코드(게임 관리, 스테이지 진행, 버튼 등)
- 외부 도구: iTween(발판 회전), Hierarchy 2(에디터)
- 그림 속 글꼴: 넥슨 Lv1 고딕

<sub>표지는 Google Play에 공개한 게임 그림입니다. 다른 그림은 게임 그림과 플레이 화면으로 다시 구성했고, 탄막의 각도는 설명용 예시입니다.</sub>
