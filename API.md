# MEMO
// TODO:
- response and request data structures

# Overview
## Root Endpoint
`API_DOMAIN/api`

## Response Error Format
This is an example for validation error messages.

```json
{
	"status": 502,
	"message": "Bad gateway.",
	"errors": {
		"validation": {
			"name": [
				"name is required",
				"name must be string"
			],
			"email": [
				"name is required",
				"name must be string"
			]
		}
	}
}
```

# Public API
Public API is open api that does not required authentication.

| Method |     Endpoint      |             Description             |
| :----- | :---------------- | :---------------------------------- |
| GET    | /posts            | Get all posts.                      |
| GET    | /posts/:title     | Get the specified post by title.    |
| GET    | /categories       | Get all categories.                 |
| GET    | /categories/:name | Get the specified category by name. |
| GET    | /tags             | Get all tags.                       |
| GET    | /tags/:name       | Get the specified tag by name.      |
| GET    | /configs          | Get all configs.                    |

## Post
### Get all posts
#### Endpoint
`GET /posts`

#### Query Parameters
| Name |  Type   | Required |       Description       |
| :--- | :------ | :------- | :---------------------- |
| page | integer | optional | A page number of posts. |

#### Example Response
```json
Request URL: https://example.com/posts
Request Method: GET
Status Code: 200
Pagination-Count: 20
Pagination-Page: 1
Pagination-Limit: 20
// TODO: editing
[
  {
    "id": 1,
    "status": "draft"
  },
  {
    "id": 2,
    "status": "published"
  },
  {
    "id": 3,
    "status": "archived"
  }
]
```

```json
Request URL: https://example.com/posts?page=5
Request Method: GET
Status Code: 200
Pagination-Count: 20
Pagination-Page: 5
Pagination-Limit: 20
// TODO: editing comments
[
  {
    "id": 1
  },
  {
    "id": 2
  },
  {
    "id": 3
  }
]
```

### Get the specified post by title
#### Endpoint
`GET /posts/:title`

#### Path Parameters
| Name  |  Type  | Required |    Description     |
| :---- | :----- | :------- | :----------------- |
| title | string | required | A title of a post. |

#### Example Response
```json
Request URL: https://example.com/posts/foo
Request Method: GET
Status Code: 200
// TODO: editing
{
  "id": 1
}
```

### Get all categories
#### Endpoint
`GET /categories`

#### Query Parameters
| Name |  Type   | Required |         Description          |
| :--- | :------ | :------- | :--------------------------- |
| page | integer | optional | A page number of categories. |

#### Example Response
```json
Request URL: https://example.com/categories
Request Method: GET
Status Code: 200
// TODO: editing
{
  "id": 1
}
```

```json
Request URL: https://example.com/categories?page=5
Request Method: GET
Status Code: 200
Pagination-Count: 20
Pagination-Page: 5
Pagination-Limit: 20
// TODO: editing
[
  {
    "id": 1
  },
  {
    "id": 2
  },
  {
    "id": 3
  }
]
```

### Get the specified category by name
#### Endpoint
`GET /categories/:name`

#### Path Parameters
| Name |  Type  | Required |      Description      |
| :--- | :----- | :------- | :-------------------- |
| name | string | required | A name of a category. |

#### Example Response
```json 
Request URL: https://example.com/categories/foo
Request Method: GET
Status Code: 200
// TODO: editing
{
  "id": 1
}
```

### Get all tags
#### Endpoint
`GET /tags`

#### Query Parameters
| Name |  Type   | Required |      Description       |
| :--- | :------ | :------- | :--------------------- |
| page | integer | optional | A page number of tags. |

#### Example Response
```json
Request URL: https://example.com/tags
Request Method: GET
Status Code: 200
// TODO: editing
{
  "id": 1
}
```

```json
Request URL: https://example.com/tags?page=5
Request Method: GET
Status Code: 200
Pagination-Count: 20
Pagination-Page: 5
Pagination-Limit: 20
// TODO: editing 
[
  {
    "id": 1
  },
  {
    "id": 2
  },
  {
    "id": 3
  }
]
```

