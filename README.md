![Pace — 일정부터 출발까지, 하루의 흐름을 나의 페이스로](assets/pace-cover.png)

<p align="center"><strong>약속 시간과 이동 경로에 맞춰 출발 시간을 알려주는 캘린더 앱</strong></p>
<p align="center">UMC 9기 · Team Pace　｜　2026.01 – 2026.07　｜　Android 12 이상 · 미출시</p>

<p align="center">
  <a href="#features">주요 기능</a>　·　
  <a href="#architecture">일정 관리 구조</a>　·　
  <a href="#stack">기술 스택</a>　·　
  <a href="#team">Android 팀</a>
</p>

<a id="features"></a>

## 주요 기능

| 홈 | 일정 | 경로 | 출발 알람 |
| :---: | :---: | :---: | :---: |
| [![다음 약속까지 남은 시간과 오늘 일정](assets/demo/home.png)](assets/demo/home.png) | [![12월 31일 도서 반납과 공연이 함께 보이는 주간 달력](assets/demo/day.png)](assets/demo/day.png) | [![시청역에서 뚝섬역까지 2호선으로 이동하는 경로](assets/demo/route.png)](assets/demo/route.png) | [![출발까지 15분 남았다는 안내와 알림 끄기 버튼이 보이는 전체 화면 알람](assets/demo/departure-screen.png)](assets/demo/departure-screen.png) |

<p align="center"><sub>2025.12.31 성수아트홀 〈JTO Plays Sheets of Sound〉 · 시연용 일정과 경로</sub></p>

### 일반 일정 등록

‘서울도서관 도서 반납’을 일반 일정으로 등록합니다. 날짜와 시간을 정하고 ‘서울’을 검색한 뒤, 지도에서 서울도서관을 선택해 저장합니다.

<p align="center">
  <img src="assets/demo/pace-register-general.webp" width="300" alt="서울도서관을 검색해 도서 반납 일정을 저장하는 과정"><br>
  <sub>16초 · <a href="assets/demo/pace-register-general.mp4">MP4 원본</a></sub>
</p>

<details>
<summary>일반 일정 등록 화면 보기</summary>

| 장소 선택 | 일반 일정 |
| :---: | :---: |
| [![서울도서관 위치와 주소 확인](assets/demo/library.png)](assets/demo/library.png) | [![서울도서관을 장소로 지정한 도서 반납 일정](assets/demo/general.png)](assets/demo/general.png) |

</details>

### 경로 일정 등록

공연 일정에는 서울도서관에서 성수아트홀까지 가는 길을 저장합니다. ‘성수’를 검색해 공연장을 고른 뒤, 오후 7시 50분에 도착하는 네 가지 경로 중 시청역에서 2호선을 타는 경로를 선택합니다.

<p align="center">
  <img src="assets/demo/pace-register-route.webp" width="300" alt="성수아트홀을 검색하고 네 가지 경로를 비교해 공연 일정을 저장하는 과정"><br>
  <sub>24초 · <a href="assets/demo/pace-register-route.mp4">MP4 원본</a></sub>
</p>

<details>
<summary>경로 일정 등록 화면 보기</summary>

| 경로 비교 | 경로 일정 등록 | 저장한 일정 상세 |
| :---: | :---: | :---: |
| [![서울도서관에서 성수아트홀까지 가는 경로 후보](assets/demo/choices.png)](assets/demo/choices.png) | [![선택한 경로와 알림이 포함된 공연 일정](assets/demo/route-editor.png)](assets/demo/route-editor.png) | [![공연 시간과 이동 경로, 일정 10분 전과 출발 15분 전 알림을 확인하는 일정 상세](assets/demo/schedule-detail.png)](assets/demo/schedule-detail.png) |

</details>

### 홈과 달력

홈에서는 출발이나 일정 시작 15분 전부터 카드에 남은 시간이 표시됩니다. 카드를 오른쪽으로 밀면 목록 맨 위에 고정되고, 왼쪽으로 밀면 수정·삭제 메뉴가 열립니다.

월간 달력 아래의 목록을 올리면 주간 보기로 바뀝니다. 목록을 옆으로 넘기면 달력의 선택 날짜도 함께 바뀝니다.

