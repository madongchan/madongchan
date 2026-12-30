![banner](https://github.com/madongchan/madongchan/assets/63357336/b57da0f9-1dc7-4b45-b7ca-7112e56e2845)

# 마동찬

Steam과 모바일 게임의 출시와 라이브 운영을 경험한 Unity 게임 클라이언트 개발자입니다. 게임마다 다시 짜던 코드는 [UniCore](https://github.com/madongchan/UniCore)로 묶어 공개했습니다.

| | |
|:--|:--|
| **연락처** | [mdc0078@gmail.com](mailto:mdc0078@gmail.com) |
| **블로그** | [onesside-world.tistory.com](https://onesside-world.tistory.com/) |
| **출시한 게임** | [DPS](https://github.com/madongchan/madongchan/blob/main/games/dps.md) · [촤라락 디펜스](https://github.com/madongchan/madongchan/blob/main/games/tged.md) · [샴블즈](https://github.com/madongchan/madongchan/blob/main/games/shambles.md) · [We're Here, Papa](https://github.com/madongchan/madongchan/blob/main/games/papa.md) · [이름표는 멈추지 않아!](https://github.com/madongchan/madongchan/blob/main/games/nametag.md) |
| **개인 작업** | [쪼꼬미즈](https://github.com/madongchan/madongchan/blob/main/games/hamstay.md) · [UniCore](https://github.com/madongchan/madongchan/blob/main/games/unicore.md) · [DirectX 11](https://github.com/madongchan/madongchan/blob/main/games/dx11.md) |
| **공부 기록** | [Unity-Practice](https://github.com/madongchan/Unity-Practice) 멀티플레이와 디자인 패턴 · [Algorithm-Practice](https://github.com/madongchan/Algorithm-Practice) 알고리즘 풀이 |

## 경력

### 디테일게임즈 · 게임 클라이언트 개발

2026.03 ~ 2026.11

<table>
<tr>
<td width="42%" valign="top"><a href="https://github.com/madongchan/madongchan/blob/main/games/dps.md"><img src="docs/dps.gif" width="100%" alt="DPS: 데스크탑 황혼 원정대"></a>
<h4><a href="https://github.com/madongchan/madongchan/blob/main/games/dps.md">DPS: 데스크탑 황혼 원정대</a></h4>
<p>Steam 방치형 RPG</p>
<p><b>기간</b> 2026.08 ~ 2026.11<br>
<b>인원</b> 6명 (서버·기획 1, 그래픽 3, 클라이언트 2)<br>
<b>출시</b> <a href="https://store.steampowered.com/app/5135440/">Steam</a> (2026.11)</p>
<p><code>Unity</code> <code>C#</code> <code>Win32 API</code> <code>Steamworks</code></p>
</td>
<td valign="top">
<h4>데이터와 언어</h4>
<ul>
<li><b>폰트 메모리 99% 감소</b><br>러시아어로 플레이해도 중국어, 한국어까지 16개 언어의 폰트가 전부 메모리에 올라왔습니다. 지금 쓰는 언어만 비동기로 불러오게 바꿔, 러시아어 기준 326.1MB가 1.5MB로 줄었습니다.</li>
<li><b>16개 언어 현지화 도구</b><br>구글 시트에서 번역을 받아도 Unity의 번역 표에는 따로 옮겨야 했습니다. 시트를 받으면 바뀐 문구를 찾아 16개 언어에 추가, 수정, 삭제까지 맞추는 에디터 도구를 만들었습니다.</li>
<li><b>데이터 테이블 22종</b><br>제작 재료나 상자 보상 같은 수치는 시트에서 고치고 버튼으로 내려받습니다. 코드에 숫자를 적지 않아, 밸런스를 바꿀 때 코드를 고치지 않습니다.</li>
</ul>
<h4>게임</h4>
<ul>
<li><b>아이템 시스템</b><br>가방, 장비, 창고, 공방, 무역이 <code>BaseItemManager</code> 하나를 상속합니다. 넣기, 빼기, 합치기, 정렬을 한 곳에만 구현해서, 한 번 고치면 다섯 곳에 모두 적용됩니다.</li>
<li><b>자동 합성</b><br>합성이 공방 화면 코드에 묶여 있어 창을 닫으면 멈췄습니다. 로직을 화면에서 분리한 뒤로는 전투만 띄워 둬도 재료를 골라 계속 합성합니다.</li>
<li><b>바탕화면 위의 게임 창</b><br>Win32 API로 배경이 투명한 창을 만들었습니다. 커서 아래가 투명하면 클릭을 뒤에 있는 프로그램으로 넘기고, 모니터마다 다른 화면 배율에도 크기를 맞춥니다.</li>
</ul>
<h4>서버와 Steam</h4>
<ul>
<li><b>서버 동기화 (공동)</b><br>아이템을 옮기면 화면에 먼저 반영하고 요청은 모아 보냅니다. 서버가 거절하면 옮기기 전으로 되돌리고(롤백), 보내기 전에 게임이 꺼져도 다음 접속 때 이어서 보냅니다.</li>
<li><b>Steam 연동</b><br>로그인, 업적, DLC, 장터 거래를 연결했습니다. DLC는 게임을 다시 켜지 않아도 사는 즉시 열립니다.</li>
</ul>
<h4>출시와 운영</h4>
<ul>
<li><b>저장 형식 검사</b><br>저장 형식이 바뀌면 기존 유저의 저장을 읽지 못할 수 있습니다. 빌드할 때 배포한 형식과 비교해, 기록되지 않은 변경이 있으면 빌드를 멈춥니다.</li>
<li><b>라이브 패치</b><br>출시 뒤 패치 빌드를 여섯 번 만들어 Steam에 배포했습니다.</li>
</ul>
</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/madongchan/madongchan/blob/main/games/tged.md"><img src="docs/tged.gif" width="100%" alt="역대급 영지 설계사: 촤라락 디펜스"></a>
<h4><a href="https://github.com/madongchan/madongchan/blob/main/games/tged.md">역대급 영지 설계사: 촤라락 디펜스</a></h4>
<p>웹툰 원작 모바일 디펜스</p>
<p><b>기간</b> 2026.03 ~ 2026.08<br>
<b>인원</b> 8명 (기획 1, 그래픽 3, 클라이언트 2, 서버 1, PM 1)<br>
<b>출시</b> <a href="https://play.google.com/store/apps/details?id=com.detailgames.tged">Google Play</a>, <a href="https://apps.apple.com/kr/app/id6757594307">App Store</a> (2026.02)</p>
<p><code>Unity</code> <code>C#</code> <code>Addressables</code></p>
</td>
<td valign="top">
<h4>새 컨텐츠</h4>
<ul>
<li><b>도전 탭 구조 개선</b><br>탭 화면에 레이드 로직이 섞여 있어 컨텐츠를 더하기 어려웠습니다. 컨텐츠마다 클래스를 나누고 인터페이스 하나로 묶었습니다. 새 컨텐츠는 클래스를 만들어 등록하면 되고, 화면 코드는 1,231줄에서 117줄이 됐습니다.</li>
<li><b>라이브 컨텐츠 4종</b><br>진지 방어, 게릴라 매치, 속성 연구의 화면과 연출을 만들고 서버와 연결했습니다. 대진격은 시즌 결과와 순위 화면 일부를 맡았습니다.</li>
</ul>
<h4>성능</h4>
<ul>
<li><b>랭킹 서버 호출 83% 감소</b><br>순위 창을 열면 보지 않는 탭까지 여섯 컨텐츠를 모두 요청했습니다. 고른 탭만 요청하고 받은 순위를 보관해, 창을 열 때 호출이 12회에서 2회로 줄었습니다.</li>
</ul>
<h4>라이브 서비스</h4>
<ul>
<li><b>CDN 배포</b><br>게임이 실행된 뒤 내려받는 그림과 데이터를 Addressables 번들로 빌드해 배포 서버(CDN)에 올렸습니다. 번들은 앱 버전마다 다른 경로에 둡니다. 2026년 6월부터 맡았습니다.</li>
<li><b>업데이트와 핫픽스</b><br>라이브 업데이트 21회에 참여했고, 급한 버그는 고친 커밋만 옮긴 브랜치에서 따로 빌드했습니다.</li>
</ul>
</td>
</tr>
</table>

### 익스릭스 · 게임 클라이언트 개발

2024.01 ~ 2024.12

<table>
<tr>
<td width="42%" valign="top"><a href="https://github.com/madongchan/madongchan/blob/main/games/shambles.md"><img src="docs/shambles.gif" width="100%" alt="샴블즈: 종말의 후손들"></a>
<h4><a href="https://github.com/madongchan/madongchan/blob/main/games/shambles.md">샴블즈: 종말의 후손들</a></h4>
<p>PC·모바일 덱빌딩 로그라이크</p>
<p><b>기간</b> 2024.01 ~ 2024.12<br>
<b>인원</b> 7명 (기획 2, 그래픽 2, 클라이언트 3)<br>
<b>출시</b> <a href="https://store.steampowered.com/app/2289630/">Steam</a>, <a href="https://play.google.com/store/apps/details?id=com.gravity.shambles.aos">Google Play</a></p>
<p><code>Unity</code> <code>C#</code> <code>SQLite</code></p>
</td>
<td valign="top">
<h4>시스템</h4>
<ul>
<li><b>업적</b><br>진행도를 기기 안의 데이터베이스(SQLite)에 저장하고, 달성하면 Steam, Stove, Google Play 업적까지 함께 엽니다. 저장 구조부터 도감 화면까지 만들었습니다.</li>
<li><b>플레이 데이터 분석</b><br>지역 선택, 엔딩, 종료 지점 등 5종을 Unity Analytics로 모아 유저가 어디서 그만두는지 살펴봤습니다.</li>
</ul>
<h4>전투</h4>
<ul>
<li><b>보스 렉스</b><br>보스 두 종의 행동을 만들었습니다. 다음 행동을 유저에게 미리 보여 주고, 정해진 패턴을 애니메이션에 맞춰 실행합니다.</li>
<li><b>카드 9장과 버프 3종</b><br>방어도가 깎이면 모든 적에게 피해를 주는 「거친 갑옷」, 손패의 비용을 낮추는 카드 등을 추가했습니다. 전투의 기본 구조는 팀원이 만들었습니다.</li>
</ul>
</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/madongchan/madongchan/blob/main/games/papa.md"><img src="docs/papa.gif" width="100%" alt="We're Here, Papa"></a>
<h4><a href="https://github.com/madongchan/madongchan/blob/main/games/papa.md">We're Here, Papa</a></h4>
<p>Steam VR 공포 게임</p>
<p><b>기간</b> 2023.07 ~ 2025.02 (입사 전후 팀 활동 포함)<br>
<b>인원</b> 5명 (기획 1, 그래픽 3, 클라이언트 1)<br>
<b>출시</b> <a href="https://store.steampowered.com/app/3297360/">Steam</a> (2024.12)</p>
<p><code>Unreal Engine</code> <code>Blueprint</code></p>
</td>
<td valign="top">
<h4>VR 조작</h4>
<ul>
<li><b>물건 잡기</b><br>손이 물건을 하나만 기억해서, 여러 개를 겹쳐 잡으면 나머지가 손에 붙어 떨어지지 않았습니다. 잡은 물건을 모두 배열에 담고, 놓을 때 하나씩 놓아 해결했습니다.</li>
</ul>
<h4>공포 연출</h4>
<ul>
<li><b>쫓아오는 귀신</b><br>Behavior Tree로 행동을 고르고 NavMesh로 길을 찾습니다. 이동 명령과 추격 애니메이션이 겹치지 않도록 이동은 애니메이션(루트 모션)에 맡겼습니다.</li>
<li><b>부딪히는 소리</b><br>물건이 부딪힌 속도와 재질에 따라 다른 소리가 납니다.</li>
</ul>
<h4>현지화</h4>
<ul>
<li><b>13개 언어 자막</b><br>자막이 UI 블루프린트에 직접 적혀 있어 언어를 더할 수 없었습니다. 문장을 데이터 테이블로 옮기고, 번호로 지금 언어의 문장을 찾게 바꿨습니다. 출시 뒤 유저의 요청으로 추가했습니다.</li>
</ul>
</td>
</tr>
</table>

## 개인·팀 작업

<table>
<tr>
<td width="42%" valign="top"><a href="https://github.com/madongchan/madongchan/blob/main/games/hamstay.md"><img src="docs/hamstay.gif" width="100%" alt="쪼꼬미즈 : 햄스테이"></a>
<h3><a href="https://github.com/madongchan/madongchan/blob/main/games/hamstay.md">쪼꼬미즈 : 햄스테이</a></h3>
<p>하숙집을 꾸미고 동물 이웃과 사는 게임</p>
<p><b>기간</b> 2026.12 ~ 진행 중<br>
<b>인원</b> 1명 (기획, 개발)<br>
<b>체험</b> <a href="https://madongchan.github.io/hamster-house/">웹 체험판</a></p>
<p><code>Unity</code> <code>C#</code></p>
</td>
<td valign="top">
<h4>하숙집</h4>
<ul>
<li><b>이웃의 행동 (Utility AI)</b><br>기분, 성격, 가구까지의 거리, 최근에 한 일로 행동마다 점수를 매기고, 점수가 높은 행동일수록 자주 고릅니다. 같은 방에서도 이웃마다 하는 일이 다릅니다.</li>
<li><b>방 회전</b><br>도트로 그린 방을 90도씩 돌려 볼 수 있습니다. 도는 동안만 가구를 입체로 바꿔 보여 주고, 멈추면 원래 그림으로 돌아옵니다.</li>
</ul>
<h4>카페 미니게임</h4>
<ul>
<li><b>재료 쌓기</b><br>재료가 그릇 안에서 구르고 서로 기대며 쌓입니다. Unity 물리 엔진 대신, 볼록한 다각형끼리 부딪히고 밀어내는 계산을 직접 구현했습니다.</li>
</ul>
<h4>안정성</h4>
<ul>
<li><b>저장 보호와 기기 변경</b><br>망가진 저장이나 더 새 버전의 저장은 덮어쓰지 않고 이유를 알려 줍니다. 휴대폰을 바꿀 때는 저장을 글자로 복사해 이어 할 수 있습니다.</li>
<li><b>자동 테스트</b><br>게임 규칙을 Unity 엔진과 분리해 화면 없이도 테스트합니다. 지금 테스트는 550개가 넘습니다.</li>
</ul>
</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/madongchan/madongchan/blob/main/games/unicore.md"><img src="https://raw.githubusercontent.com/madongchan/UniCore/main/Documentation~/images/demo.gif" width="100%" alt="UniCore"></a>
<h3><a href="https://github.com/madongchan/madongchan/blob/main/games/unicore.md">UniCore</a></h3>
<p>게임마다 다시 짜던 코드를 모은 Unity 라이브러리</p>
<p><b>기간</b> 2026.12 ~ 진행 중<br>
<b>인원</b> 1명<br>
<b>버전</b> <a href="https://github.com/madongchan/UniCore">v0.5.1</a></p>
<p><code>C#</code> <code>Unity 6</code></p>
</td>
<td valign="top">
<h4>저장</h4>
<ul>
<li><b>안전한 저장</b><br>저장 도중에 게임이 꺼져도 이전 파일이 남도록, 임시 파일에 먼저 쓴 뒤 교체합니다. 파일을 읽지 못하면 백업에서 복구합니다.</li>
<li><b>하트 충전</b><br>게임을 꺼 둔 동안에도 시간이 흐른 만큼 하트를 채우고, 다음 하트까지 남은 시간을 알려 줍니다.</li>
</ul>
<h4>화면과 성능</h4>
<ul>
<li><b>팝업</b><br>「정말 삭제할까요?」 같은 창의 답을 <code>await</code> 한 줄로 받습니다. 뒤로 가기를 누르면 맨 위 팝업부터 닫힙니다.</li>
<li><b>오브젝트 풀</b><br>총알처럼 자주 생기고 사라지는 오브젝트를 다시 씁니다. 같은 오브젝트를 두 번 돌려주는 실수는 바로 예외로 알립니다.</li>
</ul>
<h4>품질</h4>
<ul>
<li><b>자동 테스트</b><br>라이브러리를 고칠 때마다 확인할 수 있도록 테스트를 1,100개 넘게 작성했습니다.</li>
</ul>
</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/madongchan/madongchan/blob/main/games/dx11.md"><img src="https://raw.githubusercontent.com/madongchan/computer-graphics/main/docs/collision.gif" width="100%" alt="DirectX 11 배틀로얄 장면"></a>
<h3><a href="https://github.com/madongchan/madongchan/blob/main/games/dx11.md">DirectX 11 배틀로얄 장면</a></h3>
<p>게임 엔진 없이 만든 3인칭 장면</p>
<p><b>기간</b> 2025.03 ~ 2025.12<br>
<b>인원</b> 1명 (학교 과제)</p>
<p><code>C++</code> <code>DirectX 11</code> <code>HLSL</code></p>
</td>
<td valign="top">
<h4>이동</h4>
<ul>
<li><b>벽 충돌</b><br>벽에 비스듬히 부딪혀도 멈추지 않고 벽을 따라 미끄러집니다. 이동을 축마다 나눠, 모델을 감싼 상자(AABB)가 겹치는지 검사했습니다.</li>
</ul>
<h4>렌더링</h4>
<ul>
<li><b>노멀 매핑</b><br>평평한 바닥에 요철이 있는 것처럼 보이게 하는 셰이더를 HLSL로 작성했습니다. 텍스처에 담긴 방향을 TBN 행렬로 바꿔 빛을 계산합니다.</li>
<li><b>점 조명</b><br>거리에 따라 약해지는 조명 3개를 수업 예제의 셰이더에 더했습니다.</li>
</ul>
</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/madongchan/madongchan/blob/main/games/nametag.md"><img src="docs/nametag.gif" width="100%" alt="이름표는 멈추지 않아!"></a>
<h3><a href="https://github.com/madongchan/madongchan/blob/main/games/nametag.md">이름표는 멈추지 않아!</a></h3>
<p>2D 플랫포머</p>
<p><b>기간</b> 2021.09 ~ 2022.11<br>
<b>인원</b> 6명 (그래픽 3, 클라이언트 3), 팀장<br>
<b>출시</b> Google Play, <b>2022 홍익대 공모전 우수상</b></p>
<p><code>Unity</code> <code>C#</code></p>
</td>
<td valign="top">
<h4>플레이어</h4>
<ul>
<li><b>네 가지 변신</b><br>물총, 부채, 색칠, 가위로 변신할 때마다 이동과 공격이 달라집니다. 색칠 형태는 연필과 같은 색의 벽에만 붙습니다.</li>
</ul>
<h4>보스</h4>
<ul>
<li><b>에어컨 보스</b><br>약한 바람과 강한 바람을 번갈아 불다가 지칩니다. 바람이 셀수록 장애물이 빠르게 날아옵니다.</li>
<li><b>청소기 보스</b><br>보스와 같은 색의 종이를 맞혀야 체력이 줄고, 다른 색을 맞히면 탄막으로 반격합니다.</li>
</ul>
<h4>팀장</h4>
<ul>
<li><b>일정과 출시</b><br>6명 팀의 일정과 기술 의견을 조율해 Google Play에 출시했습니다.</li>
</ul>
</td>
</tr>
</table>
