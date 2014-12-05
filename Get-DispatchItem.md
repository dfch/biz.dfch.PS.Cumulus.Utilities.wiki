
NAME

    Get-CumulusDispatchItem
    
SYNOPSIS

    This Cmdlet assigns a Command or RequestItem to a caller and sets the state of the entity accordingly
    
SYNTAX

    Get-CumulusDispatchItem [-Id] <Int32> [-EntityName] <String> [-Requester <String>] [-svc <Hashtable>] [-As <String>] [<CommonParameters>]
    
    Get-CumulusDispatchItem [-Entity] <Object> [-Requester <String>] [-svc <Hashtable>] [-As <String>] [<CommonParameters>]
    
    Get-CumulusDispatchItem [-Uri] <Uri> [-Requester <String>] [-svc <Hashtable>] [-As <String>] [<CommonParameters>]
    
    
DESCRIPTION

    This Cmdlet assigns a Command or RequestItem to a caller and sets the state of the entity accordingly
    

PARAMETERS

    -Id <Int32>
        The id of the entity to modify.
        
        Required?                    true
        Position?                    1
        Default value                0
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -EntityName <String>
        The entity type to modify
        
        Required?                    true
        Position?                    2
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Entity <Object>
        The entity to modify
        
        Required?                    true
        Position?                    1
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Uri <Uri>
        The REST uri of the entity
        
        Required?                    true
        Position?                    1
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Requester <String>
        The requester to assign the entity to
        
        Required?                    false
        Position?                    named
        Default value                $ENV:COMPUTERNAME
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
        Specifies the return format of this Cmdlet
        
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

    
EXAMPLE1

    
    C:\PS>Get-DispatchItem 42 Command
    
    
    Get the Command entity with id 42 assigned to the caller.
    
    
    
    
    
    
RELATED LINKS





