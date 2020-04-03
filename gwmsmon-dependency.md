1. https://cms-gwmsmon.cern.ch/poolview/json/totals
> site name, OS, SINGULARITY, MaxCpus, MaxMemMB

2. https://cms-gwmsmon.cern.ch/poolview/json/summary
> Name, TotalRunningJobs, TotalRunningCpus, MaxJobsRunning, TotalIdleJobs, TotalIdleCpus, Status

3. http://cmsgwms-frontend-global.cern.ch/vofrontend/stage/mcore_siteinfo.json
> has only site names that are used

4. https://cms-gwmsmon.cern.ch/prodview//json/site_summary
> CpusInUse, CpusPending

5. http://cms-gwmsmon.cern.ch/totalview//json/site_summary
> not used anymore

6. http://cms-gwmsmon.cern.ch/prodview//json/maxusedcpus
> sixdays of every site

we also use , http://cms-gwmsmon.cern.ch/prodview/json/%s/summary for a lot of requests from the system. The function(def getGlideMon) is here - https://github.com/CMSCompOps/WmAgentScripts/blob/master/utils.py#L7145 which is being used by the equalizor module. https://github.com/CMSCompOps/WmAgentScripts/blob/master/Unified/equalizor.py

 