- 여러 날에 걸친 일정은 달력의 같은 줄에 이어서 표시합니다.
- 매주 반복하는 일정은 이번 주만 옮기거나 전체 일정을 한 번에 수정할 수 있습니다.
- 제목으로 일정을 검색하고 색상과 경로 포함 여부로 결과를 좁힐 수 있습니다. 편집 모드에서는 여러 일정을 골라 한 번에 삭제할 수 있습니다.

<p align="center">
  <img src="assets/demo/pace-calendar.webp" width="300" alt="홈에서 일정을 고정하고 달력과 검색으로 일정을 찾는 과정"><br>
  <sub>18초 · <a href="assets/demo/pace-calendar.mp4">MP4 원본</a></sub>
</p>

<details>
<summary>달력과 일정 관리 화면 보기</summary>

| 월간 달력 | 일정 검색 | 여러 일정 선택 |
| :---: | :---: | :---: |
| [![12월의 반복 일정과 여러 날에 걸친 일정](assets/demo/month.png)](assets/demo/month.png) | [![도서로 검색한 일정 두 건](assets/demo/find.png)](assets/demo/find.png) | [![목록에서 두 일정을 선택한 편집 화면](assets/demo/select.png)](assets/demo/select.png) |

</details>

### 장소와 대중교통

지도에서 장소를 고르거나 이름으로 검색합니다. 집과 회사를 등록해 두면 출발지나 도착지로 바로 쓸 수 있고, 자주 가는 장소는 그룹별로 저장할 수 있습니다.

- 출발 시각이나 도착 시각을 지정하고, 최단 시간·최소 환승·최소 도보 기준으로 경로를 정렬합니다.
- 경로를 펼치면 도보 구간과 승하차 지점, 중간 정거장을 볼 수 있습니다.
- 경로 탭에서 이동 경로가 있는 일정만 날짜별로 모아 보고, 저장한 경로를 다시 열 수 있습니다.

<p align="center">
  <img src="assets/demo/pace-route.webp" width="300" alt="저장한 이동 경로에서 지하철 정거장과 하차 후 도보 구간을 확인하는 과정"><br>
  <sub>10초 · <a href="assets/demo/pace-route.mp4">MP4 원본</a></sub>
</p>

<details>
<summary>저장한 경로와 하차 안내 보기</summary>

| 경로 일정 목록 | 지하철 정거장 | 하차 후 도보 |
| :---: | :---: | :---: |
| [![12월 31일 공연에 저장한 경로](assets/demo/saved-routes.png)](assets/demo/saved-routes.png) | [![시청역에서 승차한 뒤 지나는 역](assets/demo/stations.png)](assets/demo/stations.png) | [![뚝섬역 6번 출구에서 성수아트홀까지 도보 이동](assets/demo/arrival.png)](assets/demo/arrival.png) |

</details>

### 출발 알림과 일정 알림

오후 8시 공연에 10분 일찍 도착하도록 설정했습니다. 서울도서관에서 성수아트홀까지 35분이 걸리면 출발 시간은 **오후 7시 15분**입니다.

![오후 7시 출발 알림, 7시 15분 출발, 7시 50분 도착 예정, 8시 공연 시작](assets/pace-timeline.svg)

출발 알림과 일정 알림은 따로 설정할 수 있습니다. 이 예시에서 출발 알림은 출발 15분 전인 오후 7시, 일정 알림은 공연 시작 10분 전인 오후 7시 50분으로 설정했습니다. 기본 알림은 소리 없이 두 번 진동합니다.

화면이 꺼져 있어도 출발 알림이 뜨면 잠금을 풀지 않고 **알림 끄기**를 누를 수 있습니다. 기기에서 알림과 전체 화면 알림을 허용해야 합니다.

<p align="center">
  <img src="assets/demo/pace-departure.webp" width="300" alt="오후 7시에 잠금 화면 위로 서울 날씨와 출발까지 남은 15분이 표시되고, 알림 끄기를 누르면 잠금 화면으로 돌아가는 모습"><br>
  <sub>8초 · <a href="assets/demo/pace-departure.mp4">MP4 원본</a></sub>
</p>

### 로그인과 기본 설정

카카오로 로그인한 뒤 사용할 캘린더와 ‘미리 도착’ 시간, 출발·일정 알림을 설정합니다. 홈의 설정에서는 새 일정을 저장할 기본 캘린더와 앱에 표시할 캘린더를 따로 선택할 수 있습니다.

