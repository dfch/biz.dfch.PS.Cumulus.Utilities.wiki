
NAME

    Set-CumulusHealthCheck
    
SYNOPSIS

    Updates a health check of creates a new entry.
    
SYNTAX

    Set-CumulusHealthCheck [-Name] <String> [-Description] <String> [-Status] <String> [-TimeStamp <DateTime>] [-Active] [-CreateIfNotExist] [-svc 
    <Hashtable>] [-As <String>] [<CommonParameters>]
    
    Set-CumulusHealthCheck [-CreateIfNotExist] [-svc <Hashtable>] [-As <String>] [<CommonParameters>]
    
    
DESCRIPTION

    Updates a health check of creates a new entry.
    
    This Cmdlet lets you update an existing health check or create a new health check if the specified health check does not exist.
    

PARAMETERS

    -Name <String>
        Specifies the name of the health check to modify
        
        Required?                    true
        Position?                    1
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Description <String>
        specifies a description for this health check
        
        Required?                    true
        Position?                    2
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Status <String>
        specifies the status of this health check
        
        Required?                    true
        Position?                    3
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -TimeStamp <DateTime>
        Specifies the timestamp of the healthcheck
        
        Required?                    false
        Position?                    named
        Default value                [DateTime]::UtcNow.ToString('yyyy-MM-ddTHH:mm:ss.ffffffzzz')
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Active [<SwitchParameter>]
        Indicate whether the health check is active or not
        
        Required?                    false
        Position?                    named
        Default value                True
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -CreateIfNotExist [<SwitchParameter>]
        [Parameter(Mandatory = $true, Position = 0, ValueFromPipeline = $true, ParameterSetName = 'o')]
        [alias("hc")]
        [CumulusWrapper.Utilities.HealthCheck] $InputObject
        ,

        Specifies to create a new healthcheck if it does not exist
        
        Required?                    false
        Position?                    named
        Default value                False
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
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer and OutVariable. For more information, see 
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 
    
INPUTS

    
OUTPUTS

    
EXAMPLE1

    
    C:\PS>Set-HealthCheck IPAM -Description "Partition EMEA is currently not available" -Status "DEGRADED"
    
    
    
    
    
    
    
    
EXAMPLE2

    
    C:\PS>Set-HealthCheck SCCM -Description "All systems running fine. Have fun!" -Status "OK" -CreateIfNotExist
    
    
    
    
    
    
    
    
    
RELATED LINKS





