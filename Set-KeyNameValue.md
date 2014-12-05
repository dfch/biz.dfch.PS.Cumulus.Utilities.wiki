
NAME

    Set-CumulusKeyNameValue
    
SYNTAX

    Set-CumulusKeyNameValue [-Key] <string> [-Name] <string> [-Value] <string> [-NewKey <string>] [-NewName <string>] [-NewValue <string>] [-CreateIfNotExist] 
    [-svc <hashtable>] [-As <string> {default | json | json-pretty | xml | xml-pretty}]  [<CommonParameters>]
    
    
PARAMETERS

    -As <string>
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      ReturnFormat
        Dynamic?                     false
        
    -CreateIfNotExist
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      c
        Dynamic?                     false
        
    -Key <string>
        
        Required?                    true
        Position?                    0
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      k
        Dynamic?                     false
        
    -Name <string>
        
        Required?                    true
        Position?                    1
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      n
        Dynamic?                     false
        
    -NewKey <string>
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    -NewName <string>
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    -NewValue <string>
        
        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false
        
    -Value <string>
        
        Required?                    true
        Position?                    2
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      v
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
        -- To view the Help topic for this cmdlet online, type: "Get-Help Set-CumulusKeyNameValue -Online" or 
           go to http://dfch.biz/biz/dfch/PS/Cumulus/Utilities/Set-KeyNameValue/.




