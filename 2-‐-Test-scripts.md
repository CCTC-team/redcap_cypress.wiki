### Test (feature) scripts

***

Test scripts reside within the git repository for the project. Guidance for using git is not within the scope of this wiki - there is endless information online - this is a good starting point https://git-scm.com/. However, at the very least you should understand that code files (test scripts in this case) are held within 'branches'. 

A repo can have an unlimited number of branches. Each branch contains a set of code files (feature test scripts in our case). **Branching allows multiple users to work on separate parts of the overall validation process without interfering with one anothers' work**. When each have completed their revisions they are merged back together into the most important branch - this is called 'main'.

There is more on how the branches are managed in later pages of this wiki.

Tests are written using a [Gherkin](https://cucumber.io/docs/gherkin/reference/) syntax and using the [cucumber-js](https://cucumber.io/docs/installation/javascript/) framework. Details of how to work with cucumber and Gherkin are outside the scope of this wiki.

### Anatomy of a test script

***

It is important that test scripts follow a formal convention. For our purposes, primarily to simplify the documentation and help automate its creation, user specs and functional specs are included together in their respective feature file. The feature file (test script) should look something like the below:

```
Feature: Data Import - Data Collection and Storage

    As a REDCap end user, I want to see that:
    The below user requirements are met
    #---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
    # User Interface  
    # 16.1 The system shall support the ability to download two versions of a data import template formatted as a CSV file, one to accommodate records in rows and one to accommodate records in columns. 
    # 16.2 The system shall allow data to be uploaded with the csv template to create and modify records. 
    # 16.3 The system shall highlight data modifications for user confirmation. 
    # 16.4 The system shall import only valid formats for text fields with validation. 
    # 16.5 The system shall import only valid choice codes for radio buttons, dropdowns, and checkboxes. 
    # 16.6 The system shall ignore survey identifier and timestamp fields on all data import spreadsheets and allow all other data to be imported. 
    # 16.7 The system shall require the event name in the csv file when importing data to a longitudinal study. 
    # 16.8 The system shall require the repeating instrument and instance number in the csv file when importing data to a repeating event project. 
    # 16.9 The system shall not allow data to be changed on locked data entry forms. 
    # 16.10 The system shall not allow a new record to be imported if user does not have Create Records access. 
    # 16.11 The system shall allow data to be changed only by a user who has “edit” access to the data entry form. 
    # 16.12 The system shall provide the option to allow blank values to overwrite existing saved values. 
    # 16.13 The system shall provide the ability to assign data instruments to a data access group with the Data Import Tool. 
    #---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

    Scenario: Project Setup 1 - Create Project 16_DataImport_v1115
        Given I am an "admin" user who logs into REDCap
        And I create a project named "16_DataImport_v1115" with project purpose Practice / Just for fun via CDISC XML import from fixture location "cdisc_files/core/07_DesignForms_v1115.xml"
        When I click on the link labeled "User Rights"
        And I enter "test_user" into the field identified by "[id=new_username]"
        And I click on the button labeled "Add with custom rights"
        And I check the checkbox identified by "[name=design]"
        And I check the checkbox identified by "[name=data_import_tool]"
        And I select the User Right named "Lock/Unlock Records" and choose "Locking / Unlocking"
        And I check the checkbox identified by "[name=lock_record_multiform]"
        And I click on the button labeled "Add user" in the dialog box
    
    ...
```

This uses the following template:

```
Feature: ...

    As a REDCap end user, I want to see that:
    The below user requirements are met
    #----------------------------------------
    # USER SPEC INFO HERE - note, must include leading #
    # USER SPEC INFO HERE 
    #----------------------------------------

    Scenario: 
        Given ...
        When ...
        Then ...
        ...
```

In order for automated documentation to work, the above format must be followed. For reporting purposes, the script will split the user spec from the functional spec.

Note that the number of dashes (-) after the hash (#) that delimits the user spec can be any number as long as there's at least 3. The dashes should be immediately followed by a line break.