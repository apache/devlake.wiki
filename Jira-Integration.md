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


