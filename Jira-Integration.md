## Jira Versions

different version of JIRA server. that would make things different.

- Cloud Version
- Community Version 

## Jira API

- Cloud API /rest
- Agile API /agile

different version of JIRA API, that provide different query and results. they have some overlap but not same.

## Jira Fields

- Standard Fields
  fields like issuetype, status is a starndard fields. 
- Custom Fields
  there is a lot of custom fields. jira allow user to define their own fields. 
  like the sprint is not a standard fields but a custom, like customfields_100024.
  so if we need some fields that not standard fields, we should list customfields and find out which one is the target field

## Jira Values

- common types

  date, number, string,... jira support the common types

- jira object type

  jira object type has id, key, name and other properties. jira issuetype, jira status and jira status cateory are jira object type.
  the value of jira object type could be any value by the users definition. while do caculating, we may need a fields mapping

  `{ 
  id: 100001,
  key: 'xx',
  name: 'jira_name'
}`

- jira type

  Jira type is a type defined by user. that could be anything .
  the user defined type is go with custom field. 

  eg. we get the sprint field id `customfields_100024` and get the sprint value.
  we may get a 'string' that's sprint name. we may get an object with sprint fields. we may get a 'string' is a serialized object/class.

  `Sprint 1`

  `{ name: 'Sprint 1', start: '2021-01-01', end: '2021-01-10' }`

  `jira.subdomain.sprint[name=sprint 1,start=2021-01-01,end=2021-01-10]`


## Jira Datas

### Get Jira Basic Infos

- Jira Fields

  get all fields and custom fields. so we can find the field id we needed

- Jira Status

  get all issue status. config the enrichment if we need some aggregation for business logic

- Jira Issue Types

  get all issue types. config the enrichment if we need some aggregation for business logic

- Jira Priority

  get all issue priorities. config the enrichment if we need some aggregation for business logic

### Get Jira Projection Infos
 
- Jira Projects

  Sync All from jira would take too much time/space. list the project and choose the needs would be helpful

- Jira Boards/Sprint

  Run a scrum project, the sprint would be useful.list the scrum board and sprints for the next enrichment would be useful.

### Get Jira Datas

- Jira Issue

  jira issue is the basic data we always needed.

  - Jira Issue Changelog

    issue always return the updated fields. get changelogs for the timeline

  - Jira Issue Worklog

    get the timespent details

  - Jira Issue Remotelinks

    get the relations of issue with external source

  - Jira Issue Comments

  

