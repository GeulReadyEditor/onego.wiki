### Content<br>

|Method|Path Parameter|설명|Request Field|Response Field|
|:---:|:---:|----|---|---|
|GET|/content|Find 5 contents in a page, message body의 내용에 따라 tag, 작성자 id로 |{userId:String, tag:String}||
|PUT|/content|글을 수정한다.|{}||
|DELETE|/content|글을 삭제한다.|{contentId:String}||
|POST|/content|글을 등록한다.|{contentId:String, userId:String}||
<br><br>

### User<br>

|Method|URI|반환 값|
|:---:|:---:|----|
||ROOT/|게시글 목록?|
||ROOT/||
<br><br>

### Content<br>

|Method|URI|반환 값|
|:---:|:---:|----|
||ROOT/|게시글 목록?|
||ROOT/||
<br><br>