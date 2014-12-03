	
NAME
	
    Set-Command	
    	
SYNOPSIS
	
    This Cmdlet updates a Command entity.	
    	
SYNTAX
	
    Set-Command [-Command] <Object> [-Description <String>] [-Parameters <String>] [-Status <String>] [-svc <Object>] [<CommonParameters>]	
    	
    Set-Command [-CommandId] <Int32> [-Description <String>] [-Parameters <String>] [-Status <String>] [-svc <Object>] [<CommonParameters>]	
    	
    	
DESCRIPTION
	
    This Cmdlet updates a Command entity.	
        	
    The Cmdlet allows the modification of either Description, Parameters or Status property.	
    	
	
PARAMETERS
	
    -Command <Object>	
        Specifies a Command entity to update	
        	
        Required?                    true	
        Position?                    1	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -CommandId <Int32>	
        Specifies the id of a Command entity to update	
        	
        Required?                    true	
        Position?                    1	
        Default value                0	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -Description <String>	
        Specifies the new description contents of the given Command entity	
        	
        Required?                    false	
        Position?                    named	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -Parameters <String>	
        Specifies the new Status contents of the given Command entity	
        	
        Required?                    false	
        Position?                    named	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -Status <String>	
        Specifies the new Status contents of the given Command entity	
        	
        Required?                    false	
        Position?                    named	
        Default value                	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -svc <Object>	
        Specifies the reference to the Cumulus service reference	
        	
        Required?                    false	
        Position?                    named	
        Default value                $biz_dfch_PS_Cumulus_Utilities.Services	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    <CommonParameters>	
        This cmdlet supports the common parameters: Verbose, Debug,	
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,	
        OutBuffer and OutVariable. For more information, see 	
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 	
    	
INPUTS
	
    	
OUTPUTS
	
    	
    	
RELATED LINKS
	
	
	
	
	
