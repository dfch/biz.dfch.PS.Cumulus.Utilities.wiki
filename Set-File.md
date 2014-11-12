	
NAME
	
    Set-CumulusFile	
    	
SYNOPSIS
	
    Sets or updates a file in the Cumulus file repository.	
    	
SYNTAX
	
    Set-CumulusFile [[-Name] <String>] [-Path] <FileInfo> [[-Description] <String>] [-Version <Int32>] [-svc <Hashtable>] [-As <String>] 	
    [-WhatIf] [-Confirm] [<CommonParameters>]	
    	
    Set-CumulusFile [[-Name] <String>] [[-Value] <String>] [[-Checksum] <String>] [[-Description] <String>] [-Version <Int32>] [-svc 	
    <Hashtable>] [-As <String>] [-WhatIf] [-Confirm] [<CommonParameters>]	
    	
    	
DESCRIPTION
	
    Sets or updates a file in the Cumulus file repository. Set-File writes arbitrary data to the Cumulus file repository. You can either 	
    specify a path to a file to upload the contents of a file or a string value. Upon insert or update the Cumulus server calculates a checksum 	
    of the contents uploaded. You can also just specify a checksum without a value to only keep track of checksums (for larger external files). 	
    If an entry with the same name already exists in the file repository a new entry with an incremented version is automatically created.	
    	
	
PARAMETERS
	
    -Name <String>	
        	
        Required?                    false	
        Position?                    1	
        Default value                $Path.Name	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -Value <String>	
        	
        Required?                    false	
        Position?                    2	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -Checksum <String>	
        	
        Required?                    false	
        Position?                    3	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -Path <FileInfo>	
        	
        Required?                    true	
        Position?                    2	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -Description <String>	
        	
        Required?                    false	
        Position?                    3	
        Default value                [String]::Empty	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -Version <Int32>	
        	
        Required?                    false	
        Position?                    named	
        Default value                0	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -svc <Hashtable>	
        	
        Required?                    false	
        Position?                    named	
        Default value                (Get-Variable -Name $MyInvocation.MyCommand.Module.PrivateData.MODULEVAR -ValueOnly).Services	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -As <String>	
        	
        Required?                    false	
        Position?                    named	
        Default value                default	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -WhatIf [<SwitchParameter>]	
        	
        Required?                    false	
        Position?                    named	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -Confirm [<SwitchParameter>]	
        	
        Required?                    false	
        Position?                    named	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    <CommonParameters>	
        This cmdlet supports the common parameters: Verbose, Debug,	
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,	
        OutBuffer and OutVariable. For more information, see 	
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 	
    	
INPUTS
	
    	
OUTPUTS
	
    	
NOTES
	
    	
    	
        See module manifest for required software versions and dependencies at: 	
        http://dfch.biz/PS/Cumulus/Utilities/biz.dfch.PS.Cumulus.Utilities.psd1/	
    	
EXAMPLE1
	
    	
    C:\PS>Creates or updates a file name 'myFile' with contents from path 'G:\Github\biz.dfch.PS.Cumulus.Utilities\Set-File.ps1'. Version is 	
    automatically incremented if file entity already exists.	
    	
    	
    $r = Set-CumulusFile myFile -Path G:\Github\biz.dfch.PS.Cumulus.Utilities\Set-File.ps1	
    $r.Descriptor.Entity	
    	
    Id          : 7011	
    Name        : myFile	
    Version     : 2	
    Description :	
    Value       : [...]	
    Checksum    : 7E-3A-A8-31-E7-D9-E1-01-1E-7C-A3-3A-A5-29-6D-0C-6F-78-0B-2D-48-3A-75-D2-F9-EE-62-A8-E2-38-12-1D	
    CreatedBy   : SERVER1\Edgar.Schnittenfittich	
    Created     : 11/12/2014 8:33:25 AM +00:00	
    ModifiedBy  : SERVER1\Edgar.Schnittenfittich	
    Modified    : 11/12/2014 8:33:25 AM +00:00	
    RowVersion  : {0, 0, 0, 0...}	
    	
    POST http://cumulus/ApplicationData.svc/Files HTTP/1.1	
    DataServiceVersion: 3.0;NetFx	
    MaxDataServiceVersion: 3.0;NetFx	
    Content-Type: application/json;odata=minimalmetadata	
    Accept: application/json;odata=minimalmetadata	
    Accept-Charset: UTF-8	
    User-Agent: Microsoft ADO.NET Data Services	
    Host: cumulus	
    Content-Length: 6570	
    Expect: 100-continue	
    	
    {
	
        "odata.type": "LightSwitchApplication.File",	
        "Checksum": null,	
        "Created": null,	
        "CreatedBy": null,	
        "Description": "",	
        "Id": 0,	
        "Modified": null,	
        "ModifiedBy": null,	
        "Name": "myFile",	
        "RowVersion": null,	
        "Value": "[...]",	
        "Version": 0	
    }
	
    	
    	
    	
    	
    	
