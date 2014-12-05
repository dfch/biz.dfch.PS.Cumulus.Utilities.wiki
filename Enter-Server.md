
NAME

    Enter-CumulusServer
    
SYNOPSIS

    Performs a login to a Cumulus server.
    
SYNTAX

    Enter-CumulusServer [[-ServerBaseUri] <Uri>] [[-BaseUrl] <String>] [[-Credential] <Object>] [<CommonParameters>]
    
    
DESCRIPTION

    Performs a login to a Cumulus server. This is the first Cmdlet to be executed and required for all other Cmdlets of this module. It creates service 
    references to the routers of the application.
    

PARAMETERS

    -ServerBaseUri <Uri>
        [Optional] The ServerBaseUri such as 'https://cumulus/'. If you do not specify this value it is taken from the module configuration file.
        
        Required?                    false
        Position?                    1
        Default value                $biz_dfch_PS_Cumulus_Utilities.ServerBaseUri
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -BaseUrl <String>
        [Optional] The BaseUrl such as '/cumulus/'. If you do not specify this value it is taken from the module configuration file.
        
        Required?                    false
        Position?                    2
        Default value                $biz_dfch_PS_Cumulus_Utilities.BaseUrl
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Credential <Object>
        Encrypted credentials as [System.Management.Automation.PSCredential] with which to perform login. Default is credential as specified in the module 
        configuration file.
        
        Required?                    false
        Position?                    3
        Default value                $biz_dfch_PS_Cumulus_Utilities.Credential
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer and OutVariable. For more information, see 
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 
    
INPUTS

    See PARAMETER section for a description of input parameters.
        
    
    
    
OUTPUTS

    This Cmdlet returns a hashtable with references to the DataServiceContexts of the application. On failure it returns $null.
        
    
    
    
NOTES

    
    
        See module manifest for required software versions and dependencies at: 
        http://dfch.biz/biz/dfch/PS/Cumulus/Utilities/biz.dfch.PS.Cumulus.Utilities.psd1/
    
EXAMPLE1

    
    C:\PS>Perform a login to a Cumulus server with default credentials (current user) and against server defined within module configuration xml file.
    
    
    $svc = Enter-Cumulus;
    $svc
    
    Name            Value
    ----            -----

    SecurityData    CumulusWrapper.SecurityData.SecurityData
    Utilities       CumulusWrapper.Utilities.Utilities
    ApplicationData CumulusWrapper.ApplicationData.ApplicationData
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/Cumulus/Utilities/Enter-Server/ 




