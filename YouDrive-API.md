### YouDrive API
* [Introduction](#introduction)
* [Account](#account)
 1. [GET/youdrive/api/v1/account](#getyoudriveapiv1account)
 2. [POST/youdrive/api/v1/account](#postyoudriveapiv1account)
 3. [POST/youdrive/api/v1/account/refresh](#postyoudriveapiv1accountrefresh)

### Introduction
This page provides a suggestion for the REST API of the next gen YouDrive application. 

### Account
_An Account represents user data in the context of a logged in used. Users must create an account to be able to access secured resources._
* the application should create an account for the logged-in user if a GET returns 404.

#### GET/youdrive/api/v1/account
Used for logged in user by passing a third-party key in the cookies.

**Request** must contain a third-party token

**Response**

`STATUS 200 OK`
```json
{  
   "links":[  
      {  
         "href":"http://localhost:8080/youdrive/api/v1/account/refresh",
         "rel":"refreshToken"
      }
   ],
   "id":"35a8059a-87ef-418d-8720-6e6446aeefbc",
   "locale":"en-US",
   "refreshToken": "e8684a0f-2ee0-45ef-9441-d908e556e1db  //if used
}
```
`STATUS 404 Not Found`
```json
{  
   "errorMessages":[  
      "No resource found"
   ]
}
```

#### POST/youdrive/api/v1/account
Used to register a new user.

**Request** must contain a third-party token

**Response**

`STATUS 201 Created`
```json
{  
   "links":[  
      {  
         "href":"http://localhost:8080/youdrive/api/v1/account/refresh",
         "rel":"refreshToken"
      }
   ],
   "id":"35a8059a-87ef-418d-8720-6e6446aeefbc",
   "locale":"en-US",
   "refreshToken": "e8684a0f-2ee0-45ef-9441-d908e556e1db  //if used
}
```
`STATUS 500 Internal Server Error`
```json
{  
   "errorMessages":[  
      "An unexpected error has occurred, please try again"
   ]
}
```

#### POST/youdrive/api/v1/account/refresh
Is used to update the session token, create new session.

**Request**

**_Query Parameters_**

Parameter | Type | Description
--------- | ---- | -----------
refreshToken | _string_ | refresh token which must be exchanged for new tokens

**Response**

`STATUS 200 OK`
```json
{  
   "refreshToken":"fd7374b3-9a3d-4daa-899e-df319c358f37"
}
```
`STATUS 404 Not Found`
```json
{  
   "errorMessages":[  
      "failed to get client token from oAuth2 server"
   ]
}
```