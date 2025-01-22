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

## PowerShell cmdlet Methods
* A "method" is a set of instructions that specify an action you can perform on the object returned by the cmdlet
* kill method for a process object returned by get-process cmdlet, terminates a process
* A "MEthod" is a set of instructions that specify an action you can perform on the object returned by the cmdlet
* kill method for a process object returned by Get-Process cmdlet, terminates a process.
* $notepad = Get-Process notepad
* A method bleongs to an object.  Not necessarily returned by a cmdlet
* cmdlets return a list of objects.

## Powershell Where-Object
* PowerShell includes the $PSItem variable and its alias, $_, as automatic variables in script blocks that process the current object, such as in the pipeline
* The $_ automatic variable represents each object that's passed to the Where-Object cmdlet.  The first command uses the script block format, the second command uses the comparison statement format.
