
NAME

    New-CumulusKeyNameValue
    
SYNOPSIS

    Creates a K/N/V entry in Cumulus.
    
SYNTAX

    New-CumulusKeyNameValue [-Key] <String> [-Name] <String> [-Value] <String> [-svc <Hashtable>] [-As <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
    
DESCRIPTION

    Creates a K/N/V entry in Cumulus.
    
    You must specify all three parameters 'Key', 'Name' and 'Value'. If the entry already exists no update of the existing entry is performed.
    

PARAMETERS

    -Key <String>
        Specifies the key to modify
        
        Required?                    true
        Position?                    1
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Name <String>
        Specifies the name to modify
        
        Required?                    true
        Position?                    2
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Value <String>
        Specifies the value to modify
        
        Required?                    true
        Position?                    3
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -svc <Hashtable>
        Service reference to Cumulus
        
        Required?                    false
        Position?                    named
        Default value                (Get-Variable -Name $MyInvocation.MyCommand.Module.PrivateData.MODULEVAR -ValueOnly).Services
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -As <String>
        Specifies the return format of the Cmdlet
        
        Required?                    false
        Position?                    named
        Default value                default
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -WhatIf [<SwitchParameter>]
        
        Required?                    false
        Position?                    named
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Confirm [<SwitchParameter>]
        
        Required?                    false
        Position?                    named
        Default value                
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

    
    C:\PS>New-KeyNameValue myKey myName myValue
    
    
    Id         : 3131
    Key        : myKey
    Name       : myName
    Value      : myValue
    CreatedBy  : SERVER1\Administrator
    Created    : 11/13/2014 11:08:46 PM +00:00
    ModifiedBy : SERVER1\Administrator
    Modified   : 11/13/2014 11:08:46 PM +00:00
    RowVersion : {0, 0, 0, 0...}
    
    Create a new K/N/V entry if it not already exists.
    
    
    
    
    
EXAMPLE2

    
    C:\PS>New-KeyNameValue -Key myKey -Name myName -Value myValue
    
    
    Id         : 3131
    Key        : myKey
    Name       : myName
    Value      : myValue
    CreatedBy  : SERVER1\Administrator
    Created    : 11/13/2014 11:08:46 PM +00:00
    ModifiedBy : SERVER1\Administrator
    Modified   : 11/13/2014 11:08:46 PM +00:00
    RowVersion : {0, 0, 0, 0...}
    
    Create a new K/N/V entry if it not already exists.
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/Cumulus/Utilities/New-KeyNameValue/
    Set-KeyNameValue: http://dfch.biz/biz/dfch/PS/Cumulus/Utilities/Set-KeyNameValue/ 




