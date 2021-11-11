# How to use the triggers page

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

For Jira, you can specify many connections at once in case you want to connect to several different Jira instances and want to merge the data.

