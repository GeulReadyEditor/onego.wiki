### Content<br>
### 객체 설명<br>
#### Board
|Variable Type|Variable Name|
|:---:|:---:|
|String|id|
|String|email|
|String|nickName|
|String|title|
|String|subitle|
|String|titleImage|
|int|likes|
|Date|modDatetime|
|List&lt;Content&gt;|contents|
|List&lt;Comment&gt;|comments|
|List&lt;String&gt;|tags|
<br>

#### TempBoard
|Variable Type|Variable Name|
|:---:|:---:|
|String|id|
|String|email|
|String|title|
|String|subitle|
|String|titleImage|
|Date|modDatetime|
|List&lt;Content&gt;|contents|
|List&lt;Memo&gt;|memos|
|List&lt;String&gt;|tags|
<br>

#### Content
|Variable Type|Variable Name|
|:---:|:---:|
|int|no|
|String|title|
|String|subitle|
|String|content|
<br>

#### Comment
|Variable Type|Variable Name|
|:---:|:---:|
|String|id|
|String|email|
|String|nickName|
|String|comment|
|Date|modDatetime|
<br>

#### Memo
|Variable Type|Variable Name|
|:---:|:---:|
|int|no|
|String|memo|
<br>

### User
|Variable Type|Variable Name|
|:---:|:---:|
|String|userId|
|String|email|
|String|nickName|
|String|intro|
|String|profileImage|
|List&lt;String&gt;|scraps|
|List&lt;String&gt;|likes|
|List&lt;String&gt;|followers|
|List&lt;String&gt;|followings|
|List&lt;String&gt;|tags|


#### TempBoard API
|Method|Path Parameter|설명|Request Field|Response Field|
|:---:|:---:|----|---|---|
|GET|/tempBoard|한 페이지당 최대 5개의 tempBoard 데이터를 불러온다 |{<br>&nbsp;userEmail:String, <br>&nbsp;pageNumber:int<br>}|List&lt;tempBoard&gt;|
|GET|/tempBoard|tempBoardId에 대응되는 특정 tempBoard 데이터를 불러온다 |{<br>&nbsp;tempBoardId:String, <br>}|List&lt;tempBoard&gt;|
|GET|/tempBoard/count|tempBoardId에 대응되는 tempBoard 갯수를 불러온다 |{<br>&nbsp;userEmail:String, <br>}|List&lt;tempBoard&gt;|
|POST|/tempBoard|tempBoard를 저장 하고 생성한 tempBoardId를 받는다.|{<br>&nbsp;tempBoard<br>(id 입력x)<br>}|tempBoardId:String|
|POST|/tempBoard|tempBoard를 수정 하고 갱신한 tempBoardId를 받는다. |{<br>&nbsp;tempBoard<br>}| tempBoardId:String|
|DELETE|/tempBoard|tempBoard를 삭제한다.|{<br>&nbsp;boardIdx:String<br>}|boolean|
<br>

