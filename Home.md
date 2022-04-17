# Welcome to the VSAV_MatchDB wiki!

## Docker Commands

Running the Docker build: 
Install Docker: [Read How-To Here](https://docs.docker.com/engine/install/ubuntu/)
`docker-compose up --build`

To Spin down containers:
`docker-compose down --remove-orphans`

Restart containers:
`docker-compose down --remove-orphans; docker-compose up --build`

Running manage.py
`docker exec -it vsav_matchdb_api_1 bash`

<Insert steps for creating django super user etc>

## Running the build outside of docker (linux):

* Install poetry

* https://python-poetry.org/docs/
* `curl -sSL https://raw.githubusercontent.com/python-poetry/poetry/master/get-poetry.py | python -`

* `cd <repo>/api`
* `./start_server.sh` - Start server should: Restart OTHER docker containers. Read env files from `../config`. Find ip of docker network and overwrite postgres host. Run the poetry install and start django. 

## Debugging

If you would like debugpy server to wait for the debugger to connect before starting uncomment this line in manage.py:
`//debugpy.wait_for_client()`

### Via Docker: 
Run docker compose. 
Open VSCODE. On latest commit .vscode folder should be included. Go to debug tab: You should find a debug configuration called `Dbg Django: Docker Attach`. Add a breakpoint in VSCODE Hit play. 


### Locally:
Same as above but run: `Dbg Django: Local Attach` configuration EXCEPT You must also specify the python interpreter to be used, ctrl+shift+p, select interpreter: `matchdb-api-somehash` -- you will know it is correct because the path starts with `/.cache/pypoetry`

## Running Django Migrations

### Via Docker
Tunnel into the container:
`docker exec -it vsav_matchdb_api_1 bash`
Then run 
`python manage.py`

### Locally

Run the script `run_manage_locally.sh` and then whatever commands you would pass to migrate.py.
