## vocms0272

### 1. unified_component_monitor.sh

### 2. [sync.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/sync.sh)
This script is used to sync the github repository changes to the vo machine.

### 3. [credentials.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/credentials.sh)
This script makes the variables for the **cookies** like jira, mcm, and user proxy in the /tmp folder.

### 4. [clearcycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/clearcycle.sh)
This script runs a common_cycle.sh which makes a lock and then runs **completor** and **closor** modules(also early announce for closor), storing logs through the cWrap.sh script.

### 5. [errorcycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/errorcycle.sh)
This script checks and sets a lock with common_cycle.sh and runs **showError** module with --manual as a parameter.

### 6. [toperrorcycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/toperrorcycle.sh)
This script checks and sets a lock with common_cycle.sh and runs **showError** module for top errors with --top as a parameter.

### 7. [cWrap.sh Unified/messagor.py](https://github.com/CMSCompOps/WmAgentScripts/blob/master/cWrap.sh)
This script runs the **messagor** module which sends emails related to output datasets produced.

### 8. [cleanlog.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/cleanlog.sh)
This script cleans the logs in the local, cache and html directories. 

## vocms0273

### 1. [sync.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/sync.sh)
This script is used to sync the github repository changes to the vo machine.

### 2. [credentials.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/credentials.sh)
This script makes the variables for the **cookies** like jira, mcm, and user proxy in the /tmp folder.

### 3. [postcycle-strict.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/postcycle-strict.sh)
This script checks and sets a lock and runs **checkor** module with --strict parameter.

### 4. [postcycle-update.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/postcycle-update.sh)
This script checks and sets a lock and runs **checkor** module with --update parameter.

### 5. [runerrorcycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/runerrorcycle.sh)
This script checks and sets a lock and runs **showError** module with --ongoing parameter.

### 6. [cleanlog.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/cleanlog.sh)
This script cleans the logs in the local, cache and html directories. 

## vocms0274

### 