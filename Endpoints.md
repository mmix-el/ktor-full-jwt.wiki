## User registration 

**URL** : `/api/registration`

**Method** : `POST` 

**Data example** :
```json
{
    "firstName": "Bob",
    "lastName": "Marton",
    "email": "bob@gmail.com",
    "password": "qwerty123"
}
```
### ✔️ Success response
**Code** : `200 OK`

**Content example** :
```json
{
    "status": "registered"
}
```

### ❌ Error response (type A)
**Code** : `400 Bad Request`

**Condition** : If the JSON request fails validation.

**Content example** :
```json
{
    "errors": [
        {
            "field": "firstName",
            "reason": "must have at least 2 characters"
        },
        {
            "field": "lastName",
            "reason": "must have at least 2 characters"
        },
        {
            "field": "email",
            "reason": "invalid email address"
        },
        {
            "field": "password",
            "reason": "must have at least 8 characters"
        }
    ]
}
```

### ❌ Error response (type B)
**Code** : `400 Bad Request`

**Condition** : If the email already registered.

**Content example** :
```json
{
    "errors": [
        {
            "field": "email",
            "reason": "this email is already registered"
        }
    ]
}
```

-----------------
-----------------
-----------------

## User authentication
 * Authentication by email and password

**URL** : `/api/login`  

**Method** : `POST`  

**Data example** :
```json
{
    "email": "bob@gmail.com",
    "password": "qwerty123"
}
```

### ✔️ Success response
**Code** : `200 OK`

**Content example** :
```json
{
    "accessToken": "XXXXXX.YYYYYY.ZZZZZZ",
    "refreshToken": "d19e6fcd-ee18-4b38-acae-d1f7b9109118"
}
```
### ❌ Error response

**Code** : `401 Unauthorized`

**Condition** : If 'email' and 'password' combination is wrong.

-----------------
-----------------
-----------------

## Refresh token
 * Refresh user access token

**URL** : `/api/refresh`  

**Method** : `POST`

**Data example** :
```json
{
    "refreshToken": "d19e6fcd-ee18-4b38-acae-d1f7b9109118"
}
```

### ✔️ Success response
**Code** : `200 OK`

**Content example** :
```json
{
    "accessToken": "KKKKKK.NNNNNN.DDDDDD",
    "refreshToken": "b1349089-8f71-464f-a0fa-f2675252693e"
}
```

### ❌ Error response
**Code** : `400 Bad Request`

**Condition** : If the refresh token is invalid or expired.

**Content example** :
```json
{
    "description": "invalid token"
}
```

-----------------
-----------------
-----------------

## Get user info
    Get user info from the database 'users' by id.

**URL** : `/users/me`  

**Method** : `GET`

**Requred header** : `Authorization: "Bearer <ACCESS_TOKEN>"`

### ✔️ Success response
**Code** : `200 OK`

**Content example** :
```json
{
    "id": "3490bad4-9af4-4329-9e8a-91ee2edf5ee8",
    "email": "bob@gmail.com",
    "firstName": "Bob",
    "lastName": "Marton"
}
```

### ❌ Error response

**Code** : `401 Unauthorized`

**Condition** : If the access token is invalid or expired.
