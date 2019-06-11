## Relval campaigns

Relval campaigns are automatically created and deleted by unified.

**Relval campaign creation**:

[Unified/bathcor.py](https://github.com/CMSCompOps/WmAgentScripts/blob/master/Unified/batchor.py#L35) creates the campaigns with default config:

The fraction pass is always supposed to be 0.

`
 default_setup = {

        "go" :True,

        "parameters" : {

            "SiteWhitelist": [ "T1_US_FNAL" ],

            "MergedLFNBase": "/store/relval",

            "Team" : "relval",

            "NonCustodialGroup" : "RelVal"

            },

        "custodial_override" : "notape",

        "phedex_group" : "RelVal",

        "lumisize" : -1,

        "fractionpass" : 0.0,

        "maxcopies" : 1

        }
`

**Relval campaign deletion**

[code deleting the campaign](https://github.com/CMSCompOps/WmAgentScripts/blob/master/Unified/batchor.py#L123)

[closing campaign in closor](https://github.com/CMSCompOps/WmAgentScripts/blob/001865c975d64c07b214cd0d8d85c2258d3510d2/Unified/closor.py#L378)

**Checking relval campaigns**

* ReqMgr2 JSON's gives the name of the campaign for the relval workflow
* It doesn't exist in campaigns.json
* Run 
`python campaignsConfiguration.py --name {campaign name}`
* This gives you the configuration of the campaign