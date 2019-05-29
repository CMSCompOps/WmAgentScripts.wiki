## vocms0272

### 1. unified_component_monitor.sh

### 2. [sync.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/sync.sh)
This script is used to _sync_ the GitHub repository changes to the vo machine.

### 3. [credentials.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/credentials.sh)
This script makes the variables for the **cookies** like _jira_, _mcm_, and _user proxy_ in the /tmp folder.

### 4. [clearcycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/clearcycle.sh)
This script runs a common_cycle.sh which makes a lock and then runs **completor** and **closor** modules(also early announce for closor), storing logs through the cWrap.sh script.

### 5. [errorcycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/errorcycle.sh)
This script checks and sets a lock with common_cycle.sh and runs **showError** module with _--manual_(Retrieve for all workflows needing help) as a parameter.

### 6. [toperrorcycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/toperrorcycle.sh)
This script checks and sets a lock with common_cycle.sh and runs **showError** module for top errors with _--top_ (Retrieve the top N offenders)as a parameter.

### 7. [cWrap.sh Unified/messagor.py](https://github.com/CMSCompOps/WmAgentScripts/blob/master/cWrap.sh)
This script runs the **messagor** module which sends emails related to output datasets produced.

### 8. [cleanlog.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/cleanlog.sh)
This script cleans the logs in the _local_, _cache_ and _html_ directories. 

## vocms0273

### 1. [sync.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/sync.sh)
This script is used to _sync_ the Github repository changes to the vo machine.

### 2. [credentials.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/credentials.sh)
This script makes the variables for the **cookies** like _jira_, _mcm_, and _user proxy_ in the /tmp folder.

### 3. [postcycle-strict.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/postcycle-strict.sh)
This script checks and sets a lock and runs **checkor** module with _--strict_ parameter.
[checking workflows that freshly completed](https://github.com/CMSCompOps/WmAgentScripts/blob/master/Unified/checkor.py#L87)

### 4. [postcycle-update.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/postcycle-update.sh)
This script checks and sets a lock and runs **checkor** module with _--update_ parameter.
[checking workflows that have not completed yet](https://github.com/CMSCompOps/WmAgentScripts/blob/master/Unified/checkor.py#L92)

### 5. [runerrorcycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/runerrorcycle.sh)
This script checks and sets a lock and runs **showError** module with _--ongoing_ (Retrieve for all ongoing) parameter.

### 6. [cleanlog.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/cleanlog.sh)
This script cleans the logs in the _local_, _cache_ and _html_ directories. 

## vocms0274

### No acronjobs except clearing logs.

## vocms0275

### 1. [chechmem.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/checkmem.sh)
This script saves memory used by all machines(0268,0269,0272,0273,0274,0275) and saves in '/data/unified/www/logs/checkmem/' directory.

### 2. 