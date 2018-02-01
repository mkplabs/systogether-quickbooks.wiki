Obj is an Apex Wrapper

#Constructors

``
ST4QB.Obj( sObject sfRecord )
``

``
ST4QB.Obj( String qbObject, Map<String,Object> qbRecord )
``

#Methods

``
get( String attribute )
``

``
set ( String attribute, Object value )
``

``
set ( Map<String,Object> attributes )
``

``
fromsObject()
``

Sets the current Obj's mappings if null, sets the qbRecord, and then returns the Obj
