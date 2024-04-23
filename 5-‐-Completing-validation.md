## Reporting the outcome

User M is then responsible for producing the appropriate documentation. This is automated - check the /CCTC-team/gh-val repository for details of how to do this. The automated process will make the following checks and report accordingly:

- check urls in the project cards point to the 'redcap_val' branch
- make sure that the 'redcap_val' branch is up-to-date
- check that all the checkboxes within the project cards are ticked as complete
- make a check that the person undertaking reviews is not the same as the person who is the assignee
    
If the automated checks are not used, User M should undertake them manually.

The final report will include all relevant information about the validation process undertaken and should be retained as evidence for future audit and inspection.

## Managing git

The git repository should now contain all the test scripts in a passing state. Any branches used for revising the scripts should have been merged into 'redcap_val' already. The development branches can be retained or removed as desired. 

The 'redcap_val' branch should be tagged with the new version - in this example, it should be tagged as v13. 
User M is then responsible for creating an *annotated* tag of the version rather than a lightweight tag. See [git tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging). The given tag should follow the appropriate naming convention e.g. v13 in this example. The actual tag used may differ i.e. it should mimic the version of the REDCap being validated. For the purposes of REDCap validation, tags should be in the format redcap_v*.*.* as these are protected in the repository. An appropriate message should be included. The tag provides a permanent pointer to the state of the feature test scripts at the time when the validation was completed. 
