## Overview

This example will demonstrate the process of taking the latest validated version (v12) to the target version v13. It includes updating the test scripts and managing the project board and shows how new features are added and existing features are revised in git. It does not contain detailed information about how to use git. Refer to the References section for further information.

### git branching strategy

***

There are different ways of working with a git repository. For the purposes of validation, the strategy being employed can be represented graphically;

```mermaid
    %%{init: { 'logLevel': 'debug', 'theme': 'dark', 
    'gitGraph': { 'parallelCommits': false, 'mainBranchOrder': 1 },
    'themeVariables': {
              'tagLabelColor': 'black',
              'tagLabelBackground': 'white',              
              'tagLabelFontSize': '14px',
              'tagLabelBorder': 'darkgrey'
       } } }%%
    gitGraph TB:
        commit id: "59accbf9" tag: "v11"
        commit id: "3e7d8431" tag: "v12"
        branch "v13 user A" order: 0
        branch "v13 user B" order: 2
        commit id:"new feature A"
        commit id:"fix feature B"
        checkout main
        
        checkout "v13 user A"
        commit id:"new feature X"
        commit id:"fix feature Y"
        commit id:"another new feature Z"
        checkout main
        merge "v13 user A" id:"user A merge"
        
        checkout main
        merge "v13 user B" id:"user B merge"
        commit id: "5120277e" tag: "v13"
```

Read the git graph from top to bottom. Every dot represents a commit and every commit has a unique id associated with it - in the above, only the ids for the main branch are shown e.g. 5120277e for v13. In reality, there may be more commits than are shown. The ones given represent the completion of the relevant piece of work.

The git tags are shown for the main version commits i.e. v11, v12 and v13. Tags are used to 'tag' a commit with further extra information. In this case, the tag represents a final, validated version of REDCap.

The 'main' branch in pink is exactly as the name suggests - i.e. the main, most important branch, and for our purposes represents the latest validated version of REDCap. The light grey and green branches ('v13 user A' and 'v13 user B' respectively) are branches that are used for developing the features.

## The process

The following explains the process for managing the test script updates and the board. 

#### Actors 

In this example, there are 4 actors;

- User A - a feature writer - will work on features X, Y and Z
- User B - another feature writer - will work on features A and B
- User R - a reviewer
- User M - the validation manager

Users can be both feature writers and reviewers. However reviewers cannot review their own features. The validation manager can also be a feature writer and can perform the required validation manager steps. However they cannot review any features that they may have written.

#### Current state

The git graph shows the following state;

1. v11 has been worked on in the past and has been validated
1. v12 is the current live version - this has also been validated
1. v13 is the target new version

### Undertaking the process

In order to update REDCap to a new version from the current validated version (v12) to the target version (v13), the process is as follows;

1. User M updates the board to set the project cards to an initial state for the new version. This will run via a script and will:
    - reopen every project card (issue) 
    - move every card to the `To do` bucket
    - add a v13 label to every card
    - clear all previously completed review checkboxes
1. features that have been removed will be deleted from the board
1. unchanged features will be moved to the `Pre review` bucket
1. changed or new features will be picked up by the respective user - either on a card by card basis, at which point they will add themselves as an assignee, or centrally where cards will be apportioned in advance and cards given the appropriate assignee
1. user A creates a branch from the main branch called 'v13 user A' (note that branch names can be anything but must follow a convention). Creating a branch from the last main version will include all the feature scripts from the previously completed v12 testing
1. at the same time, user B creates a branch called 'v13 user B' in the same way User A did. As many branches as needed can be created
1. users will act depending on the review status of the card;
    1. _where an existing feature has been changed_, each user will;
        - review the labels for the card ensuring they are correct and include the latest version label
        - review the pre and post review checkboxes to ensure they are reset to blank
        - update the board, moving their assigned card to the `Scripting in progress` bucket
        - make any necessary updates to the test script
        - once changes are complete and the developer is satisfied that they have fulfilled the feature requirements with a passing test, they will move the card to the `Pre review` bucket
    1. _where a new feature has been identified_, each user will;
        - create a new card from the appropriate issue template
        - create a new test script in the appropriate location using the template from above
        - add the necessary labels i.e. a version label and include themselves as assignee
        - create the appropriate test script in the appropriate location
        - update the project card details by including the url to the new feature using `Feature link:` (note: at this point, the url will include the users branch and not main. The initial empty feature may need to be checked in to acquire the url although it is easy to work it out without doing this) and provide a `Brief description`
        - new cards should automatically be placed in the `To do` bucket
        - once work on the new feature begins, move the card to the `Scripting in progress` bucket
        - once changes are complete and the developer is satisfied they have fulfilled the feature requirements, they will move the card to the `Pre review` bucket
1. User R will review scripts in the `Pre review` bucket. In order for a reviewer to gain access to scripts, the feature writer will need to commit and push their changes to the appropriate branch. The reviewer should make their own decisions on the level of review they perform. Test scripts need to addressed on a case-by-case basis. A feature review will result in a happy or failed path;
    - _happy path_ - if User R is satisfied (based on the criteria defined in the Pre review part of the card), User R will 
        - update the Pre review checkboxes and run the test script 
        - assuming the script passes, the card is moved to the `Tests pass` bucket 
        - if the script fails, the feature moves to the failed path
        - in the event of an exception i.e. the test doesn't fully pass or there is some dissatisfaction with the script, the feature can still be processed on the happy path if the reviewer deems that appropriate. **Any exceptions must be documented on the project card**
    - _failed path_ - if User R is dissatisfied with the test script or finds that it doesn't pass and decides it needs further work, User R will
        - include details about the failure by creating a comment on the project card. Any assignee will automatically receive a notification. Specific users can also be notified using @ e.g. `@rmh54`. See the References page and github docs for information on writing in github, including the use of slash commands. **Important! Communication about features should be undertaken solely within github. Do not use emails or Teams unless a copy of the content is added to the board. The best solution is to keep all communications within github and with the appropriate feature card**
        - move the card back to the `Scripting in progress` bucket
        - the assigned user should then respond appropriately. The discussion and changes to code continue until the user and reviewer are satisfied, at which point the card is moved to the `Pre review` bucket and User R follows the usual review process, but this time the card will follow the happy path
        - good management practices of test scripts should be followed. For example, it would be good practice to commit changes regularly. Any local, working changes can only be seen by others once the changes are committed and pushed.
