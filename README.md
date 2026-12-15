# Buying Timing

QQQ 매수 타이밍 대시보드 (CNN 공포탐욕지수 · 150일선 괴리 · 주봉 RSI · EMA 3선).
GitHub Pages에 올리면 휴대폰 홈 화면에 앱처럼 설치할 수 있어요 (PWA).

## 파일
| 파일 | 역할 |
|---|---|
| `index.html` | 앱 본체 |
| `manifest.webmanifest` | 앱 이름·아이콘·전체화면 설정 |
| `sw.js` | 오프라인 실행, 새 버전 자동 확인 |
| `icon-192.png`, `icon-512.png` | 앱 아이콘 |

## GitHub에 올리기
1. github.com에서 **New repository** → 이름 예: `buying-timing` → Public → Create.
2. 저장소 화면에서 **Add file → Upload files**로 위 5개 파일(이 README 포함)을 폴더째가 아니라 **파일 그대로** 올리고 **Commit changes**.
3. **Settings → Pages → Build and deployment**에서 Source를 **Deploy from a branch**, Branch를 **main / (root)** 로 선택하고 Save.
4. 1~2분 뒤 `https://내아이디.github.io/buying-timing/` 주소가 생겨요.

## 휴대폰에 앱으로 설치
- **아이폰**: Safari로 위 주소 열기 → 공유 버튼 → **홈 화면에 추가**
- **안드로이드**: Chrome으로 주소 열기 → 메뉴(⋮) → **앱 설치** 또는 **홈 화면에 추가**

## 자동 시세 (선택)
앱 맨 아래 "자동 업데이트"에 twelvedata.com 무료 API 키를 한 번 저장하면 QQQ 종가를 자동으로 받아요.
키는 그 기기의 브라우저에만 저장되고, **코드나 GitHub에는 넣지 마세요.** 키 없이도 CSV를 올려 쓸 수 있어요.
공포탐욕지수는 CNN에서 자동으로 가져오고, 막히면 "데이터 넣기"에 직접 입력하세요.

## 수정본을 다시 올릴 때
같은 이름의 파일을 **Upload files**로 덮어쓰면 돼요. 예전 화면이 보이면 `sw.js` 첫 줄의 `buying-timing-v2` 숫자를 올려서 다시 올리고, 앱을 완전히 종료했다가 다시 여세요.
설정과 입력값은 기기별로 저장돼서 폰과 PC가 서로 공유되지 않아요.
