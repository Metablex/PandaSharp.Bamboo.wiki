This service handles all kinds of requests regarding Bamboo builds that are part of every plan.\
The following functions are available:

## GetAllBuilds()
Gets all builds of all plans.

| Optional request parameter          | Description                                              |
| ----------------------------------- | -------------------------------------------------------- |
| WithMaxResult(int maxResult)        | Limits the maximum amount of returned results            |
| StartAtIndex(int startIndex)        | Starting index of result list (zero-based)               |
| OnlyFailedBuilds()                  | Include only failed builds                               |
| OnlySuccessfulBuilds()              | Include only successful builds                           |
| OnlyUncompletedBuilds()             | Include only uncompleted builds                          |
| OnlyWithIssues(string[] jiraIssues) | Include only builds that have these Jira issues assigned |
| OnlyWithLabels(string[] labels)     | Include only builds that have these labels added         |
| IncludeBuildInformation()           | Includes detailed information to every build             |

## GetBuildsOfPlan(string projectKey, string planKey)
## GetInformationOfLatestBuild(string projectKey, string planKey)
## GetInformationOfBuild(string projectKey, string planKey, uint buildNumber)
## GetCommentsOfBuild(string projectKey, string planKey, uint buildNumber)
## AddCommentToBuild(string projectKey, string planKey, uint buildNumber, string comment)
## GetLabelsOfBuild(string projectKey, string planKey, uint buildNumber)
## AddLabelToBuild(string projectKey, string planKey, uint buildNumber, string label)
## DeleteLabelOfBuild(string projectKey, string planKey, uint buildNumber, string label)