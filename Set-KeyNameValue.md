	
NAME
	
    Set-CumulusKeyNameValue	
    	
SYNOPSIS
	
    	
SYNTAX
	
    Set-CumulusKeyNameValue [-Key] <String> [-NewKey <String>] [-Name] <String> [-NewName <String>] [-Value] <String> [-NewValue <String>] 	
    [-CreateIfNotExist] [-svc <Hashtable>] [-As <String>] [<CommonParameters>]	
    	
    	
DESCRIPTION
	
    	
	
PARAMETERS
	
    -Key <String>	
        	
        Required?                    true	
        Position?                    1	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -NewKey <String>	
        	
        Required?                    false	
        Position?                    named	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -Name <String>	
        	
        Required?                    true	
        Position?                    2	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -NewName <String>	
        	
        Required?                    false	
        Position?                    named	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -Value <String>	
        	
        Required?                    true	
        Position?                    3	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -NewValue <String>	
        	
        Required?                    false	
        Position?                    named	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -CreateIfNotExist [<SwitchParameter>]	
        	
        Required?                    false	
        Position?                    named	
        Default value                False	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -svc <Hashtable>	
        	
        Required?                    false	
        Position?                    named	
        Default value                (Get-Variable -Name $MyInvocation.MyCommand.Module.PrivateData.MODULEVAR -ValueOnly).Services	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -As <String>	
        	
        Required?                    false	
        Position?                    named	
        Default value                default	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    <CommonParameters>	
        This cmdlet supports the common parameters: Verbose, Debug,	
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,	
        OutBuffer and OutVariable. For more information, see 	
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 	
    	
INPUTS
	
    	
OUTPUTS
	
    default | json | json-pretty | xml | xml-pretty | PSCredential | Clear	
        	
    	
    	
    	
NOTES
	
    	
    	
        See module manifest for dependencies and further requirements.	
    	
EXAMPLE1
	
    	
    C:\PS>Create a new K/N/V entry if it not exists.	
    	
    	
    Set-CumulusKeyNameValue myKey myName myValue -CreateIfNotExist	
    	
    Id         : 3131	
    Key        : myKey	
    Name       : myName	
    Value      : myValue	
    CreatedBy  : SERVER1\Administrator	
    Created    : 11/13/2014 11:08:46 PM +00:00	
    ModifiedBy : SERVER1\Administrator	
    Modified   : 11/13/2014 11:08:46 PM +00:00	
    RowVersion : {0, 0, 0, 0...}	
    	
    	
    	
    	
    	
EXAMPLE2
	
    	
    C:\PS>Update an existing K/N/V with new key and new value.	
    	
    	
    Set-CumulusKeyNameValue myKey -NewKey myNewKey myName myValue -NewValue myNewValue	
    	
    Id         : 3131	
    Key        : myNewKey	
    Name       : myName	
    Value      : myNewValue	
    CreatedBy  : SERVER1\Administrator	
    Created    : 11/13/2014 11:08:46 PM +00:00	
    ModifiedBy : SERVER1\Administrator	
    Modified   : 11/13/2014 11:08:46 PM +00:00	
    RowVersion : {0, 0, 0, 0...}	
    	
    	
    	
    	
    	
EXAMPLE3
	
    	
    C:\PS>Update an existing K/N/V with new key and new value. Return format is json with pretty-print.	
    	
    	
    Set-CumulusKeyNameValue myNewKey -NewKey myNewKey2 myName myNewValue -NewValue myNewValue2 -as json-pretty	
    {
	
      "Id":  3131,	
      "Key":  "myNewKey2",	
      "Name":  "myName",	
      "Value":  "myNewValue2",	
      "CreatedBy":  "SERVER1\\Administrator",	
      "Created":  "\/Date(1415920126010)\/",	
      "ModifiedBy":  "SERVER1\\Administrator",	
      "Modified":  "\/Date(1415920126010)\/",	
      "RowVersion":  [	
        0,
	
        0,
	
        0,
	
        0,
	
        0,
	
        2,
	
        152,
	
        17
	
        ]
	
    }
	
    	
    	
    	
    	
    	
    	
RELATED LINKS
	
    Online Version: http://dfch.biz/PS/Cumulus/Utilities/Set-KeyNameValue/ 	
	
	
	
	
