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

### 응답 데이터 형식
<br>
1. 게시글 하나<br>

``` json

{
"article" : {
   "id" : 100,
   "title" : "힘의 차이가 느껴지십니까",
   "author" : "Lee Jerry",
   ""

  }
}

```
