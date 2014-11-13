DESCRIPTION

Most "Get" Cmdlets provide an optional parameter '-ListAvailable' which is the DefaultParameterSetName too, if available). That means that you can either have the Cmdlet "Get" a specific entity from the entity set or the whole entity set (often in an abbreviated form).
This is helpful in case you do not know the exact name of an entity you would like to retrieve. E.g. [[Get-HealthCheck]] can either list you all available health checks or retrieve a single instance.

USAGE

	# Specifying no input at all ...
	PS > Get-CumulusHealthCheck;
	ApplicationStartup
	Database
	Status
	SystemInformationIpAddress
	SystemInformationServerName

	# ... or the parameter '-ListAvailable' often makes no difference for "Get" Cmdlets
	PS > Get-CumulusHealthCheck -ListAvailable;
	ApplicationStartup
	Database
	Status
	SystemInformationIpAddress
	SystemInformationServerName

	# Now retrieve a single healthcheck instance, e.g. 'Status'
	PS > Get-CumulusHealthCheck Status;

	Id          : Status
	Description : All system components are running OK. Have fun.
	TimeStamp   : 11/8/2014 1:16:32 PM +00:00
	Status      : OK
	Active      : True