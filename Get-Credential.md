Get-Credential
==============

NAME

    Get-CumulusCredential

SYNTAX

    Get-CumulusCredential [-svc <hashtable>] [-ListAvailable]  [<CommonParameters>]

    Get-CumulusCredential [-Name] <string> [-svc <hashtable>] [-UnScramble] [-As <string> {default | json | json-pretty | xml | xml-pretty | PSCredential | Clear}]  [<CommonParameters>]

    Get-CumulusCredential [-ManagementCredential] <ManagementCredential> [-svc <hashtable>] [-UnScramble] [-As <string> {default | json | json-pretty | xml | xml-pretty | PSCredential | Clear}]  [<CommonParameters>]

    Get-CumulusCredential -ScrambledPassword <string> [-svc <hashtable>] [-As <string> {default | json | json-pretty | xml | xml-pretty | PSCredential | Clear}]  [<CommonParameters>]


PARAMETERS

    -As <string>

        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           scrambled, name, o
        Aliases                      ReturnFormat
        Dynamic?                     false

    -ListAvailable

        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           list
        Aliases                      Registered
        Dynamic?                     false

    -ManagementCredential <ManagementCredential>

        Required?                    true
        Position?                    0
        Accept pipeline input?       false
        Parameter set name           o
        Aliases                      None
        Dynamic?                     false

    -Name <string>

        Required?                    true
        Position?                    0
        Accept pipeline input?       false
        Parameter set name           name
        Aliases                      None
        Dynamic?                     false

    -ScrambledPassword <string>

        Required?                    true
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           scrambled
        Aliases                      Password
        Dynamic?                     false

    -UnScramble

        Required?                    false
        Position?                    Named
        Accept pipeline input?       false
        Parameter set name           name, o
        Aliases                      Decrypt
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
        -- To view the Help topic for this cmdlet online, type: "Get-Help Get-CumulusCredential -Online" or
           go to http://dfch.biz/PS/Cumulus/Utilities/Get-Credential/.