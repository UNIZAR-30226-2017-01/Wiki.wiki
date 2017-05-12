## HTTP method allowed

|  Method  |              Description                  |
| -------- | ----------------------------------------- |
| `GET`    | Get a resource or get a list of resources |
| `POST`   | Create a control                          |
| `PUT`    | Update (next version)                     |
| `DELETE` | Delete a resource                         |
## Code Response

|  Code  |                         Description                          |
| ------ | ------------------------------------------------------------ |
| `200`  | Success                                                      |
| `201`  | Success - new resource build.                                |
| `204`  | Success - there is not a resource to response                |
| `400`  | Bad Request - i.e. invalid request                           |
| `401`  | Unauthorized - no token for this resource                    |
| `404`  | Not Found - resource doesn't exist                           |
| `422`  | Unprocessable Entity - i.e. validation error                 |
| `429`  | Request exceeded the limit                                   |
| `500`  | Server error                                                 |
| `503`  | Server holidays                                              |
## Endpoints
### Get user
#### [GET] /api/user
##### Request
```json
-H "Content-Type: application/json"
-H "Authorization: admin"
```
##### Response
```json
HTTP/1.1 200 OK
Date: Sat, 01 Apr 2017 18:43:41 GMT
Connection: keep-alive
Content-Type: application/json
Content-Length: 42
Server: Jetty(9.0.6.v20130930)
Via: 1.1 vegur

{"id":2,"name":"admin","password":"admin"}
```
### Create a new user
#### [POST] /api/user/signup
##### Request
```json
-H "Content-Type: application/json"
-body {"name":"test","password":"test"}
```
##### Response
```json
HTTP/1.1 200 OK
Date: Sat, 01 Apr 2017 18:43:41 GMT
Connection: keep-alive
Content-Type: application/json
Content-Length: 42
Server: Jetty(9.0.6.v20130930)
Via: 1.1 vegur

{"id":2,"name":"admin","password":"admin"}
```
### Login user
#### [POST] /api/user/login
##### Request
```json
-H "Content-Type: application/json"
-body {"name":"test","password":"test"}
```
##### Response
```json
HTTP/1.1 200 OK
Date: Sat, 01 Apr 2017 18:43:41 GMT
Connection: keep-alive
Content-Type: application/json
Content-Length: 42
Server: Jetty(9.0.6.v20130930)
Via: 1.1 vegur

{"id":2,"name":"admin","password":"admin"}
```
### Get recipes
#### [GET] /api/recipes
##### Request
```json
-H "Content-Type: application/json"
-H "Authorization: admin"
```
##### Response
```json
HTTP/1.1 200 OK
Date: Sat, 01 Apr 2017 18:43:41 GMT
Connection: keep-alive
Content-Type: application/json
Content-Length: 42
Server: Jetty(9.0.6.v20130930)
Via: 1.1 vegur

[{
  "id": 26,
  "ingredients": [
    {
      "id": 60,
      "name": "Pechuga",
      "quantity": "2Kg",
      "recipe": 26,
      "step": -1
    }
  ],
  "name": "receta espaguetis",
  "outstanding": 0,
  "person": 0,
  "picture": "",
  "steps": [
    {
      "id": 20,
      "information": "Colocar en una olla agua con un poco de aceite y sal y llevar a ebullicion",
      "ingredients": [
        {
          "id": 61,
          "name": "Comino",
          "quantity": "50 gramos",
          "recipe": -1,
          "step": 20
        }
      ],
      "recipe": 26,
      "step": 1,
      "timer": 0,
      "utensils": [
        {
          "id": 18,
          "name": "Alfombra",
          "recipe": -1,
          "step": 20
        }
      ]
    }
  ],
  "total_time": 1,
  "user": {
    "id": 1,
    "name": "test",
    "password": "test"
  },
  "utensils": [
    {
      "id": 17,
      "name": "plato",
      "recipe": 26,
      "step": -1
    }
  ]
},
{
  "id": 26,
  "ingredients": [
    {
      "id": 60,
      "name": "Pechuga",
      "quantity": "2Kg",
      "recipe": 26,
      "step": -1
    }
  ],
  "name": "receta espaguetis",
  "outstanding": 0,
  "person": 0,
  "picture": "",
  "steps": [
    {
      "id": 20,
      "information": "Colocar en una olla agua con un poco de aceite y sal y llevar a ebullicion",
      "ingredients": [
        {
          "id": 61,
          "name": "Comino",
          "quantity": "50 gramos",
          "recipe": -1,
          "step": 20
        }
      ],
      "recipe": 26,
      "step": 1,
      "timer": 0,
      "utensils": [
        {
          "id": 18,
          "name": "Alfombra",
          "recipe": -1,
          "step": 20
        }
      ]
    }
  ],
  "total_time": 1,
  "user": {
    "id": 1,
    "name": "test",
    "password": "test"
  },
  "utensils": [
    {
      "id": 17,
      "name": "plato",
      "recipe": 26,
      "step": -1
    }
  ]
}]
```
#### [GET] /api/recepie/{id}
##### Request
```json
-H "Content-Type: application/json"
-H "Authorization: admin"
```
##### Response
```json
HTTP/1.1 200 OK
Date: Sat, 01 Apr 2017 18:43:41 GMT
Connection: keep-alive
Content-Type: application/json
Content-Length: 42
Server: Jetty(9.0.6.v20130930)
Via: 1.1 vegur

{
  "id": 26,
  "ingredients": [
    {
      "id": 60,
      "name": "Pechuga",
      "quantity": "2Kg",
      "recipe": 26,
      "step": -1
    }
  ],
  "name": "receta espaguetis",
  "outstanding": 0,
  "person": 0,
  "picture": "",
  "steps": [
    {
      "id": 20,
      "information": "Colocar en una olla agua con un poco de aceite y sal y llevar a ebullicion",
      "ingredients": [
        {
          "id": 61,
          "name": "Comino",
          "quantity": "50 gramos",
          "recipe": -1,
          "step": 20
        }
      ],
      "recipe": 26,
      "step": 1,
      "timer": 0,
      "utensils": [
        {
          "id": 18,
          "name": "Alfombra",
          "recipe": -1,
          "step": 20
        }
      ]
    }
  ],
  "total_time": 1,
  "user": {
    "id": 1,
    "name": "test",
    "password": "test"
  },
  "utensils": [
    {
      "id": 17,
      "name": "plato",
      "recipe": 26,
      "step": -1
    }
  ]
}
```
### Update recepies
#### [PUT] /api/recepie/{id}
##### Request
```json
-H "Content-Type: application/json"
-H "Authorization: admin"
--data=
{
  "id": 20,
  "ingredients": [
    {
      "id": 48,
      "name": "Lechuga",
      "quantity": "2Kg",
      "recipe": 20,
      "step": -1
    }
  ],
  "name": "ensalada",
  "outstanding": 1,
  "person": 5,
  "picture": "",
  "steps": [
    {
      "id": 14,
      "information": "Limpiar la lechuga",
      "ingredients": [
        {
          "id": 49,
          "name": "Comino",
          "quantity": "50 gramos",
          "recipe": -1,
          "step": 14
        }
      ],
      "total_time": 15,
      "recipe": 20,
      "step": 1
    }
  ],
  "total_time": 1
}
```
##### Response
```json
HTTP/1.1 200 OK
Date: Sat, 01 Apr 2017 18:43:41 GMT
Connection: keep-alive
Content-Type: application/json
Content-Length: 42
Server: Jetty(9.0.6.v20130930)
Via: 1.1 vegur

{
  "id": 20,
  "ingredients": [
    {
      "id": 48,
      "name": "Lechuga",
      "quantity": "2Kg",
      "recipe": 20,
      "step": -1
    }
  ],
  "name": "ensalada",
  "outstanding": 1,
  "person": 5,
  "picture": "",
  "steps": [
    {
      "id": 14,
      "information": "Limpiar la lechuga",
      "ingredients": [
        {
          "id": 49,
          "name": "Comino",
          "quantity": "50 gramos",
          "recipe": -1,
          "step": 14
        }
      ],
      "recipe": 20,
      "step": 1,
      "timer": 0,
      "utensils": []
    }
  ],
  "total_time": 1,
  "utensils": []
}
```
### Create a new recepies
#### [POST] /api/recepie
##### Request
```json
-H "Content-Type: application/json"
-H "Authorization: admin"
--data=
{
  "ingredients": [
  	{
      "name": "Pechuga",
      "quantity": "2Kg"
    }
  ],
  "name": "receta espaguetis",
  "outstanding": 0,
  "person": 0,
  "picture": "",
  "steps": [
  	{
      "information": "Colocar en una olla agua con un poco de aceite y sal y llevar a ebullicion",
      "ingredients": [
      	{
          "name": "Comino",
          "quantity": "50 gramos"
      	}
      ],
  	  "step": 1,
      "total_time": 15,
	  "utensils": [
      {
        "name": "Alfombra"
      }
     ]
  	}
  ],
  "total_time": 1,
  "utensils": [
    {
      "name": "plato"
    }
   ],
  "user": {
    "id": 1,
    "name": "test",
    "password": "test"
  }
}
```
##### Response
```json
HTTP/1.1 200 OK
Date: Sat, 01 Apr 2017 18:43:41 GMT
Connection: keep-alive
Content-Type: application/json
Content-Length: 42
Server: Jetty(9.0.6.v20130930)
Via: 1.1 vegur

{
  "id": 26,
  "ingredients": [
    {
      "id": 60,
      "name": "Pechuga",
      "quantity": "2Kg",
      "recipe": 26,
      "step": -1
    }
  ],
  "name": "receta espaguetis",
  "outstanding": 0,
  "person": 0,
  "picture": "",
  "steps": [
    {
      "id": 20,
      "information": "Colocar en una olla agua con un poco de aceite y sal y llevar a ebullicion",
      "ingredients": [
        {
          "id": 61,
          "name": "Comino",
          "quantity": "50 gramos",
          "recipe": -1,
          "step": 20
        }
      ],
      "recipe": 26,
      "step": 1,
      "timer": 0,
      "utensils": [
        {
          "id": 18,
          "name": "Alfombra",
          "recipe": -1,
          "step": 20
        }
      ]
    }
  ],
  "total_time": 1,
  "user": {
    "id": 1,
    "name": "test",
    "password": "test"
  },
  "utensils": [
    {
      "id": 17,
      "name": "plato",
      "recipe": 26,
      "step": -1
    }
  ]
}
```
