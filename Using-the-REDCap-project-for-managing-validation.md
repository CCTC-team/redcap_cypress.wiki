
Test scripts reside within the git repository for the project. Guidance for using git is not within the scope of this wiki - there is endless information online - this is a good starting point https://git-scm.com/. However, at the very least you should understand that code files (test scripts in this case) are held within 'branches'. 

### The test script

Test scripts reside within the git repository for the project. Guidance for using git is not within the scope of this wiki - there is endless information online - this is a good starting point https://git-scm.com/. However, at the very least you should understand that code files (test scripts in this case) are held within 'branches'. 

![git branch diagram example](https://tilburgsciencehub.com/topics/automation/version-control/advanced-git/images/feature-branching.png)

```mermaid
    %%{init: { 'logLevel': 'debug', 'theme': 'default' , 'themeVariables': {
              'tagLabelColor': 'black',
              'tagLabelBackground': 'lavender',              
              'tagLabelFontSize': '14px'
       } } }%%
    gitGraph
        commit id: "59accbf9" tag: "v11"
        commit id: "3e7d8431" tag: "v12"
        branch "v13 user A"
        branch "v13 user B"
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