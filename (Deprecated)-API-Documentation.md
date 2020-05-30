## API Documentation

### This document has been deprecated. Instead, please refer to [here](https://draft-waffle.atlassian.net/wiki/spaces/DRAFTWAFFL/pages/33108/API+Documentation).

* * *

- Initial Data

| Table  | Content                                                                                                                                   |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| User   | `username="OAUTH2_TESTUSER", email="authuser@test.com", region=1, role="TEST_API,ROLE_USER,USER"`                                         |
| User   | `username="PASSWORD_TESTUSER", email="passworduser@test.com", password="testpassword"(encoded), region=1, role="TEST_API,ROLE_USER,USER"` |
| Region | `name="TEST_REGION"`                                                                                                                      |
- User Api Controller
    - User story(Scenario)
        - 새로운 사용자 : /api/v1/user/signup/ (회원가입) -> /api/v1/user/signin/ (가입 후 로그인, `Authentication` 발급) -> /api/v1/user/me/ (`Authentication`을 Headers에 포함해 서비스 사용)
        - 기존 사용자 : /api/v1/user/signin/ (로그인, `Authentication` 발급) -> /api/v1/user/me/ (`Authentication`을 Headers에 포함해 서비스 사용)


| Method | URL             | Request                                                     | Response  | Description                                                                                                                                                                                                                                                                     |
| ------ | --------------- | ----------------------------------------------------------- | --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| POST   | /api/v1/user/signin/           | `{grantType="OAUTH", accessToken, authProvider}`            | empty     | oAuth2를 통한 로그인 방식입니다. grantType은 OAUTH 명시하여야 합니다. authProvider는 KAKAO, FACEBOOK 등이 가능하지만 테스트환경에서는 TEST 를 사용해 주세요                                                                                                                     |
| POST   | /api/v1/user/signin/           | `{grantType="PASSWORD", email, password}`                     | empty  | Email & password 매칭을 통한 로그인 방식입니다. grantType은 PASSWORD를 명시하여야 합니다.                                                                                                                                                                                       |
| GET    | /api/v1/user/me/     | empty                                                       | `{email}` | Authentication이 필요합니다. 로그인 중인 유저의 이메일을 보내줍니다.                                                                                                                                                                                                            |
| POST   | /api/v1/user/signup/ | `{grantType="OAUTH", accessToken, authProvider, username }` | `{User}`  | oAuth2를 통한 새 사용자 생성 endpoint입니다. grantType은 OAUTH를 명시하여야 합니다. authProvider는 KAKAO, FACEBOOK 등이 가능하지만 테스트환경에서는 TEST 를 사용해 주세요. 이때 생성되는 유저의 email은 accessToken + "@test.com" 입니다. 로그인 성공시 유저 정보를 반환합니다. |
| POST   | /api/v1/user/signup/ | `{grantType="PASSWORD", email, password, username}` | `{User}`  | Email & password를 통한 새 사용자 생성 endpoint입니다. grantType은 PASSWORD를 명시하여야 합니다. 로그인 성공시 유저 정보를 반환합니다.                                                                                                                                          |
| POST   | /api/v1/user/info/ | `[{"regionName": "TEST_REGION",	"preferences": [{  "startAt": "HH:mm:ss",			  "endAt": "HH:mm:ss","dayOfWeek": "MONDAY"}]}]` | empty  | User의 선호 지역, 시간을 설정합니다. 시간은 요일, 시작시간, 종료시간을 List로 받아 다중으로 저장합니다.                                                                                                                              |
| GET   | /api/v1/user/playable/ | `?regionName=&dayOfWeek&startTime(HHmmss)&endTime` | `[{userid}]`  | User의 선호 지역, 시간을 설정합니다. 시간은 요일, 시작시간, 종료시간을 List로 받아 다중으로 저장합니다.                                                                                                                              |