NAME

    Get-CumulusKeyNameValue

SYNTAX

    Get-CumulusKeyNameValue [[-Key] <string>] [[-Name] <string>] [[-Value] <string>] [[-OrderBy] <string[]> {Key | Name | Value}] [[-Select]
    <string[]> {Key | Name | Value}] [-svc <hashtable>] [-As <string> {default | json | json-pretty | xml | xml-pretty}]  [<CommonParameters>]

    Get-CumulusKeyNameValue [[-OrderBy] <string[]> {Key | Name | Value}] [[-Select] <string[]> {Key | Name | Value}] [-svc <hashtable>]
    [-ListAvailable] [-As <string> {default | json | json-pretty | xml | xml-pretty}]  [<CommonParameters>]


PARAMETERS

    -As <string>

        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      ReturnFormat
        Dynamic?                     false

    -Key <string>

        Required?                    false
        Position?                    0
        Accept pipeline input?       false
        Parameter set name           name
        Aliases                      k
        Dynamic?                     false

    -ListAvailable

        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           list
        Aliases                      None
        Dynamic?                     false

    -Name <string>

        Required?                    false
        Position?                    1
        Accept pipeline input?       false
        Parameter set name           name
        Aliases                      n
        Dynamic?                     false

    -OrderBy <string[]>

        Required?                    false
        Position?                    3
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false

    -Select <string[]>

        Required?                    false
        Position?                    4
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      Return, s
        Dynamic?                     false

    -Value <string>

        Required?                    false
        Position?                    2
        Accept pipeline input?       false
        Parameter set name           name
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
        -- To view the Help topic for this cmdlet online, type: "Get-Help Get-CumulusKeyNameValue -Online" or
           go to http://dfch.biz/PS/Cumulus/Utilities/Get-KeyNameValue/.