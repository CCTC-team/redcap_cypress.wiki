## Overview

This example will demonstrate the process of taking the latest validated version (v12) to the target version v13. It includes updating the test scripts and managing the project board and shows how new features are added and existing features are revised in git. It does not contain detailed information about how to use git. Refer to the References section for further information.

### git branching strategy

***

There are different ways of working with a git repository. For the purposes of validation, the strategy being employed can be represented graphically as below;

```mermaid
sequenceDiagram    
    
    actor uM as User M        
    Note over uM: initiate new target v13

    create participant aS as Automated script
    uM-->>+aS: invoke set up script
    aS-->>uM: set up complete
    deactivate aS
    
    create participant com as Reviewed and complete    
    uM-->>+com: move unchanged feature cards
    Note over com: project bucket
    
    
    create actor uA as user A    
    
    uM-->>+uA: notify user A work can begin
    uA-->>+com: move unchanged feature cards
    
    create participant g as git
    uA-->>+g: create new branch v13_A    
    create participant sip as Scripting in Progress
    Note over sip: project bucket
    
    uA-->>+sip: pick feature to work on, check card, move card
    create participant f as Feature  

    rect rgba(148, 219, 240, .5)
        alt is new feature
            rect rgba(240, 220, 148, .5)
                loop create card, create feature until satisfied
                    uA-->+f: card added, feature complete
                end
            end
        else is changed feature
            rect rgba(240, 220, 148, .5)
                loop edit feature until satisfied
                    uA-->+f: feature complete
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
                    uB->+f: card added, feature complete
                end
            end
        else is changed feature
            rect rgba(240, 220, 148, .5)
                loop edit feature until satisfied
                    uB->+f: feature complete
                end
            end
        end        
    end
    
    uB-->>+pr: move card
    deactivate uB
    
    create actor uR as user R
    
    pr-->>+uR: undertake pre review

    create participant tp as Tests pass
    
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

    Note over uM: safely store report - DONE   
        
```