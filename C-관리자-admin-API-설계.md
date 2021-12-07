## 로그인 필요 표시 ⛔
<br>**Request Header**<br>
Authorization: Bearar + JWT

# admin API
| 기능      | Method | URL                                           | Request                        | Response                                               |
|-----------|--------|---------------------------------------|-----------------------------------|-----------------------------------------------------|
| 기수 탐색 | GET    | turn                                |                                | { data:List<turn> }                                    |
| 기수 생성 | POST   | admin/turn/{turnname}           |⛔ turnname                       | idx                                                             |
| 기수 수정 | PUT    | admin/turn                       |⛔ { "oldTurn":"이전기수", "newTurn":"바꿀기수" } | idx                                                    |
| 기수 삭제 | DELETE | admin/turn/{turnname}            |⛔ turnName                       | idx                                                            |
| 공지 탐색  | GET    | admin/notice/{url}              | turn                           | { data: List<url,  urlName,   urlSection> }                    |
| 공지 생성  | POST   | admin/notice                    |⛔ {"urlName":"공지이름", "url":"url", "urlSection":"발제or타임어택"}                 | url                                                    |
| 공지 수정  | PUT    | admin/notice                    |⛔{"fromUrlName":"이전공지이름", "fromUrl":"이전url", "toUrlName":"바꿀공지이름", "toUrl":"바꿀url" "turn":"기수"}| url                                                    |
| 공지 삭제  | DELETE | admin/notice                   |⛔"urlName":"공지이름", "url":"url", "turn": "기수", "urlSection":"발제or타임어택"}       | url                                                    |
| User 탐색 | GET    | admin/user                     |⛔"userTurnInfo":"유저의 기수", "curPage":"현재페이지", "searchWord":"검색할이름"}         | { count: '' data: List<userName, name, blog, github> } |
| User 삭제 | DELETE | admin/{userid}                  |⛔userid                                                   | username                                               |
<br>
