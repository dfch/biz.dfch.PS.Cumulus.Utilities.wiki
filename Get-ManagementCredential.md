
NAME

    Get-CumulusManagementCredential
    
SYNOPSIS

    Retrieves one or more entities from the ManagementCredential entity set.
    
SYNTAX

    Get-CumulusManagementCredential [-Select <String[]>] [-First <Int32>] [-svc <Hashtable>] [-ListAvailable] [-As <String>] [-WhatIf] [-Confirm] 
    [<CommonParameters>]
    
    Get-CumulusManagementCredential [[-Id] <Int32>] [-Select <String[]>] [-First <Int32>] [-svc <Hashtable>] [-As <String>] [-WhatIf] [-Confirm] 
    [<CommonParameters>]
    
    Get-CumulusManagementCredential [[-Name] <String>] [-CreatedBy <String>] [-ModifiedBy <String>] [-Select <String[]>] [-ValueOnly] [-DefaultValue <Object>] 
    [-ConvertFromJson] [-First <Int32>] [-svc <Hashtable>] [-As <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
    
DESCRIPTION

    Retrieves one or more entities from the ManagementCredential entity set.
    
    You can retrieve one ore more entities from the entity set by specifying 
    Id, Name or other properties.
    

PARAMETERS

    -Id <Int32>
        Specifies the name of the entity
        
        Required?                    false
        Position?                    1
        Default value                0
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Name <String>
        
        Required?                    false
        Position?                    1
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -CreatedBy <String>
        Filter by creator
        
        Required?                    false
        Position?                    named
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ModifiedBy <String>
        Filter by modifier
        
        Required?                    false
        Position?                    named
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Select <String[]>
        Specify the attributes of the entity to return
        
        Required?                    false
        Position?                    named
        Default value                @()
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ValueOnly [<SwitchParameter>]
        Specifies to return only values without header information. 
        This parameter takes precendes over the 'Select' parameter.
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -DefaultValue <Object>
        This value is only returned if the regular search would have returned no results
        
        Required?                    false
        Position?                    named
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ConvertFromJson [<SwitchParameter>]
        Specifies to deserialize JSON payloads
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -First <Int32>
        Limits the output to the specified number of entries
        
        Required?                    false
        Position?                    named
        Default value                0
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -svc <Hashtable>
        Service reference to Cumulus
        
        Required?                    false
        Position?                    named
        Default value                (Get-Variable -Name $MyInvocation.MyCommand.Module.PrivateData.MODULEVAR -ValueOnly).Services
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ListAvailable [<SwitchParameter>]
        Indicates to return all file information
        
        Required?                    false
        Position?                    named
        Default value                False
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

    The Cmdlet can either return all available entities or filter entities on 
    specified conditions.
    See PARAMETERS section on possible inputs.
        
    
    
    
OUTPUTS

    default | json | json-pretty | xml | xml-pretty
    
    In addition output can be filtered on specified properties.
        
    
    
    
NOTES

    
    
        See module manifest for required software versions and dependencies.
    
EXAMPLE1

    
    C:\PS>Get-ManagementCredential -ListAvailble -Select Name
    
    
    Retrieves the name of all ManagementCredentials.
    
    
    
    
    
EXAMPLE2

    
    C:\PS>Get-ManagementCredential myvCenter -Select Description -ValueOnly -ConvertFrom-Json
    
    
    Retrieves the ManagementCredential 'myvCenter' and only returns the 'Description' property 
    of it. In addition the contents of the property will be converted from JSON.
    
    
    
    
    
EXAMPLE3

    
    C:\PS>Get-ManagementCredential -ListAvailble -Select Name -First 3
    
    
    Retrieves the name of the first 3 ManagementCredentials.
    
    
    
    
    
EXAMPLE4

    
    C:\PS>Get-ManagementCredential 4005 -Select Name -ValueOnly
    
    
    Retrieves the name of the ManagementCredential with Id 4005.
    
    
    
    
    
EXAMPLE5

    
    C:\PS>Get-ManagementCredential -ModifiedBy Administrator -Select Id, Name
    
    
    Retrieves Id and Name of all ManagementCredentials that have been modified by user 
    with name 'Administrator' (case insensitive substring match).
    
    
    
    
    
EXAMPLE6

    
    C:\PS>Get-ManagementCredential CumulusScheduler -Select Value -ValueOnly -DefaultValue 42
    
    
    Retrieves the 'Value' property of a ManagementCredential with Name 'CumulusScheduler' 
    and 42 if the entity is not found.
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/Cumulus/Utilities/Get-ManagementCredential/ 




