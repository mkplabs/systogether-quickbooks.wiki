Obj is an Apex Wrapper

# Constructors
The following are constructors for EmailFileAttachment.
* ST4QB.Obj( sObject sfRecord )

Creates a new instance of the Obj class setting the sfRecord to the supplied sObject.


* ST4QB.Obj( String qbObject, Map<String,Object> qbRecord )

Creates a new instance of the Obj class setting the qbObject to the supplied String and the qbRecord to the supplied Map.

# Properties

Obj Properties can only be accessed via the **get** and **set** methods
* String qbObject
* Map<String,Object> qbRecord
* List<Map<String,Object>> mappings
* sObject sfRecord

# Methods
* [get(String attribute)](#get) 
* [set(String attribute, Object value)](#set) 
* [set(Map<String,Object> attributes)](#set) 
* [fromSObject()](#fromSObject) 
* [toSObject()](toSObject)
* [retrieve()](retrieve)
* [save()](save)
* [save(Boolean sparse)](save)

### get
````
\\Get the current value of the qbObject property
String qbObject = obj.get('qbObject');

\\Get the current value of the mappings property
List<Map<String,Object>> mappings = obj.get('mappings');

\\Get the current value of the qbRecord property
Map<String,Object> qbRecord = obj.get('qbRecord');

\\Get the current value of the sfRecord property
sObject sfRecord = obj.get('sfRecord');

\\Get the current value of one of the qbObject property attributes
String quickbooksId = obj.get('Id');
````

### set
````
\\Set the current value of the qbObject property
obj.set('qbObject','Invoice');

\\Set the current value of the qbRecord property
obj.set('qbRecord',new Map<String,Object>);

\\Set the current value of the mappings property
obj.set('mappings',new List<Map<String,Object>>);

\\Set the current value of the sfRecord property
obj.set('sfRecord',new Account());

\\Set the current value of one of the qbObject property attributes
obj.set('Id','1');

\\Set multiple attributes on the qbObject property 
obj.set(new Map<String,Object>{'Id'=>'1','Name'=>'Customer'});
````

### fromSObject
````
\\Populate qbRecord based on an sObject
Account acc = new Account(Name='Test',Quickbooks_Id__c='1');
obj.set('sfRecord',acc);
obj.fromSObject();
system.assert( obj.get('Id') == acc.Quickbooks_Id__c );
````


Sets the current Obj's mappings if null, sets the qbRecord, and then returns the Obj
