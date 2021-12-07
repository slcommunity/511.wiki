|기능|Method|URL|Request|response|
|---|:---|:---:|---:|---:|
|최신 블로그 글|GET|/posts|URL|{<br>idx:1,<br>title:게시글제목,<br>summary:게시물요약,<br>postlink:게시물URL,<br>imageurl:이미지URL,<br>user:사용자<br>}
|검색|GET|/posts/{searchtext}|searchtext<br>selecter|{<br>idx:1,<br>title:게시글제목,<br>summary:게시물요약,<br>postlink:게시물URL,<br>imageurl:이미지URL,<br>user:사용자<br>}