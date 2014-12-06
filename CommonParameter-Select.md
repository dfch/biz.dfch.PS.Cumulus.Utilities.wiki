# DESCRIPTION

Most of the **Get**-Cmdlets have a parameter that lets you specify which properties should be returned from the Cmdlets. For example, when selecting Commands you can specify to only return Id and Name property, instead of the full entity:

	PS > Get-CumulusCommand -Select Id,Name
	   Id Name
	   -- ----
	12076 AddToLocalAdmin
	12077 AddToLocalRdp
	11070 NsLookup
	26109 PingTest
	26110 PingTest
	23083 SccmProvisioning
	15080 SystemInfo

In addition to selecting only specify properties you can furthermore limit the number of returned entities:

	PS > Get-CumulusCommand -Select Id,Name -First 3
	   Id Name
	   -- ----
	12076 AddToLocalAdmin
	12077 AddToLocalRdp
	11070 NsLookup

When selecting only a single property you can also specify to only return the value essentially skipping the header name:

	PS > Get-CumulusCommand 23083 -Select Status
	Status
	------
	Pending

	PS > Get-CumulusCommand 23083 -Select Status -ValueOnly
	Pending

Often properties contain JSON encoded data that you can deserialize on the fly when querying data from Cumulus:

When selecting only a single property you can also specify to only return the value essentially skipping the header name:

	PS > Get-CumulusCommand 23083 -Select Parameters -ValueOnly
	{"Tiering":"BRONZE","Owner":"Edgar.Schnittenfittich"}
	
	PS > Get-CumulusCommand 23083 -Select Parameters -ValueOnly -Convert
	Name    Value
	----    -----
	Tiering BRONZE
	Owner   Edgar.Schnittenfittich

## Parameter Order

Normally the order on how you specify parameters is not relevant. However, when using **Select**, **ValueOnly** und **Convert** you have to specify them in this order:

1. Select
2. ValueOnly
3. Convert

# DEFINITION

	# Specify the attributes of the entity to return
	[Parameter(Mandatory = $false)]
	[string[]] $Select = @()
	,
	# Specifies to return only values without header information. 
	# This parameter takes precendes over the 'Select' parameter.
	[ValidateScript( { if(1 -eq $Select.Count -And $_) { $true; } else { throw("You must specify exactly one 'Select' property when using 'ValueOnly'."); } } )]
	[Parameter(Mandatory = $false, ParameterSetName = 'name')]
	[Alias("HideTableHeaders")]
	[switch] $ValueOnly
	,
	# This value is only returned if the regular search would have returned no results
	[Parameter(Mandatory = $false, ParameterSetName = 'name')]
	[Alias("default")]
	$DefaultValue
	,
	# Specifies to deserialize JSON payloads
	[ValidateScript( { if($ValueOnly -And $_) { $true; } else { throw("You must set the 'ValueOnly' switch when using 'ConvertFromJson'."); } } )]
	[Parameter(Mandatory = $false, ParameterSetName = 'name')]
	[Alias("Convert")]
	[switch] $ConvertFromJson
	,
	# Limits the output to the specified number of entries
	[Parameter(Mandatory = $false)]
	[Alias("top")]
	[int] $First
