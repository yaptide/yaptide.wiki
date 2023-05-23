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
#### Method `GET` - requires auth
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
#### Method `GET` - requires auth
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

#### Method `GET` - requires auth
Allows for getting job status and results.

**Request parameters:**
```
page_size?: <string>
page_idx?: <string>
order_by?: <string>
order_type?: <string>
```
 * `page_size` specifies the page size from range `[0,100]` - incorrect or non provided value will result in sending page with size `10`,
 * `page_idx` specifies the page index to be send - incorrect or non provided value will result in sending page with index `0`,
 * `order_by` specifies the parameter by which pages are sorted, available are `start_time` or `end_time` - incorrect or non provided value will result in sending page sorted by `start_time`,
 * `order_type` specifies the order in which pages are sorted, available are `ascend` or `descend` - incorrect or non provided value will result in sending page sorted by `ascend`,

**Response JSON for code: 200**
```
{
	"message": <string>,
	"page_count": <int>,
	"simulations_count": <int>,
	"simulations": [
		{
			"title": <string>,
			"job_id": <string>,
			"start_time": <date>,
			"end_time": <date>|NULL,
			"metadata": {
				"platform": <string>,
				"server": <string>,
				"input_type": <string>,
				"sim_type": <string>
			}
		}
	]
}
```
 * `page_count` returns the number of available pages,
 * `simulations_count` returns the number of owned simulations,
 * `simulations` is a list of simulations returned in requested page,
 * * `title` custom title set to for this simulation
 * * `job_id` id of the job
 * * `start_time` starting time of the simulation
 * * `end_time` ending time of the simulation - if it is still running the value is NULL
 * * `metadata` static additional informations
 * * * `platform` specifies platform on which simulation is running, can be `DIRECT` or `BATCH`
 * * * `server` specifies platform on which simulation is running, can be `DIRECT` or `BATCH`
 * * * `input_type` specifies input which was used to run simulation, can be `YAPTIDE_PROJECT` or `INPUT_FILES`
 * * * `sim_type` specifies simulator which was used to run simulation, can be `SHIELDHIT` or `DUMMY`

**Response JSON for code: 400, 500**
```
{
	"message": <string>
}
```

### Route `'/user/clusters'` - requires auth
Returns clusters available for the user

**Response JSON for code: 200**
```
{
	"message": <string>,
	"clusters": [
		{
			"cluster_name": <string>
		}
	]
}
```

**Response JSON for code: 400, 500**
```
{
	"message": <string>
}
```

### Route `'/user/update'`
Not useful for the moment

## Jobs Routes
### Route `'/jobs/direct'` and `'/jobs/batch'`
Most API for these routes are the same, that's why they are grouped together.

#### Method `POST` - requires auth
Allows for submitting jobs.
**Request JSON:**
```
{
    "ntasks": <int>,
    "sim_type": <string>,
    "title"?: <string>,
    "input_type": <string>,
    "input_files"?: <dict>,
    "input_json"?: <dict>,
    "batch_options"?: <dict>
}
```
 * `ntasks` specifies number of parallel tasks to be run, default is maximum available for `'/jobs/direct'` and 1 for `'/jobs/batch'`,
 * `title` custom title set to for this simulation, default is `workspace`,
 * `sim_type` specifies simulator type, can be `shieldhit` or `dummy`,
 * `input_type` specifies the type of sent input: `editor` or `files`,
 * `input_files` is required if `input_type` is `files`, following format is expected:
```
{
	"beam.dat": <string>,
	"detect.dat": <string>,
	"geo.dat": <string>,
	"mat.dat": <string>
}
```
* `input_json` is required if `input_type` is `editor`,
 * `batch_options` works only for `/jobs/batch` endpoint and should have this structure:
```
{
	"cluster_name"?: <string>,
	"array_options"?: <dict>,
	"array_header"?: <string>,
	"collect_options"?: <dict>,
	"collect_header"?: <string>
}
```
* * `cluster_name` stands for the cluster to be used to run simulation; it has to be one of available clusters for the user - check `'/user/clusters'` endpoint description; if it is not provided or provided cluster name is incorrect, first available cluster will be used
* * `array_header` and `collect_header` are headers for files run on SLURM with sbatch
* * `array_options` and `collect_options` are dictionaries of command line options used while running files with sbatch. Pairs should be option name as key and option value as value. If 2 same parameters are specified in both `options` and coresponding `header`,  parameters from `header` will be ignored because command line options are more important for the SLURM
* * available options can be found here: https://slurm.schedmd.com/sbatch.html
* * NOTE: if `batch_options` is not provided, SLURM will run both scripts with default settings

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

**Additional info in response from `'/jobs/batch'`**
```
{
	"sh_files?": {
		"submit": <string>
		"array": <string>
		"collect": <string>
	}
	"submit_stdout?": <string>
}
```
* `sh_files` contains sh files used by the job:
* * `submit` is a file which prepares the environment and starts `array` and `collect`
* * `array` is array job script which runs the simulation
* * `collect` is a script collecting results generated by simulation
* `submit_stdout` is output generated by `submit.sh`

