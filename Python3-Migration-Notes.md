This page is intended to show the differences between old version of the code and the new one.

### ReqMgrReader
Includes all functions from utils.py talking to the request manager.

Python 2 | Python 3 | tested | notes
:--- | :--- | :---: | :---
`utils.py/getAgentConfig()`| `src/python/Services/ReqMgr/ReqMgrReader.getAgentConfig()`| :x: |
`utils.py/getReqmgrInfo()`| `src/python/Services/ReqMgr/ReqMgrReader.getReqmgrInfo()` | :white_check_mark: |
`utils.py/getWorkload()` | `src/python/Services/ReqMgr/ReqMgrReader.getWorkflowSchema()` | :white_check_mark: | * there is duplicated code in utils.py/workflowInfo() (~line 3814) doing the same thing, use try_cache=True if keeping the same behavior
`utils.py/getWorkflowByCampaign()` | `src/python/Services/ReqMgr/ReqMgrReader.getWorkflowSchemaByCampaign()` | :white_check_mark: |
`utils.py/getWorkflowById()` | `src/python/Services/ReqMgr/ReqMgrReader.getWorkflowSchemaByPrepId()` | :white_check_mark: | * changed endpoint from couchdb, so dicts don't have the keys: _rev and _attachments
`utils.py/getWorkflowByOutput()` | `src/python/Services/ReqMgr/ReqMgrReader.getWorkflowSchemaByOutput()` | :white_check_mark: | * changed endpoint from couchdb, so dicts don't have the keys: _rev and _attachments
`utils.py/getWorkflows()` | `src/python/Services/ReqMgr/ReqMgrReader.getWorkflowsByStatus()` | :white_check_mark: |
`utils.py/getWorkflowsByName()` | `src/python/Services/ReqMgr/ReqMgrReader.getWorkflowSchemaByName()` | :white_check_mark:|
`utils.py/workflowInfo.getSplittingsNew()` | `src/python/Services/ReqMgr/ReqMgrReader.getSplittingsNew()` | :white_check_mark: |
`utils.py/workflowInfo.getSchema()` | `src/python/Services/ReqMgr/ReqMgrReader.getWorkflowSchema()` | :white_check_mark: | * use drop_null=True and make_copy=True to get the same behavior


