# WebSiteBinding

## SYNOPSIS

Test Binding of Web Site

## DESCRIPTION

Used To Determine if Website is Running Desired Binding

## PARAMETERS

### Target [String]

```powershell
[Parameter(
  Mandatory = $true,
  Position = 1,
  ParameterSetName = 'Set 1')]
```

### Qualifier [string]

```powershell
[Parameter(
  Mandatory = $true,
  Position = 2,
  ParameterSetName = 'Set 1')]
```

### Property [String]

```powershell
[Parameter(
  Mandatory = $true,
  Position = 3,
  ParameterSetName = 'Set 1')]
```

### Should [ScriptBlock]

```powershell
[Parameter(
  Mandatory = $true,
  Position = 4,
  ParameterSetName = 'Set 1')]
```


## Assertions

Match, Be

## EXAMPLES

### -------------------------- EXAMPLE 1 --------------------------

```powershell
WebSite TestSite http protocol { Should be "http" }
```

### -------------------------- EXAMPLE 2 --------------------------

```powershell
WebSite TestSite https bindingInformation { Should match '443' }
```

### -------------------------- EXAMPLE 3 --------------------------

```powershell
WebSite TestSite https sslFlags { Should be 1 }
```
