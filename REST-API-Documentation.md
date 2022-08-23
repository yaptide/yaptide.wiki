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
Validation error (code 400)
```json
{
    "message": "Wrong data provided"
}
```
User existing error (code 403)
```json
{
    "message": "User existing"
}
```
Server error (code 500)
```json
{
    "message": "Internal server error"
}
```

### Route `'/auth/login'`

### Route `'/auth/refresh'`

### Route `'/auth/status'`

### Route `'/auth/logout'`

## Simulation Routes

## User Routes

## Plgrid Routes