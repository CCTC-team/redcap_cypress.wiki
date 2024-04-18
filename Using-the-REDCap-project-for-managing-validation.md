
Test scripts reside within the git repository for the project. Guidance for using git is not within the scope of this wiki - there is endless information online - this is a good starting point https://git-scm.com/. However, at the very least you should understand that code files (test scripts in this case) are held within 'branches'. 

### The test script

Test scripts reside within the git repository for the project. Guidance for using git is not within the scope of this wiki - there is endless information online - this is a good starting point https://git-scm.com/. However, at the very least you should understand that code files (test scripts in this case) are held within 'branches'. 

![git branch diagram example](https://tilburgsciencehub.com/topics/automation/version-control/advanced-git/images/feature-branching.png)

```mermaid
graph TD;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
```

```mermaid
gitGraph
   commit
   commit
   branch develop
   commit
   commit
   commit
```
