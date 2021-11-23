|기능|Method|URL|Request|response|
|---|:---|:---:|---:|---:|
|회원가입|POST|/signup|{<br>“id” : “  “,<br>“password” : “  “,<br>“name“ : “  “,<br>“blog” : “  “,<br>“github” : “  “,<br>“turn” : “  “<br>}|{<br>“msg” : “회원가입 성공여부”<br>}
|로그인|POST|/login|{<br>“id” : “  “,<br>“password” : “  “<br>}|{<br>“msg” : “로그인 성공 여부”<br>}
|ID출석체크|PSOT|/signup/check|{<br>“id” : “  “<br>}
|중복 여부 
|마이페이지|GET|/users/{userId}|내용 12|유저 정보
|수정페이지|PUT|/users/{userId}|{<br>“id” : “  “,<br>“password” : “  “,<br>“name“ : “  “,<br>“blog” : “  “,<br>“github” : “  “,<br>“turn” : “  “<br>}|{<br>“msg” : “정보수정 성공 여부”<br>}
|기수별사용자|GET|/users/{turn}|내용 12|List \<User>
