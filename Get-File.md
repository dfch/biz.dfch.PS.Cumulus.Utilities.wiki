
NAME

    Get-CumulusFile
    
SYNOPSIS

    Retrieves a file from the file store.
    
SYNTAX

    Get-CumulusFile [-svc <Hashtable>] [-ListAvailable] [-As <String>] [<CommonParameters>]
    
    Get-CumulusFile [-Name] <String> [[-Version] <Int32>] [[-CreatedBy] <String>] [[-ModifiedBy] <String>] [[-Select] <String[]>] [-svc <Hashtable>] 
    [-AllVersions] [-ExactName] [-As <String>] [<CommonParameters>]
    
    
DESCRIPTION

    Retrieves a file from the file store.
    
    You can retrieve any files and versions from the file store. By default only the latest version is returned.
    

PARAMETERS

    -Name <String>
        Specifies the name of the entity
        
        Required?                    true
        Position?                    1
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Version <Int32>
        Filter by version
        
        Required?                    false
        Position?                    2
        Default value                0
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -CreatedBy <String>
        Filter by creator
        
        Required?                    false
        Position?                    3
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ModifiedBy <String>
        Filter by modifier
        
        Required?                    false
        Position?                    4
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Select <String[]>
        Specify the attribute of the file to return
        
        Required?                    false
        Position?                    5
        Default value                @()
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
        
    -AllVersions [<SwitchParameter>]
        Indicates to return all version information
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ExactName [<SwitchParameter>]
        Specifies to perform case sensitive search on the given name
        
        Required?                    false
        Position?                    named
        Default value                True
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

    
NOTES

    
    
        See module manifest for required software versions and dependencies.
    
EXAMPLE1

    
    C:\PS>Get-File "myFile" -Version 4
    
    
    Retrieves the file 'myFile' with the version '4' from the file store.
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/Cumulus/Utilities/Get-File/ 




