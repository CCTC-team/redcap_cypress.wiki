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
    Note over uA: create new branch v13_A
    create participant sip as Scripting in Progress
    uA-->>+sip: sss
    Note over uA: get feature, move to 'Scripting in progress`, make edits
    

```