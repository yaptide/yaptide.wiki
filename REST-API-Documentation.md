



# Routes

## Hello World

### Route `'/'`

#### Method `GET`
Allows to check if server is alive.

**Response JSON for code: 200**
```
{
    "message": "Hello world!"
}
```

## Authorisation Routes

### Route `'/auth/register'`
#### Method `PUT`
Allows registration of new users

**Request JSON:**
```
{
    "username": <string>,
    "password": <string>
}
```
**Response JSON for codes: 201, 400, 403, 500**
```
{
    "message": <string>
}
```

### Route `'/auth/login'`
#### Method `POST`
Allows to login the user - server sets refresh and access tokens in cookies

**Request JSON:**
```
{
    "username": <string>,
    "password": <string>
}
```
**Response JSON for code: 202**
```
{
    "message": <string>,
    "access_exp": <int>,
    "refresh_exp": <int>
}
```

**Response JSON for codes: 400, 401, 500**
```
{
    "message": <string>
}
```

### Route `'/auth/refresh'`
#### Method `GET`
Allows to refresh access token - server sets new access token in cookies

**Response JSON for code: 200**
```
{
    "message": <string>,
    "access_exp": <int>
}
```

**Response JSON for codes: 401, 403, 500**
```
{
    "message": <string>
}
```

### Route `'/auth/status'`
#### Method `GET`
Allows to retrieve logged in user data

**Response JSON for code: 200**
```
{
    "message": <string>,
    "username": <string>
}
```

**Response JSON for codes: 401, 403, 500**
```
{
    "message": <string>
}
```

### Route `'/auth/logout'`
#### Method `DELETE`
Allows to logout the user - server removes tokens from cookies

**Response JSON for code: 200**
```
{
    "message": <string>
}
```

## User Routes
### Route `'/user/simulations'`
#### Method `GET`
Allows for getting job status and results.

**Request parameters:**
```
page_size: <string>
page_idx: <string>
order_by: <string>
order_type: <string>
```

### Route `'/user/update'`

## Jobs Routes
### Route `'/jobs/direct'` and `'/jobs/batch'`
Most API for these routes are the same, that's why they are grouped together.

#### Method `POST`
Allows for submitting jobs.
**Request JSON:**
```
{
    "ntasks": <int>,
    "title": <string>,
    "sim_type": <string>,
    "sim_data": <dict>,
    "batch_options": <dict>
}
```
 * `ntasks` specifies number of parallel tasks to be run,
 * `title` custom title set to for this simulation,
 * `sim_type` specifies simulator type, can be `shieldhit` or `dummy`,
 * `sim_data` can be either a YAPTIDE project JSON or files' dictionary as follows:
```
{
	"beam.dat": <string>,
	"detect.dat": <string>,
	"geo.dat": <string>,
	"mat.dat": <string>
}
```
 * `batch_options` works only for `/jobs/batch` endpoint and should have this structure:
```
{
	"advanced": <string>,
	"cmd_options": <dict>
}
```
* `advanced` is a header for `batch.sh` file run on cluster, `OPTIONAL`
* `cmd_options` is a dictionary of command lines used while running `batch.sh`, if 2 same parameters are specified in both `cmd_options` and `advanced`, `cmd_options` are more important for the SLURM, so parameters from `advanced` will ignored, `OPTIONAL`
* available options can be found here: https://slurm.schedmd.com/sbatch.html
* NOTE: if `batch_options` is empty, SLURM will run `batch.sh` with default settings

**Response JSON for code: 202**
```
{
	"job_id": <string>,
	"message": <string>
}
```

**Response JSON for code: 400, 500**
```
{
	"message": <string>
}
```

#### Method `GET`
Allows for getting job status and results.

**Request parameters:**
```
job_id: <string>
```

**Response JSON for code: 200**
```
{
	"message": <string>
	"job_state": <string>,
	"result": <dict>,
	"job_tasks_status": [
		{
			"task_id": <int>
			"task_state": <string>
			"simulated_primaries": <int>
			"requested_primaries": <int>
			"estimated_time": {
				"hours": <int>,
				"minutes": <int>,
				"seconds": <int>,
			}
			"run_time": {
				"hours": <int>,
				"minutes": <int>,
				"seconds": <int>,
			}
		}
	]
	"error": <string>
	"logfile": <string>
	"input_files": <dict>
}
```
* `job_state` and `task_state` can be: `PENDING`, `RUNNING`, `COMPLETED` or `FAILED`,
* `result` is returned only, when `job_state` is `COMPLETED`,
* `end_time` is returned only, when `job_state` is `COMPLETED`,
* `estimated_time` is returned only, when `task_state` is `RUNNING` - not always because estimation is prepared after some period of time,
* `run_time` is returned only, when `task_state` is `COMPLETED`,
* `error` is returned only, when `job_state` is `FAILED`,
* `logfile` is `OPTIONAL`,
* `input_files` is `OPTIONAL`.

**Response JSON for code: 400, 500**
```
{
	"message": <string>
}
```

**Response JSON for codes: 404, 408**
```
{
	"exit_code": <int>,
	"output": <string>,
	"message": <string>
}
```
#### Method `DELETE`
Allows for job cancelation, requires `PROXY` header.

**Request parameters:**
```
job_id: <string>
```

**Response JSON for code: 204**
```
{
	"message": <string>
}
```

**Response JSON for code: 400**
```
{
	"message": <string>
}
```

**Response JSON for codes: 404, 408, 500**
```
{
	"exit_code": <int>,
	"output": <string>,
	"message": <string>
}
```