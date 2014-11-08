DESCRIPTION

Most of the Cmdlets have an option '-As' that lets you specify the return format of the Cmdlet. Some Cmdlets introduce their own return format, such as [[Get-Credential]] but most of the time you can choose between a native / default format and json and xml encodings.

So for example when return the HealthCheck status for 'Status' you can get back either a PSCustomObject or choose to have the result to be returned as a JSON encoding as you can see in the following examples.

Every Cmdlet can define its own meaning for the "default" return format. If you do not specify a return format the Cmdlet will set it to "default".

RETURNFORMAT DEFAULT

	PS > Get-CumulusHealthCheck Status -As default


	Id          : Status
	Description : All system components are running OK. Have fun.
	TimeStamp   : 11/8/2014 12:45:32 PM +00:00
	Status      : OK
	Active      : True



RETURNFORMAT JSON

	PS > Get-CumulusHealthCheck Status -As json
	{"Id":"Status","Description":"All system components are running OK. Have fun.","TimeStamp":"\/Date(1415450732259)\/","Status":"OK","Active":true
	}

RETURNFORMAT JSON-PRETTY

	PS > Get-CumulusHealthCheck Status -As json-pretty
	{
		"Id":  "Status",
		"Description":  "All system components are running OK. Have fun.",
		"TimeStamp":  "\/Date(1415450732259)\/",
		"Status":  "OK",
		"Active":  true
	}

RETURNFORMAT XML

	PS > Get-CumulusHealthCheck Status -As xml
	<?xml version="1.0"?><Objects><Object Type="CumulusWrapper.Utilities.HealthCheck"><Property Name="Id" Type="System.String">Status</Property><Pro
	perty Name="Description" Type="System.String">All system components are running OK. Have fun.</Property><Property Name="TimeStamp" Type="System.
	DateTimeOffset">11/8/2014 12:45:32 PM +00:00</Property><Property Name="Status" Type="System.String">OK</Property><Property Name="Active" Type="S
	ystem.Boolean">True</Property></Object></Objects>

RETURNFORMAT XML-PRETTY

	PS > Get-CumulusHealthCheck Status -As xml-pretty
	<?xml version="1.0"?>
	<Objects>
	  <Object Type="CumulusWrapper.Utilities.HealthCheck">
		<Property Name="Id" Type="System.String">Status</Property>
		<Property Name="Description" Type="System.String">All system components are running OK. Have fun.</Property>
		<Property Name="TimeStamp" Type="System.DateTimeOffset">11/8/2014 12:45:32 PM +00:00</Property>
		<Property Name="Status" Type="System.String">OK</Property>
		<Property Name="Active" Type="System.Boolean">True</Property>
	  </Object>
	</Objects>