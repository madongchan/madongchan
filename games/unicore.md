<img src="img/unicore-cover.png" width="100%" alt="UniCore 표지. 진행 중인 개인 작업, C#과 Unity 6">

[저장소 보기](https://github.com/madongchan/UniCore)

게임을 만들 때마다 다시 짜던 저장, 화면, UI, 소리 코드를 모은 Unity 라이브러리입니다.

<img src="img/unicore-map.png" width="100%" alt="저장과 시간, 화면, 반복 부품 세 묶음">

## 1. 저장과 시간

### 저장

저장하는 도중에 게임이 꺼져도 이전 파일이 남도록, 임시 파일에 먼저 쓴 뒤 교체합니다. 파일을 읽지 못하면 백업에서 복구합니다.

<img src="img/unicore-save.png" width="100%" alt="MarkDirty를 부르면 저장하고, 본 파일이 깨지면 백업을 읽는 흐름">

더 새로운 버전에서 만든 저장은 덮어쓰지 않습니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `SaveStore<T>` | 바뀐 데이터를 모아 쓰고, 읽지 못하면 백업에서 복구 |
| `SaveFiles` | 임시 파일에 쓴 뒤 본 파일과 `.bak`을 교체 |
| `SaveRunner` | 일시정지, 포커스 잃음, 종료 때 바로 저장 |

</details>

### 하트 충전

모바일 게임에서 시간이 지나면 하나씩 차는 하트를 계산합니다. 게임을 꺼 둔 시간도 더해 줍니다.

<img src="img/unicore-time.png" width="100%" alt="꺼 둔 시간만큼 하트가 차는 흐름">

기기 시계를 과거로 돌리면 하트를 더하거나 빼지 않고, 그 시각부터 다시 셉니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `RefillTimer` | 지난 시간만큼 채우고 남는 시간은 넘김 |
| `RefillState` | 저장해 두는 개수와 기준 시각 |
| `OfflineTimer` | 꺼 둔 시간을 최대값 안에서 잼 |

</details>

## 2. 화면

### 팝업

「정말 삭제할까요?」 같은 창을 띄우고 유저의 답을 코드 한 줄(`await`)로 받습니다.

<img src="img/unicore-popup.png" width="100%" alt="팝업을 열고 확인인지 아닌지 답을 받는 흐름">

뒤로 가기를 처리할 때 `HandleBack`을 부르면 맨 위에 열린 창부터 닫힙니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `PopupStack` | 열린 팝업을 순서대로 관리 |
| `Popup` | `Confirm` 또는 `Close`로 닫힘 |

</details>

### 화면 전환

화면을 어둡게 덮은 동안 다음 화면을 불러오고, 준비가 끝나면 다시 보여 줍니다. 덮여 있을 때는 유저의 터치를 막습니다.

<img src="img/unicore-cover-screen.png" width="100%" alt="화면을 덮고 일을 한 뒤 다시 여는 흐름">

Unity 씬을 바꿀 때는 `TryLoadAsync`를 부릅니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `ScreenTransition` | 덮고, 일을 기다리고, 다시 엶 |
| `InputBlocker` | 덮은 동안 입력을 막음 |
| `OverlayCanvas` | 덮는 화면을 만듦 |

</details>

## 3. 오브젝트 풀과 소리

### 오브젝트 풀

총알처럼 자주 생기고 사라지는 물체를 매번 새로 만들지 않고 다시 씁니다.

<img src="img/unicore-pool.png" width="100%" alt="풀에서 꺼내 쓰고 돌려주는 흐름">

다 쓴 물체를 두 번 돌려주면 바로 오류로 알려 줍니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `PrefabPool<T>` | 미리 만들기, 꺼내기, 돌려받기 |
| `IPoolable` | 꺼낼 때와 돌려줄 때 알림 |

</details>

### 소리

효과음과 배경음을 재생합니다. 동시에 낼 수 있는 효과음이 가득 차면 가장 오래된 소리부터 바꿉니다.

<img src="img/unicore-sound.png" width="100%" alt="효과음 자리가 차면 가장 오래된 소리를 새 소리로 바꾸는 흐름">

음량 설정을 저장하는 일은 게임 쪽에서 합니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `SoundPlayer` | 효과음 자리 배분, 배경음 교체와 페이드 |
| `SoundSettings` | 이름, 클립, 음량 목록을 담는 에셋 |
| `SoundEntry` | 소리 하나의 설정과 동시 재생 수 |

</details>

## 가져다 쓴 것

- Unity 기능: uGUI, 오디오, JsonUtility
- 그림 글꼴: Noto Sans KR, Consolas

<sub>그림은 저장소 데모의 화면 모양과 도트 고양이를 옮겨 새로 그렸습니다. 파일 이름, 하트 개수, 소리 목록은 설명용 예시입니다.</sub>
