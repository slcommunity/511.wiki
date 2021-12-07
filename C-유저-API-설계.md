## 로그인 필요 표시 ⛔
<br>**Request Header**<br>
Authorization: Bearar + JWT

# USER API
| 기능        | Method | URL                                                                    | Request                                  | Response                                               |
|--------------|--------|------------------------------------------------------------------------------|-----------------------------------------------|------------------------------------------------------|
| 로그인    |POST| /user/sign-in|{<br>"username": "아이디",<br>"password": "비밀번호"<br>} | {<br>“msg” : “로그인 성공 여부”<br>}|
| 회원가입  |POST| /user/sign-up|{<br>username: ID,<br>name: 이름,<br>password: PW,<br>blog: 블로그 링크,<br>github: 깃헙 링크,<br>turn: 기수<br>}| {<br>“msg” : “회원가입 성공여부”<br>}|
| 회원 정보 |GET| /user/{username} |⛔|{<br>username: ID,<br>name: 이름,<br>password: PW,<br>blog: 블로그 링크,<br>github: 깃헙 링크<br>,image: S3 이미지 링크<br>}|
| 회원 정보 수정 |PUT|/user|⛔<br>{<br>name: 이름,<br>password: PW,<br>blog: 블로그 링크,<br>github: 깃헙 링크<br>,image: S3 이미지 링크<br>}|{<br>“msg” : “수정 성공 여부”<br>}|
| ID 중복 확인  |GET| /user/validation/username/{username}|   |{<br>“msg” : “중복 여부”<br>}|


<br><br>
# 멤버카드
| 기능        | Method | URL                                                                    | Request                        | Response                                               |
|--------------|--------|------------------------------------------------------------------------------|--------------------------------|------------------------------------------------------|
|멤버카드 전체|GET|/users||{<br>name: 이름,<br>blog: 블로그 링크,<br>github: 깃헙 링크,<br>image: S3 이미지 링크,<br>turn: 기수 정보<br>}  |
|멤버카드 이름 검색|GET|/users/{searchName}||{<br>name: 이름,<br>blog: 블로그 링크,<br>github: 깃헙 링크,<br>image: S3이미지 링크,<br>turn: 기수 정보<br>}|

<br><br>
# 내가 쓴 글/댓글
| 기능        | Method | URL                                                                    | Request                        | Response                                               |
|--------------|--------|------------------------------------------------------------------------------|--------------------------------|------------------------------------------------------|
| 내가 쓴 글|GET| /user/boards| ⛔| {<br>idx: 게시판 idx,<br>title: 게시판 제목,<br>content: 게시물 내용,<br>createdAt: 글 작성일,<br>username: 작성자<br>} |
| 내가 쓴 댓글 |GET| /user/comments|⛔|{<br>idx: 댓글 idx,<br>content: 댓글 내용,<br>boardIdx: 게시물 idx,<br>boardTitle: 게시물 제목,<br>name: 작성자,<br>createdAt: 작성일<br>} |