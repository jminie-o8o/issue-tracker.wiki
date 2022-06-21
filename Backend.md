# 이슈트래커 API 명세

인용문 처리 해 놓은 부분들은 안드로이드 분들께서 한번 확인해 주시면 감사하겠습니다!

## 1. 이슈 관련 기능

### 이슈 목록 보기
# 이슈트래커 API 명세

## 1. 이슈 관련 기능

### 이슈 목록 보기

GET `/issues`


```json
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

```

### 이슈 검색하기

GET `/issues?title=”제목"`

- 이슈 목록 보기와 response 동일

### 이슈 상세 정보 보기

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

### 이슈 추가하기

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

```
{
	"issueId": 3
}

```

### 이슈 내용 수정하기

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

### 이슈 열기 / 닫기

PATCH `/issues/{issueId}/status`

`issueId`에 해당하는 이슈의 상태가 Open일 때는 Close, Close일 때는 Open으로 토글됨.

- response (status code가 200일 경우)

```json
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}

```

### 이슈 삭제하기

DELETE `/issues/{issueId}`

- response

```
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}

```

### 댓글 보기

GET `/issues/{issueId}/comments`

- response

```json
[
	{
		"commentId": 1,
		"authorName": "Josh",
		"authorProfileImageUrl": "https://s3.ap-northeast-2.amazonaws.com/mybucket/image.jpg",
		"content": "댓글 내용입니다.",
		"createdAt": "2022-06-13T15:55:24",
		"modifiedAt": "2022-06-13T15:55:24"

	},
	{
		"commentId": 2,
		"authorName": "Ivy",
		"authorProfileImageUrl": "https://s3.ap-northeast-2.amazonaws.com/mybucket/image.jpg",
		"content": "댓글 내용입니다.",
		"createdAt": "2022-06-13T15:55:24",
		"modifiedAt": "2022-06-13T15:55:24"
	}
]
```

### 댓글 추가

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

### 댓글 수정

PATCH `/issues/{issueId}/comments/{commentId}`

- request
    
    ```json
    	{
    		"userId": 142,
    		"content": "쓸 댓글 내용",
    	}
    ```
    
- response (응답코드 200일 경우)

```
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}
```

### 댓글 삭제

DELETE `/issues/{issueId}/comments/{commentId}`

- response (응답코드 200일 경우)

```
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}
```

### 이미지 업로드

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
    	"imageUrl": "https://s3.ap-northeast-2.amazonaws.com/mybucket/image.jpg"
    }
    
    ```
    

## 2. 레이블 관련 기능

### 전체 레이블 보기

GET `/labels`

```json
[
	{
		"labelId": 12,
		"name": "Feature"
		"description": "새로운 기능 추가",
		"backgroundColor": "0xFFFFFF"
		"letterColor": "0x000000"
	},
	{
		"labelId": 11,
		"name": "Fix"
		"description": "버그 수정",
		"backgroundColor": "0xFFFFFF"
		"letterColor": "0x000000"
	}
]
```

### 레이블 추가

POST `/labels`

- request

```json
{
	"name": "Feature"
	"description": "새로운 기능 추가",
	"backgroundColor": "0xFFFFFF"
	"letterColor": "0x000000"
}

```

- response (status code 200일 경우)

```
{
	"labelId": 124
}

```

## 3. 마일스톤 관련 기능

### 마일스톤 추가

POST /milestones

- request

```python
{
	"title": "마일스톤 1",
	"description": "마일스톤입니다."
	"dueDate": "2022-06-13"
}
```

- response

```python
{
	"milestoneId": 142
}
```

### 마일스톤 목록 보기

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

### 마일스톤 상세 보기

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

### 마일스톤 수정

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

```
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}

```

### 마일스톤 삭제

DELETE `/milestones/{milestoneId}`

- response

```
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}

```

GET `/issues`

> 안드로이드 분들이 작성해 주신 플로우 화면 참고해서, 이슈 목록에서 필요해 보이는 정보들을 우선 넣었습니다. 추가하거나 뺄 데이터 있으면 말씀해 주세요!
> 

```json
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

```

### 이슈 검색하기

GET `/issues?title=”제목"`

- 이슈 목록 보기와 response 동일

### 이슈 상세 정보 보기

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

### 이슈 추가하기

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
}

```

- response (status code가 200일 경우)

```
{
	"issueId": 3
}

```

### 이슈 수정하기

PATCH `/issues/{issueId}`

- request

```json
{
	"mileStoneId": 2,
	"labelId": 2,
	"authorId": 1521,
	"assigneeId": 402,
	"title": "API 명세 작성하기",
	"description": "API 명세를 작성합니다.",
	"isOpened": true,
}

```

- response (status code가 200일 경우)

```json
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}

```

### 이슈 삭제하기

DELETE `/issues/{issueId}`

- response

```
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}

```

### 댓글 보기

GET `/issues/{issueId}/comments`

- response

```json
[
	{
		"commentId": 1,
		"authorName": "Josh",
		"authorProfileImageUrl": "https://s3.ap-northeast-2.amazonaws.com/mybucket/image.jpg",
		"content": "댓글 내용입니다.",
		"createdAt": "2022-06-13T15:55:24",
		"modifiedAt": "2022-06-13T15:55:24"

	},
	{
		"commentId": 2,
		"authorName": "Ivy",
		"authorProfileImageUrl": "https://s3.ap-northeast-2.amazonaws.com/mybucket/image.jpg",
		"content": "댓글 내용입니다.",
		"createdAt": "2022-06-13T15:55:24",
		"modifiedAt": "2022-06-13T15:55:24"
	}
]
```

### 댓글 추가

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

### 댓글 수정

PATCH `/issues/{issueId}/comments/{commentId}`

- request
    
    ```json
    	{
    		"userId": 142,
    		"content": "쓸 댓글 내용",
    	}
    ```
    
- response (응답코드 200일 경우)

```
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}
```

### 댓글 삭제

DELETE `/issues/{issueId}/comments/{commentId}`

- response (응답코드 200일 경우)

```
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}
```

### 이미지 업로드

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
    	"imageUrl": "https://s3.ap-northeast-2.amazonaws.com/mybucket/image.jpg"
    }
    
    ```
    

## 2. 레이블 관련 기능

### 전체 레이블 보기

GET `/labels`

```json
[
	{
		"labelId": 12,
		"name": "Feature"
		"description": "새로운 기능 추가",
		"backgroundColor": "0xFFFFFF"
		"letterColor": "0x000000"
	},
	{
		"labelId": 11,
		"name": "Fix"
		"description": "버그 수정",
		"backgroundColor": "0xFFFFFF"
		"letterColor": "0x000000"
	}
]
```

### 레이블 추가

POST `/labels`

- request

```json
{
	"name": "Feature"
	"description": "새로운 기능 추가",
	"backgroundColor": "0xFFFFFF"
	"letterColor": "0x000000"
}

```

- response (status code 200일 경우)

```
{
	"labelId": 124
}

```

## 3. 마일스톤 관련 기능

### 마일스톤 목록 보기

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

### 마일스톤 상세 보기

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

### 마일스톤 수정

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

```
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}

```

### 마일스톤 삭제

DELETE `/milestones/{milestoneId}`

- response

```
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}

```