1. To progress validation, project cards should be moved to the `Post review` bucket. This can be performed by anyone involved in the validation project
1. User M, the validation manager, will review all cards in the `Post review` bucket. They will make a final review of the content of the feature. For each card they will;
    - respond to the post review checkboxes accordingly and check any further details. In the event of an exception being recorded, they will satisfy themselves that is acceptable and that it has been sufficiently well documented
    - check the project card labels are correct
    - review any discussions and comments to ensure they are adequately resolved
    - review the feature script
    
    At this point, it is expected that each project card is complete and correct, and that the test script is passing.    

    _In the event of a 'failure' in the above process_, User M will;
    - raise a comment on the project card with the relevant information
    - move the project card back across the board to the appropriate bucket - if a test script is failing it is moved to `Scripting in progress`. If there is another issue with the card that does not require a change to the test script, it is moved to `Pre review`
    - the assigned user should then address the comments and the card restarts its progress across the board
1. Once cards have successfully passed post review, they can be moved into the `Reviewed and complete` bucket. User M will
    - Liaise with the feature writer to ensure the branch on which the feature has been developed is checked in
    - Merge the feature branch into the main branch
    - Close the issue. The issue will then remain closed until the next version of REDCap is being validated, at which point it will be reopened as described in this process
     
User M is responsible for ensuring that all code changes are committed and merged to the main branch. 

Once all feature writers have completed their tasks, all removed features have had their cards deleted and all unchanged features have their cards moved back to the `Reviewed and complete` bucket, the validation is considered complete.

### Sequence diagram of process

```mermaid
sequenceDiagram    
          
    actor uM as User M        
    Note over uM: initiate new target v13

    create participant aS as Automated script
    uM-->>+aS: invoke set up script
    aS-->>+uM: set up complete
    deactivate aS
    
    create participant bin as Remove
    uM-->>+bin: delete redundant features and cards

    create participant com as Reviewed and complete    
    uM-->>+com: move unchanged feature cards
    Note over com: project bucket
        
    create actor uA as user A    
        
    uM-->>+uA: notify user A work can begin
    deactivate uM

    uA-->>+com: move unchanged feature cards
    
    create participant g as git
    uA-->>+g: create new branch v13_A    
    create participant sip as Scripting in Progress
    Note over sip: project bucket
    
    uA-->>+sip: pick feature to work on, check card, move card
    create participant f as Feature  
    activate f

    rect rgba(148, 219, 240, .5)
        alt is new feature
            rect rgba(240, 220, 148, .5)
                loop create card, create feature until satisfied
                    uA->>+f: card added, feature complete
                end
            end
        else is changed feature
            rect rgba(240, 220, 148, .5)
                loop edit feature until satisfied
                    uA->>+f: feature complete
                end
            end
        end    
    end

    create participant pr as Pre review
    Note over pr: project bucket
    uA-->>+pr: move card
    deactivate uA

    create actor uB as user B
    uM-->>+uB: notify user B work can begin    
    uB-->>+com: move unchanged feature cards
    activate uB
    
    uB-->>+g: create new branch v13_B    
    uB-->>+sip: pick feature to work on, check card, move card
    
    rect rgba(148, 219, 240, .5)        
        alt is new feature
            rect rgba(240, 220, 148, .5)
                loop create card, create feature until satisfied
                    uB->>+f: card added, feature complete
                end
            end
        else is changed feature
            rect rgba(240, 220, 148, .5)
                loop edit feature until satisfied
                    uB->>+f: feature complete
                end
            end
        end        
    end
    
    uB-->>+pr: move card
    deactivate uB
    
    create actor uR as user R
    
    pr-->>+uR: undertake pre review

    create participant tp as Tests pass
    Note over tp: project bucket
    
    rect rgba(148, 219, 240, .5)
        alt pre review success - happy path    
            uR->>+tp: move card, feature complete        
        else pre review failed - failed path    
            uR->>+sip: move card, feature failed, repeat process        
        end
    end

    deactivate uR

    create participant postr as Post review
    tp-->>+postr: move card, tests pass
    Note over postr: project bucket   

    activate uM
    uM-->>postr: review feature and card for post review
    
    rect rgba(148, 219, 240, .5)
        alt post review success                    
            postr->>+com: move card, SUCCESS    
            com-->>uM: when all features complete, finish validation steps
        else post review failed    
            rect rgba(148, 219, 240, .5)
                alt test script failed
                    postr->>+sip: script failed, repeat process
                else other issue
                    postr->>+pr: move card, card issue, repeat process        
                end
            end
        end
    end 

    uM-->>+uA: confirm completion of features 
    uM-->>+uB: confirm completion of features 

    Note over uA: ensure committed and pushed branch
    Note over uB: ensure committed and pushed branch

    uM-->>g: merge user A and user B branches into main        
    uM-->>+aS: invoke checking and reporting script
    deactivate uM

    aS-->>uM: checking and reporting complete
    deactivate aS
    
    uM-->>g: tag new version v13

    Note over uM: safely store report - DONE   
        
```