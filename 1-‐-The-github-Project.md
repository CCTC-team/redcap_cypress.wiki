### Project board

***

The REDCap project board (CCTC-team/projects/REDCap) manages everything related to the development of feature tests. It contains the following buckets:

| name  | description   |
|---|---|
| To do  | This item hasn't started  |
| Scripting in progress  | The test script is actively being developed  |
| Pre review  | The test script is being reviewed prior to being executed  |
| Tests pass  | The test script is written and the test(s) pass(es), or the test(s) partly pass(es) and there are details of why an exception should be permitted  |
| Post review  | The test script is under review by someone other than the test author. The checklist items must be reviewed before moving to finalisation  |
| Reviewed and complete  | The test script has been reviewed and all check list items are complete. Any exceptions are clearly documented  |

As features progress they transition across the board. In the above table, they transition downwards from an initial 'To do' state to the final 'Reviewed and complete' state.

Features are represented by project cards. A card will reside in only one bucket at any one time. The bucket represents the current state of the feature represented by the card.

### Project card

***

Each card represents a feature. A card is created as an Issue within its appropriate repository. For REDCap, this is the same repository as this wiki i.e. CCTC-team/redcap_cypress.

A card contains the following parts:

- a title - this is the name of the feature
- free text content - in markdown and contains information about the feature. In particular, the feature link should reference the related feature file within the repo. Pre and post review check boxes should only be completed when the card is in the related bucket e.g.

```
Feature link: https://github.com/CCTC-team/redcap_cypress/blob/main/cypress/features/core/data/import.feature

Brief description: The importing feature is used for x y and z

Pre review:
 [ ] The script targets the correct feature sufficiently
 [ ] The user requirements are met

Post review:
 [ ] The script targets the correct feature sufficiently
 [ ] The script matches the source manual script
 [ ] The script appropriately tests the feature
```

- labels - these are used to tag a card, e.g. as a 'core feature', or with a specific REDCap version
- assignee - the responsible individual managing the feature
- comments - any number of comments can be added to a card. This should be used as the primary mechanism for discussing features, raising problems with implementation etc. Github includes built in mechanisms for targeting comments to other issues, users, specific chunks of code via permalinks etc. Refer to the References section or github docs for further information
- timeline items - these are automatically added by github to keep a history of revisions

Creating Project Cards:

  Project or Issue cards are created from 'Issues' tab inside redcap_cypress repository.
1. Create a new issue by clicking on the button 'New issue', select the issue template 'REDCap Feature'
2. Add a title and enter brief description. Do not change any headings in the description. 
3. Assign to Projects - select 'REDCap Validation'
4. Assign labels accordingly:

     - Core feature
     - Non-core feature
     - Gherkin
     - Automated
     - Manual

Moving Issue Cards across Github Dashboard:

1. The validation manager will create issue cards for all features with Brief description, link to empty User spec and empty feature file, in 'To do' list.
2. Developer will move this issue card from 'To do' bucket to 'Scripting in progress' bucket. Add User spec in redcap_cypress/user_requirement_specification. Add feature file in redcap_cypress/manual_scripts. Add the link to User spec and feature file in the issue card (of developer branch)
3. Once completed, tag reviewer and write a comment 'Completed' e.g. @mintoo: Completed.
4. Reviewer will be notified and can review the script. Reviewer moves the issue card from 'Scripting in progress' bucket to 'Pre review' bucket. The reviewer writes the comments in the issue card, tags the developer with comment 'Review Completed' .i.e. @Tan: Review Completed.
5. Developer moves the issue card from 'Pre review' bucket to 'Scripting in progress' bucket. Developer changes the code if needed and responds in the comments.
6. Repeat steps 3-5 until code review is completed successfully .i.e. Review is completed with no changes suggested from the reviewer.
7. Reviewer runs the code and once passed (or partly passed and there are details of why an exception is permitted), ticks the checkbox in the Pre review section of the issue card, puts a comment 'Pre Review Completed' and moves the issue card to 'Test pass' bucket.
8. Reviewer checks the script against the checklist in Post review section of the issue card and if satisfied, checks the checklist and moves it into the 'Review and complete' bucket. If not satisfied, tags the developer with comments giving reasons. Developer moves the issue card to 'Scripting in progress' bucket if required and the script follows the process of Pre-review, Test Pass and Post- Review until it finally moves to 'Review and complete' bucket. If no changes are needed, developer writes a comment giving appropriate reasons.
9. The validation manager merges the feature file and User spec to redval_val branch.

