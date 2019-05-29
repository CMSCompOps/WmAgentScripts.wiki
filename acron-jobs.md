# vocms0272
1. ## [/afs/cern.ch/user/c/cmsunified/mon/unified_component_monitor.sh]
()

2. ## [/data/unified/WmAgentScripts/credentials.sh create](https://github.com/CMSCompOps/WmAgentScripts/blob/master/sync.sh)
sync.sh is used to sync the github changes to the vo machine.

3. ## [/data/unified/WmAgentScripts/clearcycle.sh]
(https://github.com/CMSCompOps/WmAgentScripts/blob/master/clearcycle.sh)

/data/unified/WmAgentScripts/errorcycle.sh &> /dev/null
/data/unified/WmAgentScripts/toperrorcycle.sh &> /dev/null
/data/unified/WmAgentScripts/cWrap.sh Unified/messagor.py
/data/unified/WmAgentScripts/cleanlog.sh &> /dev/null
