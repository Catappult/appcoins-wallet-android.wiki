**Branch pattern**
* [feature/hotfix/bugfix/refactor]/APPC-XXX_something_xpto

**Commit pattern**
* type(scope): description, Ex: feat/fix(APPC-XXX): [add/remove/fix/refactor] button xpto

**Branchs and PRs flow**
![Git Flow](https://cms.atyantik.com/uploads/git_e82c8ea461.png)

**Rules**
* Always do rebase to sync feature branch with dev. Merge is just to merge branches.
* PRs needs to be _Ready for review_ and completely filled to be reviewed.
* To execute a failed Jenkins pipeline again, just comment _**run-jenkins-build**_ on PR.