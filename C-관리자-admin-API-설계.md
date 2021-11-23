|기능|Method|URL|Request|response|
|---|:---|:---:|---:|---:|
|Admin 기수별 사용자 가져오기|GET|/admin/user/turn|turn|List\<User>
|Admin 기수 생성|POST|/admin/turn|turn|turn(Int)
|Admin 기수 삭제|DELETE|/admin/turn|turn|turn(int)
|Admin 기수 수정|PUT|/admin/turn|turn, turn|message
|Admin 발제모음 생성|POST|/admin/presentation|pre, pre|message
|Admin 발제모음 삭제|DELETE|/admin/presentation|pre|message
|Admin 발제모음 수정|PUT|/admin/presentation|pre|message
|Admin 타임어택 생성|POST|/admin/weeklytest|title/url|message
|Admin 타임어택 삭제|DELETE|/admin/weeklytest|title|message
|Admin 타임어택 수정|PUT|/admin/weeklytest|title/url, url|message
|Admin 게시판 글 삭제|DELETE|/admin/board/{idx}|idx|message
|Admin 게시판 댓글 삭제|DELETE|/admin/board/{idx}|idx|message
<br>
