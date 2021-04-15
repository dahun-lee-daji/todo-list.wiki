# API Document

## Card API

### Card Create

- Description : 카드를 하나 생성(add)

- Request

```http
POST /api/cards
```

- Request Body

```
{
    "cardId": 2,
    "title": "title12",
    "content": "woody hi",
    "isApp": true,
    "position": 65535,
    "columnId": 2,
    "createdTime": "2021-04-15 01:34:11"
}
```

- Response

```
no response body
```

### Card Read

- Description : 모든 카드 목록 조회

- Request

```http
GET /api/cards
```

- Response

```
[
   {
     "cardId":1,
     "title":"title1",
     "content":"content1",
     "isApp":true,
     "position":65535,
     "createdTime":"2021-04-12 13:41:12"
   }, 
   { 
     "cardId":2,
     "title":"title2",
     "content":"content2",
     "isApp":true,
     "position":131070,
     "createdTime":"2021-04-12 13:41:12"
   }, 
   {
     "cardId":3,
     "title":"title3",
     "content":"content3",
     "isApp":false,
     "position":262140,
     "createdTime":"2021-04-12 13:41:12"
   }
]
```

### Card Update

- Description : 특정 카드 하나를 수정

- Request

```http
PUT /api/cards/{cardId}
```

- Request Body

```
{
    "cardId": 2,
    "title": "title12",
    "content": "woody hi",
    "isApp": true,
    "position": 65535,
    "columnId": 2,
    "createdTime": "2021-04-15 01:34:11"
}
```

- Response

```
no response body
```

### Card Delete

- Description : 특정 카드 하나를 삭제

- Request

```http
DELETE /api/cards/{cardId}
```

- Response

```
no response body
```

---

## Column API

### Column Create - not used

- Description : 칼럼 하나를 추가

- Request

```http
POST /api/columns
```

- Response

```
no response body
```

### Column Read - not used

- Description : 특정 Column의 카드들을 모두 가져옴

- Request

```http
GET /api/columns/{columnId}
```

- Response

```json
[
   {
     "cardId":1,
     "title":"title1",
     "content":"content1",
     "isApp":true,
     "position":65535,
     "createdTime":"2021-04-12 13:41:12"
   }, 
   { 
     "cardId":2,
     "title":"title2",
     "content":"content2",
     "isApp":true,
     "position":131070,
     "createdTime":"2021-04-12 13:41:12"
   }, 
   {
     "cardId":3,
     "title":"title3",
     "content":"content3",
     "isApp":false,
     "position":262140,
     "createdTime":"2021-04-12 13:41:12"
   }
]
```

### Column Update - not used

- Description : 특정 Column을 수정 (title만 수정)

- Request

```http
PUT /api/columns/{columnId}
```

- Response

```
no response body
```

### Column Delete - not used

- Description : 특정 Column 하나를 삭제

- Request

```http
DELETE /api/columns/{columnId}
```

- Response

```
no response body
```

---

## History API

- Description : History를 모두 가져옴

### History Read

- Request

```http
GET /api/histories
```

- Response

```json
[
  {
     "author":"August",
     "title":"title1",
     "action":"add",
     "from":null,
     "to":"ToDo",
     "date":"2021-04-12 13:47:36"
  },
  {
     "author":"roach",
     "title":"title2",
     "action":"move",
     "from":"ToDo",
     "to":"Doing",
     "date":"2021-04-12 13:47:36"
  }
]

```

- History의 create는 서버에서 모든 api가 호출될 때 마다 호출되도록 구현
- History의 update/delete는 불가능하도록 구현
---

## References

### REST API design with Spring
- https://spring.io/guides/gs/rest-service/
- https://spring.io/guides/tutorials/rest/

### RESTful URL design
- https://restfulapi.net/resource-naming/
- https://digitalbourgeois.tistory.com/54
- https://sanghaklee.tistory.com/57
- https://apiguide.readthedocs.io/en/latest/build_and_publish/use_RESTful_urls.html

### API Documentation
- https://learning.postman.com/docs/publishing-your-api/documenting-your-api/
- https://swagger.io/resources/articles/documenting-apis-with-swagger/
- https://stripe.com/docs/api/expanding_objects