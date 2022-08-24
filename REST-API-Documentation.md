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
### Route `'/plgrid/jobs'`

#### Method `POST`
Allows for job submission, requires `PROXY` header.

**Request JSON:**
```json
{
    "beam.dat": "<string>",
    "detect.dat": "<string>",
    "geo.dat": "<string>",
    "mat.dat": "<string>",
    "nodes": "<int>",
    "ntasks": "<int>",
    "walltime": {
        "hours": "<int>",
        "minutes": "<int>",
        "seconds": "<int>"
    }
    "account": "<string>"
}
```

**Response JSON for code: 201**
```json
{
  "job_id": "<string>",
  "job_status": "<string>",
  "message": "<string>"
}
```

**Response JSON for code: 400**
```json
{
  "message": "<string>"
}
```

**Response JSON for codes: 408, 422, 500**
```json
{
  "exit_code": "<int>",
  "output": "<string>",
  "message": "<string>"
}
```
#### Method `GET`
Allows for getting job status and results, requires `PROXY` header.

**Request parameters:**
```
job_id: <string>
```

**Response JSON for code: 200**
```json
{
  "job_id": "<string>",
  "job_status": "<string>",
  "job_result": "<dict>",
  "message": "<string>"
}
```
`job_result` is returned only, when job status is FINISHED

**Response JSON for code: 400**
```json
{
  "message": "<string>"
}
```

**Response JSON for codes: 404, 408, 500**
```json
{
  "exit_code": "<int>",
  "output": "<string>",
  "message": "<string>"
}
```
#### Method `DELETE`
Allows for job cancelation, requires `PROXY` header.

**Request parameters:**
```
job_id: <string>
```

**Response JSON for code: 204**
```json
{
  "message": "<string>"
}
```

**Response JSON for code: 400**
```json
{
  "message": "<string>"
}
```

**Response JSON for codes: 404, 408, 500**
```json
{
  "exit_code": "<int>",
  "output": "<string>",
  "message": "<string>"
}
```