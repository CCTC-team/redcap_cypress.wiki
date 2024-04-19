```mermaid
sequenceDiagram    
    
    box manager
    actor uM as User M
    end
    
    Note over uM: initiate new target v13

    create participant aS as Set up script
    uM-->>+aS: invoke
    aS-->>+uM: set up complete
    
    create actor uA as user A
    uM-->>+uA: notify user A work can begin
    activate uA       
    create participant gA as git
    uA-->>+gA: create new branch v13_A    
    create participant sip as Scripting in Progress
    uA-->>+sip: check card, move card
    create participant f as Feature    
    loop create/edit features until satisfied
        uA-->+f: Feature complete
    end    
    create participant pr as Pre review
    uA-->>+pr: move card
    deactivate uA

    create actor uB as user B
    uM-->>+uB: notify user B work can begin    
    activate uB
    
    uB-->>+gA: create new branch v13_B    
    uB-->>+sip: check card, move card
    loop create/edit features until satisfied
        uB-->+f: Feature complete
    end    
    uB-->>+pr: move card
    deactivate uB

    create actor uR as user R
    ur-->>+pr: move card
    
```