<p align="center">
  <img src="assets/demo/pace-settings.webp" width="300" alt="미리 도착 시간과 일정 알림, 출발 알림을 설정하는 과정"><br>
  <sub>12초 · <a href="assets/demo/pace-settings.mp4">MP4 원본</a></sub>
</p>

<details>
<summary>캘린더와 알림 설정 화면 보기</summary>

| 기본 설정 | 일정 알림 설정 | 출발 알림 설정 |
| :---: | :---: | :---: |
| [![기본 캘린더와 미리 도착 시간 설정](assets/demo/settings.png)](assets/demo/settings.png) | [![일정 시작 10분 전을 선택한 설정 화면](assets/demo/event-alarm.png)](assets/demo/event-alarm.png) | [![출발 15분 전을 선택한 설정 화면](assets/demo/departure-alarm.png)](assets/demo/departure-alarm.png) |

</details>

<a id="architecture"></a>

## 일정 관리 구조

일반 일정은 **Android Calendar Provider**를 통해 기기 캘린더에, 경로가 있는 일정은 **Pace 서버**에 저장합니다. 두 곳에서 읽어 온 일정을 Room에 저장하고, 홈과 일정 탭은 Room에서 날짜별 일정을 조회합니다.

![일정 조회 흐름. 기기 캘린더와 Pace 서버에서 읽은 일정을 Repository가 Room에 반영하고, ViewModel이 날짜별로 묶어 홈과 일정 탭에 전달합니다.](assets/pace-data.svg)

| 변경 사항 | 처리 방식 |
| --- | --- |
| 기기 캘린더 변경 | 일정 ID로 변경된 항목을 찾아 갱신합니다. Pace에서 고정한 날짜와 장소 상세 정보는 유지합니다. |
| 경로 일정 수정 | 기존 예약을 취소하고 새 출발·도착 시각에 맞춰 알림과 일반 일정 전환 작업을 다시 예약합니다. |
| 도착 예정 시각 이후 | 경로 일정을 기기 캘린더에 일반 일정으로 저장합니다. Room에 반영된 것을 확인한 뒤 서버에 기존 일정 삭제를 요청합니다. |

<a id="stack"></a>

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Android UI | Kotlin · XML · View Binding · Fragment · ViewPager2 · Kizitonwose Calendar |
| 상태 관리와 의존성 주입 | ViewModel · Coroutines · Flow · Hilt |
| 일정 저장과 조회 | Room · Android Calendar Provider |
| 서버 통신과 로그인 | Retrofit · OkHttp · Gson · Kakao SDK |
| 지도와 장소 검색 | Google Maps SDK for Android · Places SDK for Android |
| 알림과 백그라운드 작업 | AlarmManager · PendingIntent · WorkManager |

<details>
<summary><strong>개발 환경과 실행 조건</strong></summary>

- Android 12(API 31) 이상에서 실행됩니다. `compileSdk`와 `targetSdk`는 36입니다.
- 로그인과 경로 검색에는 Pace 서버 연결과 카카오·Google API 설정이 필요합니다.
- 캘린더를 읽고 편집하려면 캘린더 권한이 필요합니다. 알림과 정확한 알람은 기기 설정에서 허용해야 합니다.

</details>

<a id="team"></a>

## Android 팀

| 팀원 | 주요 작업 |
| --- | --- |
| [@0Whitebird0](https://github.com/0Whitebird0) | Android 팀장 · 일정 탭과 반복 일정, 기기 캘린더·서버 일정 통합, 홈 일정 목록과 경로 상세 화면 개선 |
| [@daeun-io](https://github.com/daeun-io) | 홈 화면과 카드 스와이프, 달력 UI, 경로 상세 화면과 지하철 시간표 |
| [@sungahbak](https://github.com/sungahbak) | 카카오 로그인과 온보딩, 권한 안내, 일정 작성·알림 설정 UI와 알람 화면 |
| [@yongyong213](https://github.com/yongyong213) | 장소 검색과 지도 마커, 저장 장소 관리, 경로 탐색·지하철 도착 정보 연동, 경로 일정 목록 |

[Android 소스 코드](https://github.com/UMCTeamPace/Pace_android/tree/develop/app/src/main/java/com/example/pace)
