	
NAME
	
    Get-CumulusKeyNameValue	
    	
SYNOPSIS
	
    Retrieves keyed name/value pairs from the Cumulus server.	
    	
SYNTAX
	
    Get-CumulusKeyNameValue [[-OrderBy] <String[]>] [[-Select] <String[]>] [-svc <Hashtable>] [-ListAvailable] [-As <String>] 	
    [<CommonParameters>]	
    	
    Get-CumulusKeyNameValue [[-Key] <String>] [[-Name] <String>] [[-Value] <String>] [[-OrderBy] <String[]>] [[-Select] <String[]>] [-svc 	
    <Hashtable>] [-As <String>] [<CommonParameters>]	
    	
    	
DESCRIPTION
	
    Retrieves keyed name/value pairs from the Cumulus server.	
    	
    The K/N/V store stores arbitrary data that can be selected by either key, name, value or a combination of both. Besides specifying a 	
    selection you can furthermore define the order, the selected columns and the return format.	
    	
	
PARAMETERS
	
    -Key <String>	
        Specifies the Key property of the entity. Most of the time this will be a specifier like 'cumulus.topic.subtopic'.	
        	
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
        Specifies the Name property of the entity.	
        	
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
        	
        Required?                    false	
        Position?                    5	
        Default value                @('Key','Name','Value')	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -svc <Hashtable>	
        [Parameter(Mandatory = $false)]	
        [Alias("Desc")]	
        [Switch] $Descending = $false	
        ,
	
        	
        Required?                    false	
        Position?                    named	
        Default value                (Get-Variable -Name $MyInvocation.MyCommand.Module.PrivateData.MODULEVAR -ValueOnly).Services	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -ListAvailable [<SwitchParameter>]	
        	
        Required?                    false	
        Position?                    named	
        Default value                False	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -As <String>	
        	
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
	
    You basically specify key, name and value to be retrieved. If one or more of these parameters are omitted all entities are returned that 	
    match these criteria.	
        	
    	
    	
    	
OUTPUTS
	
    default | json | json-pretty | xml | xml-pretty	
        	
    	
    	
    	
NOTES
	
    	
    	
        See module manifest for dependencies and further requirements.	
    	
EXAMPLE1
	
    	
    C:\PS>Retrieves the first 5 entities from the entity set. Not specifing Key, Name or Value is the same as you would specify the 	
    'ListAvailable' parameter.	
    	
    	
    Get-CumulusKeyNameValue | Select -First 5	
    	
    Key                               Name              Value	
    ---                               ----              -----
	
    com.ebay.infrastructure.inventory ApplicationSystem Application Server	
    com.ebay.infrastructure.inventory ApplicationSystem Genesys	
    com.ebay.infrastructure.inventory ApplicationSystem Other	
    com.ebay.infrastructure.inventory ApplicationSystem Print Server	
    com.ebay.infrastructure.inventory ApplicationSystem Term Server	
    	
    	
    	
    	
    	
EXAMPLE2
	
    	
    C:\PS>Gets all entris with Key 'biz.dfch.infrastructure.inventory'.	
    	
    	
    Get-CumulusKeyNameValue biz.dfch.infrastructure.inventory	
    	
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
	
    	
    C:\PS>As previous example. Gets all entris with Key 'biz.dfch.infrastructure.inventory' but now also specifies Name 'ServerRole'.	
    	
    	
    Get-CumulusKeyNameValue biz.dfch.infrastructure.inventory	
    	
    Key                               Name       Value	
    ---                               ----       -----
	
    biz.dfch.infrastructure.inventory ServerRole DEV	
    biz.dfch.infrastructure.inventory ServerRole INT	
    biz.dfch.infrastructure.inventory ServerRole PROD	
    	
    	
    	
    	
    	
EXAMPLE4
	
    	
    C:\PS>As previous example. Gets all entris with Key 'biz.dfch.infrastructure.inventory' but now also specifies Name 'ServerRole' and also 	
    specify return format as 'json-pretty'.	
    	
    	
    Get-CumulusKeyNameValue biz.dfch.infrastructure.inventory -As json-pretty	
    	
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
	
    	
    	
    	
    	
    	
EXAMPLE5
	
    	
    C:\PS>Gets all entris with Key 'biz.dfch.infrastructure.inventory' and Name 'ServerTier' but only return the Value.	
    	
    	
    (Get-CumulusKeyNameValue biz.dfch.infrastructure.inventory ServerTier -Select Value).Value	
    	
    Tier 2	
    Tier 3	
    Tier 4	
    	
    	
    	
    	
    	
    	
RELATED LINKS
	
    Online Version: http://dfch.biz/PS/Cumulus/Utilities/Get-KeyNameValue/ 	
	
	
	
	
