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

[{"id":2,"name":"test","person":3,"total_time":2,"user":{"id":1,"name":"test","password":"test"}},{"id":3,"name":"test","person":3,"total_time":2,"user":{"id":1,"name":"test","password":"test"}},{"id":4,"name":"test","person":3,"total_time":2,"user":{"id":1,"name":"test","password":"test"}}]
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

{"id":3,"name":"test","person":3,"total_time":2,"user":{"id":1,"name":"test","password":"test"}}
```
### Update recepies
#### [PUT] /api/recepie/{id}
### Delete recepies
#### [DELETE] /api/recepie/{id}
### Create a new recepies
#### [POST] /api/recepie
