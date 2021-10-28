## Description
Right now we have all tool layer graphs and metrics. This includes plugins and compound plugins. We want to make a layer that is more generic but this makes it difficult to capture all metrics.

## The benefits of the domain layer
1. Graphs are shared across plugins and this saves time for our developers
2. Metrics can be provided that encompass multiple productivity plugins. Some teams have Jira AND Github as their way to work. 
3. Common metrics are written in common code to keep thing clean

## Question
1. What metrics and graphs do we expect the domain layer to provide to the user? Do we want all metrics and graphs represented by domain layer?
2. How do we know which metrics belong in the tool layer and which ones belong in the domain layer?
3. If we want to present tool level metrics to the user, each tool layer plugin needs their own Grafana dashboard? Example: A Jira dashboard or a Github dashboard
4. If we support 10 plugins and the user only enables 4/10, do we selectively show them graphs in Grafana? How is this done? Do we generate Grafana json config files based on the plugins they want?
5. For compound plugins, there are theoretically infinite combinations. Are we making a compound plugin for the intersection of each plugin?
6. As we add more plugins, how is the domain layer maintained?
7. Should we have domain layer plugins or should the plugins themselves handle the saving to the domain layer? It makes sense to have it in the plugin since all calculations can be done when the records are enhanced or collected.

## Answers
1. As many metrics as we can that are common to multiple plugins. Only a portion can be represented by the domain layer. The rest have to be the tool layer.
2. Metrics belong to the domain layer if they are shared by more than one plugin. 
3. Yes. There should be a custom dashboard for each plugin that contains all metrics and graphs that are ONLY used by that plugin. As future plugins get made and data is shared, they become domain level metrics.
4. Yes. Each user gets a custom set of grafana dashboards and metrics based on the plugins that they have collected data for. If a user only enables Github for instance, they will see domain layer graphs that github supports and all unique github metrics.
5. We only make compound plugins as they come up as a business requirement. These are custom metrics that require data from multiple sources and only if it makes sense
6. Each plugin is responsible for maintaining the domain layer pieces that they can. This will have to manually done since we can't automatically decide which metrics are common and which ones are not. The plugin maintainer makes these decisions and others can request new features of fork the plugin repo and help with code.
7. No, we want the plugins to be separate for now

verified by @hezyin 

## Additional reading

https://merico.feishu.cn/docs/doccn6ZyxRzUgKMFXzWTwzcWH7f#



