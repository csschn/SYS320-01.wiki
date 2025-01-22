## Powershell cmdlet Properties
* Properties are members of the class that contain data.  Different types of objects have different properties.
* To get the properties of an object, use the Get-Member cmdlet
* The object Process returned from Get-Process cmdlet has a property called ProcessName which is a String type property
* Do not expect the default view of a cmdlet to include every property
* Get-Process displays only 7 properties (and extended properties)
* To get all the properties you can use, use "Select *"

## PowerShell Extended Properties
* ScriptProperty: A property defined by script language whose value is the output of a script
* AliasProperty: Defines a new name for an existing property
* NoteProperty: Defines a property that has a static value
