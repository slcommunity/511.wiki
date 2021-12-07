| 기능      | Method | URL                                                                    | Request                        | Response                                               |
|-----------|--------|------------------------------------------------------------------------------|--------------------------------|------------------------------------------------------------|
| 기수 탐색 | GET    | admin/turn                                                             |                                | { data:List<> }                                    |
| 기수 생성 | POST   | admin/turn/{turnName}                                                  | turnName                       | idx                                                    |
| 기수 수정 | PUT    | admin/turn                                                             | { "oldTurn":"", "newTurn":"" } | idx                                                    |
| 기수 삭제 | DELETE | admin/turn/{turnName}                                                  | turnName                       | idx                                                    |
| 공지 탐색  | GET    | admin/url/{url}                                                        | turn                           | { data: List<url,  urlName,   urlSection> }            |
| 공지 생성  | POST   | admin/url?urlName=''&url=''&turn=''&urlSection=''                  |                                | url                                                    |
| 공지 수정  | PUT    | admin/url?fromUrlName=''&fromUrl=''&toUrlName=''&toUrl=''&turn=''|                                | url                                                    |
| 공지 삭제  | DELETE | admin/url?urlName=''&url=''&turn=''&urlSection=''                  |                                | url                                                    |
| User 탐색 | GET    | admin/user?userTurnInfo=''&curPage=''&searchWord=''                 |                                | { count: '' data: List<username, name, blog, github> } |
| User 삭제 | DELETE | user/{userId}                                                          | userId                         | username                                               |
<br>