### Get the specified tag by name
#### Endpoint
`GET /tag/:name`

#### Path Parameters
| Name |  Type  | Required |   Description    |
| :--- | :----- | :------- | :--------------- |
| name | string | required | A name of a tag. |

#### Example Response
`GET /tag/foo`

```json 
Request URL: https://example.com/tag/foo
Request Method: GET
Status Code: 200
// TODO: editing
{
  "id": 1
}
```

### Get all configs
#### Endpoint
`GET /configs`

#### Example Response
```json
Request URL: https://example.com/configs
Request Method: GET
Status Code: 200
// TODO: editing
{
  "id": 1
}
```

# Private API

Private API is closed api that does required authentication.

| Method |     Endpoint      |             Description              |
| :----- | :---------------- | :----------------------------------- |
| POST   | /authenticate     | Get a json web token by credentials. |
| POST   | /posts            | Store a newly post.                  |
| PATCH  | /posts/:title     | Update the specified post.           |
| DELETE | /posts/:title     | Remove the specified post.           |
| PATCH  | /comments/:id     | Update the specified comment.        |
| DELETE | /comments/:id     | Remove the specified comment.        |
| POST   | /categories       | Store a newly post.                  |
| PATCH  | /categories/:name | Update the specified category.       |
| DELETE | /categories/:name | Remove the specified category.       |
| POST   | /tags             | Store a newly tag.                   |
| PATCH  | /tags/:name       | Update the specified tag.            |
| DELETE | /tags/:name       | Remove the specified tag.            |
| POST   | /configs          | Store a newly tag.                   |
| PATCH  | /configs/:name    | Update the specified config by name. |

### Get a json web token by credentials
#### Endpoint
`POST /authenticate`

```json
Request URL: https://example.com/authenticate
Request Method: POST
Status Code: 200
// TODO: editing
{
  "email": "example@example.com",
  "password": "Password123",
}
```

#### Example Request
`POST /authenticate`

#### Example Response
```json
Request URL: https://example.com/authenticate
Request Method: POST
Status Code: 200
// TODO: editing
{
  "token": "tokenfoobar123"
}
```

### Store a newly post
#### Endpoint
`POST /posts`

#### Example Request
```json
Request URL: https://example.com/posts
Request Method: POST
Status Code: 200
Authorization: Bearer tokenfoobar123
// TODO: editing
{
  "id": "1",
}
```

#### Example Response
```json
Request URL: https://example.com/posts
Request Method: POST
Status Code: 200
// TODO: editing
{
  "id": "1",
}
```

### Update the specified post
#### Endpoint
`POST /posts/:title`

#### Example Request
```json
Request URL: https://example.com/posts/foo
Request Method: POST
Status Code: 200
Authorization: Bearer tokenfoobar123
// TODO: editing
{
  "id": "1",
}
```

#### Example Response
```json
Request URL: https://example.com/posts/foo
Request Method: POST
Status Code: 200
// TODO: editing
{
  "id": "1",
}
```

### Remove the specified post
#### Endpoint
`POST /posts/foo`

#### Example Request
```json
Request URL: https://example.com/posts/foo
Request Method: POST
Status Code: 200
Authorization: Bearer tokenfoobar123
// TODO: editing
{
  "id": "1",
}
```

#### Example Response
```json
Request URL: https://example.com/posts/foo
Request Method: POST
Status Code: 200
// TODO: editing
{
  "id": "1",
}
```

## Update the specified comment
#### Endpoint
`POST /posts/foo`

#### Example Request
```json
Request URL: https://example.com/posts/foo
Request Method: POST
Status Code: 200
Authorization: Bearer tokenfoobar123
// TODO: editing
{
  "id": "1",
}
```

#### Example Response
```json
Request URL: https://example.com/posts/foo
Request Method: POST
Status Code: 200
// TODO: editing
{
  "id": "1",
}
```

### Remove the specified comment
#### Endpoint
`POST /posts/foo`

#### Example Request
```json
Request URL: https://example.com/posts/foo
Request Method: POST
Status Code: 200
Authorization: Bearer tokenfoobar123
// TODO: editing
{
  "id": "1",
}
```