#### Method `GET` - requires auth
Allows for getting job status.

**Request parameters:**
```
job_id: <string>
```

**Response JSON for code: 200**
```
{
	"message": <string>
	"job_state": <string>,
	"job_tasks_status": [
		{
			"task_state": <string>
			"simulated_primaries": <int>
			"requested_primaries": <int>
			"last_update_time": <date>
			"estimated_time"?: {
				"hours": <int>,
				"minutes": <int>,
				"seconds": <int>,
			}
		}
	]
}
```
* `job_state` can be: `PENDING`, `RUNNING`, `COMPLETED` or `FAILED`,
* `job_tasks_status` contains information about job's tasks:
* * `task_state` can be: `PENDING`, `RUNNING`, `COMPLETED` or `FAILED`,
* * `simulated_primaries` - primaries already calculated by the task,
* * `requested_primaries` - primaries to calculate for this task,
* * `last_update_time` last time when task was updated,
* * `estimated_time` is returned only, when `task_state` is `RUNNING` - not always because estimation is prepared after some period of time.

`error`, `logfiles`, `input_files`, `input_json` and `results` are deprecated:
* `error` is now sent as message,
* `logfiles` - accessed via `/logfiles` endpoint,
* `results` - accessed via `/results` endpoint,
* `input_files` and `input_json` - accessed via `/inputs` endpoint.

**Response JSON for code: 400, 500**
```
{
	"message": <string>
}
```

**Response JSON for codes: 404, 408**
```
{
	"message": <string>
}
```
#### Method `DELETE` - requires auth, NOT AVAILABLE
Allows for job cancelation.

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

## Inputs Route

### Route `'/inputs'`

#### Method `GET` - requires auth
Allows for retrieving input used to run simulation
**Request parameters:**
```
job_id: <string>
```
**Response JSON for code: 200**
```
{
	"message": <string>,
	"input": {
		"input_json"?: <dict>,
		"input_files": <dict>,
		"input_type": <string>,
		"number_of_all_primaries": <int>
	}
}
```
* `input`:
* * `input_json` - available only if simulation was run with JSON input,
* * `input_files` - files used by simulation,
* * `input_type` - simulation input type, can be: `editor` and `files`,
* * `number_of_all_primaries` - requested number of all primaries ,

**Response JSON for code: 400, 404, 500**
```
{
	"message": <string>
}
```

## Results Routes
### Route `'/results'`
Now it works properly only for simulations run on `direct`. Fetching results from `batch` will always end up with getting response with 400 status code.

#### Method `GET` - requires auth
Allows getting results of the simulation
**Request parameters:**
```
job_id: <string>
```
**Response JSON for code: 200**
```
{
	"message": <string>,
	"estimators": <list>
}
```
* `estimators` is a list of resulting estimators .

**Response JSON for code: 400, 404, 500**
```
{
	"message": <string>
}
```

### Route `'/results/batch'`
We weren't able to fully migrate `batch` results to new endpoint for now, so it is still required to use this endpoint

#### Method `GET` - requires auth
Allows getting results of the simulation
**Request parameters:**
```
job_id: <string>
```
**Response JSON for code: 200**
```
{
	"message": <string>,
	"estimators": <list>
}
```
* `estimators` is a list of resulting estimators.

**Response JSON for code: 400, 404, 500**
```
{
	"message": <string>
}
```


## Tasks Routes
### Route `'/tasks/update'`
Route dedicated for Backend internal communication

#### Method `POST` - only for backend
Updates task state
**Request JSON:**
```
{
    "simulation_id": <int>,
    "task_id": <string>,
    "update_key": <string>,
    "update_dict": <dict>
}
```
* `simulation_id` id of task's parent simulation
* `task_id` id task to update
* `update_key` authentication key provided to tasks
* `update_dict` dict containing update data
**Response JSON for all codes**
```
{
	"message": <string>
}
```


## Log files Routes
### Route `'/logfiles'`
Route dedicated for Backend internal communication

#### Method `POST` - only for backend
Updates task state
**Request JSON:**
```
{
    "simulation_id": <int>,
    "update_key": <string>,
    "logfiles": <dict>
}
```
* `simulation_id` id of task's parent simulation
* `update_key` authentication key provided to tasks
* `logfiles` dict containing log files
**Response JSON for all codes**
```
{
	"message": <string>
}
```

#### Method `GET` - requires auth
Allows getting results of the simulation
**Request parameters:**
```
job_id: <string>
```
**Response JSON for code: 200**
```
{
	"message": <string>,
	"logfiles": <dict>
}
```
* `logfiles` dict of log files with names as keys and content as values.

**Response JSON for code: 400, 404, 500**
```
{
	"message": <string>
}
```