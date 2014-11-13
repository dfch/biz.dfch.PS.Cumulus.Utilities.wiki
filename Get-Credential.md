	
NAME
	
    Get-CumulusCredential	
    	
SYNOPSIS
	
    Gets a ManagementCredential from a Cumulus Server.	
    	
SYNTAX
	
    Get-CumulusCredential [-svc <Hashtable>] [-ListAvailable] [<CommonParameters>]	
    	
    Get-CumulusCredential [-Name] <String> [-svc <Hashtable>] [-UnScramble] [-As <String>] [<CommonParameters>]	
    	
    Get-CumulusCredential [-ManagementCredential] <ManagementCredential> [-svc <Hashtable>] [-UnScramble] [-As <String>] [<CommonParameters>]	
    	
    Get-CumulusCredential -ScrambledPassword <String> [-svc <Hashtable>] [-As <String>] [<CommonParameters>]	
    	
    	
DESCRIPTION
	
    Gets a ManagementCredential from a Cumulus Server.	
    	
    Retrieves a ManagementCredential and decrypts the password if the caller has the 'ManagementCredentialHelperCanRead' permission.	
    	
	
PARAMETERS
	
    -Name <String>	
        The name of the ManagementCredential entity.	
        	
        Required?                    true	
        Position?                    1	
        Default value                	
        Accept pipeline input?       true (ByValue)	
        Accept wildcard characters?  false	
        	
    -ManagementCredential <ManagementCredential>	
        A ManagementCredential you have retrieved by returning entities from the ApplicationData.ManagementCredentials entity set.	
        	
        Required?                    true	
        Position?                    1	
        Default value                	
        Accept pipeline input?       true (ByValue)	
        Accept wildcard characters?  false	
        	
    -ScrambledPassword <String>	
        	
        Required?                    true	
        Position?                    named	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -svc <Hashtable>	
        	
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
        	
    -UnScramble [<SwitchParameter>]	
        	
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
	
    You can either specify a name of a ManagementCredential or a complete ManagementCredential entity.	
        	
    	
    	
    	
OUTPUTS
	
    default | json | json-pretty | xml | xml-pretty | PSCredential | Clear	
        	
    	
    	
    	
NOTES
	
    	
    	
        See module manifest for dependencies and further requirements.	
    	
EXAMPLE1
	
    	
    C:\PS>List all available ManagementCredential. Same as if you specified '-ListAvailable'.	
    	
    	
    Get-CumulusCredential	
    	
    CumulusAdmin	
    CumulusDatabase	
    CumulusService	
    CumulusWorker01	
    Test-HealthCheck	
    	
    	
    	
    	
    	
EXAMPLE2
	
    	
    C:\PS>Get a ManagementCredential and return it as the native object.	
    	
    	
    $mc = Get-CumulusCredential Test-HealthCheck	
    $mc.GetType()	
    	
    IsPublic IsSerial Name                       BaseType	
    -------- -------- ----                       --------
	
    True     False    ManagementCredentialHelper System.Object	
    	
    $mc	
    	
    Id          : 4005	
    Name        : Test-HealthCheck	
    Description : Test-HealthCheck	
    Username    : Test-HealthCheck	
    Password    : Test-HealthCheck	
    Created     : 8/10/2014 8:11:31 PM	
    CreatedBy   : SERVER1\Administrator	
    Modified    : 8/10/2014 8:11:31 PM	
    ModifiedBy  : SERVER1\Administrator	
    	
    	
    	
    	
    	
EXAMPLE3
	
    	
    C:\PS>Get a ManagementCredential and return it as a PSCredential object.	
    	
    	
    $cred = Get-CumulusCredential Test-HealthCheck -As PSCredential	
    $cred.GetType()	
    	
    IsPublic IsSerial Name         BaseType	
    -------- -------- ----         --------
	
    True     True     PSCredential System.Object	
    	
    	
    	
    	
    	
EXAMPLE4
	
    	
    C:\PS>Get a ManagementCredential and return it as a json pretty-printed string.	
    	
    	
    Get-CumulusCredential Test-HealthCheck -As json-pretty	
    {
	
      "Id":  4005,	
      "Name":  "Test-HealthCheck",	
      "Description":  "Test-HealthCheck",	
      "Username":  "Test-HealthCheck",	
      "Password":  "Test-HealthCheck",	
      "Created":  "\/Date(1407694291744)\/",	
      "CreatedBy":  "SERVER1\\Administrator",	
      "Modified":  "\/Date(1407694291744)\/",	
      "ModifiedBy":  "SERVER1\\Administrator"	
    }
	
    	
    	
    	
    	
    	
    	
RELATED LINKS
	
    Online Version: http://dfch.biz/PS/Cumulus/Utilities/Get-Credential/ 	
	
	
	
	
