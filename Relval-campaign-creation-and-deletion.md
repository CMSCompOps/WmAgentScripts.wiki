## Relval campaigns

Relval campaigns are automatically created and deleted by unified.

**Relval campaign creation**:

Unified/bathcor.py creates the campaigns with default config:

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

        }`

**Relval campaign deletion**

(code deleting the campaign)[https://github.com/CMSCompOps/WmAgentScripts/blob/master/Unified/batchor.py#L123]