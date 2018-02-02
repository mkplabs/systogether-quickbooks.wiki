#Post Install Instructions

1. Create a new field on the PricebookEntry Object as follows:
````
Field Type: Text
Length: 255
Field Label: Quickbooks Id
Field Name: Quickbooks_Id__c
Unique: Checked, Case Sensitive
External ID: Checked
````

2. Authenticate with Quickbooks as follows:
a. Click Setup | Security | Named Credentials
b. Edit the SysTogether (Quickbooks) named Credential
c. Ensure the "Start Authentication Flow on Save" checkbox is checked and click Save
d. You will be prompted to login to Quickbooks
e. After logging in, SysTogether is now able to access Quickbooks on your behalf.

