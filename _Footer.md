## 1. 전체회원 조회
Get all members
/member 

**HTTP Request:** 
```
GET /member HTTP/1.1
Host: localhost:8080
```

**Curl Request:**
`$ curl ‘http://localhost:8080/member' -i -X GET`

**HTTP Response:**
```
HTTP/1.1 200 OK
Content-Type: application/ json
Content-Length: 234
```
## 2. 특정회원 조회

Get member by ID
/member/{id}

**HTTP Request:**
```
GET /member/0 HTTP/1.1
Host: localhost:8080
```
**Curl Request**
`$ curl ‘http://localhost:8080/member/0' -i -X GET`

**HTTP Response:**
```
HTTP/1.1 200 OK
Content-Type: application/ json
Content-Length: 82
```
