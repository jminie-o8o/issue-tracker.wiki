# 이슈트래커 기능 API 명세

## 1. 이슈 관련 기능

### 1-1. 이슈 목록 보기

GET `/issues`

필터: `issues?isOpened=true&authorId=1&labelId=2&milestoneId=3`

- isOpened: true / false
- 나머지는 각 author, label, milestone의 id값(정수)
- 조건 없을 시 열림 상태의 이슈 조회됨.

```json
{
	"issues": 
	[
		{
			"issueId": 1,
			"mileStoneTitle": "마일스톤1",
			"label":
				{"labelId": 1, "name": "Feature", "backgroundColor": "0xFFFFFF", "letterColor": "0x000000"},
			"title": "API 명세 작성하기",
			"description": "API 명세를 작성합니다.",
			"isOpened": false
		},
		{
			"issueId": 2,
			"mileStoneTitle": "마일스톤1",
			"label":
				{"labelId": 1, "labelName": "Feature", "labelColor": "0xFFFFFF"},
			"title": "위키 수정하기",
			"description": "API 관련 위키 수정.",
			"isOpened": true
		}
	]
}

```

### 1-2. 이슈 검색하기

GET `/issues?title=제목`

- 이슈 목록 보기와 response 동일

### 1-3. 이슈 상세 정보 보기

GET `/issues/{issueId}`

- response

```json
{
	"issueId": 1,
	"mileStone":
		{"milestoneId": 1, "name": "마일스톤1"},
	"label":
		{"labelId": 1, "name": "Feature", "backgroundColor": "0xFFFFFF", "letterColor": "0x000000"},
	"author": 1521,
	"assigneeId": 402,
	"title": "API 명세 작성하기",
	"description": "API 명세를 작성합니다.",
	"isOpened": true,
	"createdAt": "2022-06-13T15:55:24",
	"modifiedAt": "2022-06-13T15:55:24"
}

```

### 1-4. 이슈 추가하기

POST `/issues`

- request

```json
{
	"mileStoneId": 2,
	"labelId": 1,
	"authorId": 1521,
	"assigneeId": 2506,
	"title": "API 명세 작성하기",
	"description": "API 명세를 작성합니다.",
	"isOpened": true,
}

```

- response (status code가 200일 경우)

```json
{
	"issueId": 3
}
```

### 1-5. 이슈 내용 수정하기

PATCH `/issues/{issueId}`

- request

```json
{
	"labelId": 2,
	"authorId": 1521,
	"assigneeId": 402,
	"title": "API 명세 작성하기",
	"description": "API 명세를 작성합니다.",
}

```

- response (status code가 200일 경우)

```json
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}

```

### 1-6. 이슈 열기 / 닫기

PATCH `/issues/{issueId}/status`

`issueId`에 해당하는 이슈의 상태가 Open일 때는 Close, Close일 때는 Open으로 토글됨.

- response (status code가 200일 경우)

```json
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}

```

### 1-7. 이슈 삭제하기

DELETE `/issues/{issueId}`

- response

```json
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}

```

### 1-8. 이슈 여러 개 열기 / 닫기

PATCH `/issues`

- request

```json
{
	"issueIds": [1, 2]
}
```

- response(200일 경우)

```json
{
	"statusCode": 200,
	"message": "이슈 상태가 변경되었습니다."
}
```

### 1-9. 이슈 여러 개 삭제

DELETE `/issues`

- request

```json
{
	"issueIds": [1, 2]
}
```

- response(200일 경우)

```json
{
	"statusCode": 200,
	"message": "이슈가 성공적으로 삭제되었습니다."
}
```

### 1-10 이슈 댓글 보기

GET `/issues/{issueId}/comments`

- response

```json
{
	"comments":
	[
		{
			"commentId": 1,
			"authorName": "Josh",
			"authorProfileImageUrl": "<https://s3.ap-northeast-2.amazonaws.com/mybucket/image.jpg>",
			"content": "댓글 내용입니다.",
			"createdAt": "2022-06-13T15:55:24",
			"modifiedAt": "2022-06-13T15:55:24"
	
		},
		{
			"commentId": 2,
			"authorName": "Ivy",
			"authorProfileImageUrl": "<https://s3.ap-northeast-2.amazonaws.com/mybucket/image.jpg>",
			"content": "댓글 내용입니다.",
			"createdAt": "2022-06-13T15:55:24",
			"modifiedAt": "2022-06-13T15:55:24"
		}
	]
}
```

### 1-11. 이슈 댓글 추가

POST `/issues/{issueId}/comments`

- request

