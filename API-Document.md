# API Document

## Card API

### Card Create

- Description : 카드를 하나 생성(add)

- Request

```http
POST /api/cards
```

- Response

```json
{
	"cardId" : "{cardId}"
}
```

### Card Read

- Description : 카드를 모두 읽음 -> 현재는 사용안함

- Request

```http
GET /api/cards
```

- Response

```json
{
	"cardId" : "{cardId}"
}
```

### Card Update

- Description : 특정 카드 하나를 수정

- Request

```http
PUT /api/cards/{cardId}
```

- Response

```json
{
	"cardId" : "{cardId}"
}
```

### Card Delete

- Description : 특정 카드 하나를 삭제

- Request

```http
DELETE /api/cards/{cardId}
```

- Response

```json
{
	"cardId" : "{cardId}"
}
```

---

## Column API

### Column Create

- Description : 칼럼 하나를 추가

- Request

```http
POST /api/columns
```

- Response

```json
{
	"cardId" : "{cardId}"
}
```

### Column Read

- Description : 칼럼 하나를 가져옴

- Request

```http
GET /api/columns
```

- Response

```json
{
	"cardId" : "{cardId}"
}
```

### Column Update

- Description : 특정 아이템 하나를 수정. (title만 수정)

- Request

```http
POST /api/columns/{columnId}
```

- Response

```json
{
	"cardId" : "{cardId}"
}
```

### Column Delete

- Description : 특정 아이템 하나를 삭제

- Request

```http
DELETE /api/columns/{columnId}
```

- Response

```json
{
	"cardId" : "{cardId}"
}
```

---

## History API

- Description : 히스토리를 모두 가져옴

### History Read

- Request

```http
GET /api/histories
```

- Response

```json
{
	"cardId" : "{cardId}"
}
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