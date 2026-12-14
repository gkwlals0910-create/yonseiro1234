# 연세로 서버

설치할 패키지 없이 Node.js 18 이상만 있으면 실행됩니다.

## 실행

```bash
node server.js
```

브라우저에서 http://localhost:3000 을 열면 됩니다.
같은 와이파이의 휴대폰에서는 `http://<이 컴퓨터 IP>:3000` 으로 접속할 수 있습니다.

처음 실행하면 시연 데이터(민원 4건)가 `data/db.json` 에 만들어집니다.
처음 상태로 되돌리려면 서버를 끄고 `data/db.json` 을 지운 뒤 다시 실행하세요.

## 환경 변수 (선택)

| 이름 | 설명 | 기본값 |
|---|---|---|
| `PORT` | 서버 포트 | `3000` |
| `ANTHROPIC_API_KEY` | 넣으면 "행정 문서로 변환"이 Claude로 동작합니다. 없으면 기본 양식으로 변환됩니다. | 없음 |
| `ANTHROPIC_MODEL` | 변환에 쓸 모델 | `claude-haiku-5-5` |
| `TOKEN_SALT` | 익명 ID를 만들 때 쓰는 비밀값. 실제 운영 시 반드시 바꾸세요. | 시연용 값 |
| `DATA_FILE` | 데이터 저장 위치 | `data/db.json` |

예: `ANTHROPIC_API_KEY=sk-ant-... PORT=8080 node server.js`

## 인터넷에 올리기 (Railway)

1. GitHub에 새 저장소를 만들고 이 폴더의 파일을 모두 올립니다 (`data` 폴더는 빼도 됩니다).
2. railway.com 에서 GitHub로 로그인 → New Project → Deploy from GitHub repo → 저장소 선택.
3. 프로젝트 화면 빈 곳을 우클릭 → Volume 추가 → 이 서비스에 연결, Mount path는 `/data`.
   (볼륨이 붙으면 서버가 자동으로 그 안에 `db.json`을 저장합니다. 볼륨이 없으면 다시 배포할 때마다 데이터가 초기화됩니다.)
4. 서비스 → Variables 에 `TOKEN_SALT`(아무 긴 문자열)를 넣고, 원하면 `ANTHROPIC_API_KEY`도 넣습니다.
5. 서비스 → Settings → Networking → Generate Domain 을 누르면 접속 주소가 생깁니다.
6. 그 주소 뒤에 `/api/health` 를 붙여 열었을 때 `{"ok":true,...}` 가 보이면 성공입니다.

## 서버가 하는 일

- 로그인: 학교 메일을 서버에서 확인하고, 익명 ID를 서버에서 만들어 세션을 발급합니다 (새로고침해도 로그인이 유지됩니다).
- 접수·공감·댓글·신고·해결 확인과 관리자 처리(긴급도 판정, 담당자 배정, 답변, 이관, 경고)를 모두 서버에서 검사하고 저장합니다.
- 관리자 기능은 관리자 계정으로 로그인한 세션만 쓸 수 있습니다.
- 학생 화면에는 관리자 전용 원문(마스킹 전 글)과 내부 판정 기록을 보내지 않습니다.
- 알림은 글쓴이와 공감한 모든 학생에게 쌓이고, 화면은 5초마다 새 내용을 불러옵니다.

## API

| 요청 | 설명 |
|---|---|
| `POST /api/login` | `{email, role, agree}` → 세션 발급 |
| `POST /api/logout` | 세션 종료 |
| `GET /api/state` | 현재 데이터 (헤더 `X-Session`) |
| `POST /api/action` | `{type, ...}` — submit, vote, comment, feedback, reportTicket, reportComment, setPref, markNotesRead, staff* |
| `POST /api/convert` | 행정 문서 변환 |
| `GET /api/health` | 상태 확인 |

## 참고

- 실제 학교 메일 인증(인증 메일 발송)은 아직 없습니다. 지금은 `@yonsei.ac.kr` 형식만 확인합니다.
- 관리자 계정 목록은 `server.js` 의 `STAFF_ACCOUNTS` 에서 바꿀 수 있습니다.
- 데이터는 JSON 파일 하나에 저장됩니다. 사용자가 많아지면 데이터베이스로 옮기는 것이 좋습니다.