#### Board&Comment API
|Method|Path Parameter|설명|Request Field|Response Field|
|:---:|:---:|----|---|---|
|GET|/board|한 페이지당 최대 5개의 board 데이터를 불러온다, boardId로 검색시 길이가 1인 List&lt;temp_board&gt;를 반환. message body의 parameter에 따라 각각 검색 가능 |{<br>&nbsp; boardId:String,<br>&nbsp; userEmail:String, <br>&nbsp; title:String, <br>&nbsp; nickName:String,<br>&nbsp; tag:String ,  <br>&nbsp; (*필수)pageNumber:Int <br>}  |List&lt;board&gt;|
GET|/board/count|검색시(title,nickName,tag 각각을 이용한 검색가능, 전부 null일 경우 전체 board반환) 페이징을 위한 총 board의 갯수를 반환 |{<br>&nbsp; title:String, <br>&nbsp;nickName:String, <br>&nbsp;tag:String<br>}  |Number|
|POST|/board|작성 중인 글을 포스팅한다.|{<br>&nbsp; userEmail:String, <br>&nbsp; nickName:String, <br>&nbsp; title:String, <br>&nbsp; subtitle:String, <br>&nbsp; titleImageFile:MultipartFile, &nbsp; contents:List&lt;Content&gt;, <br>&nbsp; tags:List&lt;String&gt; <br>}|boolean|
|PUT|/board|포스트된 글을 수정한다.|{<br>&nbsp;boardId:String,<br>&nbsp; title:String, <br>&nbsp; subtitle:String, <br>&nbsp; titleImageFile:MultipartFile, &nbsp; contents:List&lt;Content&gt;, <br>&nbsp; tags:List&lt;String&gt; <br>}|boolean|
|DELETE|/board|포스트 글을 삭제한다.|{<br>&nbsp;boardId:String<br>}|boolean|
|GET|/comment|포스트의 댓글을 10개씩 한 페이지를 가져온다.|{<br>&nbsp;boardId:String, <br>&nbsp;pageNumber:Int <br>}|List&lt;comment&gt;|
|POST|/comment|포스트의 댓글을 등록한다.|{<br>&nbsp;boardId:String,<br>&nbsp;userEmail:String,<br>&nbsp;nickName:String, <br>&nbsp;comment:String <br>}|boolean|
|PUT|/comment|포스트의 댓글을 수정한다.|{<br>&nbsp;boardId:String, <br>&nbsp;commentId:String, <br>&nbsp;userEmail:String,<br>&nbsp;nickName:String,<br>&nbsp;comment:String <br>}|boolean|
|DELETE|/comment|포스트의 댓글을 삭제한다.|{<br>&nbsp;boardId:String, <br>&nbsp;commentId:String<br>}|boolean|
<br>

#### User
|Method|Path Parameter|설명|Request Field|Response Field|
|:---:|:---:|:----:|---|---|
|GET|/users/{email}|사용자 정보를 가져온다|{<br>&nbsp;email:String<br>}|user|
|POST|/users|사용자 정보를 저장한다|{<br>&nbsp;email:String, <br>&nbsp;nickname:String,<br>&nbsp;intro:String<br>}|boolean|
|PUT|/users/{email}|사용자 정보를 수정한다,<br>개별 수정 가능|{<br>&nbsp;nickname:String,<br>&nbsp;intro:String,<br>&nbsp;profileImageFile:MultipartFile,<br>&nbsp;tag:String<br>}|boolean|
|DELETE|/users/{email}|사용자 삭제한다|{<br>&nbsp;email:String<br>}|boolean|

<br><br>

#### Follow
|Method|Path Parameter|설명|Request Field|Response Field|
|:---:|:---:|:----:|---|---|
|GET|/followers/{email}|사용자 follower 목록을 가져온다|{}|List&lt;String&gt;|
|GET|/followings/{email}|사용자 following 목록을 가져온다|{}|List&lt;String&gt;|
|POST|/followings/{email}|email의 following 목록에 followrEmail을 추가하고 followEmail의 follower목록에 email을 추가한다 |{<br>&nbsp;followEmail:String<br>}|boolean|
|DELETE|/followings/{email}|email의 following 목록에 followrEmail을 삭제하고 followEmail의 follower목록에 email을 삭제한다|{<br>&nbsp;followEmail:String<br>}|boolean|

<br><br>
<br><br>

#### Like
|Method|Path Parameter|설명|Request Field|Response Field|
|:---:|:---:|:----:|---|---|
|POST|/{boardId}|게시글에 좋아요 버튼을 누르면, 게시글의 좋아요 count가 1 증가하고 user의 좋아요 글 목록에 게시글이 추가된다.|{<br>&nbsp;userEmail:String<br>}|boardLikes:int|
|POST|/{boardId}|좋아요 버튼을 누른 게시글에 좋아요 버튼을 다시 누르면, 게시글의 좋아요 count가 1 감소하고 user의 좋아요 글 목록에 해당 게시글이 삭제된다.|{<br>&nbsp;userEmail:String<br>}|boardLikes:int|

<br><br>