# DnsHost

**SYNOPSIS**
>Test DNS resolution to a host.
   
**SYNTAX**
>     DnsHost [-Name] <String> [-Should] <ScriptBlock> [<CommonParameters>]
        
**DESCRIPTION**
>Test DNS resolution to a host.
    
**PARAMETERS**
>     -Name <String>
>         The hostname to resolve in DNS.
>         
>     -Should <ScriptBlock>
>         A Script Block defining a Pester Assertion.
>         
>     <CommonParameters>
>         This cmdlet supports the common parameters: Verbose, Debug,
>         ErrorAction, ErrorVariable, WarningAction, WarningVariable,
>         OutBuffer, PipelineVariable, and OutVariable. For more information, see 
>         about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 
    
**EXAMPLE 1**    
>    `PS C:\>DnsHost nonexistenthost.mymadeupdomain.tld { should be $null }    `

**EXAMPLE 2**
>    `PS C:\>DnsHost www.google.com { should not be $null }` 