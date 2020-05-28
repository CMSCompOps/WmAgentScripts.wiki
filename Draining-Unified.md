## Stop and Resume running the modules in Unified. 

> https://github.com/CMSCompOps/WmAgentScripts/blob/master/cWrap.sh#L31

ssh into any unified vocms machine and run the following to stop or start all the unified modules.

### **Stop** modules from running 

`touch /eos/cms/store/unified/unified_drain`

### **Resume** running the modules

`rm /eos/cms/store/unified/unified_drain`



