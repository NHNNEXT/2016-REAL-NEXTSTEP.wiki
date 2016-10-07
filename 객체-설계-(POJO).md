# 사용자 (user)
- social login (GitHub)
- id:
- name: 이름(실명)
- nickname: 닉네임
- profileImage:
- ?List: 수업중인 강의 목록 (JPA-Map)
- ?List: 수강중인 강의 목록 (JPA-Map)

# 강의 (lecture)
- id: Auto-generated value
- name: String
- description: String - 한줄 설명 (필요할까?)
- professor: Reference
- status: 예정, 진행중, 완료
- participants: Reference (table)
- courses: Reference (JPA-Map)

# 수업 (course)
- id:
- title: String
- lecture: Reference
- goals: Reference (JPA-Map)

# 학습목표 (goal/issue) (애매)
- id:
- title:
- course: Reference
- comments:
- attachments:

# 논의 (discussion)
- id:
- comment/content: String
- attachments:
- parent: Reference (goal/issue)

# 논의답글 (discussion)
- type: REPLY (boolean/integer)
- parent: Reference (discussion)


# 교수냐 학생이냐
- 사용자에 대해서 지정될건지 (wishket, entry, ...)
- 강의에 대해서 지정될건지 - [v]
