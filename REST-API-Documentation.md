# Routes

## Hello World

### Route `'/'`

#### Method `GET`
Allows to check if server is alive.

**Parameters:**
None

**Response JSON:**
Successful response (code 200)
```json
{
    "message": "Hello world!"
}
```

## Authorisation Routes

### Route `'/auth/register'`
#### Method `PUT`
Allows registration of new users

**Request JSON:**
```json
{
    "login_name": "<string>",
    "password": "<string>"
}
```
**Response JSON:**
Successful response (code 201)
```json
{
    "message": "User created"
}
```
Error response (codes 400, 403, 500)
```json
{
    "message": "[message content]"
}
```

### Route `'/auth/login'`
#### Method `POST`
Allows user to login - server sets refresh and access tokens in cookies

**Request JSON:**
```json
{
    "login_name": "<string>",
    "password": "<string>"
}
```
**Response JSON:**
Successful response (code 202)
```json
{
    "message": "Successfully logged in"
    "access_exp": "<int>",
    "refresh_exp": "<int>",
}
```
Error response (codes 400, 401, 500)
```json
{
    "message": "[message content]"
}
```

### Route `'/auth/refresh'`

### Route `'/auth/status'`

### Route `'/auth/logout'`

## Simulation Routes

## User Routes

## Plgrid Routes