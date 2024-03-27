## Install
https://docs.docker.com/compose/install/

## General

Overview:
* all services share same network (log is <code> Creating network (..) with the default driver </code>)
* network aliases are created based on service's names and can be used anywhere in application source code 
* commands
** start containers: <code> docker-compose up </code>
** start containers: <code> docker-compose up -d </code>
** check docker-compose.ymlk is valid <code> docker-compose config </code>
** build image, start container: <code> docker-compose up --build </code>
** list running containers <code> docker-compose ps </code>
** execute a command <code> docker-compose exec <SERVICE_NAME> <COMMAND> </code>
** stop containers: <code> docker-compose down </code>

## File structure
`docker-compose.yml`

[Lint](http://yaml-online-parser.appspot.com) 

```
VERSION: '<COMPOSE_VERSION_NUMBER>'
<SERVICE_NAME>
   build:
      context:    <BUILD_CONTEXT>
      dockerfile: <DOCKER_FILE>
   ports:
      - "<LOCAL_PORT>:<CONTAINER_PORT>" 
   volumes:
      -                 <PRESERVE_CONTAINER_FOLDER>
      - "<LOCAL_FOLDER>:<CONTAINER_FOLDER>" 
   environment:
      -<ENVIRONMENT_VARIABLE_NAME>=<<ENVIRONMENT_VARIABLE_VALUE>
   command: ["<COMMAND", "<PARAMETER_1>", "<PARAMETER_2>"]  
```

## Environment variable

### Interpolation

Syntax :
- `$VARIABLE`
- `${VARIABLE}` 
- `"$$VARIABLE"` to prevent interpolation and get `$VARIABLE` so it will be interpolated somewhere else

Default :
- `${VARIABLE:-default}` evaluates to `default` if VARIABLE is unset or empty
- `${VARIABLE-default}` evaluates to `default` only if VARIABLE is **unset**
- `${VARIABLE:-${FOO}}` evaluate to `$FOO` if $VARIABLE is **unset**
Mandatory :
- `${VARIABLE:?message}`:  if VARIABLE is unset or empty, exits with `message` 
- `${VARIABLE?err}`: if VARIABLE is **unset**, exits with `message`

https://docs.docker.com/compose/compose-file/12-interpolation/

### precedence
Mind the precedence ! 
Having any ARG or ENV setting in a Dockerfile evaluates only if there is no Docker Compose entry.
https://docs.docker.com/compose/environment-variables/envvars-precedence/

The order of precedence (highest to lowest) is as follows:
- `docker compose run --env FOO=bar`
- Substituted from your shell 
 ```shell
<SERVICE_NAME>
    environment:
    - FOO=${FOO}
```
- Set using just the environment attribute in the Compose file
```shell
<SERVICE_NAME>
  environment:
    - FOO=BAR
```
- Use of the --env-file argument in the CLI
```shell
`docker compose --env-file .env
```
`.env`
```dotenv
FOO=bar
```
- Use of the env_file attribute in the Compose file
```shell
<SERVICE_NAME>
  env_file:
    - local.env
```
`local.env`
```dotenv
FOO=bar
```
-  Set using an .env file placed at base of your project directory
`.env`
```dotenv
FOO=bar
```
-  Set in a container image in the ENV directive
```dockerfile
ENV FOO=BAR
FROM alpine
```
 
### from file

#### single`.env`
https://docs.docker.com/compose/environment-variables/set-environment-variables/

You can read them from `.env` file
```dotenv
POSTGRES_DB=somedb
```

Reference them with ${} as regular environment variable
`docker-compose`
```yaml
environment:
  POSTGRES_DB: "MY-${POSTGRES_DB}"
```

Check result
```shell
docker compose config
```

#### several files

If you want to use 
- more than one `.env` file
- name it differently or store it elsewhere
Then you can supply their name and mandatory status in the service

https://docs.docker.com/compose/environment-variables/set-environment-variables/#additional-information

```yaml
<SERVICE_NAME>
    env_file:
    - path: ./default.env
      required: true # default
    - path: ./override.env
      required: false
```

You can always override these settings using CLI `--env-file` 

## Naming

If no name is given, the name will be `<FOLDER>_<IMAGE>`.
You can change the prefix (folder) by passing your own.
To do so, pass `--project-name <PROJECT_NAME>` parameter.

You can override this name by supplying a `container_name` element.

You can also give a custom host name, so you can avoid using `localhost` to refer to it in network and enforce 12-factor app rules.

## Restart policy
restart: 
* "no"
* on-failure
* unless-stopped
* always

## Pull

Policy:
- always
- missing
- never
https://github.com/compose-spec/compose-spec/blob/master/spec.md#pull_policy

## Start (up)

[Doc](https://docs.docker.com/engine/reference/commandline/compose_up/)

Pull (if needed), build, start
```shell
docker compose up --pull missing --build <SERVICE>
```

Stateless: if an anonymous container is used, you can drop it using
`--renew-anon-volumes`

### Healthcheck

Define healthcheck command: it will be run in the container
- postgresql : `PGPASSWORD=<PASSWORD> psql -U <USER_NAME> -d <DATABASE_NAME>`
- http (if wget is available) : `sh -c "wget -q -O- http://localhost:8080/health"`
- keycloak : ``

Test it: it should return 0 when the service is healthy
````shell
docker exec --tty --interactive <CONTAINER_NAME> bash
<COMMAND>
echo $?
````

In `docker-compose.yml`
- add `healthcheck` property to the service you want to wait for
```compose
    healthcheck:
      test: "PGPASSWORD=permissions psql -U permissions -d permissions_db"
      interval: 10s
      timeout: 10s
      retries: 5
```
- add `depends_on` property to the service that will wait
```compose
    depends_on:
      <SERVICE_NAME>:
        condition: service_healthy
```

If no service is to wait, you can use `hello-world` image.
```compose
services:
  wait:
    image: hello-world
    container_name: wait   
    depends_on:
      <SERVICE_NAME>:
        condition: service_healthy
```

Then test
```shell
docker compose up --detach
```

If your service does not respond, you'll get an timeout error
```shell
 ✘ Container <CONTAINER_NAME>        Error                         162.8s   
 ⠦ Container wait                    Recreated                     152.5s 
dependency failed to start: container <CONTAINER_NAME> is unhealthy
```

If the logs show that it has started succesfully, you can debug healthcheck
```shell
docker inspect --format "{{json .State.Health }}" <CONTAINER_NAME> | jq
```

You'll get
```shell
> 

{
  "Status": "starting",
  "FailingStreak": 1,
  "Log": [
    {
      "Start": "2024-02-28T15:58:54.948143982+01:00",
      "End": "2024-02-28T15:58:55.420688109+01:00",
      "ExitCode": 1,
      "Output": ""
    }
  ]
}
```

## Stop 

### All services

```shell
docker compose down 
```
### Single service

Use `stop`.

Then you can :
- start it again `start`;
- restart it `restart`;
- delete if `rm`.

## Quota and resources
https://docs.docker.com/compose/compose-file/deploy/#resources

You can restrict memory and RAM, but not I/O
https://superuser.com/questions/1306172/limit-usage-of-disk-i-o-by-docker-container-using-compose

Use `deploy/resources/limits` property
```yaml
     deploy:
        resources:
           limits:
              cpus: '1'
              memory: 128m
```

