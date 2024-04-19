### Project board

The REDCap project board (CCTC-team/projects/REDCap) manages everything related to the development of feature tests. It contains the following buckets;

| name  | description   |
|---|---|
| To do  | This item hasn't started  |
| Scripting in progress  | The test script is actively being developed  |
| Pre review  | The test script is being reviewed prior to being executed  |
| Test pass  | The test script is written and the test(s) pass(es), or the test(s) partly pass(es) and there are details of why an exception should be permitted  |
| Post review  | The test script is under review by someone other than the test author. The checklist items must be reviewed before moving to finalisation  |
| Reviewed and complete  | The test script has been reviewed and all check list items are complete. Any exceptions are clearly documented  |

As features progress, they transition across the board. In the above table, they transition downwards from an initial 'To do' state, to the final 'Reviewed and complete' state.

Features are represented by project cards. A card will reside in only one of the buckets at any one time; the bucket represents the current state of the feature represented by the card.

### Project card

Each card represents a feature. A card is created as an Issue within its appropriate repository.

A card contains the following parts;

- a title - this is the name of the feature
- free text content - in markdown and contains information about the feature. In particular, the feature link should reference the related feature file within the repo. Pre and post review check boxes should only be completed when the card is in the related bucket e.g.

```
Feature link: [https://github.com/CCTC-team/redcap_cypress/blob/main/cypress/features/core/data/import.feature](https://github.com/CCTC-team/redcap_cypress/blob/main/cypress/features/core/data/import.feature)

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
- comments - any number of comments can be added to a card. This should be used as the primary mechanism for discussing features, raising problems with implementation etc. Github includes built in mechanism for targeting comments to other issues, users, specific chunks of code via permalinks etc. Refer to the References section or github docs for further information
- timeline items - these are automatically added by github to keep a history of revisions

