# File

## SYNOPSIS
Test a File.

## DESCRIPTION
Test the Existance or Contents of a File.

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
Exist and Contain

## EXAMPLES
### -------------------------- EXAMPLE 1 --------------------------

```powershell
File C:\inetpub\wwwroot\iisstart.htm { Should Exist }
```

### -------------------------- EXAMPLE 2 --------------------------

```powershell
File C:\inetpub\wwwroot\iisstart.htm { Should Contain 'text-align:center' }
```