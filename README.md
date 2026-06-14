# 돼지 의상 룰렛 타이머

OBS 브라우저 소스로 사용할 수 있는 의상별 룰렛 타이머입니다. 후원 이벤트가 들어오면 룰렛을 돌려 돼지 의상 또는 멧돼지 의상 타이머에 시간을 추가하거나 감소시킵니다.

## 주요 기능

- 돼지 의상 / 멧돼지 의상 타이머 2개 독립 동작
- 3,900원 후원: 룰렛으로 20분 또는 30분 추가
- 4,000원 후원: 룰렛으로 20분 또는 30분 감소
- 설정 페이지와 OBS 오버레이 페이지 분리
- 최근 룰렛 기록 표시
- 테스트 후원 버튼 제공
- 공식 OAuth / 세션 API 연동 구조 포함

## 준비물

- Node.js 20 이상
- 공식 개발자센터 애플리케이션
- API Scope: 후원 조회

## 설치

```bash
npm install
```

`.env.example`을 복사해 `.env`를 만듭니다.

```bash
copy .env.example .env
```

`.env`에 개발자센터에서 발급받은 값을 넣습니다.

```env
PLATFORM_CLIENT_ID=내_Client_ID
PLATFORM_CLIENT_SECRET=내_Client_Secret
PLATFORM_REDIRECT_URI=http://localhost:3000/auth/callback
```

개발자센터의 로그인 리디렉션 URL도 아래와 똑같이 맞춰야 합니다.

```text
http://localhost:3000/auth/callback
```

## 실행

```bash
npm run build
npm start
```

설정 페이지:

```text
http://127.0.0.1:3000/settings
```

OBS용 투명 오버레이:

```text
http://127.0.0.1:3000/overlay?transparent=1
```

권장 OBS 브라우저 소스 크기:

```text
1100 x 180
```

## 사용 순서

1. 서버를 실행합니다.
2. 설정 페이지를 엽니다.
3. OAuth 연결을 진행합니다.
4. 세션 연결 상태가 `subscribed_donation`인지 확인합니다.
5. OBS 브라우저 소스에 투명 오버레이 URL을 넣습니다.
6. 후원 이벤트가 들어오면 룰렛 결과와 타이머가 갱신됩니다.

## 주의사항

- `.env` 파일은 절대 GitHub에 올리지 마세요.
- `server/data/tokens.json`에는 인증 토큰이 저장되므로 공유하지 마세요.
- 다른 사용자는 각자 본인의 개발자센터 앱을 만들어 Client ID와 Client Secret을 넣어야 합니다.
- 공식 서비스명을 앱 이름이나 패키지명에 직접 넣지 않는 것을 권장합니다.
