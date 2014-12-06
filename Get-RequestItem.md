
NAME

    Get-CumulusRequestItem
    
SYNOPSIS

    Retrieves one or more entities from the RequestItem entity set.
    
SYNTAX

    Get-CumulusRequestItem [-Select <String[]>] [-First <Int32>] [-svc <Hashtable>] [-ListAvailable] [-As <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
    Get-CumulusRequestItem [[-Id] <Int32>] [-Select <String[]>] [-First <Int32>] [-svc <Hashtable>] [-As <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
    Get-CumulusRequestItem [[-Status] <String>] [-Type <String>] [-Version <Int32>] [-Template <String>] [-CreatedBy <String>] [-ModifiedBy <String>] [-Select 
    <String[]>] [-ValueOnly] [-DefaultValue <Object>] [-ConvertFromJson] [-First <Int32>] [-svc <Hashtable>] [-As <String>] [-WhatIf] [-Confirm] 
    [<CommonParameters>]
    
    
DESCRIPTION

    Retrieves one or more entities from the RequestItem entity set.
    
    You can retrieve one ore more entities from the entity set by specifying 
    Id, Status or other properties.
    

PARAMETERS

    -Id <Int32>
        Specifies the id of the entity
        
        Required?                    false
        Position?                    1
        Default value                0
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Status <String>
        Specifies the name of the entity
        
        Required?                    false
        Position?                    1
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Type <String>
        Filter by type name
        
        Required?                    false
        Position?                    named
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Version <Int32>
        Filter by version number
        
        Required?                    false
        Position?                    named
        Default value                0
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Template <String>
        Filter by template name
        
        Required?                    false
        Position?                    named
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

    
    C:\PS>Get-RequestItem -ListAvailble -Select Status
    
    
    Retrieves the Status of all RequestItems.
    
    
    
    
    
EXAMPLE2

    
    C:\PS>Get-RequestItem Pending -Type SccmProvisioning -Version 0
    
    
    -Template VirtualMachineRequestTemplate -First 1 -Select Parameters 
     -ValueOnly -ConvertFromJson -DefaultValue 'Nothing found';
    
    Retrieves the first request item with Status Pending, Type 'SccmProvisioning', 
    Version 0 and Template 'VirtualMachineRequestTemplate'. The response includes 
    only the Parameters property which will be JSON decoded. In case no entity is 
    found the DefaultValue 'Nothing found' is returned.
    
    
    
    
    
EXAMPLE3

    
    C:\PS>Get-RequestItem PENDING -Select Description -ValueOnly -ConvertFrom-Json
    
    
    Retrieves the RequestItem with Status 'PENDING' and only returns the 
    'Description' property of it. In addition the contents of the property will 
    be converted from JSON.
    
    
    
    
    
EXAMPLE4

    
    C:\PS>Get-RequestItem -ListAvailble -Select Status -First 3
    
    
    Retrieves the Status of the first 3 RequestItems.
    
    
    
    
    
EXAMPLE5

    
    C:\PS>Get-RequestItem 4005 -Select Status -ValueOnly
    
    
    Retrieves the Status of the RequestItem with Id 4005.
    
    
    
    
    
EXAMPLE6

    
    C:\PS>Get-RequestItem -ModifiedBy Administrator -Select Id, Status
    
    
    Retrieves Id and Status of all RequestItems that have been modified by user 
    with name 'Administrator' (case insensitive substring match).
    
    
    
    
    
EXAMPLE7

    
    C:\PS>Get-RequestItem PENDING -Select Description -ValueOnly -DefaultValue 42
    
    
    Retrieves the 'Description' property of a RequestItem with Status 'PENDING' 
    and 42 if the entity is not found.
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/Cumulus/Utilities/Get-RequestItem/ 




