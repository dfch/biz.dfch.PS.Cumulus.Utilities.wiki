NAME

    Set-CumulusFile

SYNTAX

    Set-CumulusFile [[-Name] <string>] [-Value] <string> [[-Description] <string>] [-Version <int>] [-svc <hashtable>] [-As <string> {default |
    json | json-pretty | xml | xml-pretty}] [-WhatIf] [-Confirm]  [<CommonParameters>]

    Set-CumulusFile [[-Name] <string>] [-Path] <FileInfo> [[-Description] <string>] [-Version <int>] [-svc <hashtable>] [-As <string> {default
    | json | json-pretty | xml | xml-pretty}] [-WhatIf] [-Confirm]  [<CommonParameters>]


PARAMETERS

    -As <string>

        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      ReturnFormat
        Dynamic?                     false

    -Confirm

        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      cf
        Dynamic?                     false

    -Description <string>

        Required?                    false
        Position?                    2
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false

    -Name <string>

        Required?                    false
        Position?                    0
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      n
        Dynamic?                     false

    -Path <FileInfo>

        Required?                    true
        Position?                    1
        Accept pipeline input?       false
        Parameter set name           path
        Aliases                      None
        Dynamic?                     false

    -Value <string>

        Required?                    true
        Position?                    1
        Accept pipeline input?       false
        Parameter set name           value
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
        -- To view the Help topic for this cmdlet online, type: "Get-Help Set-CumulusFile -Online" or
           go to http://dfch.biz/PS/Cumulus/Utilities/Set-File/.
