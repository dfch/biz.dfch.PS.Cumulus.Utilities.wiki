
NAME

    New-CumulusAddress
    
SYNOPSIS

    Creates a new IP address
    
SYNTAX

    New-CumulusAddress [-Name] <String> [[-Value] <IPAddress>] [-Description <String>] [-Type <String>] [-Status <String>] -VlanName <String> [-svc 
    <Hashtable>] [-As <String>] [<CommonParameters>]
    
    
DESCRIPTION

    Creates a new IP address
    
    Creates a new IP address in Cumulus and in its connected backend IPAM and DNS 
    systems. If specified VLAN name does not exist an error is thrown. If the an 
    IP Address is specified as value and it already exists an error is thrown.
    

PARAMETERS

    -Name <String>
        Specifies the name of the new IP address
        
        Required?                    true
        Position?                    1
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Value <IPAddress>
        Specfies the value of the new IP address. Currently only IPv4 supported
        
        Required?                    false
        Position?                    2
        Default value                0.0.0.0
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Description <String>
        Specifies the description of the new address
        
        Required?                    false
        Position?                    named
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Type <String>
        Specifies the address type to create. Currently only 'fixedaddress' supported
        
        Required?                    false
        Position?                    named
        Default value                fixedaddress
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Status <String>
        Specifies the status of the new address. Currently only 'Allocated' supported
        
        Required?                    false
        Position?                    named
        Default value                Allocated
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -VlanName <String>
        Specifies the name of Vlan from which the address should be allocated
        
        Required?                    true
        Position?                    named
        Default value                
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
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer and OutVariable. For more information, see 
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 
    
INPUTS

    
OUTPUTS

    
NOTES

    
    
        See module manifest for dependencies and further requirements.
    
EXAMPLE1

    
    C:\PS>$address = New-Address -Name Server42 -Description 'This is a new server entry' -VlanName 'VAR000'
    
    
    $address
    
    Id           : 31337
    Name         : Server42
    Value        : 192.0.2.15
    Description  : This is a new server entry
    Reference    : fixedaddress/496ca00323a7405781d25212cd17e6ee10.243.56.110/default
    Type         : fixedaddress
    Status       : Allocated
    Address_Vlan : 000
    
    This creates a new entry 'Server42' in the VLAN 'VAR000' and assigns the next available IP address to it
    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/Cumulus/Utilities/New-Address/ 




