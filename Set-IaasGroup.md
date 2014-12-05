
NAME

    Set-CumulusIaasGroup
    
SYNTAX

    Set-CumulusIaasGroup [-DatacenterName] <string> [-ClusterName] <string> [-Site] <string> [-Tiering] <string> {GOLD | SILVER | BRONZE} [-Type <string> 
    {vCenter}] [-Version <int>] [-CreateIfNotExist] [-ExcludedDatastores <string[]>] [-ExcludedNetworks <string[]>] [-svc <hashtable>] [-As <string> {default 
    | json | json-pretty | xml | xml-pretty}] [-WhatIf] [-Confirm]  [<CommonParameters>]
    
    Set-CumulusIaasGroup [-Name] <string> [-DatacenterName] <string> [-ClusterName] <string> [-Site] <string> [-Tiering] <string> {GOLD | SILVER | BRONZE} 
    [-Type <string> {vCenter}] [-Version <int>] [-CreateIfNotExist] [-ExcludedDatastores <string[]>] [-ExcludedNetworks <string[]>] [-svc <hashtable>] [-As 
    <string> {default | json | json-pretty | xml | xml-pretty}] [-WhatIf] [-Confirm]  [<CommonParameters>]
    
    Set-CumulusIaasGroup [-mu] <ManagementUri> [-DatacenterName] <string> [-ClusterName] <string> [-Site] <string> [-Tiering] <string> {GOLD | SILVER | 
    BRONZE} [-Type <string> {vCenter}] [-Version <int>] [-CreateIfNotExist] [-ExcludedDatastores <string[]>] [-ExcludedNetworks <string[]>] [-svc <hashtable>] 
    [-As <string> {default | json | json-pretty | xml | xml-pretty}] [-WhatIf] [-Confirm]  [<CommonParameters>]
    
    
PARAMETERS

    -As <string>
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      ReturnFormat
        Dynamic?                     false
        
    -ClusterName <string>
        
        Required?                    true
        Position?                    2
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    -Confirm
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      cf
        Dynamic?                     false
        
    -CreateIfNotExist
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      c
        Dynamic?                     false
        
    -DatacenterName <string>
        
        Required?                    true
        Position?                    1
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    -ExcludedDatastores <string[]>
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    -ExcludedNetworks <string[]>
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    -Name <string>
        
        Required?                    true
        Position?                    0
        Accept pipeline input?       false
        Parameter set name           name
        Aliases                      None
        Dynamic?                     false
        
    -Site <string>
        
        Required?                    true
        Position?                    3
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    -Tiering <string>
        
        Required?                    true
        Position?                    4
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    -Type <string>
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    -Version <int>
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    -WhatIf
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      wi
        Dynamic?                     false
        
    -mu <ManagementUri>
        
        Required?                    true
        Position?                    0
        Accept pipeline input?       false
        Parameter set name           o
        Aliases                      ManagementUri
        Dynamic?                     false
        
    -svc <hashtable>
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      Services
        Dynamic?                     false
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer and OutVariable. For more information, see 
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 
    
    
INPUTS

    None
    
    
OUTPUTS

    System.Object
    
ALIASES

    None
    

REMARKS

    Get-Help cannot find the Help files for this cmdlet on this computer. It is displaying only partial help.
        -- To download and install Help files for the module that includes this cmdlet, use Update-Help.
        -- To view the Help topic for this cmdlet online, type: "Get-Help Set-CumulusIaasGroup -Online" or 
           go to http://dfch.biz/biz/dfch/PS/Cumulus/Utilities/Set-IaasGroup/.




