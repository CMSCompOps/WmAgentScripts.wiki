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

### 2. [credentials.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/credentials.sh)
This script makes the variables for the **cookies** like _jira_, _mcm_, and _user proxy_ in the /tmp folder.

### 3. [cWrap.sh Unified/pushor.py](https://github.com/CMSCompOps/WmAgentScripts/blob/master/cWrap.sh)
This script runs the **pushor** module which checks the difference for Github, pushes if any difference is found and sends an email.

### 4. [whatjob.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/whatjob.sh)
This script checks nodes, cronjobs, and other stats and records on http://cms-unified.web.cern.ch/cms-unified/info.txt

### 5. [cleanlog.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/cleanlog.sh)
This script cleans the logs in the _local_, _cache_ and _html_ directories. 

### 6. [cleanBackfills.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/cleanBackfills.sh)
This script export user proxy, set environment, and runs cleanBackfills.py which clear old requests. 

# Production Machines 

## vocms0268

### 1. [sync.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/sync.sh)
This script is used to _sync_ the Github repository changes to the vo machine.

### 2. [credentials.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/credentials.sh)
This script makes the variables for the **cookies** like _jira_, _mcm_, and _user proxy_ in the /tmp folder.

### 3. [precycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/precycle.sh)
This script checks and sets a lock and runs **transferor** and **stagor** modules. 

### 4. [postcycle-review-recovering.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/postcycle-review-recovering.sh)
This script checks and sets a lock and runs **checkor** module with _--review_ parameter. [Look at the workflows that have already completed and had required actions](https://github.com/CMSCompOps/WmAgentScripts/blob/master/Unified/checkor.py#L98)

### 5. [shortcycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/shortcycle.sh)
This script checks and sets a lock and runs **equalizor** and **addHoc** modules.

### 6. [subscribecycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/subscribecycle.sh)
This script checks and sets a lock and runs **subscribor** module.

### 7. [viewcycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/viewcycle.sh)
This script checks and sets a lock and runs **htmlor** module.

### 8. [remainingcycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/remainingcycle.sh)
This script checks and set a lock and runs **remainor** module with number of site to parse as 5.

### 9. [cleanlog.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/cleanlog.sh)
This script cleans the logs in the _local_, _cache_ and _html_ directories.

## vocms0269

### 1. [sync.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/sync.sh)
This script is used to _sync_ the Github repository changes to the vo machine.

### 2. [credentials.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/credentials.sh)
This script makes the variables for the **cookies** like _jira_, _mcm_, and _user proxy_ in the /tmp folder.

### 3. [cWrap.sh Unified/cachor.py](https://github.com/CMSCompOps/WmAgentScripts/blob/master/cWrap.sh)
This script runs the **cachor** module.

### 4. [cWrap.sh Unified/stuckor.py](https://github.com/CMSCompOps/WmAgentScripts/blob/master/cWrap.sh)
This script runs the **stuckor** module.

### 5. [assigncycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/assigncycle.sh)
This script checks and set a lock and runs **injector**, **batchor**, and **assignor** modules.

### 6. [unlockingcycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/unlockingcycle.sh)
This script checks and set a lock and runs **lockor** module.

### 7. [postcycle-review-manual.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/postcycle-review-manual.sh)
This script checks and set a lock and runs **checkor** module with --review parameter.

### 8. [actcycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/actcycle.sh)
This script checks and set a lock and runs **actor** module which takes input from the wtc console to run ACDCs and clones.

### 9. [gqcycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/gqcycle.sh)
This script checks and set a lock and runs **gq** module.

### 10. [logscycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/logscycle.sh)
This script checks and set a lock and runs ** efficiencor** module with a parameter 1.

### 11. [inputscycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/inputscycle.sh)
This script sets a voms proxy and runs **inputs_summary.py** to check input data stat at tape .

### 12. [cleanlog.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/cleanlog.sh)
This script cleans the logs in the _local_, _cache_ and _html_ directories. 

