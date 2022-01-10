# How to release

So you are ready to push a new version of our images to Docker Hub? Great! Here is how you do it.

We have two images that have to be updated

```
https://hub.docker.com/repository/docker/mericodev/config-ui
https://hub.docker.com/repository/docker/mericodev/lake
https://hub.docker.com/repository/docker/mericodev/grafana
```

## Prerequisites

1. Clone the repo
2. Make sure you are on the `main` branch
3. `git pull --rebase`
4. Install Docker
5. Install Node
6. Get the login for docker hub for https://hub.docker.com/repositories. You can find this in our company 1Password Triforce Vault

NOTE: It is important that you change "tagname" to the next tag based on github tags. https://github.com/merico-dev/lake/tags

## (optional) Clean old docker images from your machine

```
docker rm -f $(docker ps -a -q)
docker rmi -f $(docker images -a -q)
```

## Set up your .env file

1. `cp .env.example .env`

## Build Grafana Docker Image Locally

1. `cd grafana`
2. `docker build -t mericodev/grafana:x.y.z-test .`

## Build Config-UI Docker Image Locally

1. `cd config-ui`
2. `npm i`
3. `npm run build-production`
4. `docker build -t mericodev/config-ui:x.y.z-test .`

## Build Lake Docker Image Locally

1. cd to project root
2. `docker build -t mericodev/lake:x.y.z-test .`

## (optional: use this if you want to debug docker) Test and Verify Everything Locally

1. For this, you will need to change the `docker-compose.yml` file from `image: mericodev/lake:x.y.z` to `build: .`
2. Change the `docker-compose.yml` again from `image: mericodev/config-ui:x.y.z` to `build: config-ui/.`
3. Update your .env file with this line: `DB_URL=merico:merico@tcp(mysql:3306)/lake?charset=utf8mb4&parseTime=True`
4. Restart docker containers with `docker-compose down; docker-compose up -d`
5. You should be able to run 

```
curl --location --request POST 'localhost:8080/task' \
--header 'Content-Type: application/json' \
--data-raw '[[{
    "Plugin": "github",
    "Options": {
        "repositoryName": "lake",
        "owner": "merico-dev"
    }
}]]'
```

And see a 200 Response.

5. You should be able to see the config ui here: http://localhost:4000/

## Push Test Images to Docker Hub

1. `docker push mericodev/lake:x.y.z-test`
2. `docker push mericodev/config-ui:x.y.z-test`
3. `docker push mericodev/grafana-ui:x.y.z-test`

## Verify again locally with the Docker Hub Images

1. Revert the changes you made to `docker-compose.yml`
2. Update the tag names for both images in `docker-compose.yml` to the new tagname you pushed (x.y.z-test)
3. Run the docker images `docker-compose down; docker-compose up -d` that you pull from docker hub
4. Full QA Verification - https://github.com/merico-dev/lake/wiki/QA-Release-Plan

## Update the code in github for new version tags

1. Push the `docker-compose.yml` file up in a pull request with the new production tagnames
2. Have someone merge and review it

## Push Production Images to Docker Hub

1. `docker push mericodev/lake:x.y.z`
2. `docker push mericodev/config-ui:x.y.z`

## Update github with new version tag

https://github.com/merico-dev/lake/releases/new