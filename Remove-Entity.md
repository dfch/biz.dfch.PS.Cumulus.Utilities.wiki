	
NAME
	
    Remove-Entity	
    	
SYNOPSIS
	
    Removes one or more entities from a Cumulus entity set.	
    	
SYNTAX
	
    Remove-Entity [-InputObject] <Object> [-Force] [-svc <Hashtable>] [-As <String>] [-WhatIf] [-Confirm] [<CommonParameters>]	
    	
    Remove-Entity [-Id] <Object> [-EntitySetName] <String> [[-Service] <String>] [-Force] [-svc <Hashtable>] [-As <String>] [-WhatIf] [-Confirm] 	
    [<CommonParameters>]	
    	
    	
DESCRIPTION
	
    Removes one or more entities from the Command entity set.	
    	
    You can retrieve one ore more entities from the entity set by specifying 	
    Id, Name or other properties.	
    	
	
PARAMETERS
	
    -Id <Object>	
        Specifies the id of the entity to remove	
        	
        Required?                    true	
        Position?                    1	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -EntitySetName <String>	
        Specifies the entity set name of the entity to remove	
        	
        Required?                    true	
        Position?                    2	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -Service <String>	
        Specifies the service or container name of the entity to remove	
        	
        Required?                    false	
        Position?                    3	
        Default value                ApplicationData	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -InputObject <Object>	
        Specifies the entity to remove	
        	
        Required?                    true	
        Position?                    1	
        Default value                	
        Accept pipeline input?       true (ByValue)	
        Accept wildcard characters?  false	
        	
    -Force [<SwitchParameter>]	
        Specifies the entity to remove	
        	
        Required?                    false	
        Position?                    named	
        Default value                False	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -svc <Hashtable>	
        Service reference to Cumulus	
        	
        Required?                    false	
        Position?                    named	
        Default value                (Get-Variable -Name $MyInvocation.MyCommand.Module.PrivateData.MODULEVAR -ValueOnly).Services	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -As <String>	
        Specifies the return format of the Cmdlet	
        	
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
	
    The Cmdlet can either remove entities by id or by object reference.	
    See PARAMETERS section on possible inputs.	
        	
    	
    	
    	
OUTPUTS
	
    default | json | json-pretty | xml | xml-pretty	
        	
    	
    	
    	
NOTES
	
    	
    	
        See module manifest for required software versions and dependencies.	
    	
EXAMPLE1
	
    	
    C:\PS>Remove-Entity $entity;	
    	
    	
    Removes an entity.	
    	
    	
    	
    	
    	
EXAMPLE2
	
    	
    C:\PS>Remove-Entity -Id 42 -EntitySetName Command -Confirm;	
    	
    	
    Removes entity with Id 42 from entity set 'Commands' in the default Services 	
    reference. Operation must be confirmed interactively	
    	
    	
    	
    	
    	
EXAMPLE3
	
    	
    C:\PS>Remove-Entity -Id 42 -EntitySetName Command -Service ApplicationData;	
    	
    	
    Removes entity with Id 42 from entity set 'Commands' in the 'ApplicationData' 	
    Services reference.	
    	
    	
    	
    	
    	
EXAMPLE4
	
    	
    C:\PS>Remove-Entity $entity -Force;	
    	
    	
    Remove entity '$entity' even if the entity is in a state other than 'Unchanged'	
    	
    	
    	
    	
    	
EXAMPLE5
	
    	
    C:\PS>$svc.ApplicationData.Commands |? Status -eq 'FAILED' | Remove-Entity -Confirm:$false;	
    	
    	
    Retrieves all Commands with Status 'FAILED'.	
    	
    	
    	
    	
    	
EXAMPLE6
	
    	
    C:\PS>Remove-Entity -Id 1,2,3,4 -EntitySetName Commands -Confirm:$false;	
    	
    	
    Retrieves all Command entities with Id 1,2,3,4.	
    	
    	
    	
    	
    	
    	
RELATED LINKS
	
    Online Version: http://dfch.biz/biz/dfch/PS/Cumulus/Utilities/Remove-Entity/ 	
	
	
	
	