EXAMPLE2
	
    	
    C:\PS>Creates or updates a file name 'myFile' with contents value string ("Hello, world`r`n"). Version is automatically incremented if file 	
    entity already exists.	
    	
    	
    $r = Set-CumulusFile myFile -Value 'Write-Host "Hello, world`r`n"'	
    $r.Descriptor.Entity	
    	
    	
    Id          : 7012	
    Name        : myFile	
    Version     : 3	
    Description :	
    Value       : Write-Host "Hello, world`r`n"	
    Checksum    : A0-36-A8-C1-8E-8D-E3-14-28-A0-8A-D5-68-6E-E6-2C-C0-45-FC-4C-CE-4D-CE-30-F1-36-96-BC-04-90-A1-09	
    CreatedBy   : SERVER1\Edgar.Schnittenfittich	
    Created     : 11/12/2014 8:34:22 AM +00:00	
    ModifiedBy  : SERVER1\Edgar.Schnittenfittich	
    Modified    : 11/12/2014 8:34:22 AM +00:00	
    RowVersion  : {0, 0, 0, 0...}	
    	
    POST http://cumulus/ApplicationData.svc/Files HTTP/1.1	
    DataServiceVersion: 3.0;NetFx	
    MaxDataServiceVersion: 3.0;NetFx	
    Content-Type: application/json;odata=minimalmetadata	
    Accept: application/json;odata=minimalmetadata	
    Accept-Charset: UTF-8	
    User-Agent: Microsoft ADO.NET Data Services	
    Host: cumulus	
    Content-Length: 238	
    Expect: 100-continue	
    	
    {
	
        "odata.type": "LightSwitchApplication.File",	
        "Checksum": null,	
        "Created": null,	
        "CreatedBy": null,	
        "Description": "",	
        "Id": 0,	
        "Modified": null,	
        "ModifiedBy": null,	
        "Name": "myFile",	
        "RowVersion": null,	
        "Value": "Write-Host \"Hello, world`r`n\"","Version":0	
    }
	
    	
    	
    	
    	
    	
EXAMPLE3
	
    	
    C:\PS>Creates or updates a file name 'myLargeIsoFile' with no contents but specify a checksum instead. Version is automatically incremented 	
    if file entity already exists.	
    	
    	
    $r = Set-CumulusFile myLargeIsoFile -Description "Actual file is at \\CORPORATE\Share1\myLargeIso.iso" -Checksum 	
    7E-3A-A8-31-E7-D9-E1-01-1E-7C-A3-3A-A5-29-6D-0C-6F-78-0B-2D-48-3A-75-D2-F9-EE-62-A8-E2-38-12-1D
	
    $r.Descriptor.Entity	
    	
    	
    Id          : 7013	
    Name        : myLargeIsoFile	
    Version     : 0	
    Description : Actual file is at \\CORPORATE\Share1\myLargeIso.iso	
    Value       :	
    Checksum    : 7E-3A-A8-31-E7-D9-E1-01-1E-7C-A3-3A-A5-29-6D-0C-6F-78-0B-2D-48-3A-75-D2-F9-EE-62-A8-E2-38-12-1D	
    CreatedBy   : SERVER1\Edgar.Schnittenfittich	
    Created     : 11/12/2014 8:35:48 AM +00:00	
    ModifiedBy  : SERVER1\Edgar.Schnittenfittich	
    Modified    : 11/12/2014 8:35:48 AM +00:00	
    RowVersion  : {0, 0, 0, 0...}	
    	
    POST http://cumulus/ApplicationData.svc/Files HTTP/1.1	
    DataServiceVersion: 3.0;NetFx	
    MaxDataServiceVersion: 3.0;NetFx	
    Content-Type: application/json;odata=minimalmetadata	
    Accept: application/json;odata=minimalmetadata	
    Accept-Charset: UTF-8	
    User-Agent: Microsoft ADO.NET Data Services	
    Host: cumulus	
    Content-Length: 363	
    Expect: 100-continue	
    	
    {
	
        "odata.type": "LightSwitchApplication.File",	
        "Checksum": "7E-3A-A8-31-E7-D9-E1-01-1E-7C-A3-3A-A5-29-6D-0C-6F-78-0B-2D-48-3A-75-D2-F9-EE-62-A8-E2-38-12-1D",	
        "Created": null,	
        "CreatedBy": null,	
        "Description": "Actual file is at \\\\CORPORATE\\Share1\\myLargeIso.iso",	
        "Id": 0,	
        "Modified": null,	
        "ModifiedBy": null,	
        "Name": "myLargeIsoFile",	
        "RowVersion": null,	
        "Value": "",	
        "Version": 0	
    }
	
    	
    	
    	
    	
    	
    	
RELATED LINKS
	
    Online Version: http://dfch.biz/PS/Cumulus/Utilities/Set-File/ 	
	
	
	
	
