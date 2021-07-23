### Content<br>

|Method|Path Parameter|설명|Request Field|Response Field|
|:---:|:---:|----|---|---|
|GET|/tempBoard| - tempBoard의 id로 요청이 들어오는 경우 temp_board의 모든 데이터를 채워서 길이가 1인 List&lt;temp_board&gt;반환<br> - 그외 parameter 요청의 경우 tempBoard의 board_id,title을 채워서 최대길이 5인 List&lt;temp_board&gt;로 반환|{<br>&nbsp;userId:String, <br>&nbsp;tempBoardId:String, <br>&nbsp;pageNumber: Int<br>}|List&lt;temp_board&gt;|
|POST|/tempBoard|temp_board를 저장한다.|{<br>&nbsp;temp_board<br>}|boolean|
|PUT|/tempBoard|temp_board를 수정한다.|{<br>&nbsp;temp_board<br>}|boolean|
|DELETE|/tempBoard|temp_board를 삭제한다.|{<br>&nbsp;boardIdx:String<br>}|boolean|
|GET|/board| - board의 id로 요청이 들어오는 경우 board의 모든 데이터를 채워서 길이가 1인 List&lt;board&gt;반환<br> - 그외 parameter 요청의 경우 board의 board_id,title,nickname,userId만 채워서 최대길이 5인 List&lt;board&gt;로 반환|{<br>&nbsp;boardId:String,<br>&nbsp; boardTitle:String, <br>&nbsp;nickName:String,<br>&nbsp;tag:String , <br>&nbsp;pageNumber: Int<br>}|List&lt;board&gt;|
|POST|/board|작성 중인 글을 포스팅한다.|{<br>&nbsp;temp_board<br>}|boolean|
|DELETE|/board|포스트 글을 삭제한다.|{<br>&nbsp;boardId:String<br>}|boolean|
|GET|/comment|포스트의 댓글을 페이지당 10개 가져온다.|{<br>&nbsp;boardId:String<br>&nbsp;commentNo:String, <br>&nbsp;pageNumber: Int <br>}|List&lt;comment&gt;|
|POST|/comment|포스트의 댓글을 등록한다.|{<br>&nbsp;boardId:String<br>&nbsp;commentNo:String, <br>&nbsp;comment:String <br>}|boolean|
|PUT|/comment|포스트의 댓글을 수정한다.|{<br>&nbsp;boardId:String<br>&nbsp;commentNo:String, <br>&nbsp;comment:String <br>}|boolean|
|DELETE|/comment|포스트의 댓글을 삭제한다.|{<br>&nbsp;boardId:String<br>commentNo:String<br>}|boolean|


<br><br>

### User<br>

|Method|Path Parameter|설명|Request Field|Response Field|
|:---:|:---:|:----:|---|---|
|GET|/user/|사용자 정보를 가져온다|{<br>&nbsp;_id:String<br>}|user|
|POST|/user|사용자 정보를 저장한다|{<br>&nbsp;_id:String, <br>&nbsp;email:String,<br>&nbsp;nickName:String <br>&nbsp;intro:String <br>&nbsp;profileImage:String<br>}|boolean|
|PUT|/user|요청(command)에 따라 사용자 정보를 수정한다|{<br>&nbsp;command:string<br>&nbsp;nickName:String <br>&nbsp;intro:String <br>&nbsp;profileImage:String<br>&nbsp;scrap_board_id:String,<br>&nbsp;like_board_id:String,<br>&nbsp;follower_user_id:String, <br>&nbsp;following_user_id:String, <br>&nbsp;tag:String<br>}|boolean|
|DELETE|/user|사용자 삭제한다|{<br>&nbsp;user_id:String<br>}|boolean|

<br><br>
