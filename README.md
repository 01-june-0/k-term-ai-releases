<p align="center"><img src="docs/assets/icon-256.png" width="104" alt="kTerm.AI 아이콘"></p>

<h1 align="center">kTerm.AI</h1>

<p align="center"><b>터미널 · SSH · 파일 · AI를 한 화면에</b><br>말로 명령을 만들고, AI 에이전트에게 서버 일을 맡깁니다. 쓰던 구독 · API 키 · 로컬 AI 서버를 그대로 연결합니다.<br>macOS · Windows 테스트 버전 · 무료</p>

<p align="center"><a href="https://01-june-0.github.io/k-term-ai-releases/"><b>소개 페이지</b></a> · <a href="https://01-june-0.github.io/k-term-ai-releases/#demo">시연 영상 (전체 57초 · 에이전트 58초)</a> · <a href="https://github.com/01-june-0/k-term-ai-releases/releases/latest">최신 릴리스</a></p>

<p align="center"><a href="https://01-june-0.github.io/k-term-ai-releases/#demo"><img src="docs/assets/demo-poster.jpg" width="760" alt="시연 영상 보기 (소개 페이지로 이동)"></a></p>

## 설치 · 업데이트

**macOS** (Apple silicon, Intel 모두) — macOS 기본 **터미널** 앱에서:

```bash
curl -fsSL https://raw.githubusercontent.com/01-june-0/k-term-ai-releases/main/install.sh | bash
```

**Windows** (64비트) — PowerShell에서:

```powershell
[Net.ServicePointManager]::SecurityProtocol = 'Tls12'; irm https://raw.githubusercontent.com/01-june-0/k-term-ai-releases/main/install.ps1 | iex
```

새 버전이 나오면 앱 안에 업데이트 안내가 뜨고, **업데이트**를 누르면 내려받아 다시 시작합니다.
같은 설치 명령을 다시 실행해도 최신 버전으로 업데이트됩니다. 설정과 저장한 호스트는 그대로 남습니다.
명령으로 업데이트할 때는 kTerm.AI를 먼저 종료하세요 (열린 터미널·SSH 세션은 닫힙니다). kTerm.AI 안의 터미널에서는 업데이트할 수 없습니다.

## 둘러보기

<table>
<tr>
<td><img src="docs/assets/cards/o2.webp" width="260" alt="접속하면 파일도 바로 옆에"></td>
<td><img src="docs/assets/cards/o4.webp" width="260" alt="명령어는 말로, 비밀번호는 가려서"></td>
<td><img src="docs/assets/cards/o5.webp" width="260" alt="일은 맡기고, 위험한 건 확인만"></td>
</tr>
<tr>
<td><img src="docs/assets/cards/o3.webp" width="260" alt="서버 4대에 한 번에"></td>
<td><img src="docs/assets/cards/o6.webp" width="260" alt="내 클라우드 폴더로 암호화 동기화"></td>
<td><img src="docs/assets/cards/o7.webp" width="260" alt="RDP · VNC도 앱 안에서"></td>
</tr>
<tr>
<td><img src="docs/assets/cards/o8.webp" width="260" alt="구독 · API · 로컬 서버까지"></td>
<td><img src="docs/assets/cards/g5.webp" width="260" alt="자동 실행은 AI가 아니라 kTerm이 정해요"></td>
<td><img src="docs/assets/cards/o9.webp" width="260" alt="작은 불편을 하나씩 지웠어요"></td>
</tr>
</table>

## 알아 둘 점

- 테스트 버전이라 Apple·Microsoft의 정식 서명이 없습니다.
- **macOS**: 위 설치 명령으로 설치하면 바로 열립니다. 릴리스 페이지에서 zip을 직접 받아 풀면 "확인되지 않은 개발자" 경고로 열리지 않으니 설치 명령을 써 주세요.
- **Windows**: "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 누르세요.
- macOS에서 처음 실행할 때 키체인 접근을 묻는 창이 뜰 수 있습니다. **항상 허용**을 누르면 됩니다.
- AI 기능은 설정 → AI에서 구독 CLI(Claude Code · Codex · Antigravity(Gemini)), API 키(Claude · GPT · Gemini), 로컬 AI 서버(Ollama 등) 중 하나를 고릅니다. AI 에이전트는 Antigravity를 뺀 나머지로 쓸 수 있습니다. CLI는 따로 설치·로그인되어 있어야 하고, 설치 방법은 같은 화면에 있습니다. Windows에서는 WSL 안에 설치한 CLI도 쓸 수 있습니다 (설정 → AI → 실행 위치).

## 삭제

- **macOS**: `응용 프로그램`의 kTerm.AI를 휴지통으로 옮깁니다. 설정까지 지우려면 `~/Library/Application Support/ai.kterm.app`, `~/Library/WebKit/ai.kterm.app`, `~/Library/Caches/ai.kterm.app` 폴더도 지웁니다. 저장한 비밀번호·키는 **키체인 접근** 앱에서 `ai.kterm.app`을 검색해 지웁니다. 세션 기록을 켰다면 `~/Documents/kTerm.AI Logs` 폴더도 남아 있습니다.
- **Windows**: 설정 → 앱 → kTerm.AI → 제거. 제거 화면에서 **애플리케이션 데이터 삭제하기**를 체크하면 설정도 함께 지워집니다. 저장한 비밀번호·키는 **자격 증명 관리자** → Windows 자격 증명에서 `ai.kterm.app` 항목을 지웁니다. 세션 기록을 켰다면 문서 폴더의 `kTerm.AI Logs`도 남아 있습니다.

## 문제 알리기

버그나 불편한 점은 [Issues](https://github.com/01-june-0/k-term-ai-releases/issues/new/choose)에 올려 주세요(GitHub 계정이 필요합니다).

- 0.1.5부터는 앱의 **설정 → 정보 → 문제 알리기…**(맥은 메뉴 막대의 도움말에도 있음)에서 버전 · OS · 최근 오류 기록을 함께 담아 바로 올릴 수 있습니다. 올리기 전에 올라갈 내용을 모두 보여 주고, 비밀번호 · 키 · 서버 주소는 가립니다.
- 이슈는 **누구나 볼 수 있습니다.** 서버 주소 · 계정 이름 · 비밀번호 · 키는 적지 말아 주세요. 남에게 보이면 안 되는 내용은 앱의 「파일로 저장」으로 저장해 배포한 사람에게 직접 전해 주세요.
- 화면 캡처는 이슈 입력 칸에 끌어다 놓으면 올라갑니다.
