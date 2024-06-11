## Overview

This example will demonstrate the process of taking the latest validated version v12 to the target version v13. It includes updating the test scripts and managing the project board and shows how new features are added and existing features are revised in git. It does not contain detailed information about how to use git. Refer to the References section for further information.

## The process

The following explains the process for managing the test script updates and the board. 

#### Actors 

In this example, there are 4 actors:

- User A - a feature writer - will work on features X, Y and Z
- User B - another feature writer - will work on features A and B
- User R - a reviewer
- User M - the validation manager

Users can be both feature writers and reviewers. However reviewers cannot review their own features. The validation manager can also be a feature writer and can perform the required validation manager steps. However they cannot review any features that they may have written.

#### Current state

The [git graph](https://github.com/CCTC-team/redcap_cypress/wiki/4.1-%E2%80%90-git-strategy#branching-strategy) shows the following state:

1. v11 has been worked on in the past and has been validated
1. v12 is the current live version - this has also been validated
1. v13 is the targeted new version

### Undertaking the process

In order to update REDCap from the current validated version (v12) to the new target version (v13), the process is as follows:

1. User M updates the board to set the project cards to an initial state for the new version. This will run via a script and will:
    - reopen every project card (issue) 
    - move every card to the `To do` bucket
    - add a v13 label to every card
    - clear all previously completed review checkboxes
1. features that have been removed will be deleted from the board
1. unchanged features will be moved to the `Pre review` bucket
1. changed or new features will be picked up by the respective user - either on a card by card basis, at which point they will add themselves as an assignee, or centrally where cards will be apportioned in advance and cards given the appropriate assignee
1. user A creates a branch from the 'redcap_val' branch called 'v13 user A' (note that branch names can be anything but must follow a convention). Creating a branch from the last 'redcap_val' version will include all the feature scripts from the previously completed v12 testing
1. at the same time, user B creates a branch called 'v13 user B' in the same way User A did. As many branches as needed can be created
1. users will act depending on the review status of the card:
    1. _where an existing feature has been changed_, each user will:
        - review the labels for the card ensuring they are correct and include the latest version label
        - review the pre and post review checkboxes to ensure they are reset to blank
        - update the board, moving their assigned card to the `Scripting in progress` bucket
        - make any necessary updates to the test script
        - update the project card details by updating the url under the 'Feature link:' section from the users branch to the redcap_val branch (note: when complete, the url must be for the 'redcap_val' branch)
        - once changes are complete and the developer is satisfied that they have fulfilled the feature requirements with a passing test, they will move the card to the `Pre review` bucket
    1. _where a new feature has been identified_, each user will:
        - create a new card from the appropriate issue template
        - create a new test script in the appropriate location using the template from above
        - add the necessary labels i.e. a version label and include themselves as assignee
        - update the project card details by including the url to the new feature using `Feature link:` (note: at this point, the url will include the users branch and not 'redcap_val'. The initial empty feature may need to be checked in to acquire the url although it is easy to work it out without doing this) and provide a `Brief description`
        - new cards should automatically be placed in the `To do` bucket
        - once work on the new feature begins, move the card to the `Scripting in progress` bucket
        - once changes are complete and the developer is satisfied they have fulfilled the feature requirements, they will move the card to the `Pre review` bucket
1. User R will review scripts in the `Pre review` bucket. In order for a reviewer to gain access to scripts, the feature writer will need to commit and push their changes to the appropriate branch. The reviewer should make their own decisions on the level of review they perform. Test scripts need to addressed on a case-by-case basis. A feature review will result in a happy or failed path:
    - _happy path_ - if User R is satisfied (based on the criteria defined in the Pre review part of the card), User R will: 
        - update the Pre review checkboxes and run the test script 
        - assuming the script passes, the card is moved to the `Tests pass` bucket. Details of how to run tests and to document their output is beyond the scope of this wiki. Please refer to the main [redcap_cypress](https://github.com/aldefouw/redcap_cypress/wiki) repository for details 
        - if the script fails, the feature moves to the failed path
        - in the event of an exception i.e. the test doesn't fully pass or there is some dissatisfaction with the script, the feature can still be processed on the happy path if the reviewer deems that appropriate. **Any exceptions must be documented on the project card**
    - _failed path_ - if User R is dissatisfied with the test script or finds that it doesn't pass and decides it needs further work, User R will:
        - include details about the failure by creating a comment on the project card. Any assignee will automatically receive a notification. Specific users can also be notified using @ e.g. `@rmh54`. See the References page and github docs for information on writing in github, including the use of slash commands. **Important! Communication about features should be undertaken solely within github. Do not use emails or Teams unless a copy of the content is added to the board. The best solution is to keep all communications within github and with the appropriate feature card**
        - move the card back to the `Scripting in progress` bucket
        - the assigned user should then respond appropriately. The discussion and changes to code continue until the user and reviewer are satisfied, at which point the card is moved to the `Pre review` bucket and User R follows the usual review process, but this time the card will follow the happy path
        - good management practices of test scripts should be followed. For example, it would be good practice to commit changes regularly. Any local, working changes can only be seen by others once the changes are committed and pushed.
1. To progress validation, project cards should be moved to the `Post review` bucket. This can be performed by anyone involved in the validation project
1. User M, the validation manager, will review all cards in the `Post review` bucket. They will make a final review of the content of the feature. For each card they will:
    - respond to the post review checkboxes accordingly and check any further details. In the event of an exception being recorded, they will satisfy themselves that is acceptable and that it has been sufficiently well documented
    - check the project card labels are correct
    - review any discussions and comments to ensure they are adequately resolved
    - review the feature script
    
    At this point, it is expected that each project card is complete and correct, and that the test script is passing.    

    _In the event of a 'failure' in the above process_, User M will:
    - raise a comment on the project card with the relevant information
    - move the project card back across the board to the appropriate bucket - if a test script is failing it is moved to `Scripting in progress`. If there is another issue with the card that does not require a change to the test script, it is moved to `Pre review`
    - the assigned user should then address the comments and the card restarts its progress across the board
1. Once cards have successfully passed post review, they can be moved into the `Reviewed and complete` bucket. User M will:
    - Liaise with the feature writer to ensure the branch on which the feature has been developed is checked in. If the branch is considered complete, User M will request the feature writer make a pull request to the 'redcap_val' branch if not already done. For best practices for working with git refer to [git best practices](https://github.com/CCTC-team/redcap_cypress/wiki/4.1-%E2%80%90-git-strategy#git-best-practices)
    - Review the pull request for the user's branch in order to merge the content into the 'redcap_val' branch
    - Close the issue. The issue will then remain closed until the next version of REDCap is being validated, at which point it will be reopened as described in this process
     
User M is responsible for ensuring that all code changes are committed and merged to the 'redcap_val' branch. 

Once all feature writers have completed their tasks and the revised feature cards are in the `Reviewed and complete` bucket, all removed features have had their cards deleted and all unchanged features have their cards moved back to the `Reviewed and complete` bucket, the validation is considered complete.

See the [sequence diagram](https://github.com/CCTC-team/redcap_cypress/wiki/4.2-%E2%80%90-Sequence-diagram-of-process) of the above process

### Syncing with source repository

As this repository is forked, any changes from the original repository can be synced with the content of this one. However, as we are using the 'redcap_val' branch which is local to this repository, any syncing will not affect the code or status of issues on our project board. 