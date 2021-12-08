| 기능      | Method | URL                                                                    | Request                        | Response                                               |
|-----------|--------|------------------------------------------------------------------------------|--------------------------------|------------------------------------------------------------|
| 게시물작성 | POST    | /boards    |   {user, title, contents}  |  {"username": "이름","contents": "게시글"}   | 
| 게시물 수정 | PUT   | /boards    | {user, title, contents}  |   {"username": "이름","contents": "게시글","lastModifiedDate": "2021-12-01"          |
| 게시물 삭제 | DELETE    | /boards  | {user, title, contents} |  "result": "success", "msg": " 게시글 삭제되었습니다."  |
| 게시물 검색 | GET | /boards  |   |   {user, title, contents}     |
| 게시물 상세보기  | GET    | /board/{idx}  |    |     List\<board>     |
| 댓글 작성  | POST   |  /comments     |  {user, comments}     |    {"username": "이름","comments": "댓글"}      |
| 댓글 수정  | PUT    | /comments    |   {user, comments}    |      {"username": "이름","contents": "댓글","lastModifiedDate": "2021-12-01"      |
| 댓글 삭제  | DELETE |  /comments   |   {user, comments}     |  "result": "success","msg": "댓글 삭제되었습니다."                                                |



