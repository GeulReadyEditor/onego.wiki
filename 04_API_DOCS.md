### Content<br>

|Method|Path Parameter|설명|Request Field|Response Field|
|:---:|:---:|----|---|---|
|GET|/temp_board|Find 5 contents in a page, message body의 내용에 따라 tag, 작성자 id로 |{<br>&nbsp;&nbsp;userId:String, <br>boardIdx:String,<br>&nbsp;&nbsp;tag:String , <br>&nbsp;&nbsp;pageNumber: Int<br>}||
|POST|/temp_board|글을 저장한다.|{temp_board}||
|PUT|/temp_board|글을 수정한다.|{temp_board}||
|GET|/board|Find 5 contents in a page, message body의 내용에 따라 tag, 작성자 id로 |{<br>&nbsp;&nbsp;userId:String,<br> title:String, <br>nickName:String,<br>&nbsp;&nbsp;tag:String , <br>&nbsp;&nbsp;pageNumber: Int<br>}||
|POST|/board|글을 저장한다.|{temp_board}||
|DELETE|/board|글을 삭제한다.|{boardIdx:String}||
|GET|/comment|댓글을 가져온다.|{commentId:String, pageNumber: Int }||
|POST|/comment|댓글을 등록한다.|{commentId:String, comment:String}||
|PUT|/comment|댓글을 수정한다.|{commentId:String, comment:String }||
|DELETE|/comment|댓글을 삭제한다.|{commentId:String, }||


<br><br>

### User<br>

|Method|Path Parameter|설명|Request Field|Response Field|
|:---:|:---:|:----:|---|---|
|GET|/user/|사용자 정보를 가져온다|{userId:String}||
|POST|/user|사용자 정보를 저장한다|{<br>&nbsp;&nbsp;userId:String, <br>&nbsp;&nbsp;userId:String, <br>&nbsp;&nbsp;userNickname:String, <br>&nbsp;&nbsp;temp_board<br>}||
|PUT|/user|사용자 정보를 수정한다|{<br>&nbsp;&nbsp;scrap_board_id:String,<br>&nbsp;&nbsp;like_board_id:String,<br>&nbsp;&nbsp;follower_user_id:String, <br>&nbsp;&nbsp;following_user_id:String, <br>&nbsp;&nbsp;tag:String, <br>&nbsp;&nbsp;nickname:String<br>}||
|DELETE|/user|사용자 삭제한다|{user_id:String}||

<br><br>
