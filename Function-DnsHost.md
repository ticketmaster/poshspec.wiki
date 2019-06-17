# DnsHost

## SYNOPSIS

Test DNS resolution to a host.

## DESCRIPTION

Test DNS resolution to a host.

## PARAMETERS

### Target [String]

```powershell
[Parameter(
  Mandatory = $true,
  Position = 2,
  ParameterSetName = 'Set 1')]
```

### Should [ScriptBlock]

```powershell
[Parameter(
  Mandatory = $true,
  Position = 3,
  ParameterSetName = 'Set 1')]
```

## Assertions

-Be

## EXAMPLES
### -------------------------- EXAMPLE 1 --------------------------

```powershell
dnshost nonexistenthost.mymadeupdomain.tld { should -Be $null }
```

### -------------------------- EXAMPLE 2 --------------------------

```powershell
dnshost www.google.com { should -Not -Be $null }
```
