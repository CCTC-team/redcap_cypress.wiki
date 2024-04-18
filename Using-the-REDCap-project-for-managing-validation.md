
Test scripts reside within the git repository for the project. Guidance for using git is not within the scope of this wiki - there is endless information online - this is a good starting point https://git-scm.com/. However, at the very least you should understand that code files (test scripts in this case) are held within 'branches'. 

### The test script

Test scripts reside within the git repository for the project. Guidance for using git is not within the scope of this wiki - there is endless information online - this is a good starting point https://git-scm.com/. However, at the very least you should understand that code files (test scripts in this case) are held within 'branches'. 


```mermaid
    %%{init: { 'logLevel': 'debug', 'theme': 'dark', 
    'gitGraph': { 'parallelCommits': false, 'mainBranchOrder': 1 },
    'themeVariables': {
              'tagLabelColor': 'white',
              'tagLabelBackground': 'transparent',              
              'tagLabelFontSize': '14px',
              'tagLabelBorder': 'white'
       } } }%%
    gitGraph LR:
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