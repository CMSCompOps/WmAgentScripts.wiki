> path: WmAgentScripts/.github/workflows/

1. greeting: displays a message in test to successfully commit or create a PR.

2. auto_revert: Uses [automatic-revert action](https://github.com/marketplace/actions/automatic-revert) ro revert the commit using:
```
/revert <commit_sha>
```

3. check_synatx: Uses [pycodestyle](https://github.com/marketplace/actions/pycodestyle) to check errors in Python code. 