# REST API 설계
- 일시: 2016년 10월 14일
- 버전: 2

## GET /courses
- 전체 강의 목록
- 퍼미션X
- 페이징?
- 교수별로 분류 => 클라이언트/서버?
- 예정/진행중인 강의만 표시
- 끝난 강의는 추가 요청으로 받아오기
- 한번에 다 주고 => 검색(필터)
- 끝난 강의도 검색에는 포함
- 특정한 교수의 전체 강의를 검색 (?)
```json
 {
 "id":1,
 "name": "교수 이름",
 "courses": [
      {

 		"id": 1,
 		"name": "HCI",
 		"status": "UPCOMMING"
       } 
   ]
 }
```
## GET /courses/search?query=${query}
- 해당하는 이름을 contains 하는 lectures 반환
- 끝난 강의도 포함

## GET /courses/search?professor=${professorId}&state=closed
- 특정한 교수의 강의인데 끝난 강의들

## GET /courses/${courseId}
- 특정한 강의에 대한 정보 반환

```json
{
  "id": 1,
  "name": "강의 이름",
  "instructors": [
    {
      "id": 1,
      "name": "교수 이름",
      "avatar_url": "https://..."
    }
  ],
  "lectures": [
    {
      "id": 1,
      "title": "수업 제목"
    }
  ]
}
```

## GET /courses/${courseId}/participants
- 권한 검사 => 해당 강의의 강사만 접근 가능

```json
[
  {
    "id": 1,
    "name": "교수 이름",
    "avatar_url": "https://..."
  }
]
```

## PATCH /courses/${courseId}/lectures
- 강의 내에서 수업의 순서 변경
- 권한 검사 => 해당 강의의 강사만 변경 가능

```json
{
  "swap": [17, 24]
}
```

## DELETE /courses/${courseId}
- 강의 삭제
- 권한 검사 => 해당 강의의 강사만 삭제 가능

## DELETE /lectures/${lectureId}
- 수업 삭제
- 권한 검사 => 해당 강의의 강사만 삭제 가능

## PATCH /lectures/${lectureId}/sessions
- 수업 내에서 학습목표의 순서 변경
- 권한 검사 => 해당 강의의 강사만 변경 가능

```json
{
  "swap": [17, 24]
}
```

## GET /sessions/${sessionId}
- 특정한 학습목표에 대한 정보 반환

```json
{
  "id": 1,
  "lecture": {
    "id": 1,
    "title": "수업 제목"
  },
  "comments": [
    {
      "content": "This is a first comment.",
      "attachmentUrl": "https://..."
    },
    {
      "content": "This is a second comment.",
      "attachmentUrl": "https://..."
    }
  ],
  "attachments": [
  ]
}
```

## DELETE /sessions/${sessionId}
- 학습목표 삭제
- 권한 검사 => 해당 강의의 강사만 삭제 가능

## GET /sessions/${sessionId}/participants
- 학습목표의 개인별 진행상황 표시
- 권한 검사 => 해당 강의의 강사만 접근 가능

```json
{
  "7": "close",
  "14": "open",
  "21": "close"
}
```

## PATCH /session/${sessionId}
- 학습목표의 개인별 진행상황 변경
- 권한 검사 => 해당 강의의 수강생/강사만 변경 가능

```json
{
  "state": "close"
}
```

## POST /sessions/${sessionId}/comments

```json
{
  "content": "This is a first comment.",
  "attachmentId": 7
}
```

## POST /sessions/${sessionId}/attachments

Content-type: multipart/form-data

```
"name"="name.ext"
"file"="file"
```

## GET /sessions/${sessionId}/attachments/${attachmentId}

## GET /sessions/${sessionId}/discussions

```json
{
  "dicussions": [
    {
      "id": 1,
      "title": "Discussion 1",
      "creator": {
        "id": 1,
        "name": "이름",
        "avatar_url": "https://..."
      },
      "created": "20161013T223842Z"
    },
    {
      "id": 7,
      "title": "Discussion 2",
      "creator": {
        "id": 1,
        "name": "이름",
        "avatar_url": "https://..."
      },
      "created": "20161013T223842Z"
    }
  ]
}
```

## GET /discussions/${discussionId}

```json
{
  "id": 1,
  "title": "Discussion 1",
  "content": "This is a discussion.",
  "replies": [
    {
      "id": 1,
      "comment": "This is first reply.",
      "creator": {
        "id": 1,
        "name": "이름",
        "avatar_url": "https://..."
      },
      "created": "20161013T223842Z"
    },
    {
      "id": 2,
      "comment": "This is second reply.",
      "creator": {
        "id": 1,
        "name": "이름",
        "avatar_url": "https://..."
      },
      "created": "20161013T223842Z"
    }
  ],
  "creator": {
    "id": 1,
    "name": "이름",
    "avatar_url": "https://..."
  },
  "created": "20161013T223842Z"
}
```

## POST /issues/${issueId}/discussions

```json
{
  "title": "Discussion 1",
  "content": "This is a discussion."
}
```

## POST /discussions/${discussionId}/replies

```json
{
  "comment": "This is a reply."
}


## 수강/강의중인 과목 목록
- 사용자 객체에 field 추가
- REST API 추가

### GET `/me/courses/{instruct,participate}`

```json
[
  {
    "id": 1,
    "name": "강의 이름 1",
    "state": "IN_SESSION",
    "instructors": [
      {
        "id": 1,
        "name": "교수 이름",
        "avatar_url": "https://..."
      }
    ]
  },
  {
    "id": 2,
    "name": "강의 이름 2",
    "state": "IN_SESSION",
    "instructors": [
      {
        "id": 1,
        "name": "교수 이름",
        "avatar_url": "https://..."
      }
    ]
  }
]
```

## 수강승인 기능
- `frontend` 수강생 목록에서 강의자가 수강 승인/거부/철회 가능

### PATCH `/courses/${courseId}/participants`
```json
{
    "7": "approve",
    "10": "decline",
    "12": "revoke"
}
```