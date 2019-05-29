# vocms0272
1. ### unified_component_monitor.sh

2. ### [sync.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/sync.sh)
this script is used to sync the github repository changes to the vo machine.

3. ### [credentials.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/credentials.sh)
this script makes the variables for the cookies like jira, mcm, and user proxy in the /tmp folder.

4. ## [clearcycle.sh](https://github.com/CMSCompOps/WmAgentScripts/blob/master/clearcycle.sh)

/data/unified/WmAgentScripts/errorcycle.sh &> /dev/null
/data/unified/WmAgentScripts/toperrorcycle.sh &> /dev/null
/data/unified/WmAgentScripts/cWrap.sh Unified/messagor.py
/data/unified/WmAgentScripts/cleanlog.sh &> /dev/null
