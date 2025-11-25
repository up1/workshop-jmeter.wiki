# Steps
1. [Login](https://dummyjson.com/docs/auth#auth-login)
2. [Get current auth user](https://dummyjson.com/docs/auth#auth-me)

## 1. Login

### Request
* Content-type = application/json
```
POST https://dummyjson.com/auth/login
{
    "username": "emilys",
    "password": "emilyspass"
} 
```

### Response 
* Http response code = 200
* Content-type = application/json
```
{
  "id": 1,
  "username": "emilys",
  "email": "emily.johnson@x.dummyjson.com",
  "firstName": "Emily",
  "lastName": "Johnson",
  "gender": "female",
  "image": "https://dummyjson.com/icon/emilys/128",
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...", // JWT accessToken (for backward compatibility) in response and cookies
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." // refreshToken in response and cookies
}
```

## 2. Get current auth user
### Request
```
GET https://dummyjson.com/auth/me

HEADER
- Authorization: Bearer /* YOUR_ACCESS_TOKEN_HERE from login process */'
```

### Response 
* Http response code = 200
* Content-type = application/json
```
{
  "id": 1,
  "username": "emilys",
  "email": "emily.johnson@x.dummyjson.com",
  "firstName": "Emily",
  "lastName": "Johnson",
  "gender": "female",
  "image": "https://dummyjson.com/icon/emilys/128"
  ... // other user fields
}
```

## Working with [JMeter's components](https://jmeter.apache.org/usermanual/component_reference.html)
* Sampler
  * HTTP Request
* Config Element
  * HTTP Header Manager
* Assertion
  * JSON Assertion
* Post-processor
  * JSON Extractor