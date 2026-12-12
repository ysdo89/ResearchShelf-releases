# 연구 서재 (ResearchShelf)

**Windows용 논문 PDF 서재** — 논문 PDF를 폴더째 모아 읽고, 형광펜·메모·태그를 달고, 그 메모를 모아 글로 잇는 PC 앱입니다.

![연구 서재 — 왼쪽은 논문 목록, 오른쪽은 형광펜을 칠한 논문](docs/screenshot-reader.png)

<sub>그림 속 논문은 화면 설명용으로 만든 가짜 PDF입니다.</sub>

## 무엇을 하나요

- **폴더 그대로 서재로** — 쓰던 PDF 폴더를 등록하면 그 자리의 PDF로 논문 목록을 만듭니다. 제목·저자·DOI는 PDF에서 뽑아 채우고, 그 폴더에 새로 넣은 PDF도 저절로 들어옵니다.
- **편하게 읽기** — 탭·나란히 보기·집중 모드·연속 스크롤, 문서 안 찾기(Ctrl+F), 약어를 더블 클릭하면 논문 안 뜻풀이.
- **형광펜과 그 자리 메모** — 4색 형광펜에 색마다 뜻(노랑 = 핵심)을 정하고, 칠한 곳에서 바로 메모·태그를 답니다. 쪽의 그림 영역에도 메모를 달 수 있고, 잘못 지워도 되돌립니다(Ctrl+Z).
- **메모를 모아 글로** — 서재 전체의 메모 모음, 캔버스(마인드맵), 원고 뼈대, 인용을 넣은 원고 쓰기.
- **찾기** — 제목·DOI·저자 검색, 모든 PDF의 본문 검색, 서재 안에서 관련 논문 찾기.
- **AI 도움(선택)** — 번역, 열린 논문 안 뜻 검색, 키워드 뽑기, 넣을 폴더 추천. 내 API 키(Gemini·OpenAI·Claude)를 넣었을 때만 씁니다. 무엇을 보내는지는 아래 [내 자료는 어디에](#내-자료는-어디에)에 적었습니다.
- **잃지 않게** — 고른 폴더에 하루 한 번 자동 백업과 되살리기, 앱 안 휴지통, 형광펜을 넣은 PDF 사본 내보내기.

## 설치

1. [최신 릴리스](https://github.com/ysdo89/ResearchShelf-releases/releases/latest) 화면 아래 **Assets**에서 둘 중 하나를 받습니다.
   - 이름이 `ResearchShelf-Setup-`으로 시작하는 `.exe` — **설치판**. 새 버전이 나오면 앱이 알려 주고, 물어본 뒤 받아서 앱을 닫을 때 설치합니다.
   - 이름이 `-portable.exe`로 끝나는 파일 — **포터블판**. 설치 없이 바로 실행합니다. 새 버전이 나오면 알려 주고, 받는 곳(이 저장소의 릴리스 화면)만 엽니다.
   - `latest.yml`·`.blockmap`은 앱이 업데이트할 때 쓰는 파일이고, `Source code`는 GitHub가 저절로 붙이는 것이라 앱이 아닙니다. 받지 않아도 됩니다.
2. 처음 실행할 때 **'Windows의 PC 보호'** 창이 뜨면 **[추가 정보] → [실행]** 을 누르세요. 코드 서명을 하지 않은 개인 배포 앱이라 뜨는 경고입니다.
   Windows 11의 **스마트 앱 컨트롤**이 켜진 PC에서는 서명 없는 앱이 막혀 실행되지 않을 수 있습니다.

필요한 것: Windows 10·11(64비트). 앱 화면은 한국어입니다.

## 내 자료는 어디에

### PDF 파일

- 폴더를 등록하면 그 자리의 PDF를 읽기만 합니다. 파일을 옮기거나 고치지 않습니다.
- **[+ PDF 추가]** 로 넣은 PDF는 서재 폴더로 **복사**하고, 고른 원본은 그대로 둡니다.
- 디스크의 파일·폴더가 바뀌는 것은 앱에서 직접 이런 일을 할 때뿐입니다: 논문·폴더 옮기기, 폴더 이름 바꾸기, 📁 새 폴더 만들기(PDF 추가 창에서 만드는 것 포함), 📂 컬렉션을 실제 폴더로 바꾸기, 서재 폴더를 구글 드라이브로 옮기기.
- PDF 내용은 고치지 않고, PDF 파일을 영구 삭제하지 않습니다. 다른 드라이브로 옮길 때 원래 자리의 파일은 Windows 휴지통으로 갑니다. 앱 안 휴지통으로 보낸 논문도 파일은 그대로 남습니다.

### 서재 기록(목록·메모·형광펜·설정)

- 이 PC의 `%APPDATA%\researchshelf`에 저장됩니다(포터블판도 같은 곳). 계정은 필요 없습니다.
- ⚙ 설정 > 백업에서 폴더(예: 구글 드라이브 안)를 고르면 그 폴더에도 하루 한 번 사본을 만들고, 다른 PC에서 되살릴 수 있습니다. PDF 파일은 백업에 들어가지 않습니다(등록한 폴더에 그대로 있습니다).

### AI — 내 API 키를 넣었을 때만

- AI 기능은 ⚙ 설정 > AI 서비스에 내 API 키(Gemini·OpenAI·Claude 중 하나)를 넣었을 때만 씁니다. 글은 내가 고른 서비스로 보냅니다. 키는 이 PC의 Windows 계정으로 암호화해 저장합니다.
- 키를 넣으면, 기본으로 켜진 두 가지는 누르지 않아도 보냅니다.
  - **새 논문 키워드 뽑기** — 앱을 처음 켠 뒤 서재에 들어온 논문(키를 넣기 전에 넣은 논문도 포함)의 제목·초록·첫 3쪽 글. 보낼 논문이 20편이 넘으면 먼저 묻습니다. 끄기: 🔭 관련 논문 찾기 화면의 '새로 넣는 논문은 자동으로'.
  - **넣을 폴더 추천** — PDF 추가 창에서, 넣을 PDF의 첫 1~2쪽 발췌와 서재 폴더 이름. 끄기: ⚙ 설정 > AI 서비스의 'PDF를 추가할 때 AI 폴더 추천 사용'.
- 번역, 뜻(AI) 검색, 관련 논문 찾기의 요청 다듬기·채점, 약어 풀이의 [AI에 묻기]는 누를 때만 보냅니다.

### 인터넷 — AI 키가 없어도 앱이 스스로 닿는 곳

1. **새 버전 확인**(GitHub). 끄기: 상단 버전 글자 → '켤 때 새 버전 확인'.
2. **새 논문의 웹 주소 찾기** — DOI(없으면 제목·첫 저자 성)를 Crossref·OpenAlex에 물어 논문의 출판사 주소를 찾습니다. 끄기: 논문을 연 뒤 정보 탭의 '새로 넣는 논문은 자동으로 찾기'.
3. **맞춤법 검사 사전** — 처음 한 번 한국어 맞춤법 사전 파일(약 11MB)을 받습니다. 앱 바탕인 Electron의 기본 동작이고, 받는 곳은 Google 서버입니다.

## 검증

릴리스마다 배포 파일로 자동 시험을 돌립니다. 몇 항목을 시험했는지, 무엇을 아직 직접 확인하지 못했는지는 각 [릴리스 노트](https://github.com/ysdo89/ResearchShelf-releases/releases)의 '검증' 절에 적습니다.

## 문의·버그 제보

[Issues](https://github.com/ysdo89/ResearchShelf-releases/issues/new/choose)에 남겨 주세요(GitHub 계정이 필요합니다). 앱 버전(상단 이름 옆 버전 글자)과 무엇을 하다가 어떻게 됐는지 적어 주시면 빨리 찾습니다. 논문 내용이나 API 키는 적지 마세요.

## 만든 사람·사용 조건

- 만든 사람: [ysdo89](https://github.com/ysdo89)
- 사용 조건: 무료로 쓸 수 있습니다. 다시 배포하거나 팔 수 없고, 보증은 없습니다. 자세한 것은 [LICENSE](LICENSE)를 보세요.
- 앱에 들어 있는 Electron·Chromium의 라이선스는 설치 폴더의 `LICENSE.electron.txt`·`LICENSES.chromium.html`에 있습니다.

## English

ResearchShelf is a Windows desktop app for research-paper PDFs. Register the folders where your PDFs already live, read them with highlights, notes and tags, and gather your notes into a canvas and a manuscript draft.

- **Download** — from the [latest release](https://github.com/ysdo89/ResearchShelf-releases/releases/latest), take the installer (file name starting with `ResearchShelf-Setup-`) or the portable version (file name ending in `-portable.exe`). If "Windows protected your PC" appears, click **More info → Run anyway**; the app is not code-signed. Windows 10/11, 64-bit.
- **Your data** — the library (list, notes, highlights, settings) is kept in `%APPDATA%\researchshelf` on your PC. No account is needed. PDFs in the folders you register stay where they are.
- **AI features** — translation, semantic search, keyword extraction and folder suggestions run only after you enter your own API key (Gemini, OpenAI or Claude).
- **Language** — the user interface is in Korean only.
- **Terms** — free to use; redistribution and sale are not allowed; no warranty. See [LICENSE](LICENSE).
- **Contact** — [Issues](https://github.com/ysdo89/ResearchShelf-releases/issues/new/choose) (GitHub account required).
