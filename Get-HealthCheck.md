
NAME

    Get-CumulusHealthCheck
    
SYNOPSIS

    Gets the Cumulus status and its connected subsystems.
    
SYNTAX

    Get-CumulusHealthCheck [-svc <Hashtable>] [-ListAvailable] [<CommonParameters>]
    
    Get-CumulusHealthCheck [-Name] <String> [-svc <Hashtable>] [-As <String>] [<CommonParameters>]
    
    
DESCRIPTION

    Gets the Cumulus status and its connected subsystems.
    
    You can either get a list of all systems or select a single health check.
    

PARAMETERS

    -Name <String>
        Specifies the name of the healthcheck
        
        Required?                    true
        Position?                    1
        Default value                
        Accept pipeline input?       true (ByValue)
        Accept wildcard characters?  false
        
    -svc <Hashtable>
        Service reference to Cumulus
        
        Required?                    false
        Position?                    named
        Default value                (Get-Variable -Name $MyInvocation.MyCommand.Module.PrivateData.MODULEVAR -ValueOnly).Services
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ListAvailable [<SwitchParameter>]
        Indicate wether to return all healthcheck information
        
        Required?                    false
        Position?                    named
        Default value                False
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

    
    C:\PS>Get-HealthCheck -ListAvailable
    
    
    Lists all health checks and its status
    
    
    
    
    
EXAMPLE2

    
    C:\PS>Get-HealthCheck SystemStatus
    
    
    Get the overall Cumulus system status
    
    
    
    
    
    
RELATED LINKS





