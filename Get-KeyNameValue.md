
NAME

    Get-CumulusKeyNameValue
    
SYNOPSIS

    Retrieves keyed name/value pairs from the Cumulus server.
    
SYNTAX

    Get-CumulusKeyNameValue [[-OrderBy] <String[]>] [[-Select] <String[]>] [-First <Int32>] [-svc <Hashtable>] [-ListAvailable] [-As <String>] 
    [<CommonParameters>]
    
    Get-CumulusKeyNameValue [[-Key] <String>] [[-Name] <String>] [[-Value] <String>] [[-OrderBy] <String[]>] [[-Select] <String[]>] [-ValueOnly] [-ConvertFrom 
    <String>] [-First <Int32>] [-DefaultValue <Object>] [-svc <Hashtable>] [-As <String>] [<CommonParameters>]
    
    
DESCRIPTION

    Retrieves keyed name/value pairs from the Cumulus server.
    
    The K/N/V store stores arbitrary data that can be selected by either key, name, value or a combination of both. Besides specifying a selection you can 
    furthermore define the order, the selected columns and the return format.
    If you specify 'object' as output type then all filter options such as 'Select' are ignored.
    

PARAMETERS

    -Key <String>
        Specifies the Key property of the entity.
        
        Required?                    false
        Position?                    1
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Name <String>
        Specifies the Name property of the entity.
        
        Required?                    false
        Position?                    2
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Value <String>
        Specifies the Value property of the entity.
        
        Required?                    false
        Position?                    3
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -OrderBy <String[]>
        Specifies the order of the returned entites. You can specify more than one property (e.g. Key and Name).
        
        Required?                    false
        Position?                    4
        Default value                @('Key','Name','Value')
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Select <String[]>
        Specifies what to return from the search
        
        Required?                    false
        Position?                    5
        Default value                @('Key','Name','Value')
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ValueOnly [<SwitchParameter>]
        Specifies to return only values without header information. 
        This parameter takes precendes over the 'Select' parameter.
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ConvertFrom <String>
        Specifies to deserialize JSON payloads
        
        Required?                    false
        Position?                    named
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -First <Int32>
        Limits the output to the specified number of entries
        
        Required?                    false
        Position?                    named
        Default value                0
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -DefaultValue <Object>
        This value is only returned if the regular search would have returned no results
        
        Required?                    false
        Position?                    named
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -svc <Hashtable>
        Specifies a references to the cumulus endpoints
        
        Required?                    false
        Position?                    named
        Default value                (Get-Variable -Name $MyInvocation.MyCommand.Module.PrivateData.MODULEVAR -ValueOnly).Services
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ListAvailable [<SwitchParameter>]
        Specifies to return all existing KNV entities
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -As <String>
        Specifies the return format of the search
        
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

    You basically specify key, name and value to be retrieved. If one or more of these parameters are omitted all entities are returned that match these 
    criteria.
    If you specify 'object' as output type then all filter options such as 'Select' are ignored.
        
    
    
    
OUTPUTS

    default | json | json-pretty | xml | xml-pretty
        
    
    
    
NOTES

    
    
        See module manifest for dependencies and further requirements.
    
EXAMPLE1

    
    C:\PS>Retrieves the first 5 entities from the entity set. Not specifing Key, Name or Value is the same as you would specify the 'ListAvailable' parameter.
    
    
    Get-CumulusKeyNameValue | Select -First 5
    
    Key                               Name              Value
    ---                               ----              -----

    com.acme.infrastructure.inventory ApplicationSystem Application Server
    com.acme.infrastructure.inventory ApplicationSystem Exchange
    com.acme.infrastructure.inventory ApplicationSystem Other
    com.acme.infrastructure.inventory ApplicationSystem Print Server
    com.acme.infrastructure.inventory ApplicationSystem Term Server
    
    
    
    
    
EXAMPLE2

    
    C:\PS>Get-CumulusKeyNameValue biz.dfch.infrastructure.inventory
    
    
    Gets all entris with Key 'biz.dfch.infrastructure.inventory'.
    
    Key                               Name       Value
    ---                               ----       -----

    biz.dfch.infrastructure.inventory ServerRole DEV
    biz.dfch.infrastructure.inventory ServerRole INT
    biz.dfch.infrastructure.inventory ServerRole PROD
    biz.dfch.infrastructure.inventory ServerTier Tier 2
    biz.dfch.infrastructure.inventory ServerTier Tier 3
    biz.dfch.infrastructure.inventory ServerTier Tier 4
    biz.dfch.infrastructure.inventory ServerTier Tier 5
    biz.dfch.infrastructure.inventory ServerTier Unknown
    biz.dfch.infrastructure.inventory Status     Deployed
    biz.dfch.infrastructure.inventory Status     Disposed
    
    
    
    
    
EXAMPLE3

    
    C:\PS>Get-CumulusKeyNameValue biz.dfch.infrastructure.inventory ServerRole
    
    
    As previous example. Gets all entris with Key 'biz.dfch.infrastructure.inventory' but now also specifies Name 'ServerRole'.
    
    Key                               Name       Value
    ---                               ----       -----

    biz.dfch.infrastructure.inventory ServerRole DEV
    biz.dfch.infrastructure.inventory ServerRole INT
    biz.dfch.infrastructure.inventory ServerRole PROD
    
    
    
    
    
