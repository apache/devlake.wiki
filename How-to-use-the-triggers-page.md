This page is found locally when you go to http://localhost:4000/triggers

## Overview

The sample JSON to send looks like this:

```
[
  [
    {
      "plugin": "jira",
      "Options": {
        "boardId": 8,
        "sourceId": 1
      }
    },
    {
      "plugin": "gitlab",
      "Options": {
        "projectId": 8967944
      }
    },
    {
      "plugin": "jenkins",
      "Options": {}
    },
    {
      "Plugin": "github",
      "Options": {
        "repositoryName": "lake",
        "owner": "merico-dev"
      }
    }
  ],
  [
    {
      "plugin": "jiradomain",
      "options": {}
    },
    {
      "plugin": "gitlabdomain",
      "options": {}
    },
    {
      "plugin": "jenkinsdomain",
      "options": {}
    },
    {
      "plugin": "githubdomain",
      "options": {}
    }
  ]
]
```

## Jira

```
{
  "plugin": "jira",
  "Options": {     
    "boardId": 8,
    "sourceId": 1
  }
},
```

For Jira, you can specify many connections at once in case you want to connect to several different Jira instances and want to merge the data. In this case you need to specify the source id. You can find this here: http://localhost:4000/integrations/jira in the "Id" column.

To find your board id, you can read this file: https://github.com/merico-dev/lake/tree/main/plugins/jira#find-board-id

## Gitlab

```
{
  "plugin": "gitlab",
  "Options": {
    "projectId": 8967944
  }
},
```

For this plugin, you simply have to find your project ID as it is documented here: https://github.com/merico-dev/lake/tree/main/plugins/gitlab#finding-project-id

## Jenkins

```
{
  "plugin": "jenkins"
  "Options": {}
},
```

This plugin needs no configuration and will automatically work.

## Github

```
{
  "Plugin": "github",
  "Options": {
    "repositoryName": "lake",
    "owner": "merico-dev"
  }
}
```

This is just the name of your user or organization for "owner" in Github and then the name of your repository. If you look at the project url you want to analyze in Github, you can see these in the url. For example, "https://github.com/facebook/react" has the "owner" as "facebook" and the "repositoryName" as "react".

Due to the rate limit of Github (2k requests per hour), if you just want to try out Dev Lake, you can try collecting data from one of the following repos, which have relatively small amounts of data:
* https://github.com/merico-dev/lake
* https://github.com/facebook/react
* https://github.com/freeCodeCamp/freeCodeCamp


