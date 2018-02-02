#Post Install Instructions

+ Create a new field on the PricebookEntry Object as follows:
````
Field Type: Text
Length: 255
Field Label: Quickbooks Id
Field Name: Quickbooks_Id__c
Unique: Checked, Case Sensitive
External ID: Checked
````

+ Authenticate with Quickbooks as follows:
  1. Click Setup | Security | Named Credentials
  2. Edit the SysTogether (Quickbooks) named Credential
  3. Ensure the "Start Authentication Flow on Save" checkbox is checked and click Save
  4. You will be prompted to login to Quickbooks
  5. After logging in, SysTogether is now able to access Quickbooks on your behalf.

