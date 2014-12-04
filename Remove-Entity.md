For most entity types Cumulus does not provide a dedicated Cmdlet to remove entities. However, this is actually very simple to do, as the following lines illustrate:

	PS > Import-Module biz.dfch.PS.Cumulus.Utilities
	PS > $svc = Enter-Cumulus
	PS > # instead of the previous commands, you could also just execute:
	PS > # Import-Module biz.dfch.PS.Cumulus.Start
	PS > $svc.ApplicationData.ManagementUris |? Name -eq 'ITT-ESXVC-001';
	PS > $mu = $svc.ApplicationData.ManagementUris |? Name -eq 'ITT-ESXVC-001';
	PS > $mu | Select -Property Name, Description, Created, Modified

	Name          Description Created                     Modified
	----          ----------- -------                     --------
	ITT-ESXVC-001 myvCenter1  7/31/2014 4:39:33 PM +00:00 10/29/2014 5:22:38 PM +00:00

	PS > $svc.ApplicationData.DeleteObject($mu);
	PS > $r = $svc.ApplicationData.SaveChanges();
	PS > $r.GetType()

	IsPublic IsSerial Name                                     BaseType
	-------- -------- ----                                     --------
	True     False    DataServiceResponse                      System.Object

	PS > $r.StatusCode
	204

1. You actually first have to grab the requested entity, sometimes there is a special "Get-Cmdlet" available for that, like [[Get-Credential]]
1. You then "remove" the object via [DeleteObject](http://msdn.microsoft.com/en-us/library/system.data.services.client.dataservicecontext.deleteobject) from the local entity cache which you can manually view by issuing the following command:

	```PS > $svc.ApplicationData.Entities```

1. You then have to commit the changes to the Cumulus server, by executing [SaveChanges](http://msdn.microsoft.com/en-us/library/cc647016).
1. Optionally you can inspect the result, usually a StatusCode of HTTP 204 is returned.