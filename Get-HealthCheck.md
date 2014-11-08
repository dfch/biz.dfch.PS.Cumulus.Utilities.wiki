NAME

    Get-CumulusHealthCheck

SYNTAX

    Get-CumulusHealthCheck [-Name] <string> [-svc <hashtable>] [-As <string> {default | json | json-pretty | xml | xml-pretty}]
    [<CommonParameters>]

    Get-CumulusHealthCheck [-svc <hashtable>] [-ListAvailable]  [<CommonParameters>]


PARAMETERS

    -As <string>

        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           name
        Aliases                      ReturnFormat
        Dynamic?                     false

    -ListAvailable

        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           list
        Aliases                      Registered
        Dynamic?                     false

    -Name <string>

        Required?                    true
        Position?                    0
        Accept pipeline input?       false
        Parameter set name           name
        Aliases                      Key, Id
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
        -- To view the Help topic for this cmdlet online, type: "Get-Help Get-CumulusHealthCheck -Online" or
           go to http://dfch.biz/PS/Cumulus/Utilities/Get-HealthCheck/.
