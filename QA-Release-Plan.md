## Assumptions

1. We are testing this application as if we know a lot about that application. We know how to read configs and code within the project to figure out things
2. Usability and new user adoption issues are to be logged with the "Usability" flag.

## Main steps

1. Download the base QA config text file
2. Start the config UI and enter in all your text file values
3. Run all the POST requests to collect and enrich data
4. View the Grafana Dashboard and verify the charts

### Download the base QA config text file

> This file is meant for QA engineers at Merico only. Some of these repos are private and will not be accessible unless you have access to Merico repos in Gitlab and Jira

The sample config file can be seen in the project at `.env.example`

You can also look in our 1Password Vault here: Vaults > Triforce > Sample Config With Real Values

### Start the config UI and enter in all your text file values

1. Clone the application

```sh
   git clone https://github.com/merico-dev/lake.git devlake
   cd devlake
   cp .env.example .env
```

2. Start Docker on your machine and then you can run `docker-compose up config-ui` to start up the configuration interface

3. Visit `localhost:4000` to setup configuration files with the config ui.

4. Copy all values manually from the 1Password text files and save.

NOTE: Make sure DB connection string uses host name `mysql`

5. Verify that all the correct values exist in the .env file

6. Run `docker-compose up -d` to start up the other services

### Run all the POST requests to collect and enrich data

1. Run `./scripts/pm.sh`
2. Wait until finished (~30 minutes)
3. Look for any errors in the logs and report them with as much context as possible

### View the Grafana Dashboard and verify the charts

1. Look for any blank charts

