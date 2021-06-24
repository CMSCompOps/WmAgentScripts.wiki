This page is intended to show the differences between old version of the code and the new one.

### ReqMgrReader
Includes all functions from utils.py talking to the request manager.

Python 2 | Python 3 | tested | notes
:--- | :--- | :---: | :---
`utils.py/getWorkload()` | `src/python/Services/ReqMgr/ReqMgrReader.getWorkflowSchema()` | :white_check_mark: | there is duplicated code in utils.py/workflowInfo.__init__() (~line 3814) doing the same thing, in this case use try_cache=True if keeping the same behavior when migrating to Python 3
`utils.py/getWorkflowByCampaign()` | `src/python/Services/ReqMgr/ReqMgrReader.getWorkflowSchemaByCampaign()` | :white_check_mark: |
`utils.py/getWorkflowByOutput()` | `src/python/Services/ReqMgr/ReqMgrReader.getWorkflowSchemaByOutput()` | :white_check_mark: | changed endpoint from couchdb
`utils.py/getWorkflowById()` | `src/python/Services/ReqMgr/ReqMgrReader.getWorkflowSchemaByPrepId()` | :white_check_mark: | changed endpoint from couchdb
`utils.py/getWorkflows()` | `src/python/Services/ReqMgr/ReqMgrReader.getWorkflowsByStatus()` | :white_check_mark: |
`utils.py/getWorkflowsByName()` | `src/python/Services/ReqMgr/ReqMgrReader.getWorkflowSchemaByName()` | :white_check_mark:|
`utils.py/workflowInfo.getSchema()` | `src/python/Services/ReqMgr/ReqMgrReader.getSchema()` | :white_check_mark: |
`utils.py/getReqmgrInfo()`| `src/python/Services/ReqMgr/ReqMgrReader.getReqmgrInfo()` | :white_check_mark: |
`utils.py/getAgentConfig()`| `src/python/Services/ReqMgr/ReqMgrReader.getAgentConfig()`| :x: |
`utils.py/workflowInfo.getSplittingsNew()` | `src/python/Services/ReqMgr/ReqMgrReader.getSplittingsNew()` | :white_check_mark: |


