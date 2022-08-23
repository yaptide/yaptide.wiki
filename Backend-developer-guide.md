# Common

## Visual Studio Code SSH targets

```bash
Host C3_frontend
  HostName 149.156.182.181
  User ubuntu

Host C3_backend
  HostName 30.30.30.8
  ProxyJump C3_frontend
  User ubuntu
```

## Disk space

Check if there is enough disk space for development (min 5 GB), call `df -h` if needed.
Usually, disk space is consumed by docker images and volumes. To remove all of them call:

```bash
docker system prune
```

# Work on an issue

## Python version

Make sure you use Python 3.9 or 3.10

## Workspace directory

Open VSCode, connect to C3_backend and open terminal.
Create a directory dedicated to your issue, suffixing it with your initials

```bash
mkdir $HOME/issue_137_lg
cd $HOME/issue_137_lg
```

Open the newly created folder in VSCode explorer.

## Get the code

Clone the repo and switch to the issue branch. Use ctrl-shift-P in VSCode and type `git clone`. Then allow VSCode to access your own repositories. Then select yaptide/yaptide repo. This would save you from the pain of logging in every time you want to push a commit, especially if you have 2FA enabled. Finally switch to the dedicated branch.

Remember to pull the submodules as well, by typing in the directory where the repo was cloned (`$HOME/issue_137_lg/yaptide`):

```bash
git submodule update --init
```

## Necessary services

### Redis
Redis - if the
```bash
docker run --detach --publish-all redis
```

This will publish all open container ports (including 6379) to random ports.
To figure out which ports have been published, type `docker ps`:
```bash
ubuntu@test-backend:~/issue_193_lg/yaptide$ docker ps
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS                                         NAMES
8d575db237b6   redis     "docker-entrypoint.s…"   56 seconds ago   Up 55 seconds   0.0.0.0:49153->6379/tcp, :::49153->6379/tcp   laughing_neumann
```

### Celery

Create a virtual environment inside your workspace (i.e. `$HOME/issue_137_lg`)!


```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Start celery, using custom Redis ports:
```bash
CELERY_BROKER_URL=redis://localhost:49153/0 CELERY_RESULT_BACKEND=redis://localhost:49153/0 celery --app yaptide.celery.worker worker -P threads --loglevel=info
```

### Flask

Open a new terminal in VSCode, activate venv, and start the Flask server on a random port (note the final part of the command, `--port '0'`):

```bash
source venv/bin/activate
FLASK_APP=yaptide.application CELERY_BROKER_URL=redis://localhost:49153/0 CELERY_RESULT_BACKEND=redis://localhost:49153/0  flask run --port '0'
```

You should get the following printout:

```bash
(venv) ubuntu@test-backend:~/issue_193_lg/yaptide$ FLASK_APP=yaptide.application CELERY_BROKER_URL=redis://localhost:49153/0 CELERY_RESULT_BACKEND=redis://localhost:49153/0  flask run --port '0'
 * Serving Flask app 'yaptide.application'
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on http://127.0.0.1:46249
```

## Run some tests

After activating venv, call 

```bash
python yaptide/examples/call_api_example.py --port 46249
```

# TODO - how to connect the frontend to the backend

Clone frontend repo
```
npm install
```

Then
```
REACT_APP_BACKEND_URL=http://localhost:46249 npm run start
```