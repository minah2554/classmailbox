# 📮 우리 반 우체통

2학년 2반의 1년을 마무리하는 **움직이는 방명록**이에요. 학생이 QR로 편지를 쓰면 교실 TV(전자칠판)에서 봉투가 열리며 편지가 펼쳐지고, 우표로 접혀 벽에 쌓여요.

## 화면 주소 (GitHub Pages 기준)
| 화면 | 주소 |
|---|---|
| 시작 화면 | `https://아이디.github.io/저장소이름/` |
| 📺 TV·전자칠판 | `https://아이디.github.io/저장소이름/tv/` |
| ✍️ 학생 편지 쓰기 (QR) | `https://아이디.github.io/저장소이름/write/` |
| 🔧 교사 관리 | `https://아이디.github.io/저장소이름/admin/` |
| 🖨 모아보기 인쇄 | `https://아이디.github.io/저장소이름/print/` |

짧은 주소라서 메신저로 보내도 링크가 잘리지 않아요.

## 설치 순서

### 1. Firebase 만들기
1. [Firebase 콘솔](https://console.firebase.google.com)에서 **프로젝트 추가**
2. **Realtime Database** → 데이터베이스 만들기 → **규칙** 탭에 `database.rules.json` 내용을 그대로 붙여넣고 **게시**
3. **Authentication** → 시작하기 → 로그인 방법 → **이메일/비밀번호** 사용 설정
4. **Authentication → 사용자 → 사용자 추가**: 이메일과 비밀번호는 `_private/관리자정보.md`를 보고 입력
5. **프로젝트 설정(⚙️) → 내 앱 → 웹 앱 추가(</>)** → 나오는 `firebaseConfig` 값을 복사

> Firebase 메뉴 이름과 무료 사용량은 바뀔 수 있어요. (확인 필요)

### 2. index.html 수정
`index.html` 맨 위 `CONFIG.firebase` 칸에 복사한 값을 붙여넣어요. `databaseURL`이 꼭 있어야 해요.

```js
firebase: {
  apiKey: "...",
  authDomain: "...",
  databaseURL: "https://....firebasedatabase.app",
  projectId: "...",
  appId: "..."
}
```

> Firebase 웹 설정값(apiKey 등)은 공개되어도 괜찮은 값이에요. 데이터는 `database.rules.json` 규칙이 지켜요.

### 3. GitHub에 올리기
- **GitHub Desktop이나 git으로 올리면** `.gitignore` 덕분에 `_private/` 폴더가 자동으로 빠져요.
- ⚠️ **GitHub 웹사이트에 끌어다 놓아 올릴 때는 `.gitignore`가 적용되지 않아요.** `_private` 폴더는 빼고 올려 주세요.
- 저장소 **Settings → Pages → Branch: main / (root)** → 저장하면 몇 분 뒤 주소가 생겨요.

### 4. 수업 당일
1. 전자칠판에서 `…/tv/` 열기 → 왼쪽 아래 **⛶ 전체화면**
2. 선생님 폰이나 PC에서 `…/admin/` 로그인 → 필요하면 **승인 후 공개** 켜기
3. 학생들이 TV의 QR을 찍고 편지 쓰기
4. 끝나면 `…/print/`에서 A4로 인쇄하거나 PDF로 저장

## 사진 편지 (올해 최고의 순간)
- 학생이 '올해 최고의 순간'에서 사진을 넣을 수 있어요. 폰에서 약 640px·100KB 이하로 줄여서 데이터베이스에 함께 저장돼요.
- **사진이 있는 편지는 승인 모드와 상관없이 항상 '대기'로 들어가요.** 관리 화면에서 확인하고 **공개**를 눌러야 TV에 떠요.
- 데이터베이스는 TV가 읽을 수 있도록 읽기가 공개되어 있어요. 행사가 끝나면 인쇄·PDF로 보관한 뒤 **전체 삭제**를 권장해요.
- `database.rules.json`이 바뀌면 Firebase 콘솔 **Realtime Database → 규칙**에 다시 붙여넣고 게시해야 해요.

## 전자칠판에서 안 보일 때
- 화면 아래에 빨간 안내가 뜨면 그 브라우저가 너무 오래된 거예요. 크롬·웨일·엣지 최신 버전으로 열어 주세요.
- 그래도 안 되면 `…/index.html?mode=tv` 주소로 직접 열어 보세요.
