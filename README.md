![banner](https://github.com/madongchan/madongchan/assets/63357336/b57da0f9-1dc7-4b45-b7ca-7112e56e2845)

# 마동찬

Unity 게임 클라이언트 개발자입니다. 게임을 만들면서 되풀이되는 코드를 라이브러리로 떼어 내고, 그 라이브러리로 다음 게임을 만듭니다.

**이메일** [mdc0078@gmail.com](mailto:mdc0078@gmail.com)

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
<b>데이터</b>
<ul>
<li>표: 아이템, 장비, 공방, 상자, DLC, 업적 등 22개를 추가하고 번호로 조회</li>
<li>현지화: 시트에서 받은 문구를 16개 언어 표에 자동으로 반영</li>
<li>문구 연결: 인스펙터에서 문구를 검색해 고르면 언어에 맞게 바뀜</li>
<li>폰트: 지금 쓰는 언어의 폰트만 메모리에 올림</li>
</ul>
<b>게임</b>
<ul>
<li>아이템: 창 다섯 곳이 넣기, 빼기, 합치기, 정렬 규칙을 상속</li>
<li>공방: 합성, 분해, 제작, 제련을 한 틀로 만들고 창을 닫아도 자동 합성</li>
<li>창: Win32 API로 투명 창과 클릭 통과, 모니터별 배율과 위치 보정</li>
<li>화면 부품: 장비 비교 툴팁, 보이는 줄만 만드는 로그, 튜토리얼</li>
</ul>
<b>연결</b>
<ul>
<li>저장: 바뀐 종류만 저장하고, 못 읽으면 백업에서 복구 (공동)</li>
<li>서버: 조작을 모아 보내고, 거절되면 되돌림 (공동)</li>
<li>Steam: 로그인, 업적, DLC 구매와 환불 반영, 장터 거래와 우편</li>
<li>인앱 결제: Steam 오버레이로 스킨 구매 (공동)</li>
</ul>
<b>도구와 배포</b>
<ul>
<li>라이브 패치: 빌드를 만들어 Steam에 6회 배포</li>
<li>저장 형식 검사: 저장 항목이 늘면 빌드를 멈추고 변환 단계를 만듦</li>
<li>전투 시뮬레이션: 에디터 네 개로 나눠 돌려 성공률 집계</li>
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
<b>도전</b>
<ul>
<li>도전 탭: 레이드, 대진격, 진지 방어가 같은 인터페이스로 카드를 등록</li>
<li>진지 방어: 날마다 새로 놓이는 전장, 순위와 보상 화면</li>
<li>게릴라 매치: 상대 목록부터 결과 판정, 연승과 재도전 연출까지</li>
</ul>
<b>성장</b>
<ul>
<li>속성 연구: 단계별 연구 목록과 해금 계산, 다음 연구 칸으로 이동</li>
</ul>
<b>순위와 보상</b>
<ul>
<li>랭킹: 순위 네 가지를 부품 하나로 표시하고 받은 순위를 재사용</li>
<li>보상 설명: 여러 창의 보상 칸이 함께 쓰는 설명 창</li>
</ul>
<b>로비</b>
<ul>
<li>영웅: 누르면 표에서 행동을 뽑아 Spine 애니메이션으로 재생</li>
</ul>
<b>배포</b>
<ul>
<li>CDN: Addressables 번들을 빌드해 버전별 경로로 업로드</li>
<li>라이브 업데이트: 21회와 핫픽스 대응, 브랜치와 테스트 빌드 관리</li>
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
<b>전투</b>
<ul>
<li>보스 렉스: 두 가지 모습, 다음 행동 예고와 패턴 순서</li>
<li>카드와 버프: 피격에 반응하는 버프, 손패 비용을 바꾸는 카드</li>
</ul>
<b>업적</b>
<ul>
<li>업적 시스템: 전투와 선택지의 진행도를 모아 SQLite에 저장</li>
<li>플랫폼 연동: Steam, Stove, Google Play로 전송</li>
<li>도감: 진행도 표시와 스포일러 가리기</li>
</ul>
<b>메뉴</b>
<ul>
<li>DLC와 옵션: DLC 버튼, 해상도, 텍스트 속도, 소리 장치</li>
</ul>
<b>기록</b>
<ul>
<li>플레이 데이터: 지역 선택, 엔딩 등 5종을 Unity Analytics로 수집</li>
</ul>
<b>배포</b>
<ul>
<li>PC 빌드: Steam과 Stove에 빌드 업로드</li>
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
<b>손</b>
<ul>
<li>잡기: 손에 닿은 물건을 목록으로 관리해 여러 개를 함께 잡고 놓음</li>
<li>스마트폰: 손에 붙이고 카메라 불빛으로 주변을 비춤</li>
<li>열쇠와 자물쇠: 같은 손으로 집어 여는 장치</li>
</ul>
<b>귀신</b>
<ul>
<li>추적: Behavior Tree로 할 일을 고르고 NavMesh로 길을 찾아 쫓아옴</li>
</ul>
<b>연출</b>
<ul>
<li>이벤트: 정해 둔 자리에 들어가면 컷신과 이벤트 시작</li>
<li>소리: 부딪힌 속도와 재질에 따라 다른 소리 재생</li>
</ul>
<b>자막</b>
<ul>
<li>13개 언어: 번호로 표에서 문장을 찾아 인물별 자막 칸에 표시</li>
</ul>
<b>배포</b>
<ul>
<li>Steam 빌드: 빌드 업로드와 VR 실행 옵션 관리</li>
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
<b>하숙집</b>
<ul>
<li>하숙생 행동: 마음, 성격, 거리로 점수를 매겨 할 일을 고름</li>
<li>방 돌리기: 도는 동안만 도트 가구를 입체로 표시</li>
</ul>
<b>가게 놀이</b>
<ul>
<li>공통 틀: 손님맞이와 마무리를 함께 쓰고 놀이만 갈아 끼움</li>
<li>재료 쌓기: 재료가 구르고 기대며 그릇에 쌓이는 계산을 직접 구현</li>
</ul>
<b>저장</b>
<ul>
<li>지키기: 못 읽는 저장이나 더 새 저장은 덮어쓰지 않고 까닭을 알림</li>
<li>옮기기: 저장을 글자로 바꿔 다른 휴대폰으로 옮김</li>
</ul>
<b>개발 도구</b>
<ul>
<li>규칙 나누기: 게임 규칙을 Unity 엔진 없이 컴파일하고 시험</li>
<li>그림 검사: 테두리 색, 반투명 도트, 가구 크기를 Python으로 검사</li>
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
<b>저장과 시간</b>
<ul>
<li>저장: 바뀐 데이터를 모아 쓰고, 파일이 깨지면 백업에서 복구</li>
<li>충전 시간: 꺼 둔 시간만큼 채우고 시계 되돌림에 대응</li>
</ul>
<b>화면</b>
<ul>
<li>팝업: await 한 줄로 답을 받고, 뒤로 가기는 맨 위 팝업부터 처리</li>
<li>화면 덮기: 덮은 동안 입력을 막고 씬이나 데이터를 불러옴</li>
</ul>
<b>반복 부품</b>
<ul>
<li>오브젝트 풀: 미리 만들기, 꺼내기, 돌려받기와 중복 반납 검사</li>
<li>소리: 자리가 차면 오래된 효과음부터 교체, 배경음 페이드</li>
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
<b>이동과 충돌</b>
<ul>
<li>충돌: 모델마다 AABB를 만들고 축을 나눠 검사해 벽을 따라 미끄러짐</li>
<li>카메라: 머리를 중심으로 도는 3인칭 시점, 상하 각도 제한</li>
</ul>
<b>화면 표현</b>
<ul>
<li>노멀 매핑: TBN 행렬로 법선을 바꿔 평평한 바닥에 굴곡 표현</li>
<li>조명: 수업 예제에 거리로 약해지는 점 조명 3개와 성분 전환 추가</li>
<li>빌보드: 체력 막대가 늘 카메라를 향함</li>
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
<b>변신</b>
<ul>
<li>네 가지 형태: 물총, 부채, 색칠, 가위마다 이동과 공격을 따로 구현</li>
<li>색칠: 연필 색과 늪, 벽의 색을 비교해 이동과 벽 붙기를 결정</li>
</ul>
<b>에어컨 보스</b>
<ul>
<li>바람: 약풍, 강풍, 지침을 되풀이하고 바람 세기에 맞춰 장애물 이동</li>
</ul>
<b>청소기 보스</b>
<ul>
<li>색 맞추기: 맞은 종이의 색을 판정해 체력을 줄이거나 탄막 발사</li>
<li>종이 장치: 물총으로 뽑아 모으고 부채 바람으로 떨어뜨림</li>
</ul>
</td>
</tr>
</table>

## 다른 저장소

- [Unity-Practice](https://github.com/madongchan/Unity-Practice) 좀비 멀티플레이 예제의 조작 변경과 디자인 패턴 정리
- [Algorithm-Practice](https://github.com/madongchan/Algorithm-Practice) CodinGame, 백준, LeetCode 풀이와 설명

## 블로그

[onesside-world.tistory.com](https://onesside-world.tistory.com/)
