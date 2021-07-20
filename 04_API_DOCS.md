### Content<br>

|Method|Path Parameter|설명|Request Field|Response Field|
|:---:|:---:|----|---|---|
|GET|/temp_board|Find 5 contents in a page, message body의 parameter에 따라 각각 검색 가능 |{<br>userId:String, <br>boardIdx:String,<br>tag:String , <br>pageNumber: Int<br>}|temp_board|
|POST|/temp_board|글을 저장한다.|{<br>&ensp;temp_board<br>}|boolean|
|PUT|/temp_board|글을 수정한다.|{<br>&ensp;temp_board<br>}|boolean|
|GET|/board|한 페이지당 5개의 board 데이터를 불러온다. contents, message body의 parameter에 따라 각각 검색 가능 |{<br>&ensp;userId:String,<br>&ensp; title:String, <br>&ensp;nickName:String,<br>&ensp;tag:String , <br>&ensp;pageNumber: Int<br>}|List&lt;board&gt;|
|POST|/board|작성 중인 글을 포스팅한다.|{<br>&ensp;temp_board<br>}|boolean|
|DELETE|/board|포스트 글을 삭제한다.|{<br>&ensp;boardIdx:String<br>}|boolean|
|GET|/comment|포스트의 댓글을 가져온다.|{<br>&ensp;commentId:String, <br>&ensp;pageNumber: Int <br>}|comment|
|POST|/comment|포스트의 댓글을 등록한다.|{<br>&ensp;commentId:String, <br>&ensp;comment:String <br>}|boolean|
|PUT|/comment|포스트의 댓글을 수정한다.|{<br>&ensp;commentId:String, <br>&ensp;comment:String <br>}|boolean|
|DELETE|/comment|포스트의 댓글을 삭제한다.|{<br>&ensp;commentId:String, }|boolean|


<br><br>

### User<br>

|Method|Path Parameter|설명|Request Field|Response Field|
|:---:|:---:|:----:|---|---|
|GET|/user/|사용자 정보를 가져온다|{userId:String}|user|
|POST|/user|사용자 정보를 저장한다|{<br>userId:String, <br>userId:String, <br>userNickname:String, <br>temp_board<br>}|boolean|
|PUT|/user|사용자 정보를 수정한다|{<br>scrap_board_id:String,<br>like_board_id:String,<br>follower_user_id:String, <br>following_user_id:String, <br>tag:String, <br>nickname:String<br>}|boolean|
|DELETE|/user|사용자 삭제한다|{user_id:String}|boolean|

<br><br>
