# sns-studio-ig-callback

SNS 콘텐츠 스튜디오(이 PC에서 도는 앱)의 인스타그램 연결용 중간 페이지.
메타의 통합 로그인은 https 돌아올 주소만 받으므로, 이 페이지가 받은 `code`·`state`를
`http://localhost:4001/api/celeb-shorts/instagram/callback`으로 그대로 넘긴다.
