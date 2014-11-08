NAME

    Get-CumulusDispatchItem

SYNTAX

    Get-CumulusDispatchItem [-Id] <int> [-EntityName] <string> {RequestItem | Command} [-Requester <string>] [-svc <hashtable>] [-As <string>
    {default | json | json-pretty | xml | xml-pretty}]  [<CommonParameters>]

    Get-CumulusDispatchItem [-Entity] <Object> [-Requester <string>] [-svc <hashtable>] [-As <string> {default | json | json-pretty | xml |
    xml-pretty}]  [<CommonParameters>]

    Get-CumulusDispatchItem [-Uri] <uri> [-Requester <string>] [-svc <hashtable>] [-As <string> {default | json | json-pretty | xml |
    xml-pretty}]  [<CommonParameters>]


PARAMETERS

    -As <string>

        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      ReturnFormat
        Dynamic?                     false

    -Entity <Object>

        Required?                    true
        Position?                    0
        Accept pipeline input?       false
        Parameter set name           o
        Aliases                      None
        Dynamic?                     false

    -EntityName <string>

        Required?                    true
        Position?                    1
        Accept pipeline input?       false
        Parameter set name           id
        Aliases                      None
        Dynamic?                     false

    -Id <int>

        Required?                    true
        Position?                    0
        Accept pipeline input?       false
        Parameter set name           id
        Aliases                      None
        Dynamic?                     false

    -Requester <string>

        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           (All)
        Aliases                      None
        Dynamic?                     false

    -Uri <uri>

        Required?                    true
        Position?                    0
        Accept pipeline input?       false
        Parameter set name           uri
        Aliases                      None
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
        -- To view the Help topic for this cmdlet online, type: "Get-Help Get-CumulusDispatchItem -Online" or
           go to http://dfch.biz/PS/Cumulus/Utilities/Get-DispatchItem/.