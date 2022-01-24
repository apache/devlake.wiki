# Summary
This document introduces the convention of using labels for DevLake issues and PRs. The convention helps us better organize issues/PRs, and can also facilitate our analysis (via DevLake) in the future.

This convention is not static, we should continue improving it until we found the best practice for us. The best practice will then be shared with the community as one data governance solution for open-source projects on GitHub.

# What Labels Do We Have?
The detailed definition of the labels below can be seen [here](https://github.com/merico-dev/lake/labels).

### Issue Labels
* Labels indicating the type of issue: `type/proposal`, `type/bug`, `type/doc`, `type/question`
* Labels indicating the priority of issue: `priority/high`, `priority/medium`, `priority/low`
* Labels indicating the appeared version of a bug-type issue: `appeared/v0.6`, `appeared/v0.7`...
* Labels indicating the affected version of a bug-type issue: `affected/v0.5`, `affected/v0.6`, `affected/v0.7`...
* Labels indicating the severity of a bug-type issue: `severity/critical`, `severity/major`, `severity/moderate`, `severity/minor`
* The label that indicates an issue is unplanned from the beginning of a milestone: `unplanned`


### PR Labels
* Labels indicating which type of work the PR is: `type/feature-development`, `type/bug-fix`
* Labels indicating which component the PR affects: `component/plugins`, `component/config-ui`, `component/framework`, `component/docs`

# How to create a new label?
A label is composed of 2 parts: `label_category/label_value`. For instance, if you want to add labels to indicate the fixed version of a bug-type issue. The labels could be like `fixed/v0.6.0`, `fixed/v0.7.0`, etc.

# When and who to add labels?
### Issue labels
* Labels added by issue creators after issue creation. For instance, issue type labels like `type/proposal`.
* Labels added by DevLake maintainers after reviewing issues. For instance, issue priority labels like `priority/high`, issue appeared-version labels, issue affected-version labels, issue severity labels.
* Labels added by DevLake project managers when added unplanned issues to a milestone. For instance, the `unplanned` label.

### PR labels
* Labels added by developers after PR creation. For instance, PR type labels like `type/bug-fix`, PR component labels like `component/plugins`.