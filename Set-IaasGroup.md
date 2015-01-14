
NAME

    Set-CumulusIaasGroup
    
SYNOPSIS

    Creates or updates an IaasGroup.
    
SYNTAX

    Set-CumulusIaasGroup [-DatacenterName] <String> [-ClusterName] <String> [-Site] <String> [-Tiering] <String> [-Type <String>] [-Version <Int32>] 
    [-CreateIfNotExist] [-ExcludedDatastores <String[]>] [-ExcludedNetworks <String[]>] [-svc <Hashtable>] [-As <String>] [-WhatIf] [-Confirm] 
    [<CommonParameters>]
    
    Set-CumulusIaasGroup [-Name] <String> [-DatacenterName] <String> [-ClusterName] <String> [-Site] <String> [-Tiering] <String> [-Type <String>] [-Version 
    <Int32>] [-CreateIfNotExist] [-ExcludedDatastores <String[]>] [-ExcludedNetworks <String[]>] [-svc <Hashtable>] [-As <String>] [-WhatIf] [-Confirm] 
    [<CommonParameters>]
    
    Set-CumulusIaasGroup [-mu] <ManagementUri> [-DatacenterName] <String> [-ClusterName] <String> [-Site] <String> [-Tiering] <String> [-Type <String>] 
    [-Version <Int32>] [-CreateIfNotExist] [-ExcludedDatastores <String[]>] [-ExcludedNetworks <String[]>] [-svc <Hashtable>] [-As <String>] [-WhatIf] 
    [-Confirm] [<CommonParameters>]
    
    
DESCRIPTION

    Creates or updates an IaasGroup.
    
    This Cmdlet is not a typical 'Set'-Cmdlet as it not just sets (or creates) 
    the contents of an IaasGroup
    

PARAMETERS

    -Name <String>
        The name of the vCenter to process.
        
        Required?                    true
        Position?                    1
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -mu <ManagementUri>
        The ManagementUri object of the vCenter to process.
        
        Required?                    true
        Position?                    1
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -DatacenterName <String>
        The name of the DataCenter to process.
        
        Required?                    true
        Position?                    2
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ClusterName <String>
        The name of the Cluster to process. This will be the name of the IaasGroup to create or update.
        
        Required?                    true
        Position?                    3
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Site <String>
        A site name for this IaasGroup.
        
        Required?                    true
        Position?                    4
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Tiering <String>
        A tiering level for this IaasGroup.
        
        Required?                    true
        Position?                    5
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Type <String>
        Specifies the IaasGroup type to set or update
        
        Required?                    false
        Position?                    named
        Default value                vCenter
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Version <Int32>
        Specifies the IaasGroup version set or update
        
        Required?                    false
        Position?                    named
        Default value                1
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -CreateIfNotExist [<SwitchParameter>]
        Specify this switch to create a new IaasGroup if no existing is found.
        
        Required?                    false
        Position?                    named
        Default value                False
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ExcludedDatastores <String[]>
        An array of regular expressions that will be matched against the datastore display names that should be skipped from import.
        
        Required?                    false
        Position?                    named
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -ExcludedNetworks <String[]>
        An array of regular expressions that will be matched against the network display names that should be skipped from import.
        
        Required?                    false
        Position?                    named
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -svc <Hashtable>
        A reference to the array of DataServiceContexts.
        
        Required?                    false
        Position?                    named
        Default value                (Get-Variable -Name $MyInvocation.MyCommand.Module.PrivateData.MODULEVAR -ValueOnly).Services
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -As <String>
        Specify the return format of this Cmdlet (e.g. json or xml output).
        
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

    
    
        See module manifest for dependencies and requirements.
    
EXAMPLE1

    
    C:\PS>Create or update a vCenter type IaasGroup (default) with name "Cluster01" by specifying vCenter, Datastore, Cluster. All networks with name 
    containing "local" will be skipped, as well as all datastores with either "vMotion", "Console", or "Mangement". Name of IaasGroup will be ABC and will 
    have a Tiering level of GOLD.
    
    
    Set-IaasGroup -Name vCenter1 -Site ABC -Tiering GOLD -Datacenter "Datacenter01" -Cluster "Cluster01" -CreateIfNotExist -ExcludedNetworks 
    @("vMotion","Management","Console") -ExcludedDatastores @("local")
    
    
    
    
    
EXAMPLE2

    
    C:\PS>Similar as previous example but by specifying IaasGroup type and version explicitly. In addition there is not blacklist specified so all networks 
    and datastores are possible for import. Cmdlet will fail if the IaasGroup does not already exist.
    
    
    Set-IaasGroup -Name vCenter1 -Site ABC -Tiering GOLD -Datacenter "Datacenter01" -Cluster "Cluster01" -Type vCenter -Version 3
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/Cumulus/Utilities/Set-IaasGroup/ 