#### Example Response
```json
Request URL: https://example.com/posts/foo
Request Method: POST
Status Code: 200
// TODO: editing
{
  "id": "1",
}
```

### Store a newly category
#### Endpoint
`POST /categories`

#### Example Request
```json
Request URL: https://example.com/categories
Request Method: POST
Status Code: 200
Authorization: Bearer tokenfoobar123
// TODO: editing
{
  "id": "1",
}
```

#### Example Response
```json
Request URL: https://example.com/categories
Request Method: POST
Status Code: 200
// TODO: editing
{
  "id": "1",
}
```

### Update the specified category
#### Endpoint
`POST /categories/foo`

#### Example Request
```json
Request URL: https://example.com/categories/foo
Request Method: POST
Status Code: 200
Authorization: Bearer tokenfoobar123
// TODO: editing
{
  "id": "1",
}
```

#### Example Response
```json
Request URL: https://example.com/categories/foo
Request Method: POST
Status Code: 200
// TODO: editing
{
  "id": "1",
}
```

### Remove the specified category
#### Endpoint
`POST /categories/foo`

#### Example Request
```json
Request URL: https://example.com/categories/foo
Request Method: POST
Status Code: 200
Authorization: Bearer tokenfoobar123
// TODO: editing
{
  "id": "1",
}
```

#### Example Response
```json
Request URL: https://example.com/categories/foo
Request Method: POST
Status Code: 200
// TODO: editing
{
  "id": "1",
}
```

### Store a newly tag
#### Endpoint
`POST /tags`

#### Example Request
```json
Request URL: https://example.com/tags
Request Method: POST
Status Code: 200
Authorization: Bearer tokenfoobar123
// TODO: editing
{
  "id": "1",
}
```

#### Example Response
```json
Request URL: https://example.com/tags
Request Method: POST
Status Code: 200
// TODO: editing
{
  "id": "1",
}
```

### Update the specified tag
#### Endpoint
`POST /tags/foo`

#### Example Request
```json
Request URL: https://example.com/tags/foo
Request Method: POST
Status Code: 200
Authorization: Bearer tokenfoobar123
// TODO: editing
{
  "id": "1",
}
```

#### Example Response
```json
Request URL: https://example.com/tags/foo
Request Method: POST
Status Code: 200
// TODO: editing
{
  "id": "1",
}
```

### Remove the specified tag
#### Endpoint
`POST /tags/foo`

#### Example Request
```json
Request URL: https://example.com/tags/foo
Request Method: POST
Status Code: 200
Authorization: Bearer tokenfoobar123
// TODO: editing
{
  "id": "1",
}
```

#### Example Response
```json
Request URL: https://example.com/tags/foo
Request Method: POST
Status Code: 200
// TODO: editing
{
  "id": "1",
}
```

### Store a newly config
#### Endpoint
`POST /configs`

#### Example Request
```json
Request URL: https://example.com/configs
Request Method: POST
Status Code: 200
Authorization: Bearer tokenfoobar123
// TODO: editing
{
  "id": "1",
}
```

#### Example Response
```json
Request URL: https://example.com/configs
Request Method: POST
Status Code: 200
// TODO: editing
{
  "id": "1",
}
```

### Update the specified config
#### Endpoint
`POST /configs/foo`

#### Example Request
```json
Request URL: https://example.com/configs/foo
Request Method: POST
Status Code: 200
Authorization: Bearer tokenfoobar123
// TODO: editing
{
  "id": "1",
}
```

#### Example Response
```json
Request URL: https://example.com/configs/foo
Request Method: POST
Status Code: 200
// TODO: editing
{
  "id": "1",
}
```

### Remove the specified config
#### Endpoint
`POST /configs/foo`

#### Example Request
```json
Request URL: https://example.com/configs/foo
Request Method: POST
Status Code: 200
Authorization: Bearer tokenfoobar123
// TODO: editing
{
  "id": "1",
}
```

#### Example Response
```json
Request URL: https://example.com/configs/foo
Request Method: POST
Status Code: 200
// TODO: editing
{
  "id": "1",
}
```