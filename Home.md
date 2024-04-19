## Introduction

This wiki provides background information and overview of the processes to follow when using the project board REDCap for managing the validation and verification of REDCap.

## Preamble

In order to meet the regulatory requirements of Validation and Verification of a software product for use with regulated trials (e.g. CTIMPs), it is imperative that the process is transparent to audit and potential inspections. 

There should be evidence of decisions made and processes followed, and all information related to the project should be retained as evidence. Updates and changes should be attributable to an individual and timestamped. This evidence should include; 

- a history of the creation of testing scripts - e.g. a delta of different versions of code scripts or manual scripts with details of who made changes and when. The script changes are held in a git repository and therefore benefit from the many advantages associated with managing code via git
- a responsible assignee
- any discussions related to the development of scripts should be documented and attributable to an individual. It should be possible to associate comments about test scripts with the script itself. Comments are associated with a specific project card
- changes to meta data should also be tracked e.g. changes to the status of the feature (i.e. the bucket in which the card resides), or changes to a label should also be tracked via an audit timeline
- evidence of review and approval of test scripts

Once a version of the software has completed validation all evidence from the process should be retained for future inspection. This should be provided in the form of a written summary or report.

The following sections of this wiki provide details of how this can be achieved using github projects.
