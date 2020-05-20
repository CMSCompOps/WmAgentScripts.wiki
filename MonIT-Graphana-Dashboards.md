### Unified Dashboard made by Dima

https://monit-grafana.cern.ch/d/c2zzcTBmz/unified?orgId=11

> Data in this dashboard is fed by a script running as an acron job in vocms0273

## New Dashboards development:
> https://its.cern.ch/jira/browse/CMSMONIT-198

### MongoDB:
> Main Dashboard running from mongodb exporter:

https://monit-grafana.cern.ch/d/dBst9dzWk/mongodb?orgId=11&refresh=10s&var-env=vocms0274:9050&var-interval=$__auto_interval_interval

> Added collectd to check the storage space in the machine 

https://monit-grafana.cern.ch/d/gXHocqQZk/user-sharad-mongodb?orgId=11&refresh=5m

### New Unified/PnR Dashboard:

https://monit-grafana.cern.ch/d/RaL64xjZk/unified_status_sharad?orgId=11&theme=dark

Exporters used:
1. eos exporter - running in vocms0275
2. node exporter - running in all unified nodes
3. process exporter - running in all unified nodes
4. other exporters running by Valentin/CMSMonIT-team to check the status of the urls like unified/wtc-console, etc.

### Node Exporter Dashboard:

https://monit-grafana.cern.ch/d/KsWSy0WZz/cmsweb-node-metrics?orgId=11&refresh=10s&var-node=vocms0268:9100&var-node=vocms0269:9100&var-node=vocms0272:9100&var-node=vocms0273:9100&var-node=vocms0274:9100&var-node=vocms0275:9100&var-node=vocms0277:9100