```json
[
	{
		"userId": 142,
		"content": "쓸 댓글 내용",
	}
]

```

- response (응답코드 200일 경우)

```json
{
	"commentId": 142
}

```

### 1-12. 이슈 댓글 수정

PATCH `/issues/{issueId}/comments/{commentId}`

- request

```json
	{
		"userId": 142,
		"content": "쓸 댓글 내용",
	}

```

- response (응답코드 200일 경우)

```json
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}

```

### 1-13. 이슈 댓글 삭제

DELETE `/issues/{issueId}/comments/{commentId}`

- response (응답코드 200일 경우)

```json
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}

```

### 1-14. 이미지 업로드

POST `/images`

유저 프로필 이미지와 이슈 내에서 사용하는 이미지 업로드 기능입니다.

- request
    
    > HTTP의 multipart를 이용해 form-data로 파일을 보내야 합니다. 저도 파일 업로드를 제대로 해본 적은 없어서, 공부 후에 더 자세히 말씀드릴게요! 아래는 안드로이드에서 서버에 파일 데이터를 보내는 방법에 관한 자료입니다.
    > 
    > - [안드로이드에서 서버에 form-data로 파일 보내기](https://gaybee.tistory.com/42)
- response
    
    ```json
    {
    	"imageId": 12,
    	"imageUrl": "<https://s3.ap-northeast-2.amazonaws.com/mybucket/image.jpg>"
    }
    
    ```
    

## 2. 레이블 관련 기능

### 2-1. 전체 레이블 보기

GET `/labels`

```json
{
	"labels":
	[
		{
			"labelId": 12,
			"name": "Feature"
			"description": "새로운 기능 추가",
			"backgroundColor": "0xFFFFFF"
		},
		{
			"labelId": 11,
			"name": "Fix"
			"description": "버그 수정",
			"backgroundColor": "0xFFFFFF"
		}
	]
}
```

### 2-2. 레이블 추가

POST `/labels`

- request

```json
{
	"name": "Feature"
	"description": "새로운 기능 추가",
	"backgroundColor": "0xFFFFFF"
}

```

- response (status code 200일 경우)

```json
{
	"labelId": 124
}

```

## 3. 마일스톤 관련 기능

### 3-1. 마일스톤 추가

POST /milestones

- request

```json
{
	"title": "마일스톤 1",
	"description": "마일스톤입니다."
	"dueDate": "2022-06-13"
}

```

- response

```json
{
	"milestoneId": 142
}

```

### 3-2. 마일스톤 목록 보기

GET `/milestones`

```json
[
	{
		"milestoneId": 123,
		"title": "마일스톤 123",
		"description": "123번째 마일스톤입니다."
		"dueDate": "2022-06-13",
		"openedIssuesCount": 2
		"closedIssuesCount": 1,
	},
	{
		"milestoneId": 124,
		"title": "마일스톤 124",
		"description": "124번째 마일스톤입니다."
		"dueDate": "2022-06-13",
		"openedIssuesCount": 3,
		"closedIssuesCount": 0,
	}
]

```

### 3-3. 마일스톤 상세 보기

GET `/milestones/{milestoneId}`

- response

```json
{
	"milestoneId": 123,
	"title": "마일스톤 1",
	"description": "마일스톤입니다."
	"dueDate": "2022-06-13",
	"openedIssues":
	[
		{"issueId": 1, "title": "API 명세 작성"},
		{"issueId": 2, "title": "맛있는 밥 먹기"}
	],
	"closedIssues":
	[
		{"issueId": 3, "title": "자기소개 하기"},
	],
	"createdAt": "2022-06-13T15:55:24",
		"modifiedAt": "2022-06-13T15:55:24"
}

```

### 3-4. 마일스톤 수정

PATCH `/milestones/{milestoneId}`

- request

```json
{
	"title": "마일스톤 1",
	"description": "마일스톤입니다."
	"dueDate": "2022-06-13",
}

```

- response

```json
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}

```

### 3-5. 마일스톤 삭제

DELETE `/milestones/{milestoneId}`

- response

```json
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}

```

### 3-6. 마일스톤 여러 개 삭제

DELETE `/milestones`

- request

```json
{
	"milestoneIds": [1, 2]
}
```

- response(200일 경우)

```json
{
	"statusCode": 200,
	"message": "마일스톤이 성공적으로 삭제되었습니다."
}
```


# 로그인 API 명세

### 1. Oauth로 로그인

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
            

### 2. 이메일/PW로 로그인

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

### 3. 회원가입(이메일/PW)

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

### 4. 로그아웃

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
