# 이슈트래커 로그인 API 명세

### Oauth로 로그인

POST `/login/oauth`

- request

```json
{
	"authCode": "fjelifjwelfijweilfwjfliwejflei",
	"oauthClientName": "KAKAO"
}
```
oautchClientName은 카카오일 경우 "KAKAO", 깃헙일 경우 "GITHUB"으로 보내주시면 됩니다.

oauth는 현재 해당 유저 정보가 서버 DB에 있으면 로그인, 없으면 신규 회원 가입을 진행하는 로직으로 되어 있습니다.(별도 회원가입 UI 불필요)

- response

```json
{
    "accessToken": {
	"token": "wjfelwifjdlifwjilfjwji",
	"expiresAt": "2022-06-28T15:55:24"
    },
    "refreshToken": {
	"token": "leijflwefjwleifjwelifjw",
	"expiresAt": "2022-06-30T15:55:24"
    }
}
```

- 이후 API 요청부터는 JWT 토큰을 header의 authorization 필드에 넣어서 보내주시면 됩니다!
    - **JWT 토큰 만료 시**
        - response(401 Not Authorized)
        
        ```json
        {
        	"status": 401,
        	"message": "엑세스 토큰이 만료되었습니다. refresh 토큰을 사용해 갱신하세요."
        }
        ```
        
        - 이후 POST `/login/refesh`
            - request
                - header의 Authorization 필드에 refresh 토큰을 담아서 요청.
            - response(refresh 토큰의 유효기한이 남았을 때)
            
            ```json
            {
                "accessToken": {
	            "token": "wjfelwifjdlifwjilfjwji",
	            "expiresAt": "2022-06-28T15:55:24"
                },
                "refreshToken": {
	            "token": "leijflwefjwleifjwelifjw",
	            "expiresAt": "2022-06-30T15:55:24"
                }
            }
            ```
            
            - response(refresh 토큰도 만료되었을 때, 401 Not authorized)
            
            ```json
            {
            	"status": 401,
            	"message": "refresh 토큰이 만료되었습니다. 다시 로그인해주세요."
            }
            ```
            

### 이메일/PW로 로그인

POST `/login`

- request

```json
{
	"email": "sample@email.net",
	"password": "samplepassword123"
}
```

- response

```json
{
    "accessToken": {
	"token": "wjfelwifjdlifwjilfjwji",
	"expiresAt": "2022-06-28T15:55:24"
    },
    "refreshToken": {
	"token": "leijflwefjwleifjwelifjw",
	"expiresAt": "2022-06-30T15:55:24"
    }
}
```

### 회원가입(이메일/PW)

POST `/register`

- request

```json
{
	"email": "sample@email.net",
	"password": "samplepassword123",
	"displayName": "Codesquad"
}
```

- response(응답코드 200일 경우)

```json
{
	"status": 200,
	"message": "회원가입에 성공했습니다."
}
```

### 로그아웃

POST /logout

- request
    - header의 Authorization 필드에 JWT 토큰을 담아서 요청
- response

```json
{
	"status": 200,
	"message": "로그아웃에 성공했습니다."
}
```