EXAMPLE4

    
    C:\PS>Get-CumulusKeyNameValue biz.dfch.infrastructure.inventory ServerRole -First 2
    
    
    As previous example. Gets all entris with Key 'biz.dfch.infrastructure.inventory' and Name 'ServerRole' but only return first 2 entries.
    
    Key                               Name       Value
    ---                               ----       -----

    biz.dfch.infrastructure.inventory ServerRole DEV
    biz.dfch.infrastructure.inventory ServerRole INT
    
    
    
    
    
EXAMPLE5

    
    C:\PS>Get-CumulusKeyNameValue biz.dfch.infrastructure.inventory -As json-pretty
    
    
    As previous example. Gets all entris with Key 'biz.dfch.infrastructure.inventory' but now also specifies Name 'ServerRole' and also specify return format 
    as 'json-pretty'.
    
    [

      {

        "Key":  "biz.dfch.infrastructure.inventory",
        "Name":  "ServerRole",
        "Value":  "DEV"
      },

      {

        "Key":  "biz.dfch.infrastructure.inventory",
        "Name":  "ServerRole",
        "Value":  "INT"
      },

      {

        "Key":  "biz.dfch.infrastructure.inventory",
        "Name":  "ServerRole",
        "Value":  "PROD"
      }

    ]

    
    
    
    
    
EXAMPLE6

    
    C:\PS>(Get-CumulusKeyNameValue ExistingKey NonExistingName -Select Value -DefaultValue "myDefaultValue").Value
    
    
    myDefaultValue
    
    
    
    
    
EXAMPLE7

    
    C:\PS>(Get-CumulusKeyNameValue biz.dfch.infrastructure.inventory ServerTier -Select Value).Value
    
    
    Gets all entris with Key 'biz.dfch.infrastructure.inventory' and Name 'ServerTier' but only return the Value.
    
    Tier 2
    Tier 3
    Tier 4
    
    
    
    
    
EXAMPLE8

    
    C:\PS>Get-CumulusKeyNameValue biz.dfch.infrastructure.inventory ServerTier -ValueOnly
    
    
    As previous example. Gets all entris with Key 'biz.dfch.infrastructure.inventory' 
    and Name 'ServerTier' but only return the Value. This example makes use of the 
    new 'ValueOnly' switch that facilitates the return of values only.
    
    Tier 2
    Tier 3
    Tier 4
    
    
    
    
    
EXAMPLE9

    
    PS >Get-KeyNameValue ConvertFromJsonTest
    
    
    Key         Name  Value
    ---         ----  -----

    ConvertFromJsonTest Name1 ["arr11","arr12"]
    ConvertFromJsonTest Name2 ["arr21","arr22"]
    ConvertFromJsonTest Name3 ["arr31","arr32"]
    
    PS > Get-KeyNameValue ConvertFromJsonTest -ValueOnly
    ["arr11","arr12"]
    ["arr21","arr22"]
    ["arr31","arr32"]
    
    PS > Get-KeyNameValue ConvertFromJsonTest -ValueOnly -Convert json
    arr11
    arr12
    arr21
    arr22
    arr31
    arr32
    
    PS > Get-KeyNameValue ConvertFromJsonTest -ValueOnly -Convert json -First 1
    arr11
    arr12
    
    PS > Set-KeyNameValue ConvertFromJsonTest Name20 Non-Valid-Json
    PS > Set-KeyNameValue ConvertFromJsonTest Name20 Non-Valid-Json -CreateIfNotExist;
    PS > Get-KeyNameValue ConvertFromJsonTest -ValueOnly
    ["arr11","arr12"]
    ["arr21","arr22"]
    Non-Valid-Json
    ["arr31","arr32"]
    PS > Get-KeyNameValue ConvertFromJsonTest -ValueOnly -Convert json -as json-pretty
    [

      [

        "arr11",
        "arr12"
      ],

      [

        "arr21",
        "arr22"
      ],

      "Non-Valid-Json",
      [

        "arr31",
        "arr32"
      ]

    ]

    
    This example shows how to decode JSON values while querying them from the KNV store.
    When the returned data is not JSON it returned unchanged
    
    
    
    
    
EXAMPLE10

    
    C:\PS>$r =  Get-KeyNameValue SCCM.OSDOperatingSystemType -as object ; $r.GetType()
    
    
    IsPublic IsSerial Name         BaseType
    -------- -------- ----         --------

    True     False    KeyNameValue System.Object
    PS > $r[0]
    Id         : 125
    Key        : SCCM.OSDOperatingSystemType
    Name       : Windows 2008 R2 STD
    Value      : 2008STDR2x64
    CreatedBy  : SERVER1\Administrator
    Created    : 8/16/2014 4:31:04 PM +00:00
    ModifiedBy : SERVER1\Administrator
    Modified   : 8/16/2014 4:31:04 PM +00:00
    RowVersion : {0, 0, 0, 0...}
    
    In this example the KNV is returned as an object, so it could be piped to 
    another Cmdlet like 'Remove-Entity'.
    Specifying 'object' as a return format overrides options like 'Select'.
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/Cumulus/Utilities/Get-KeyNameValue/ 




