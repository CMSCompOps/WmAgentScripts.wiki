This page is intended to show the differences between old version of the code and the new one.

### ReqMgrReader
Includes all functions from utils.py talking to the request manager.

Python 2 | Python 3 | tested | notes
:--- | :--- | :---: | :---
`getWorkload` | `getWorkflowSchema` | :white_check_mark: | there is duplicated code in utils.workflowInfo (~line 3814) doing the same thing, in this case use try_cache=True if keeping the same behavior when migrating to Python 3
`getWorkflowByCampaign` | `getWorkflowSchemaByCampaign` | :white_check_mark: |
`getWorkflowByOutput` | `getWorkflowSchemaByOutput` | :white_check_mark: | changed endpoint from couchdb
`getWorkflowById` | `getWorkflowSchemaByPrepId` | :white_check_mark: | changed endpoint from couchdb
`getWorkflows` | `getWorkflowsByStatus` | :white_check_mark: |
`getWorkflowsByName` | `getWorkflowSchemaByName` | :white_check_mark:|
`getSchema` | `getSchema` | :white_check_mark: |
`getReqmgrInfo`| `getReqmgrInfo` | :white_check_mark: |
`getAgentConfig`| `getAgentConfig`| :x: |
`getSplittingsNew` | `getSplittingsNew` | :white_check_mark: |


