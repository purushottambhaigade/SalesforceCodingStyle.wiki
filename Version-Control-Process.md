# Contents of the Wiki

- [[The Mission|Home]]
- [[Style Guide|Style Guide]]
- [[Code Review Process|Code Review Process]]
- Version Control Process

* * *

# Summary

With a distributed team we must adopt minimum standards to maintain delivery of quality software. Major attributes of quality software are transparency during development and secure storage of company/customer source code. The purpose of this document is to show *how* we maintain these attributes of quality in our Team's Version Control Workflow.

# Structure

## *Providers*

Depending on the project, if clients allow for remote storage of their source, code is hosted in Git repositories.

## *Salesforce Repository Conventions*

#### Sandbox Structure

The majority of client Salesforce structures will be similar to the diagram below. Each Production instance should have a Full Sandbox, or an equivalent staging environment in place of a Full Sandbox. This instance serves as the final staging area before deployment, and also the first environment where an error should be attempted to be replicated. There should not be work done directly in this environment, if possible. Instead, features and changes should be developed in Dev or Config-Only sandboxes. The amount and structure of the development-only sandboxes to be created can vary depending on the client and needs, but it is best to procure a dev sandbox exclusively. Although unnecessary, sandboxes could be provisioned by individual features, thereby reducing the impact of features between themselves.

#### Branch Structure

Mimicking the structure of the Salesforce instances for the client, there should be a branch per instance and sandbox that the client has. These branches are not meant to be committed to directly, and should not be deleted unless the sandbox itself is deactivated. Merges should be the only way those particular branches are being modified. Feature branches are created for projects, created off of the sandbox branch that the features are to be implemented in. Private feature branches, where only the owner is expected to commit to the branch, are to be created the same way.

As a given, it is possible for many users at once to be working on and committing to a “public” branch (e.g. any of the sandbox branches). If you would like to work on a “private” branch, create a feature branch with a name that begins with an identifiable shortened username. By convention, branches with usernames as prefixes should not be merged to by anyone except the intended owner in order to prevent conflicts. That said, conflicts may still occur when merging the branch upstream, but it will prevent the conflicts that come up from day-to-day push-pull workflows. Additionally, this convention is almost moot when working on a Salesforce project, since the record-of-truth lies with Salesforce and not version control, so the ultimate pull will need to be from Salesforce.

## *Using Version Control Effectively*

When starting work for the day, remember to update local work environments appropriately from the various sources. The following set of steps is recommended to ensure the latest versions of all files are in your workspace.

0. If working with Salesforce, ensure that your IDE of choice __does not push code out on updates__. This is the default in Eclipse, so be mindful of whether updating projects from Git will also push out changes, which may be disastrous if there are changes on the server not tracked in Git.
1. __Pull from remote.__ When working in a Git based repository, unless you were on a private branch, other individuals may have made changes to branches you were working on, or upstream environments were updated. Make sure to perform a __pull__ to retrieve any work from remote branches. It is also recommended that you pull with `--rebase` to eliminate extra merge commits. Most of the external changes in your projects should be coming from this step.
1. __Pull from Salesforce.__ There may be changes on the Salesforce server from unrelated projects, and at times from external sources. It is important to retrieve those changes and commit them accordingly. In practice, it should be relatively infrequent that changes will be brought in at this point, since environment branches should be tracked closely and would have already been incorporated during `git pull`.
1. __Commit frequently and freely.__ In your local environment, use commits liberally to keep track of your work, and experiment with commits as bookmarks in various stages of development. Leverage local branches as well to keep track of trial-and-error development efforts, or to temporarily track Proof of Concepts. Feel free to modify your local history as you see fit and rewrite local history as necessary.
1. __Clean up history when nearing the end of a workstream.__ While it is fine to be flexible with history when working locally, remote history should never be rewritten. Therefore, the history that gets written with `git push` should be as clean as possible. This means that while commits can be free-form and subject to change during development, they should be edited with `git rebase` to be logical, descriptive, and compliant to standards according to company guidelines when being pushed to remote.
1. __Push local changes when features are complete or EOD, or both.__ In order to begin the code review process or to notify others of changes in an environment, it is vital to push out code to remote. Pushing to remote allows others in the same environment (if any) to be notified to changes as soon as possible, making it easier to incorporate code changes and resolve conflicts.

## *Code Review*

Code review should happen on a daily basis for anyone who is actively developing features for company or customer code. It doesn’t have to be long, but feature code should have a second pair of eyes on it at a minimum. Code reviews should happen in the form of Pull Requests. Additional details can be found in the [[Code Review Guide|Code Review Process]].

## *Commits*

Each individual commit should be as atomic as possible, able to be rebased or reverted freely. Commit titles and descriptions should follow conventions as outlined in the [[Code Review Guide|Code Review Process]].

## *Pull Requests*

New code or enhancements should be made on distinct branches, like `opp-batch`, `feat-22`, or `twi-1234` to represent the item being worked on in a short branch name. Since we don’t have a formal ticketing system to generate case #s, please use the first 2-3 letters of customer name followed by a short (1-2 word) abbreviation for the work. Example: `twi-opp-batch`.

When feature branches are completed and the functionality has been code reviewed, the branch should be merged and deleted. Environment branches (master, full, sandboxes) should never be deleted.

## *Keeping Branches Updated*

When code is deployed to into an upstream environment, the source branch containing the changed files should be merged into the target branch. In the case of a deployment, this ensures that ultimately the master branch contains the latest set of changes, and properly reflects Production. However, oftentimes there are multiple sources of changes for any given client instance, so it may be possible for changes to be made to any instance that do not originate from within this repository. In that situation, the external code should be committed to the branch and clearly indicated that the source of the changes is external. Instances should be checked often to ensure that the repository is up to date.