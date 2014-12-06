This wiki contains a quick description on how to use the Cmdlets in this module and also gives some examples. Most of the help is retrieved from the inline help in the Cmdlets itself. So you can also get the documentation with "Get-Help Get-CumulusCmdlet -full".

# GENERAL

The Cmdlets in this module are used in conjunction with the d-fens Cumulus automation framework, which is a .NET based application that orchestrates infrastructure and other services. The complete application is exposed via an [ODATA](http://odata.org) based REST API. The Cmdlets in this module abstract the ODATA REST implementation by communicating with a .NET service reference inside class library that encapsulates the REST endpoints. The Cmdlets in turn facilitate handling of the .NET objects.

Furthermore this module relies on other modules and assemblies (look it up in the [module manifest](../blob/master/biz.dfch.PS.Cumulus.Utilities.psd1)), namely the PowerShell modules [biz.dfch.PS.System.Utilities](/dfch/biz.dfch.PS.System.Utilities) and [biz.dfch.PS.System.Logging](/dfch/biz.dfch.PS.System.Logging). So you have to install them as well to get it running. 

You can also download this module via [NuGet](http://nuget.org) with [Install-Package biz.dfch.PS.Cumulus.Utilities](https://www.nuget.org/packages/biz.dfch.PS.Cumulus.Utilities/) (currently the dependent modules are not referenced in this package).

All Cmdlets are now digitally signed.

# DESCRIPTION

At the end of this page you will find a list of Cmdlets contained in this module. The "DefaultCommandPrefix" for this module is "Cumulus" (which you can change in the [module manifest](../blob/master/biz.dfch.PS.Cumulus.Utilities.psd1#L145)), and thus all Cmdlets are infixed with "Cumulus" between prefix (verb) an suffix (noun). E.g. the Cmdlet "[[Get-CumulusCredential|Get-Credential]]" will be found under [[Get-Credential]].

For a list of required modules you can check the 'RequiredModules' key in the [module manifest](../blob/master/biz.dfch.PS.Cumulus.Utilities.psd1#L51). In general this module will need at least PowerShell v3 and .NET Framework v4.5.1.

The module must reside in a path that is referenced by the '$ENV:PSModulePath' variable. It is best to put it into a system path instead of a user path (unless you want to use the module only for yourself).

### LOADING THE MODULE

After loading the module with "Import-Module biz.dfch.PS.Cumulus.Utilities" there will be a global variable inside your session with the same name as your module with all dots replaced with underscore characters:

	PS > Import-Module biz.dfch.PS.Cumulus.Utilities
	PS > $biz_dfch_PS_Cumulus_Utilities

	Name          Value
	----          -----
	Controllers   {SecurityData, Utilities, ApplicationData}
	Credential    System.Net.SystemNetworkCredential
	Format        JSON
	BaseUrl       /
	ServerBaseUri http://cumulus/
	Services      {}

The name of this variable is defined in the "PrivateData" key in the [module manifest](../blob/master/biz.dfch.PS.Cumulus.Utilities.psd1#L138) under "MODULEVAR". During module load it loads the contents of the [module configuration file](../blob/master/biz.dfch.PS.Cumulus.Utilities.xml) where you define the Uri of the Cumulus server and some other settings such as Credentials and REST media format. You have to remove and reload the module to have changes in the configuration file take effect. Changes inside the global module variable '$biz_dfch_PS_Cumulus_Utilities' will have effect on the next execution of a Cmdlet.

Note: by default the current user credentials are used to connect to the Cumulus application.

### LOGIN

Before you can use any Cmdlets in this module you have to first login to the Cumulus server by using the [[Enter-Cumulus|Enter-Server]] Cmdlet. This will create you service references to all DataServiceContexts defined for the application. As there are not Cmdlets for all entity sets and operations it is best to save a reference to the DataServiceContext in a variable like this:

	PS > $svc = Enter-Cumulus;
	PS > $svc;

	Name            Value
	----            -----
	SecurityData    CumulusWrapper.SecurityData.SecurityData
	Utilities       CumulusWrapper.Utilities.Utilities
	ApplicationData CumulusWrapper.ApplicationData.ApplicationData

You can then access any entity set or action via the '$svc' variable, e.g. to retrieve all HealthCheck counters of the Cumulus application you could issues a request like this:

	PS C:\Users\Administrator> $svc.Utilities.HealthChecks

	Id          : ApplicationStartup
	Description : The system started successfully at '2014-11-08 12:09:31.858+00:00'. ApplicationData.svc OK. SecurityService.svc OK.
	TimeStamp   : 11/8/2014 12:09:31 PM +00:00
	Status      : OK
	Active      : True

	Id          : Database
	Description : Database read/write access OK.
	TimeStamp   : 11/8/2014 12:09:31 PM +00:00
	Status      : OK
	Active      : True

	Id          : Status
	Description : All system components are running OK. Have fun.
	TimeStamp   : 11/8/2014 12:09:31 PM +00:00
	Status      : OK
	Active      : True

	Id          : SystemInformationIpAddress
	Description : 10.0.0.4
	TimeStamp   : 11/8/2014 12:09:31 PM +00:00
	Status      : OK
	Active      : True

	Id          : SystemInformationServerName
	Description : Cumulus
	TimeStamp   : 11/8/2014 12:09:31 PM +00:00
	Status      : OK
	Active      : True

Keep in mind that you have to possess the appropriate permissions to execute this operation (i.e. 'HealthCheckCanRead'). To get health check information about a specific counter you could use the [[Get-HealthCheck]] Cmdlet or the [[Set-HealthCheck]] Cmdlet to set health check information.

Note: Connection to the server and permissions are only check during Cmdlet execution. So even if [[Enter-Server]] does not throw an error it does not mean that the connection to the server was successful. To make sure issue some Cmdlet like [[Get-CumulusHealthCheck -ListAvailable|Get-HealthCheck]] to make sure you can actually communicate with the server.

### MODULE Version

To retrieve the version of the module you can issue a command like this (after the module is loaded):

	PS > $m = Get-Module biz.dfch.PS.Cumulus.Utilities
	PS > $m.Version

	Major  Minor  Build  Revision
	-----  -----  -----  --------
	1      0      0      20141031

## COMMON FUNCTIONALITY

Most of the Cmdlet have a common set of input parameters that can optionally be specified:

[[CommonParameter-Svc]]

[[CommonParameter-As]]

[[CommonParameter-ListAvailable]] (for Get-* Cmdlets)

## ALIASES

[[Connect-Cumulus|Enter-Server]] Performs a login to a Cumulus server.

[[Enter-Cumulus|Enter-Server]] Performs a login to a Cumulus server.

## FUNCTIONS

[[EnterServer]] Performs a login to a Cumulus server.

[[GetAnnouncement]] Retrieves one or more entities from the Announcement entity set.

[[GetAppCategory]] Retrieves one or more entities from the AppCategory entity set.

[[GetAppScreen]] Retrieves one or more entities from the AppScreen entity set.

[[GetAuditTrail]] Retrieves one or more entities from the AuditTrail entity set.

[[GetCommand]] Retrieves one or more entities from the Command entity set.

[[GetComputer]] Retrieves one or more entities from the Computer entity set.

[[GetCredential]] Gets a ManagementCredential from a Cumulus Server.

[[GetDispatchItem]] This Cmdlet assigns a Command or RequestItem to a caller and sets the state of the entity accordingly

[[GetFile]] Retrieves a file from the file store.

[[GetHealthCheck]] Gets the Cumulus status and its connected subsystems.

[[GetIaasGroup]] Retrieves one or more entities from the IaasGroup entity set.

[[GetKeyNameValue]] Retrieves keyed name/value pairs from the Cumulus server.

[[GetLockMutexInternal]] Retrieves one or more entities from the LockMutexInternal entity set.

[[GetManagementCredential]] Retrieves one or more entities from the ManagementCredential entity set.

[[GetManagementUri]] Retrieves one or more entities from the ManagementUri entity set.

[[GetRegion]] Retrieves one or more entities from the Region entity set.

[[GetRequestItem]] Retrieves one or more entities from the RequestItem entity set.

[[GetVlan]] Retrieves one or more entities from the Vlan entity set.

[[RemoveAddress]] Removes an address from the Cumulus database and any attached IPAM backends.

[[RemoveFile]] Removes a file from the file store.

[[RemoveKeyNameValue]] Removes a KNV entry from the KNV store.

[[SetCommand]] This Cmdlet updates a Command entity.

[[SetFile]] Sets or updates a file in the Cumulus file repository.

[[SetHealthCheck]] Updates a health check of creates a new entry.

[[SetIaasGroup]] Creates or updates an IaasGroup.

[[SetKeyNameValue]] Sets or creates a K/N/V entry in Cumulus.

## OTHER FUNCTIONALITY

Not all the functionality of Cumulus is wrapped inside Cmdlets. This is especially true for 'Get' operations. So in case you want to work with an entity set or entity that is not covered by any Cmdlets you can still access and modify them via the DataServiceContext that is accessible via the session global module variable [$biz_dfch_PS_Cumulus_Utilities](../blob/master/biz.dfch.PS.Cumulus.Utilities.psd1#L137). For further information see [[CommonParameter-Svc]].

In addition, there is often no specific 'Remove' Cmdlet. However, this is easy to implement as described in [[Remove-Entity]].