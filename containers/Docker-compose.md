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
<SERVICE_NAME>
   container_name : <CONTAINER_NAME> (optionnal)
   hostname: <HOST_NAME> (optional)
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

See [here](https://github.com/GradedJestRisk/cicd-training/tree/master/docker/environment-variables) to get working example.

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
- Use of the `env_file` attribute in the Compose file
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

## Container naming

If no name is given, the name will be `$PROJECT_$SERVICE_1`.

The project name comes from: 
- `COMPOSE_NAME` environment variable;
- `--project-name <PROJECT_NAME>` parameter;
- folder name.

You can override this name by supplying a `container_name` element, but beware [it cannot be scaled](https://docs.docker.com/reference/compose-file/services/#container_name).


## Dependencies

You can express dependencies: container A needs container B to start successfully.

Short form : service-a will start as soon as service b is started
```yaml
  service-a :
    depends_on:
      - service-b
```

Long form : service-a will start as soon as s
- service b has started and exist successfully
- service c has started and healthcheck has completed successfully

```yaml
  service-a:
    depends_on:
      service-b:
        condition: service_completed_successfully
      service-c:
        condition: service_healthy
```

[example](../../cicd-training/docker/dependencies)


## Templating (`extends`)


Reuse a service definition from another file
```dockerfile
<SERVICE_NAME>
    extends:
      file: <COMPOSE_FILE_PATH>
      service: <SERVICE_NAME>
```

While you can override some attributes, if something is not allowed you'll get a nice Go compilation error
[DOC](https://docs.docker.com/compose/compose-file/05-services/#extends)

## Pull

```shell
docker compose pull
```

[Doc](https://docs.docker.com/reference/cli/docker/compose/pull/)

In `docker-compose.yml`

Policy:
- always
- missing
- never
https://github.com/compose-spec/compose-spec/blob/master/spec.md#pull_policy

!! The spec exists but does not seem to be implemented
https://stackoverflow.com/questions/37685581/how-to-get-docker-compose-to-use-the-latest-image-from-repository

## Start (up)

```shell
docker compose up --detach <OPTIONAL_SERVICES_NAME_LIST>
```

[Doc](https://docs.docker.com/engine/reference/commandline/compose_up/)

Pull (if needed - and this probably not work), build, start
```shell
docker compose up --pull missing --build <SERVICE>
```

### Wait until all containers are healthy

`--wait` option: wait for ALL services in file to be healthy before returning.
You'll need an `healthcheck` entry for each service. 

### Options
Stateless: if an anonymous container is used, you can drop it using `--renew-anon-volumes`

Anonymous volumes are :
- reused if the service is stopped using `docker compose stop <SERVICE>`;
- discarded if the service is stopped using `docker compose down`. 

See https://github.com/docker/compose/issues/7444

Containers lifecycle is influence by compose file.
If it has changed, new containers will be created unless you provide `--no-recreate`
If it has not changed, but you want fresh containers, use `--force-recreate`

### Healthcheck


Define healthcheck command: it will be run ***in the container***
- postgresql : `PGPASSWORD=<PASSWORD> psql -U <USER_NAME> -d <DATABASE_NAME>`
- http (if wget is available) : `sh -c "wget -q -O- http://localhost:8080/health"`
- keycloak : ``

Test it: it should return 0 when the service is healthy
````shell
docker exec --tty --interactive <CONTAINER_NAME> bash
<COMMAND>
echo $?
````

Check how much time it take usually and enter it as `start_period`

In `docker-compose.yml`
- add `healthcheck` property to the service you want to wait for
```compose
    healthcheck:
      test: "PGPASSWORD=permissions psql -U permissions -d permissions_db"
      start_period: 1min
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

If the logs show that it has started successfully, you can debug healthcheck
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

## Restart if errors

```yaml

    deploy:
      restart_policy:
        condition: on-failure
        delay: 30s
        max_attempts: 10
        window: 5s
```

condition:
* "no"
* on-failure
* unless-stopped
* always

[Doc](https://docs.docker.com/compose/compose-file/deploy/)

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

## Network

In brief:
- Compose sets up a single (docker) network, each container join it. 
- each container is discoverable on this network, by the swarm's members, using the service's name.
- containers are NOT discoverable outside the swarm (by the host, running dockerd) - except if exposing ports using `ports` mapping.

So you shouldn't use `container_name` or `hostname` property to pin down host name.

Long version
> By default Compose sets up a single network for your app. Each container for a service joins the default network and is both reachable by other containers on that network, and discoverable by the service's name.

> Your app's network is given a name based on the "project name", which is based on the name of the directory it lives in. You can override the project name with either the --project-name flag or the COMPOSE_PROJECT_NAME environment variable.

https://docs.docker.com/compose/how-tos/networking/

You can also give a custom host name in `hostname` [property](https://docs.docker.com/reference/compose-file/services/#hostname), so you can avoid using `localhost` to refer to it.

### Local (OS)
This will enforce 12-factor app rules.
> Make the tool gap small (in Dev/Prod parity)
[](https://12factor.net/dev-prod-parity)


This will NOT resolve name from your OS, only from containers. To do it from your OS, you can use `/etc/hosts`
```text
127.0.01 $HOST_NAME
```



## Survival guide

Name services using kebab-case: `my-service`.

Publish as few ports as possible in `ports`, prefer not exposing them on host unless mandatory, as this impose that all ports are unique. But always declare ports used by your application using `expose`.

Use `.env` file to store common values.

Do NOT use `container_name` or `hostname` property (display will be less readable in docker ps, but you will not be annoyed when using the same name between project, as docker will refuse to start a service with the same name, unless you remove the container first).

Add healthchecks and use `--wait` on `up`.

If you need to start an application not in swarm, use `hello-world` with dependencies.

```yaml
services:

  dummy-service-to-get-all-working-properly:
    image: hello-world
    depends_on:
     service-with-healthcheck:
        condition: service_healthy
     service-without-healthcheck:
        condition: service_started
```

Then start.
```shell
docker compose up dummy-service-to-get-all-working-properly
```

You will soon need these options also.
```shell
--detach --remove-orphans --force-recreate
```