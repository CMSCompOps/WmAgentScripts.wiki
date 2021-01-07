This page is created with the intention to document all the standalone scripts in this repository. If we are not able to understand and thus document a script, we should delete it, since there is nobody who can use it.

### wfsWithMissingUnmergedData.py

Script used for querying all the active workflows in wmstats and matching their
output LFNBases against a list of unmerged files (that were lost somewhere).
It will print out the request name, its status and the LFN base path to the
files missing.
Note: you need to setup your grid proxy (X509_USER_PROXY) before running it

### setCascadeStatus.py

Script to set the WM status of a set of workflows. (I did not try to run it, but if it's running, then it might be useful)
