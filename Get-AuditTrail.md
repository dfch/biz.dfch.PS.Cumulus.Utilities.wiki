
NAME

    Get-CumulusAuditTrail
    
SYNOPSIS

    Retrieves one or more entities from the AuditTrail entity set.
    
SYNTAX

    Get-CumulusAuditTrail [-Select <String[]>] [-First <Int32>] [-svc <Hashtable>] [-ListAvailable] [-As <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
    Get-CumulusAuditTrail [[-Id] <Int32>] [-Select <String[]>] [-First <Int32>] [-svc <Hashtable>] [-As <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
    Get-CumulusAuditTrail [[-Name] <String>] [-CreatedBy <String>] [-ModifiedBy <String>] [-Select <String[]>] [-ValueOnly] [-DefaultValue <Object>] 
    [-ConvertFromJson] [-First <Int32>] [-svc <Hashtable>] [-As <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
    
DESCRIPTION

    Retrieves one or more entities from the AuditTrail entity set.
    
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

    
    C:\PS>Get-AuditTrail -ListAvailble -Select Name
    
    
    Retrieves the name of all AuditTrails.
    
    
    
    
    
EXAMPLE2

    
    C:\PS>Get-AuditTrail FunctionName -Select Message -ValueOnly -ConvertFrom-Json
    
    
    Retrieves the AuditTrail 'FunctionName' and only returns the 'Message' property 
    of it. In addition the contents of the property will be converted from JSON.
    
    
    
    
    
EXAMPLE3

    
    C:\PS>Get-AuditTrail -ListAvailble -Select FunctionName -First 3
    
    
    Retrieves the name of the first 3 AuditTrails.
    
    
    
    
    
EXAMPLE4

    
    C:\PS>Get-AuditTrail 4005 -Select FunctionName -ValueOnly
    
    
    Retrieves the name of the AuditTrail with Id 4005.
    
    
    
    
    
EXAMPLE5

    
    C:\PS>Get-AuditTrail -ModifiedBy Administrator -Select Id, Message
    
    
    Retrieves Id and Message of all AuditTrails that have been modified by 
    user with name 'Administrator' (case insensitive substring match).
    
    
    
    
    
EXAMPLE6

    
    C:\PS>Get-AuditTrail ComputersInserting -Select Message -ValueOnly -DefaultValue 42
    
    
    Retrieves the 'Message' property of a AuditTrail with Name 'ComputersInserting' 
    and 42 if the entity is not found.
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/Cumulus/Utilities/Get-AuditTrail/ 




