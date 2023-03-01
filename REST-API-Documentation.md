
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

## User Routes
### TODO

## Jobs Routes
### Route `'/jobs/direct'` and `'/jobs/batch'`
Most API for these routes are the same, that's why they are grouped together.

#### Method `POST`
Allows for submitting jobs.
**Request JSON:**
```json
{
    "jobs": "<int>",
    "sim_data": "<dict>",
    "batch_options": "<dict>"
}
```
* `sim_data` can be either a YAPTIDE project JSON or files' dictionary as follows:
```json
{
	"beam.dat": "<string>",
	"detect.dat": "<string>",
	"geo.dat": "<string>",
	"mat.dat": "<string>"
}
```
* `batch_options` works only for `/jobs/batch` endpoint

**Response JSON for code: 202**
```json
{
	"job_id": "<string>",
	"message": "<string>"
}
```

**Response JSON for code: 400, 500**
```json
{
	"message": "<string>"
}
```

#### Method `GET`
Allows for getting job status and results.

**Request parameters:**
```
job_id: <string>
```

**Response JSON for code: 200**
```json
{
	"message": "<string>"
	"job_state": "<string>",
	"result": "<dict>",
	"end_time": "<date>",
	"job_tasks_status": [
		{
			"task_id": "<int>"
			"task_state": "<string>"
			"simulated_primaries": "<int>"
			"requested_primaries": "<int>"
			"estimated_time": {
				"hours": "<int>",
				"minutes": "<int>",
				"seconds": "<int>",
			}
			"run_time": {
				"hours": "<int>",
				"minutes": "<int>",
				"seconds": "<int>",
			}
		}
	]
	"error": "<string>"
	"logfile": "<string>"
	"input_files": "<dict>"
}
```
Possible `job_state` and `task_state` are: `PENDING`, `RUNNING`, `COMPLETED` or `FAILED`.
* `result` is returned only, when `job_state` is `COMPLETED`.
* `end_time` is returned only, when `job_state` is `COMPLETED`.
* `estimated_time` is returned only, when `task_state` is `RUNNING` - not always because estimation is prepared after some period of time.
* `run_time` is returned only, when `task_state` is `COMPLETED`.
* `error` is returned only, when `job_state` is `FAILED`.
* `logfile` is `OPTIONAL`.
* `input_files` is `OPTIONAL`.

**Response JSON for code: 400, 500**
```json
{
	"message": "<string>"
}
```

**Response JSON for codes: 404, 408**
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