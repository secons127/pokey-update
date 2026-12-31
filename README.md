<div align="center">

<img src="images/logo.svg" width="420" alt="Pokey">

### 콕 누르면 하루가 시작돼요

폰에서 일정을 보고, 키 하나로 내 PC의 프로그램을 여는 개인용 비서 앱

![Android 11+](https://img.shields.io/badge/Android-11%2B-A5E8CD?style=flat-square&labelColor=2A2456)
![Windows](https://img.shields.io/badge/PC-Windows-A9D2FF?style=flat-square&labelColor=2A2456)
![Wi-Fi](https://img.shields.io/badge/연결-같은%20Wi--Fi-FF9FC0?style=flat-square&labelColor=2A2456)

**[📱 폰 앱 받기](https://github.com/secons127/pokey-update/raw/main/Pokey.apk)** &nbsp;·&nbsp; **[💻 PC 프로그램 받기](https://github.com/secons127/pokey-update/raw/main/Pokey-PC.zip)**

<br>

<img src="images/home.png" width="24%" alt="시계와 하루 일정, 출근 키가 있는 홈 화면">
<img src="images/widget.png" width="24%" alt="시계, 키캡, 할 일을 모은 한 페이지 위젯">
<img src="images/schedule.png" width="24%" alt="옆으로 넘기는 달력과 그날의 일정">
<img src="images/alerts.png" width="24%" alt="ChatGPT, Claude, Gemini 완료 알림 목록">

</div>

<br>

## ✨ 할 수 있는 일

| | |
|---|---|
| 🔑 **출근 한 번에** | 키 하나로 고른 프로그램, 사이트, 문서를 모두 열어요 |
| 🧩 **키 묶음** | "회의 준비"처럼 여러 개를 한 키에 담아요 |
| 💡 **PC 켜짐 알림** | PC에 로그인하면 폰에 알림이 오고, 거기서 바로 출근을 눌러요 |
| 🤖 **AI 완료 알림** | ChatGPT, Claude, Gemini의 답변이 끝나거나 허용을 기다리면 알려요 |
| 📥 **알림 주머니** | 지난 7일의 AI 알림을 모아 두고, 왼쪽으로 밀어서 정리해요 |
| 📅 **일정과 알림** | 넘기는 달력, 반복 일정, 미리 알림, 5분 미루기 |
| ⛅ **날씨와 뉴스** | 현재 위치나 고른 도시의 온도, 미세먼지, 우산 안내와 관심 단어 뉴스를 봐요 |
| 🏠 **한 페이지 위젯** | 시계, 날씨, 키캡, 할 일, 뉴스, 디데이, 메모를 끌어서 원하는 순서로 모아요 |
| 🖥️ **PC 여러 대** | 집 PC와 노트북을 등록하고 키캡을 따로 꾸며요 |
| 🌙 **퇴근 정리** | 못 끝낸 일은 내일로 옮기고, PC도 끄거나 잠가요 |

## 🚀 처음 설치

### 1. 폰

[Pokey.apk](https://github.com/secons127/pokey-update/raw/main/Pokey.apk)를 받아 설치하고 알림을 허용해 주세요.

플레이 스토어 앱이 아니라서 **이 출처의 앱 설치 허용**을 물을 수 있어요. 허용한 뒤 돌아와 설치를 누르면 돼요.

### 2. PC

1. [Python 3.11 이상](https://www.python.org/downloads/windows/)을 설치해요. 설치 첫 화면 아래의 **Add python.exe to PATH**를 꼭 체크해요.
2. [Pokey-PC.zip](https://github.com/secons127/pokey-update/raw/main/Pokey-PC.zip)을 받아 오른쪽 클릭 → **압축 풀기**를 해요. 압축을 푼 폴더는 **옮기거나 지우지 않을 곳**에 두세요.
3. `pc-agent` 폴더의 `start.bat`을 더블클릭해요. 처음에는 필요한 파일을 받느라 조금 걸려요.
4. **폰 연결 켜기**와 **로그인할 때 시작**을 체크해요. 방화벽이 물으면 **개인 네트워크**만 허용해요.

"Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 눌러요.

### 3. 연결

1. PC에서 **폰 등록**을 눌러요.
2. 폰의 `설정 → PC 연결`에서 **노트북 찾기**를 눌러요.
3. 양쪽에 같은 숫자가 보이면 둘 다 **숫자가 같아요**를 눌러요.

PC를 더 추가하려면 새 PC에도 프로그램을 설치하고, 폰의 `설정 → PC 연결 → 다른 PC 추가`를 눌러요. 5대까지 돼요.

처음에는 **연습 모드**라 실제로 열리지 않아요. 잘 되면 PC 창에서 연습 모드를 꺼 주세요.

### 4. AI 알림 (쓰고 싶을 때만)

ChatGPT, Claude, Gemini를 쓰는 브라우저에 확장 프로그램을 **한 번만** 넣으면 돼요. 쓰는 브라우저를 눌러 주세요.

<details>
<summary><b>🔵 엣지(Edge)</b></summary>
<br>

1. 주소창에 `edge://extensions`를 복사해 넣고 Enter를 눌러요.
2. 왼쪽 메뉴에서 **개발자 모드**를 켜요. 메뉴가 안 보이면 왼쪽 위 **☰**를 눌러요.
3. 위쪽의 **압축 풀린 파일 로드**를 눌러요.
4. 압축을 푼 곳에서 `pc-agent` → `extension` 폴더를 고르고 **폴더 선택**을 눌러요.
5. 목록에 **Pokey AI 알림**이 보이면 성공이에요. 열려 있던 AI 탭은 새로 고쳐 주세요.

</details>

<details>
<summary><b>🟢 크롬(Chrome)</b></summary>
<br>

1. 주소창에 `chrome://extensions`를 복사해 넣고 Enter를 눌러요.
2. 오른쪽 위 **개발자 모드**를 켜요.
3. 왼쪽 위에 생긴 **압축해제된 확장 프로그램을 로드합니다**를 눌러요.
4. 압축을 푼 곳에서 `pc-agent` → `extension` 폴더를 고르고 **폴더 선택**을 눌러요.
5. 목록에 **Pokey AI 알림**이 보이면 성공이에요. 열려 있던 AI 탭은 새로 고쳐 주세요.

</details>

**잘 되는지 보기:** 주소창 오른쪽 퍼즐 모양(🧩) → **Pokey AI 알림** → **폰으로 시험 알림 보내기**를 눌러요.

- `extension` 폴더가 어디 있는지 모르겠으면 PC의 Pokey 창에서 **AI 알림 연결 방법**을 누르고 **예**를 눌러요. 폴더가 열려요.
- 개발자 모드는 계속 켜 두세요. 브라우저가 끄겠냐고 물으면 그대로 유지해요.
- PC의 Pokey가 켜져 있고 AI 탭이 열려 있어야 알림이 와요. AI 사이트의 화면이 바뀌면 오지 않을 수 있어요.
- Pokey를 업데이트하면 확장도 10분 안에 스스로 바뀌어요.

## 🔄 업데이트

새 버전이 나오면 폰과 PC에 **업데이트** 버튼이 나타나요. 누르면 일정과 설정은 그대로 두고 새 버전으로 바뀌어요. 바로 확인하려면 PC 창의 **새 버전 확인**을 눌러요.

## 🔒 안심하고 쓰도록

- 일정은 **폰 안에만** 저장하고, 서버나 광고가 없어요.
- 날씨와 뉴스는 **켠 경우에만** 받아요. 이때 대략적인 위치는 [Open-Meteo](https://open-meteo.com), 관심 단어는 Google 뉴스에 전달돼요. 동네 이름은 휴대폰의 주소 찾기 기능으로 알아내요.
- 폰과 PC는 같은 Wi-Fi에서 **암호화해** 직접 통신하고, 숫자를 비교해 등록한 기기끼리만 연결돼요.
- PC에 미리 등록한 것만 열 수 있어요. 파일 위치와 사이트 주소는 폰으로 보내지 않아요.
- AI 알림은 도구 이름과 상태(완료, 허용 대기)만 전해요. **대화 내용은 저장하거나 보내지 않아요.**
- 서명이 맞지 않는 업데이트는 설치하지 않아요.

## 💬 자주 묻는 것

<details>
<summary><b>폰에서 PC를 찾지 못해요</b></summary>
<br>

PC에서 **폰 등록** 창을 연 상태인지, 둘 다 같은 Wi-Fi인지 확인해 주세요. 손님용 Wi-Fi나 VPN은 연결을 막을 수 있어요. 그래도 안 되면 PC의 IPv4 주소를 폰에 직접 입력해요.

</details>

<details>
<summary><b>AI 알림이 안 와요</b></summary>
<br>

1. 🧩 → **Pokey AI 알림** → **폰으로 시험 알림 보내기**를 눌러 봐요. 폰에 안 오면 PC의 Pokey가 켜져 있는지, 폰과 연결됐는지 확인해요.
2. 시험 알림은 오는데 답변 알림만 안 오면 확장 프로그램 화면에서 Pokey의 **새로고침(↻)**을 누르고, AI 탭도 새로 고쳐요.

</details>

<details>
<summary><b>알림이 늦게 와요</b></summary>
<br>

폰 설정에서 Pokey의 배터리 사용을 **제한 없음**으로 바꿔 주세요.

</details>

<details>
<summary><b>회사 PC에서 써도 되나요?</b></summary>
<br>

회사의 허락을 먼저 받아 주세요.

</details>

---

<div align="center">
<sub>개인용으로 만든 앱이에요 · 글꼴 <a href="https://github.com/orioncactus/pretendard">Pretendard</a>, National Park (SIL OFL) · 날씨 <a href="https://open-meteo.com">Open-Meteo</a></sub>
</div>
