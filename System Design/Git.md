```
GIT/GITLAB --> with SourceTree
------------------------------
if you are using the GitLab/Git and you have some file changes in the history tab then if you pull, pull will be failed with message do sash or commit first before pull 

always first stash then pull current branch then apply stash 

stash --> pull --> apply stash ----> merge conflicts yes --> resolve conflicts with k3diff --> remove(remove means delete) the .orgi file---> then commit.
				|							    			     |	
				|--> merge conflicts no -------------------------------------------------------------|


as shown above(stash and pull), you have done code changes in current branch like uat or feature, you're changes are still in local, and you have done commit only on uat or feature branch. now switch to target branch like dev or main, and if you have any changes that you want to push to dev or main as shown above(stash and pull) do commit, and push to dev or main 
if you don't have any changes in dev or main, take latest pull of dev or main, now dev is upto date and uat or feature is also up to date and you have done commit in uat

now if you want rise an pr follow below steps else skip below step.
--------------------------------------------------------------------
firt commit and push you're changes to remote, then if you want to see merge dev to feature then after commit and push then merge from dev to feature else it will forward all changes.  
now merge dev to feature branch this way in local you're trying to see any conflicts and making life of led easy because you have any merge conflicts it will rise and resolve it by kdiffe3 once its is resolve then commit to feature branch and push feature to remote and create pr rest led will take care (remember to raise pr we need two branches in remote like feature or dev)

in this pr case led will decide rebase or merge so next time from dev or main you always need to pull it first to avoid messing the local if you mess use reset mixed and stash and pull and apply stash.

if you don't want any pr 
------------------------
now directly merge feature to dev you have any merge conflicts it will rise and resolve it by kdiffe3 once its is resolve you can push. (this for merge)
in this case of no pr you have control you decided you want rebase or merge, remember rebase only when you're feature is new branch and team doesn't have it, if team has feature branch if you remove remote feature branch then you will get fired, so based on current branch if its new branch then rebase or else merge if its old, only merge no rebase because other teammates has that branch.

to merge: merge feature branch to dev and resolve conflicts commit and push.

to rebase: rebase feature onto dev and resolve any conflicts, (for sec in SourceTree won't show which branch you're don't panic its normal, click on target where you to rebase like dev or feature anything is fine then click merge with current branch with dev or merge with current branch with feature then it will show one pop rebase process its under hold because of conflicts do you want to continue the rebase click on yes continue rebase) then you're feature branch is on top of main or dev, now main or dev is behind, and you're feature branch is top of main or dev, now lets make main and feature at same level. 

now switch to you're target branch (main or dev) and right click on feature branch --> click on merge feature branch to current branch(dev)
if you want to chek megre conflits try vice versa no conflics then go to remote and web ui raise mr or pr
---

if you want to merge then commit to you're changes to current branch like uat or feature what ever as shown above then
switch to target branch where we want to merge your current branch changes --> if you did any changes in target branch also then as shown above commit and push those

once both branch changes are committed and push if any then merge if conflicts k3diff and commit and push.


--> in source tree you can cherry pick one commit at a time you can't cherry pick multiple.  
----

Revert commit

you have don merge and now you want to revert it just right click on the commit which you want to revert then reverse commit, always click on which commit you want to revert not which commit you want at the end.


a* -+
|   |
B*  E*
|   |
C*--+  

now you made an merge i.e., a*, and now you want to revert the merge, then right click on a* which will result B*, because no mew commit above.

 don't click on B* and revert which will result D*= C*+a* without B*
---> 
Branching strategies define how code is organized, integrated, and released.

Trunk/Single Branch – Only main exists; all changes are committed here. Simple, but risky for multiple developers.

Feature Branch – Developers create branches per feature, merge to main after review. Keeps work isolated and organized.

Forking – Common in open-source; developers fork the repo, make changes, and submit pull requests. Allows external contributions without touching main repo.

Git Flow – Structured workflow with main, develop, feature, release, and hotfix branches. Suited for release management.

Environment Branches – Branches per environment (e.g., uat, prod); not widely recommended because they are hard to maintain.

Takeaway: DevOps handles CI/CD and merging rules, but as a backend developer, knowing which branch to commit to, how features are isolated, and the flow to release helps you design stable code and plan deployments.


1️⃣ 3-Branch Strategy
Branches: main → stable production code, develop → integration/testing branch, feature/* → individual features
Flow: Developers create feature branches from develop. Work is done on feature branches. Merge back to develop after review/testing. develop eventually merges into main for release.
Use case: Small teams, fewer developers, simple workflow.

2️⃣ Trunk / Mainline (Truncate)
Branches: Only main (or trunk)
Flow: All developers commit directly to main. Continuous integration & testing is done on each commit.
Use case: Very small teams, fast-paced development, minimal branching.

3️⃣ Forking Strategy
Branches: main (upstream), feature branches in forked repository
Flow: Developer forks the repo. Creates feature branches in their fork. Opens Pull Request (PR) to merge into upstream main.
Use case: Open source projects or when external contributors work on your code.

4️⃣ Git Flow

Git Flow (Detailed)
Branches in Git Flow

main (or master): Contains production-ready code. Every commit here should be deployable. Hotfixes go directly here.

develop : Integration branch for features. Reflects the latest development state. Features are merged here after code review.

feature/* : Short-lived branches for new features. Branch off from develop. Merge back into develop once the feature is complete.
Example: feature/login-page, feature/payment-integration.

release/* : Prepares a new production release. Branch off from develop. Allows final testing, bug fixes, version bumps. Merge back into both main and develop.
Example: release/1.0.0.

hotfix/* : Urgent fixes for production issues. Branch off from main. Merge back into both main and develop.
Example: hotfix/fix-login-bug.

Flow Example
Step 1: Feature Development
develop ──┐
           ├─> feature/login-page ──> merge into develop
develop ──┘


Developer creates feature/login-page from develop. Work is done and tested locally. Merge back into develop after review.

Step 2: Release Preparation
develop  ──┐
            ├─> release/1.0.0 ──> final bug fixes & version bump
main ─────┘


Once develop is stable, create a release/1.0.0 branch. QA/testers perform final checks. Any fixes go into the release branch.
Merge release/1.0.0 into main (production) and develop (to keep it updated).

Step 3: Hotfix
main   ──┐
          ├─> hotfix/fix-login-bug ──> urgent patch
develop ─┘

Bug found in production. Hotfix created from main. Merge back into main (deploy immediately) and develop (so future releases include the fix).

Advantages of Git Flow
Structured for multiple developers and releases.
Clear separation of feature development, releases, and urgent fixes.
Reduces risk of production bugs because main is always stable.

Disadvantages
Can be heavy for small teams.
Too many branches if not managed properly.
Overhead for simple projects.

✅ Key takeaway for backend devs: You mostly work on feature/* branches. Always merge your features into develop. Understand release/* and hotfix/* to know how production code is managed.
If you want, I can make a diagram showing Git Flow visually — it’s much easier to explain in one glance, especially for interviews or team discussions.


5️⃣ Environment Branches (env branch)
Branches: Separate branch per environment (dev, uat, prod)
Flow: Code merged from one environment branch to the next as it moves through testing.
Use case: Rarely recommended; hard to maintain, high overhead.


Trunk → all in main | Feature → per feature branch → merge | Fork → copy & PR | Git Flow → main + develop + feature/release/hotfix | Env → per environment (hard to maintain)


💡 Recommendation:
Small teams / small-scale company: 3-Branch Strategy or Trunk.
Large teams / large-scale company: Git Flow (structured, controlled).
```
