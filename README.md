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
<p>바탕화면에 띄워 두는 Steam 방치형 RPG</p>
<p><b>기간</b> 2026.08 ~ 2026.11<br>
<b>인원</b> 6명 (서버·기획 1, 그래픽 3, 클라이언트 2)<br>
<b>출시</b> <a href="https://store.steampowered.com/app/5135440/">Steam</a> (2026.11)</p>
<p><code>Unity</code> <code>C#</code> <code>Win32 API</code> <code>Steamworks</code></p>
</td>
<td valign="top">
<h4>데이터와 언어</h4>
<ul>
<li><b>데이터 테이블 22종</b><br>아이템 정보나 제작 재료 같은 값을 코드에 적으면, 숫자 하나를 바꿀 때도 개발자가 코드를 고쳐야 합니다. 이런 값을 구글 스프레드시트에 적어 두고 게임이 읽어 쓰도록 표 22종을 만들었습니다.</li>
<li><b>16개 언어 현지화 도구</b><br>번역한 문장도 구글 스프레드시트로 관리합니다. 번역이 바뀌면 Unity 프로젝트에 다시 옮겨야 했는데, 바뀐 문장을 찾아 16개 언어에 자동으로 반영하는 도구를 만들었습니다.</li>
<li><b>폰트 메모리 99% 감소</b><br>전에는 러시아어로 플레이해도 16개 언어의 폰트가 모두 메모리에 올라왔습니다. 지금 쓰는 언어의 폰트만 불러오게 바꿔, 러시아어 기준 326.1MB가 1.5MB로 줄었습니다.</li>
</ul>
<h4>게임</h4>
<ul>
<li><b>아이템 시스템</b><br>가방, 장비, 창고 등 아이템을 담는 곳이 다섯 군데입니다. 넣기, 빼기, 합치기, 정렬은 부모 클래스에 한 번만 구현하고 다섯 곳이 상속받습니다. 그래서 한 번 고치면 모든 곳에 적용됩니다.</li>
<li><b>자동 합성</b><br>아이템 여러 개를 합쳐 더 좋은 아이템을 만드는 기능입니다. 전에는 합성 창을 닫으면 멈췄습니다. 합성 로직을 화면 코드에서 분리해, 창을 닫고 전투를 보는 동안에도 계속되게 했습니다.</li>
<li><b>바탕화면 위의 게임 창</b><br>다른 일을 하면서 바탕화면에 띄워 두는 게임입니다. Windows가 제공하는 Win32 API로 게임 배경을 투명하게 만들고, 빈 곳을 클릭하면 뒤에 있는 프로그램이 클릭되게 했습니다.</li>
</ul>
<h4>서버와 Steam</h4>
<ul>
<li><b>서버 동기화 (팀원과 공동)</b><br>유저가 아이템을 옮기면 서버의 답을 기다리지 않고 화면에 바로 보여 줍니다. 서버가 거절하면 원래 자리로 되돌리고(롤백), 서버에 보내기 전에 게임이 꺼지면 남겨 두었다가 다음 접속 때 보냅니다.</li>
<li><b>Steam 연동</b><br>Steam 로그인과 업적, 유료 추가 컨텐츠(DLC), 유저끼리 아이템을 사고파는 장터를 게임에 연결했습니다. DLC를 사면 게임을 다시 켜지 않아도 바로 열립니다.</li>
</ul>
<h4>출시와 운영</h4>
<ul>
<li><b>저장 파일 보호</b><br>업데이트로 저장 파일의 구조가 바뀌면 기존 유저의 진행 기록을 읽지 못할 수 있습니다. 구조가 바뀌었는데 그 변경을 기록해 두지 않으면 빌드를 멈추는 검사를 만들어, 배포하기 전에 알아차리게 했습니다.</li>
<li><b>출시 뒤 업데이트</b><br>버그 수정과 개선을 담은 업데이트를 여섯 번 빌드해 Steam에 배포했습니다.</li>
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
<li><b>도전 화면 구조 개선</b><br>보스 레이드 같은 도전 컨텐츠를 한데 모아 보여 주는 화면입니다. 화면 코드에 레이드 처리가 섞여 있어 새 컨텐츠를 더하기 어려웠습니다. 컨텐츠별 클래스로 옮기고 공통 인터페이스로 묶어, 화면 코드를 1,231줄에서 117줄로 줄였습니다.</li>
<li><b>새 컨텐츠 4종</b><br>날마다 전장이 바뀌는 「진지 방어」, 상대를 차례로 이겨 연승을 쌓는 「게릴라 매치」, 능력을 단계별로 키우는 「속성 연구」의 화면과 연출을 만들었습니다. 「대진격」은 시즌 결과와 순위 화면 일부를 맡았습니다.</li>
</ul>
<h4>성능</h4>
<ul>
<li><b>순위 화면의 서버 호출 83% 감소</b><br>순위 화면을 열면 보고 있지 않은 컨텐츠의 순위까지 서버에 모두 요청했습니다. 지금 보는 순위만 요청하고 한 번 받은 순위는 다시 쓰게 해, 화면을 열 때 호출이 12회에서 2회로 줄었습니다.</li>
</ul>
<h4>라이브 서비스</h4>
<ul>
<li><b>CDN 배포</b><br>게임의 그림과 데이터 일부는 앱에 넣지 않고 파일 배포용 서버(CDN)에서 내려받습니다. 업데이트로 바뀐 파일을 Unity Addressables로 묶어 CDN에 올리는 일을 2026년 6월부터 맡았습니다.</li>
<li><b>업데이트와 긴급 수정</b><br>이 게임의 업데이트 21회에 참여했습니다. 급한 버그는 개발 중인 다른 작업이 섞이지 않게, 고친 부분만 골라 옮겨(체리픽) 따로 빌드했습니다.</li>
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
<li><b>업적</b><br>목표마다 얼마나 진행했는지를 기기 안의 데이터베이스(SQLite)에 저장합니다. 목표를 달성하면 Steam, Stove, Google Play의 업적도 함께 열립니다. 저장 구조부터 업적 목록 화면까지 만들었습니다.</li>
<li><b>플레이 데이터 분석</b><br>유저가 고른 지역, 도달한 엔딩, 게임을 끝낸 지점 등 다섯 가지 기록을 Unity Analytics로 모아, 어디서 많이 그만두는지 살펴봤습니다.</li>
</ul>
<h4>전투</h4>
<ul>
<li><b>보스 전투</b><br>샴블즈는 적의 다음 행동을 보고 낼 카드를 정하는 게임입니다. 다음 행동을 미리 보여 주고 정해진 순서대로 공격하는 보스 두 종을 만들었습니다.</li>
<li><b>카드 9장과 버프 3종</b><br>내 방어도가 깎이면 모든 적에게 피해를 주는 「거친 갑옷」, 손에 든 카드의 비용을 낮추는 카드 등을 만들었습니다. 전투의 기본 구조는 팀원이 만들었습니다.</li>
</ul>
</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/madongchan/madongchan/blob/main/games/papa.md"><img src="docs/papa.gif" width="100%" alt="We're Here, Papa"></a>
<h4><a href="https://github.com/madongchan/madongchan/blob/main/games/papa.md">We're Here, Papa</a></h4>
<p>하수도에서 귀신을 피해 탈출하는 Steam VR 공포 게임</p>
<p><b>기간</b> 2023.07 ~ 2025.02 (입사 전후 팀 활동 포함)<br>
<b>인원</b> 5명 (기획 1, 그래픽 3, 클라이언트 1)<br>
<b>출시</b> <a href="https://store.steampowered.com/app/3297360/">Steam</a> (2024.12)</p>
<p><code>Unreal Engine</code> <code>Blueprint</code></p>
</td>
<td valign="top">
<h4>VR 조작</h4>
<ul>
<li><b>물건 잡기</b><br>VR 컨트롤러로 물건을 집고 놓는 기능입니다. 물건 여러 개를 한 번에 잡으면, 놓을 때 하나만 떨어지고 나머지는 손에 붙어 있었습니다. 잡은 물건을 모두 배열에 담아 함께 놓이게 고쳤습니다.</li>
</ul>
<h4>공포 연출</h4>
<ul>
<li><b>쫓아오는 귀신</b><br>플레이어를 찾아 쫓아오는 적입니다. 언리얼의 Behavior Tree로 다음 행동을 고르고, NavMesh로 플레이어까지 가는 길을 찾게 했습니다.</li>
<li><b>부딪히는 소리</b><br>물건이 부딪힌 속도와 재질에 따라 다른 소리가 나게 만들었습니다.</li>
</ul>
<h4>현지화</h4>
<ul>
<li><b>13개 언어 자막</b><br>출시 뒤 여러 나라 유저가 자막을 요청했습니다. UI에 직접 적혀 있던 문장을 데이터 테이블로 옮기고, 고른 언어의 문장을 찾아 보여 주게 바꿨습니다.</li>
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
<li><b>스스로 움직이는 이웃 (Utility AI)</b><br>하숙집에 사는 동물들이 다음에 할 일을 스스로 고릅니다. 기분, 성격, 가구까지의 거리로 행동마다 점수를 매기고, 점수가 높은 행동을 더 자주 고릅니다.</li>
<li><b>방 돌려 보기</b><br>2D 도트 그림으로 된 방을 네 방향에서 볼 수 있습니다. 방이 도는 동안만 가구를 입체로 보여 주고, 멈추면 원래 도트 그림으로 돌아옵니다.</li>
</ul>
<h4>미니게임</h4>
<ul>
<li><b>재료 쌓기</b><br>카페에서 그릇에 재료를 떨어뜨려 쌓는 놀이입니다. 재료가 구르고 서로 기대는 움직임을 Unity의 물리 엔진 없이 직접 계산했습니다.</li>
</ul>
<h4>안정성</h4>
<ul>
<li><b>저장 보호와 기기 변경</b><br>저장 파일에 문제가 생기면 원래 파일을 남겨 두고 이유를 알려 줍니다. 휴대폰을 바꿀 때는 저장 내용을 글자로 복사해 새 휴대폰에 붙여 넣으면 이어서 할 수 있습니다.</li>
<li><b>자동 테스트</b><br>가구 배치나 재료 쌓기 같은 게임 규칙이 맞는지 코드로 확인합니다. 테스트는 550개가 넘습니다.</li>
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
<li><b>안전한 저장</b><br>저장하는 도중에 게임이 꺼져도 이전 파일이 남도록, 임시 파일에 먼저 쓴 뒤 교체합니다. 파일을 읽지 못하면 백업에서 복구합니다.</li>
<li><b>시간이 지나면 차는 하트</b><br>모바일 게임에서 시간이 지나면 하나씩 차는 하트를 계산합니다. 게임을 꺼 둔 시간도 더해 줍니다.</li>
</ul>
<h4>화면과 성능</h4>
<ul>
<li><b>팝업</b><br>「정말 삭제할까요?」 같은 창을 띄우고 유저의 답을 코드 한 줄(<code>await</code>)로 받습니다. 창이 여러 개 겹쳐 있으면 맨 위부터 닫힙니다.</li>
<li><b>오브젝트 풀</b><br>총알처럼 자주 생기고 사라지는 물체를 매번 새로 만들지 않고 다시 씁니다. 다 쓴 물체를 두 번 돌려주는 실수는 바로 오류로 알려 줍니다.</li>
</ul>
<h4>품질</h4>
<ul>
<li><b>자동 테스트</b><br>라이브러리를 고친 뒤 기존 기능이 그대로인지 확인하는 테스트를 1,100개 넘게 작성했습니다.</li>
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
<li><b>벽 충돌</b><br>캐릭터가 벽에 비스듬히 부딪혀도 멈추지 않고 벽을 따라 미끄러집니다. 물체를 감싼 상자(AABB)끼리 겹치는지를 방향마다 따로 검사했습니다.</li>
</ul>
<h4>렌더링</h4>
<ul>
<li><b>노멀 매핑</b><br>평평한 바닥에 요철이 있는 것처럼 보이게 하는 기법입니다. 표면의 방향을 담은 이미지를 읽어 빛을 계산하는 셰이더를 HLSL로 작성했습니다.</li>
<li><b>점 조명</b><br>전구처럼 멀어질수록 어두워지는 조명 3개를 그래픽스 수업의 예제 코드에 더했습니다.</li>
</ul>
</td>
</tr>
<tr>
<td width="42%" valign="top"><a href="https://github.com/madongchan/madongchan/blob/main/games/nametag.md"><img src="docs/nametag.gif" width="100%" alt="이름표는 멈추지 않아!"></a>
<h3><a href="https://github.com/madongchan/madongchan/blob/main/games/nametag.md">이름표는 멈추지 않아!</a></h3>
<p>이름표가 주인을 찾아가는 2D 플랫포머</p>
<p><b>기간</b> 2021.09 ~ 2022.11<br>
<b>인원</b> 6명 (그래픽 3, 클라이언트 3), 팀장<br>
<b>출시</b> Google Play, <b>2022 홍익대 공모전 우수상</b></p>
<p><code>Unity</code> <code>C#</code></p>
</td>
<td valign="top">
<h4>플레이어</h4>
<ul>
<li><b>네 가지 변신</b><br>플레이어는 물총, 부채, 연필, 가위로 변신합니다. 모습마다 다른 이동과 공격을 구현했습니다.</li>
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
