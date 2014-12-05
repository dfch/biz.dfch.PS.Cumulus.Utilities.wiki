
NAME

    Remove-CumulusFile
    
SYNOPSIS

    Removes a file from the file store.
    
SYNTAX

    Remove-CumulusFile [-Name] <String> [[-Version] <Int32>] [-svc <Hashtable>] [-As <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
    
    
DESCRIPTION

    Removes a file from the file store.
    

PARAMETERS

    -Name <String>
        Specifies the name of the file to remove
        
        Required?                    true
        Position?                    1
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Version <Int32>
        Specifies the version of the file to remove
        
        Required?                    false
        Position?                    2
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
        
    -As <String>
        Specifies the return format of this Cmdlet
        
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

    
EXAMPLE1

    
    C:\PS>Remove-File myFile -Confirm
    
    
    Removes a file with the name 'myFile' and lets you confirm its removal.
    
    
    
    
    
    
RELATED LINKS





