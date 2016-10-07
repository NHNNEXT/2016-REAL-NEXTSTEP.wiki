# 객체 설계 (POJO)

## User (사용자)
- social login (GitHub)

| Name | Type | Description |
| ---- | ---- | ----------- |
| id | integer | **`@Id @GeneratedValue `** |
| name | string | **Required.** 이름 (실명) |
| nickname | string | 닉네임 |
| profile | string | 프로필 이미지 |

## Lecture (강의)
| Name | Type | Description |
| ---- | ---- | ----------- |
| id | integer | **`@Id @GeneratedValue `** |
| name | string | **Required.** 강의 이름 (e.g., 실전프로젝트) |
| description | string | 강의에 대한 간략한 설명 **(논의 필요)** |
| professor | reference | **Required.** 강의를 담당하는 교수 |
| status | enum | **Required.** 강의의 상태 (예정, 진행중, 완료) |
| participants | reference | **`@ManyToMany`** 강의에 참여하는 학생 목록 |
| courses | reference | **`@OneToMany`** 강의에 포함된 수업 목록 |

## Course (수업)
| Name | Type | Description |
| ---- | ---- | ----------- |
| id | integer | **`@Id @GeneratedValue `** |
| title | string | **Required.** 수업 제목 (e.g., 10월 7일 수업) |
| lecture | reference | **Required.** **`@ManyToOne`** 수업이 포함된 강의 |
| goals | reference | **`@OneToMany`** 수업에 포함된 학습목표 목록 |

## Goal/Issue (학습목표)
| Name | Type | Description |
| ---- | ---- | ----------- |
| id | integer | **`@Id @GeneratedValue `** |
| title | string | **Required.** 학습목표 제목 |
| course | reference | **Required.** **`@ManyToOne`** 학습목표가 포함된 수업 |
| comments | reference | 코멘트 목록 |
| attachments | reference | 첨부파일 목록 |

## Discussion (논의)
| Name | Type | Description |
| ---- | ---- | ----------- |
| id | integer | **`@Id @GeneratedValue `** |
| comment/content | string | **Required.** 논의 내용 |
| attachments | reference | 첨부파일 목록 |
| parent | reference | **Required.** 논의가 포함된 학습목표 |

## DiscussionReply extends Discussion (논의답글)
| Name | Type | Description |
| ---- | ---- | ----------- |
| type | enum | `REPLY` |
| parent | reference | **Required.** 논의답글이 포함된 논의 |

# Discussion

## 사용자에 대한 type 지정
- 사용자에 대해서 교수/학생을 지정할 것인지 여부
