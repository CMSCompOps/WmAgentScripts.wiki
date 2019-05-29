# vocms0272
/afs/cern.ch/user/c/cmsunified/mon/unified_component_monitor.sh &> /dev/null

[/data/unified/WmAgentScripts/credentials.sh create &> /dev/null](https://github.com/CMSCompOps/WmAgentScripts/blob/master/sync.sh)

/data/unified/WmAgentScripts/clearcycle.sh &> /dev/null
/data/unified/WmAgentScripts/errorcycle.sh &> /dev/null
/data/unified/WmAgentScripts/toperrorcycle.sh &> /dev/null
/data/unified/WmAgentScripts/cWrap.sh Unified/messagor.py
/data/unified/WmAgentScripts/cleanlog.sh &> /dev/null
