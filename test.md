
```mermaid
sequenceDiagram    
    
    box manager
    actor uM as User M
    end
        
    Note over uM: initiate new target v13

    create participant aS as Set up script
    uM-->>+aS: invoke
    aS-->>+uM: set up complete
    
    create participant com as Reviewed and complete    
    uM-->>+com: move unchanged feature cards
    Note over com: project bucket
    
    create actor uA as user A    
    uM-->>+uA: notify user A work can begin
    uA-->>+com: move unchanged feature cards
    activate uA       
    create participant gA as git
    uA-->>+gA: create new branch v13_A    
    create participant sip as Scripting in Progress
    Note over sip: project bucket
    
    uA-->>+sip: pick feature to work on, check card, move card
    create participant f as Feature  

    alt is new feature
        loop create card, create feature until satisfied
            uA-->+f: card added, feature complete
        end
    else is changed feature
        loop edit feature until satisfied
            uA-->+f: feature complete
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
    
    uB-->>+gA: create new branch v13_B    
    uB-->>+sip: pick feature to work on, check card, move card
    
    alt is new feature
        loop create card, create feature until satisfied
            uB-->+f: card added, feature complete
        end
    else is changed feature
        loop edit feature until satisfied
            uB-->+f: feature complete
        end
    end
    
    uB-->>+pr: move card
    deactivate uB

    create actor uR as user R
    pr-->>+uR: undertake pre review

    uR-->>+com: move unchanged feature cards

    create participant tp as Tests pass
    
    alt pre review success - happy path
        loop create card, create feature until satisfied
            uR-->+tp: card added, feature complete
        end
    else is changed feature
        loop edit feature until satisfied
            uB-->+f: feature complete
        end
    end
    
```