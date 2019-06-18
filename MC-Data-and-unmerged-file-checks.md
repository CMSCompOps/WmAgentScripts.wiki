## MC and Data files:

These files are available at DAS and can be easily checked there by typing file=<file name> in the search box.

## Unmerged files:

Login to **lxplus** and setup your **voms proxy** there on lxplus. No need to login to vocms0275. Then use the following commands:

1. xrdcp -d 2 -f root://cms-xrd-global.cern.ch/<file_name> /dev/null
2. xrdfs cms-xrd-global.cern.ch locate -d -m <file_name>
3. gfal-ls <<pfn>>

to get pfn use this link:
> https://cmsweb.cern.ch/phedex/datasvc/perl/prod/lfn2pfn?node=<Site_name>&protocol=srmv2&lfn=<file_name>

Example to check pfn:
> https://cmsweb.cern.ch/phedex/datasvc/perl/prod/lfn2pfn?node=T1_ES_PIC_Disk&protocol=srmv2&lfn=/store/abc