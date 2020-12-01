This service handles all kinds of requests regarding Bamboo plans that are part of every project.\
The following functions are available:

## GetAllPlans()
Gets all plans that are currently available on Bamboo.

| Optional request parameter    | Description                                                          |
| ----------------------------- | -------------------------------------------------------------------- |
| WithMaxResult(int maxResult)  | Limits the maximum amount of returned results                        |
| StartAtIndex(int startIndex)  | Starting index of result list (zero-based)                           |
| IncludePlanInformation()      | Include additional information about plans, otherwise they are empty |

## GetInformationOfPlan(string projectKey, string planKey)
Returns some more detailed information about a single plan.

_projectKey_  - Unique key that identifies the project\
_planKey_     - Unique key that identifies the plan

| Optional request parameter          | Description                                                          |
| ----------------------------------- | -------------------------------------------------------------------- |
| WithMaxBranchResults(int maxResult) | Limits the maximum amount of returned branch information             |
| IncludePlanInformation()            | Include additional information about plans, otherwise they are empty |

## GetBranchesOfPlan(string projectKey, string planKey)
Gets all the sub-plans (branches) of the given plan.

_projectKey_  - Unique key that identifies the project\
_planKey_     - Unique key that identifies the plan

| Optional request parameter    | Description                                   |
| ----------------------------- | --------------------------------------------- |
| WithMaxResult(int maxResult)  | Limits the maximum amount of returned results |
| StartAtIndex(int startIndex)  | Starting index of result list (zero-based)    |
| OnlyEnabledBranches()         | Only return branches that are enabled         |

## GetArtifactsOfPlan(string projectKey, string planKey)
Gets all the artifacts of the given plan.

_projectKey_  - Unique key that identifies the project\
_planKey_     - Unique key that identifies the plan

| Optional request parameter    | Description                                   |
| ----------------------------- | --------------------------------------------- |
| WithMaxResult(int maxResult)  | Limits the maximum amount of returned results |
| StartAtIndex(int startIndex)  | Starting index of result list (zero-based)    |

## GetLabelsOfPlan(string projectKey, string planKey)
Gets all the labels of the given plan.

_projectKey_  - Unique key that identifies the project\
_planKey_     - Unique key that identifies the plan

## GetVcsBranchesOfPlan(string projectKey, string planKey)
Gets all the branches (of your version control system) of the given plan.

_projectKey_  - Unique key that identifies the project\
_planKey_     - Unique key that identifies the plan

| Optional request parameter    | Description                                   |
| ----------------------------- | --------------------------------------------- |
| WithMaxResult(int maxResult)  | Limits the maximum amount of returned results |
| StartAtIndex(int startIndex)  | Starting index of result list (zero-based)    |

## AddLabelToPlan(string projectKey, string planKey, string labelName)
Adds a label to the plan.

_projectKey_  - Unique key that identifies the project\
_planKey_     - Unique key that identifies the plan\
_labelName_   - The label that should be added to the plan

## DeleteLabelOfPlan(string projectKey, string planKey, string labelName)
Deletes a label from the plan.

_projectKey_  - Unique key that identifies the project\
_planKey_     - Unique key that identifies the plan\
_labelName_   - The label that should be deleted from the plan

## EnablePlan(string projectKey, string planKey)
Enables a plan.

_projectKey_  - Unique key that identifies the project\
_planKey_     - Unique key that identifies the plan

## DisablePlan(string projectKey, string planKey)
Disables a plan.

_projectKey_  - Unique key that identifies the project\
_planKey_     - Unique key that identifies the plan

## DeletePlan(string projectKey, string planKey)
Deletes a plan.

_projectKey_  - Unique key that identifies the project\
_planKey_     - Unique key that identifies the plan

## CreateBranch(string projectKey, string planKey, string branchName)
Creates a sub-plan (branch) to the given plan.

_projectKey_  - Unique key that identifies the project\
_planKey_     - Unique key that identifies the plan\
_branchName_  - Name of the sub-plan

## FavouritePlan(string projectKey, string planKey)
Favourites a plan.

_projectKey_  - Unique key that identifies the project\
_planKey_     - Unique key that identifies the plan

## UnfavouritePlan(string projectKey, string planKey)
Unfavourites a plan.

_projectKey_  - Unique key that identifies the project\
_planKey_     - Unique key that identifies the plan