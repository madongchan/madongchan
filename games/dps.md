<img src="img/y-gcover.png" width="100%" alt="DPS: 데스크탑 황혼 원정대. 2026년 8월부터 11월까지, 6명 팀에서 게임 클라이언트 개발">

[Steam 상점에서 보기](https://store.steampowered.com/app/5135440/)

https://github.com/user-attachments/assets/757ec473-6bc1-4913-a2e7-8f904e306f23

<img src="img/dps-map.png" width="100%" alt="데이터, 게임, 연결, 도구 네 묶음으로 본 DPS에서 만든 것">

## 1. 데이터

### 데이터 테이블

아이템, 공방, 상자, 업적 등의 정보를 구글 스프레드시트에 적고 게임이 읽어 씁니다. 게임을 시작할 때 표를 모두 불러오고, 다른 코드는 번호로 필요한 줄을 찾습니다.

<img src="img/dps-table.png" width="100%" alt="구글 시트의 표를 DataManager가 읽어 두고 번호로 찾아 게임에 쓰는 흐름">

표는 모두 22종이고, 버튼으로 시트를 받는 기능은 팀 공용 도구입니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `DataManager` | 시작할 때 표를 함께 읽음. 표마다 파일을 나누고 팀원과 나눠 만듦 |
| `ItemConfig`, `EquipmentConfig` | 아이템과 장비 |
| `CraftConfig`, `CubeLevelRange` | 제작과 합성 조건 |
| `CraftRandombag`, `ItemRandombag` | 제작과 상자의 뽑기 묶음 |

</details>

### 현지화

이 게임은 16개 언어를 지원하고, 번역한 문장은 구글 스프레드시트로 관리합니다. Unity 에디터에서 받기 버튼을 누르면 번역이 데이터 파일(SO)로 들어오고, 이어서 게임이 읽는 번역 표까지 자동으로 맞춥니다.

<img src="img/dps-loc.png" width="100%" alt="구글 시트에서 버튼으로 SO를 받으면 게임 글자까지 자동으로 바뀌는 흐름">

UI 글자에는 `AutoLocalizedText`를 붙이고, 목록에서 문장을 검색해 고르면 됩니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `LocalizationSyncBase` | SO가 바뀌면 StringTable에 추가, 수정, 삭제를 맞춤. 표마다 타입과 경로만 정하면 됨 |
| `LocalizationSyncGuard` | 컴파일 중이면 미루고, Key가 겹치면 멈춤 |
| `AutoLocalizedText` | 목록에서 문구를 검색해 고르면 언어에 맞게 바뀜 |
| `LocalizationPrune` | 시트에서 지운 뒤 남은 Key를 정리 |

</details>

### 폰트

유저가 고른 언어의 폰트만 불러오고, 언어를 바꾸면 이전 폰트를 메모리에서 내립니다.

<img src="img/dps-font.png" width="100%" alt="언어를 고르면 그 언어의 폰트만 불러오고 이전 폰트를 메모리에서 놓는 흐름">

글자와 드롭다운 목록의 폰트도 언어에 맞게 함께 바뀝니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `LocalizedFontHandler` | 지금 언어의 폰트 묶음을 불러오고 이전 묶음을 놓음 |
| `AutoLocalizedFont` | 글자마다 언어에 맞는 폰트로 바꿈 |
| `LocalizedDropdownFont` | 드롭다운 목록의 폰트를 바꿈 |

</details>

## 2. 게임

### 아이템

가방, 장비, 창고 등 아이템을 담는 곳이 다섯 군데입니다. 넣기, 빼기, 합치기, 정렬은 부모 클래스에 한 번만 구현하고 다섯 곳이 상속받습니다.

<img src="img/dps-item.png" width="100%" alt="ItemEntity를 BaseItemManager의 공통 규칙으로 다루고 창 다섯 곳이 상속하는 구조">

장소마다 다른 규칙만 따로 작성합니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `ItemEntity` | 종류, 개수, 고유 번호, 잠금, 박은 보석 |
| `BaseItemManager` | 넣기, 빼기, 합치기, 정렬 |
| `ItemManager` | 모든 칸을 소유. 입력, 이동, 저장, 프리셋을 파일로 나눔 |
| `BaseItemSlot` | 모든 창의 아이템 칸이 쓰는 그리기와 입력 |

</details>

### 공방과 상자

공방은 아이템을 합치고, 분해하고, 새로 만들고, 강화하는 곳입니다. 네 가지 기능이 재료 올리기와 실행 순서를 같은 코드로 씁니다. 전투에서 얻은 상자를 여는 기능도 만들었습니다.

<img src="img/dps-cube.png" width="100%" alt="재료 걸기, 결과 확정, 연출 순서">

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `CubeBasePopupView` | 탭 네 개의 공통 틀. 재료 규칙과 실행만 탭마다 다름 |
| `CubeRules` | 재료 규칙 하나가 함수 하나. 막히면 이유를 안내 |
| `ItemManager` | 공방을 닫아 두어도 도는 자동 합성 |
| `RollBag` | 합성, 제작, 상자가 함께 쓰는 뽑기 |
| `DropManager` | 상자 획득과 한 번에 열기 |

</details>

### 창과 팝업

다른 일을 하면서 바탕화면에 띄워 두는 게임입니다. Windows가 제공하는 Win32 API로 배경을 투명하게 만들고, 빈 곳을 클릭하면 뒤에 있는 프로그램이 클릭되게 했습니다.

<img src="img/dps-window.png" width="100%" alt="창을 놓으면 가장자리에 붙고 팝업이 세 열로 열리는 흐름">

창을 끌어 옮길 때는 위치를 바꾸는 요청을 모아 한 프레임에 한 번만 보냅니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `WindowHandler` | 창 위치, 배율, 모니터가 바뀔 때 보정 |
| `IWindowHost` | Windows 코드를 나눔. 에디터에서는 가짜 창으로 실행 |
| `WindowWin32MessageController` | 트레이 메뉴와 Windows 메시지 |
| `PopupLayoutHandler` | 팝업 세 열 배치와 함께 닫기 |

</details>

### 공용 UI

여러 화면이 함께 쓰는 아이템 설명 창, 단축키 안내, 확인 창 등을 만들었습니다.

<img src="img/dps-ui.png" width="100%" alt="입은 장비와 능력치를 비교하는 툴팁">

아이템 설명 창은 이름, 능력치 같은 조각을 미리 만들어 두고 아이템 종류에 맞게 이어 붙입니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `ItemTooltip` | 아이템 종류에 맞는 툴팁을 골라 조립 |
| `ItemShortcutGuide` | 지금 쓸 수 있는 단축키 안내 |
| `InfiniteScroll` | 로그 창에서 보이는 줄만 만들어 다시 씀 |
| `ConfirmPopup` | await 한 줄로 답을 받는 확인 창 |
| `ControlTutorialDirector` | 이미 해 본 조작은 건너뛰는 안내 |

</details>

## 3. 연결

### 저장과 서버

유저가 아이템을 옮기면 서버의 답을 기다리지 않고 화면에 바로 보여 줍니다. 서버가 거절하면 원래 자리로 되돌립니다.

<img src="img/dps-sync.png" width="100%" alt="조작이 화면에 바로 반영되고 파일과 서버에는 모아서 보내는 흐름">

저장의 기본 구조와 서버에 요청하는 코드는 팀원과 나눠 만들었습니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `SaveHub, SaveSlot` | 바뀐 종류만 파일로 저장하고, 못 읽으면 백업에서 복구 |
| `SyncManager` | 조작을 쌓아 두었다가 전송. 꺼져도 남음 |
| `ItemManager` | 서버가 거절하면 아이템을 원래 칸으로 되돌림 |

</details>

### Steam

업적, 유료 추가 컨텐츠(DLC), 유저끼리 아이템을 사고파는 장터를 게임에 연결했습니다.

<img src="img/dps-steam.png" width="100%" alt="업적, DLC, 무역, 우편">

스킨을 게임 안에서 결제하는 기능은 팀원과 함께 만들었습니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `AchievementManager` | 게임 기록으로 달성 판정 |
| `AchievementHandler` | Steam으로 전송. 실패하면 다시 보냄 |
| `DlcHandler` | 구매와 환불을 게임 중에 반영 |
| `TradeManager` | 아이템을 Steam 보관함으로 보냄 |
| `MailPopup` | 우편 미리 받기와 모두 받기 |

</details>

## 4. 도구

### 저장 형식 검사

저장 파일의 구조를 지난 출시 버전과 비교하는 에디터 창입니다. 기록하지 않은 변경이 있으면 빌드를 멈추고, 옛 저장을 새 구조로 바꾸는 코드의 틀을 만들어 줍니다.

<img src="img/dps-schema.png" width="100%" alt="저장 항목이 늘면 빌드를 멈추고 변환 단계를 만드는 흐름">

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `SaveSchemaHandler` | 저장 항목을 모아 배포한 형식과 비교하고 빌드를 검사 |
| `SaveSchemaWindow` | 바뀐 항목을 보여 주고 변환 단계를 만듦 |
| `GameSaveViewerWindow` | 저장 파일을 열어 보고 고침 |

</details>

### 전투 시뮬레이션

게임 난이도를 확인하려고 전투를 자동으로 여러 번 돌려, 어느 스테이지에서 자주 지는지 알려 주는 도구입니다.

<img src="img/dps-sim.png" width="100%" alt="조건을 정해 에디터 네 개로 나눠 돌리고 성공률을 합치는 흐름">

실제 게임의 전투 코드를 그대로 돌립니다. Unity 에디터 네 개가 나눠 실행합니다.

<details><summary>클래스 보기</summary>

| 클래스 | 하는 일 |
|:--|:--|
| `SimulationRunner` | 전투를 여러 판 돌리고 기록 |
| `SimulationWorkerHelper` | 에디터를 더 켜고 끔. Unity Multiplayer Play Mode 사용 |
| `SimulationJobStore` | 에디터끼리 할 일을 나눔 |
| `SimulationStatistics` | 성공률, 평균, 막히는 스테이지 |
| `CheatEditorWindow` | 원하는 캐릭터와 장비를 바로 만드는 창 |

</details>

## 가져다 쓴 것

동료가 만든 팀 공용 라이브러리를 썼습니다.

<details><summary>어디에 썼는지 보기</summary>

| 가져다 쓴 것 | 쓴 곳 |
|:--|:--|
| 시트 표 생성기 | 아이템, 공방, 업적 표를 버튼으로 받음 |
| `EventBus` | 아이템, 언어, 창이 바뀐 것을 다른 시스템에 알림 |
| `Singleton` | `ItemManager`, `DropManager`, `PopupLayoutHandler` |
| `UIStack` | 팝업을 열고 닫는 순서 |

그 밖에 UniTask, Unity Localization, Facepunch.Steamworks, PrimeTween을 썼습니다.

</details>

<sub>회사 소스 코드와 내부 도구 화면은 공개하지 않습니다. 게임 화면은 Steam 상점에 공개된 그림입니다.</sub>
