### 엔드포인트
1. 게시글 엔드포인트
   * 전체 게시글 목록 조회 : `GET /articles`
   * 특정 게시글 조회 : `GET /articles/{article-id}`
   * 게시글 생성 : `POST /articles`
   * 특정 게시글 수정 : `PUT /articles/{article-id}`
   * 특정 게시글 삭제 : `DELETE /articles/{article-id}`

<br>

2. 댓글 엔드포인트
    * 특정 게시글의 전체 댓글 목록 조회 : `GET /articles/{article-id}/comments`
    * 댓글 생성 : `POST /articles/{article-id}/comments`
    * 특정 게시글 수정 : `PUT /articles/{article-id}/comments/{comment-id}`
    * 특정 게시글 삭제 : `DELETE /articles/{article-id}/comments/{comment-id}`

<br>

### 생성, 수정 시 request body 형식 (JSON)
<br>
1. 게시글 생성 & 수정 <br>

``` json
{
   "id" : 100,
   "title" : "응애 나 애기 게시글",
   "author" : "Big Baby",
   "body" : "응애",
}
```
<br>

2. 댓글 생성 & 수정 <br>

``` json
{
   "id" : 100,
   "body" : "응애 나 애기 댓글",
}
```
<br>


### 응답 데이터 형식(JSON)
<br>
1. 게시글 하나<br>

``` json

{
"article" : {
   "id" : 100,
   "title" : "힘의 차이가 느껴지십니까",
   "author" : "Lee Jerry",
   "body" : "ㅈㄱㄴ",
   "created_at" : "2022-06-03T12:25:16.637Z",
   "updated_at" : "2022-06-03T12:25:16.637Z"
  }
}
```
<br>
2. 게시글 목록<br>

``` json

{ 
"articles" : [{
   "id" : 100,
   "title" : "힘의 차이가 느껴지십니까",
   "author" : "Lee Jerry",
   "body" : "ㅈㄱㄴ",
   "created_at" : "2022-06-03T12:25:16.637Z",
   "updated_at" : "2022-06-03T12:25:16.637Z"
  }, {
   "id" : 101,
   "title" : "안느껴지는데요",
   "author" : "Lee Jerry",
   "body" : "헤헷",
   "created_at" : "2022-06-04T12:25:16.637Z",
   "updated_at" : "2022-06-04T12:25:16.637Z"
  }]
}
```
<br>

3. 게시물의 전체 댓글 조회<br>

``` json
{ 
"comments" : [{
   "id" : 1,
   "body" : "어쩔 티비",
   "created_at" : "2022-06-03T12:25:16.637Z",
   "updated_at" : "2022-06-03T12:25:16.637Z"
  }, {
   "id" : 2,
   "body" : "저쩔 냉장고",
   "created_at" : "2022-06-04T12:25:16.637Z",
   "updated_at" : "2022-06-04T12:25:16.637Z"
  }]
}
```
<br>

