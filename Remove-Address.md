
NAME

    Remove-CumulusAddress
    
SYNOPSIS

    Removes an address from the Cumulus database and any attached IPAM backends.
    
SYNTAX

    Remove-CumulusAddress [-InputObject] <Object> [[-NetworkName] <String>] [-svc <Hashtable>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
    
DESCRIPTION

    

PARAMETERS

    -InputObject <Object>
        The IP address to remove. Supports pipeline input
        
        Required?                    true
        Position?                    1
        Default value                
        Accept pipeline input?       true (ByValue)
        Accept wildcard characters?  false
        
    -NetworkName <String>
        The name of the network of the IP address to remove
        
        Required?                    false
        Position?                    2
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -svc <Hashtable>
        Specifies the reference to the Cumulus service reference
        
        Required?                    false
        Position?                    named
        Default value                (Get-Variable -Name $MyInvocation.MyCommand.Module.PrivateData.MODULEVAR -ValueOnly).Services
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

    
NOTES

    
    
        Not consistent with other Cmdlets in this module. Needs to be revised.
    
EXAMPLE1

    
    C:\PS>Remove-Address 1.1.1.1 myNetwork
    
    
    Removes the address 1.1.1.1 from the network 'myNetwork'
    
    
    
    
    
    
RELATED LINKS





