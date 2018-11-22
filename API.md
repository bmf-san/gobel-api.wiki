# MEMO
// TODO:
- post public or private ?
- comment approved or approved pending
- validation

# Overview
## Root Endpoint
`API_DOMAIN/api`

## Response Error Format
```json
{
  "error" : {
    "status" : 502,
    "message" : "Bad gateway."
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

### Query Parameters
| Name |  Type   | Required |       Description       |
| :--- | :------ | :------- | :---------------------- |
| page | integer | optional | A page number of posts. |

#### Example Response
`GET /posts`

```json
Pagination-Count: 20
Pagination-Page: 1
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

`GET /posts?page=5`

```json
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
`GET /posts/foo`

```json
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
`GET /categories`

```json
// TODO: editing
{
  "id": 1
}
```

`GET /categories?page=5`

```json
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
`GET /categories/foo`

```json 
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
`GET /tags`

```json
// TODO: editing
{
  "id": 1
}
```

`GET /tags?page=5`

```json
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
// TODO: editing
{
  "id": 1
}
```

### Get all configs
#### Endpoint
`GET /configs`

#### Example Response
`GET /tags`

```json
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
| PATCH  | /configs/:name    | Update the specified config by name. |

### Get a json web token by credentials
#### Endpoint
`GET /posts/:title`

#### Path Parameters
| Name  |  Type  | Required |           Description            |
| :---- | :----- | :------- | :------------------------------- |
| title | string | Required | Get the specified post by title. |

#### Example Response
`GET /posts/foo`

```json
// TODO: editing
{
	username: "NewUsername",
	email: "Email@Email.com"
}
```
