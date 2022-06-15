# 이슈트래커 API 명세 초안

## 1. 이슈 관련 기능

### 이슈 목록 보기

GET `/issues`

> *안드로이드 분들이 작성해 주신 플로우 화면 참고해서, 이슈 목록에서 필요해 보이는 정보들을 우선 넣었습니다. 추가하거나 뺄 데이터 있으면 말씀해 주세요!*
> 

```json
[
	{
		"issueId": 1,
		"mileStoneId": 2,
		"labels": 
	[ 
		{"labelId": 1, "labelName": "Feature", "labelColor": "0xFFFFFF"},
		{"labelId": 2, "labelName": "Fix", "labelColor": "0xFFB3C0"}
	],
		"title": "API 명세 작성하기",
		"description": "API 명세를 작성합니다.",
		"isOpened": false,
	},
	{
		"issueId": 2,
		"mileStoneId": 3,
		"labelId":
	[
		{"labelId": 2, "labelName": "Fix", "labelColor": "0xFFB3C0"}
	],
		"title": "위키 수정하기",
		"description": "API 관련 위키 수정.",
		"isOpened": true,
	},
]
```

### 이슈 검색하기

GET `/issues?title=”제목"`

- 디비 쌩으로 검색

### 이슈 상세 정보 보기

GET `/issues/{issueId}`

- response

```json
{
	"issueId": 1,
	"mileStoneId": 2,
	"labels": 
	[ 
		{"labelId": 1, "labelName": "Feature", "labelColor": "0xFFFFFF"},
		{"labelId": 2, "labelName": "Fix", "labelColor": "0xFFB3C0"}
	],
	"arthorId": 1521,
	"assigneeId": [ 1521, 402, 2506 ],
	"title": "API 명세 작성하기",
	"description": "API 명세를 작성합니다.",
	"isOpened": true,
	"createdAt": "2022-06-13T15:55:24",
}
```

### 이슈 추가하기

POST `/issues`

- request

```json
{
	"mileStoneId": 2,
	"labelId": [ 1, 3, 4 ],
	"arthorId": 1521,
	"assigneeId": [ 1521, 402, 2506 ],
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

### 이슈 수정하기

PATCH `/issues/{issueId}`

> *이슈 open과 close를 이슈의 내용 수정과는 별개의 태스크로 관리한다면, 이 경우 REST API 경로를 어떻게 설계해야 할까?*
> 
- request

```json
{
	"mileStoneId": 2,
	"labelId": [ 1, 3, 4 ],
	"arthorId": 1521,
	"assigneeId": [ 1521, 402, 2506 ],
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

```json
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}
```

### (이슈 내에서) 사용하는 이미지 업로드

POST `/images`

- request
    
    > *HTTP의 multipart를 이용해 form-data로 파일을 보내야 합니다. 저도 파일 업로드를 제대로 해본 적은 없어서, 공부 후에 더 자세히 말씀드릴게요! 아래는 안드로이드에서 서버에 파일 데이터를 보내는 방법에 관한 자료입니다.*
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
{
	"labelId": 12,
	"name": "Feature"
	"description": "새로운 기능 추가",
	"backgroundColor": "0xFFFFFF"
}
```

### 레이블 추가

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

### 마일스톤 목록 보기

> *DB에는 issues로 FK를 담아 두어야 issue의 open/close 상태가 마일스톤 요청 시 동기화됨.*
> 

GET `/milestones`

```json
[
	{
		"milestoneId": 123,
		"arthorId": 1542,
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
}
```

### 마일스톤 수정

PATCH `/milestones/{milestoneId}`

- request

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
		{"issueId": 3, "title": "자기소개 하기"}
	],
}
```

- response

```json
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}
```

### 마일스톤 삭제

DELETE `/milestones/{milestoneId}`

- response

```json
{
	"statusCode": 200,
	"message": "요청이 완료되었습니다."
}
```