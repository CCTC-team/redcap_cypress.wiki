The content of this wiki assumes a working knowledge of git and github. 

Clarification of terms used within the wiki are given below.


***


_feature_ 

a feature is a subdivision within a larger software package that performs a certain function 

_board or project board_

in this document, 'the board' refers to the project board (CCTC-team/Projects/REDCap) within this github project.

_card or project card_

the card or project card is an item within the board. The item has a one-to-one relationship with the feature it describes. Every feature has one, and only one, project card containing related information about that feature

_bucket_

the board contains buckets representing the current status of a card. As features are worked on and developed, the card representing that feature progresses across the board to the appropriate bucket. For example, every card starts in the 'To do' bucket, and once developed, tested and approved, the card eventually resides in the 'Reviewed and complete' bucket

_user spec_

each feature has related user spec(s). The user spec outlines what the user requires the feature to perform from the user perspective

_functional spec_

each feature has related functional spec(s). The functional spec provides specific, demonstable steps that the feature should perform and provides sufficient detail for an actor (either human or machine) to follow these steps and assess the given output. The functional spec follows a Behaviour testing approach. A scenario provides a initial state, and series of steps to follow, and finally an expected outcome. A simple example is given below;

**Given** I am an admin user logged into REDCap

**When** I delete user "User A"

**Then** I should see a success message "User A has been deleted" and the user should be removed from the user list

_test script_ 

a document, usually a plain text file, that outlines a series of steps to follow that should result in the given outcome. A test script can target a feature as a whole, or can target further subfunctions of the whole feature. A test script may contain one or more scenarios that outline the behaviour of a feature. A feature may compromise of one or more test scripts. For this project, a test script contains both the user spec and functional spec within one script file

_markdown_

a lightweight markup language that creates formatted text using just plain text files

_repository or repo_

a repository (or more accurately, a git repository) is a store for code. It contains one or more files. Files can be code files or other, plain text files, such as markdown like this one. 

_issue_

an issue is an object that allows users to record information related to a code base. For our purposes, an issue represents a single feature. Issues are raised on a specific repository, and from there, can be assigned as a card on the project board