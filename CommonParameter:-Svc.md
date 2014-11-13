DESCRIPTION

Most of the Cmdlets accept an optional parameter 'svc' that lets you specify a hashtable containing a reference to the DataServiceContext of the application. By default this parameter is resolved from the [module manifest](../blob/master/biz.dfch.PS.Cumulus.Utilities.psd1#L138) where the [[Enter-Server]] Cmdlet saves the refernces upon first execution.

However, if you want to communicate with different Cumulus application servers directly (e.g. bypassing the load balancer) you could create separate service references and pass it to the Cmdlets. This might make sense when you want to check the HealthCheck of separate application servers with [[Get-HealthCheck]]. Or you could also use this to transfer data from a integration to a production system (via CI/CD cycle).

DEFINITION

	[Parameter(Mandatory = $false)]
	[Alias("Services")]
	[hashtable] $svc = (Get-Variable -Name $MyInvocation.MyCommand.Module.PrivateData.MODULEVAR -ValueOnly).Services

The '$svc' is actually just a hashtable referencing the session global module variable:

	PS > $svc
	Name            Value
	----            -----
	SecurityData    CumulusWrapper.SecurityData.SecurityData
	Utilities       CumulusWrapper.Utilities.Utilities
	ApplicationData CumulusWrapper.ApplicationData.ApplicationData

	PS > $biz_dfch_PS_Cumulus_Utilities.Services
	Name            Value
	----            -----
	SecurityData    CumulusWrapper.SecurityData.SecurityData
	Utilities       CumulusWrapper.Utilities.Utilities
	ApplicationData CumulusWrapper.ApplicationData.ApplicationData

	PS > $biz_dfch_PS_Cumulus_Utilities.Services.GetType()
	IsPublic IsSerial Name      BaseType
	-------- -------- ----      --------
	True     True     Hashtable System.Object

USAGE

	$svc1 = Enter-Cumulus https://appserver1;
	Get-HealthCheck Status -Svc $svc1;

	$svc2 = Enter-Cumulus https://appserver2;
	Get-HealthCheck Status -Svc $svc2;