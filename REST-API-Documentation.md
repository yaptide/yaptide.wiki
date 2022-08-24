# Routes

## Hello World

### Route `'/'`

#### Method `GET`
Allows to check if server is alive.

**Response JSON for code: 200**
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
**Response JSON for codes: 201, 400, 403, 500**
```json
{
    "message": "<string>"
}
```

### Route `'/auth/login'`
#### Method `POST`
Allows to login the user - server sets refresh and access tokens in cookies

**Request JSON:**
```json
{
    "login_name": "<string>",
    "password": "<string>"
}
```
**Response JSON for code: 202**
```json
{
    "message": "<string>",
    "access_exp": "<int>",
    "refresh_exp": "<int>"
}
```

**Response JSON for codes: 400, 401, 500**
```json
{
    "message": "<string>"
}
```

### Route `'/auth/refresh'`
#### Method `GET`
Allows to refresh access token - server sets new access token in cookies

**Response JSON for code: 200**
```json
{
    "message": "<string>",
    "access_exp": "<int>"
}
```

**Response JSON for codes: 401, 403, 500**
```json
{
    "message": "<string>"
}
```

### Route `'/auth/status'`
#### Method `GET`
Allows to retrieve logged in user data

**Response JSON for code: 200**
```json
{
    "message": "<string>",
    "login_name": "<string>"
}
```

**Response JSON for codes: 401, 403, 500**
```json
{
    "message": "<string>"
}
```

### Route `'/auth/logout'`
#### Method `DELETE`
Allows to logout the user - server removes tokens from cookies

**Response JSON for code: 200**
```json
{
    "message": "<string>"
}
```

## Simulation Routes
### TODO
## User Routes
### TODO
## Plgrid Routes
### `'/plgrid/jobs'`
#### Method `POST`
##### TODO
#### Method `GET`
##### TODO
#### Method `DELETE`
##### TODO