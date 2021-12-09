## TIL 최신글 API
|기능|Method|URL|Request|response|
|---|:---|:---:|---:|---:|
|최신 블로그 글|GET|/posts|URL|{<br>idx:1,<br>title:게시글제목,<br>summary:게시물요약,<br>postlink:게시물URL,<br>imageurl:이미지URL,<br>user:사용자<br>}
|검색|GET|/posts/{searchtext}|searchtext<br>selecter|{<br>idx:1,<br>title:게시글제목,<br>summary:게시물요약,<br>postlink:게시물URL,<br>imageurl:이미지URL,<br>user:사용자<br>}
## 자유게시판 API 
| 기능      | Method | URL                                                                    | Request                        | Response                                               |
|-----------|--------|------------------------------------------------------------------------------|--------------------------------|------------------------------------------------------------|
| 게시판 작성 | POST    | /boards    |   {user, title, contents}  |  {"username": "이름","contents": "게시글"}   | 
| 게시판 수정 | PUT   | /board    | {user, title, contents}  |   {"username": "이름","contents": "게시글","ModifiedAt": "2021-12-01"          |
| 게시판 삭제 | DELETE    | /board  | {user, title, contents} |  "result": "success", "msg": " 게시글 삭제되었습니다."  |
| 게시판 검색 | GET | /boards/{searchboard}  |   |   {user, title, contents}     |
| 게시글 상세보기  | GET    | /boards/{idx}  |    |       |
| 댓글 작성  | POST   |  /comments     |  {user, comments}     |    {"username": "이름","comments": "댓글"}      |
| 댓글 수정  | PUT    | /comments    |   {user, comments}    |      {"username": "이름","contents": "댓글","ModifiedAt": "2021-12-01"      |
| 댓글 삭제  | DELETE |  /comments   |   {user, comments}     |  "result": "success","msg": "댓글 삭제되었습니다."                                                |
## 유저API
## 로그인 필요 표시 ⛔
<br>**Request Header**<br>
Authorization: Bearar + JWT
| 기능        | Method | URL                                                                    | Request                                  | Response                                               |
|--------------|--------|------------------------------------------------------------------------------|-----------------------------------------------|------------------------------------------------------|
| 로그인    |POST| /user/sign-in|{<br>"username": "아이디",<br>"password": "비밀번호"<br>} | {<br>“msg” : “로그인 성공 여부”<br>}|
| 회원가입  |POST| /user/sign-up|{<br>username: ID,<br>name: 이름,<br>password: PW,<br>blog: 블로그 링크,<br>github: 깃헙 링크,<br>turn: 기수<br>}| {<br>“msg” : “회원가입 성공여부”<br>}|
| 회원 정보 |GET| /user/{username} |⛔|{<br>username: ID,<br>name: 이름,<br>password: PW,<br>blog: 블로그 링크,<br>github: 깃헙 링크<br>,image: S3 이미지 링크<br>}|
| 회원 정보 수정 |PUT|/user|⛔<br>{<br>name: 이름,<br>password: PW,<br>blog: 블로그 링크,<br>github: 깃헙 링크<br>,image: S3이미지 링크<br>}|{<br>“msg” : “수정 성공 여부”<br>}|
| ID 중복 확인  |GET| /user/validation/username/{username}|   |{<br>“msg” : “중복 여부”<br>}|
## 멤버카드
| 기능        | Method | URL                                                                    | Request                        | Response                                               |
|--------------|--------|------------------------------------------------------------------------------|--------------------------------|------------------------------------------------------|
|멤버카드 전체|GET|/users||{<br>name: 이름,<br>blog: 블로그 링크,<br>github: 깃헙 링크,<br>image: S3 이미지 링크,<br>turn: 기수 정보<br>}  |
|멤버카드 이름 검색|GET|/users/{searchName}||{<br>name: 이름,<br>blog: 블로그 링크,<br>github: 깃헙 링크,<br>image: S3이미지 링크,<br>turn: 기수 정보<br>}|
## 내가 쓴글/ 댓글
| 기능        | Method | URL                                                                    | Request                        | Response                                               |
|--------------|--------|------------------------------------------------------------------------------|--------------------------------|------------------------------------------------------|
| 내가 쓴 글|GET| /user/boards| ⛔| {<br>idx: 게시판 idx,<br>title: 게시판 제목,<br>content: 게시물 내용,<br>createdAt: 글 작성일,<br>username: 작성자<br>} |
| 내가 쓴 댓글 |GET| /user/comments|⛔|{<br>idx: 댓글 idx,<br>content: 댓글 내용,<br>boardIdx: 게시물 idx,<br>boardTitle: 게시물 제목,<br>name: 작성자,<br>createdAt: 작성일<br>} |
## Admin API 
| 기능      | Method | URL                                           | Request                        | Response                                               |
|-----------|--------|---------------------------------------|-----------------------------------|-----------------------------------------------------|
| 기수 조회 | GET    | turn                                |                                | { data:List<turn> }                                    |
| 기수 생성 | POST   | admin/turn/{turnname}           |⛔ turnname                       | idx                                                             |
| 기수 수정 | PUT    | admin/turn                       |⛔ { "oldTurn":"이전기수", "newTurn":"바꿀기수" } | idx                                                    |
| 기수 삭제 | DELETE | admin/turn/{turnname}            |⛔ turnName                       | idx                                                            |
| 공지 조회  | GET    | admin/notice/{url}              | turn                           | { data: List<url,  urlName,   urlSection> }                    |
| 공지 생성  | POST   | admin/notice                    |⛔ {"urlName":"공지이름", "url":"url", "urlSection":"발제or타임어택"}                 | url                                                    |
| 공지 수정  | PUT    | admin/notice                    |⛔{"fromUrlName":"이전공지이름", "fromUrl":"이전url", "toUrlName":"바꿀공지이름", "toUrl":"바꿀url" "turn":"기수"}| url                                                    |
| 공지 삭제  | DELETE | admin/notice                   |⛔"urlName":"공지이름", "url":"url", "turn": "기수", "urlSection":"발제or타임어택"}       | url                                                    |
| User 조회 | GET    | admin/user                     |⛔"userTurnInfo":"유저의 기수", "curPage":"현재페이지", "searchWord":"검색할이름"}         | { count: '' data: List<userName, name, blog, github> } |
| User 삭제 | DELETE | admin/{userid}                  |⛔userid                                                   | username                                               |



