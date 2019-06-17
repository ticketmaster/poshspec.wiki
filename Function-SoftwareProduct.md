# SoftwareProduct

## SYNOPSIS

Test the installed Software Packages.

## DESCRIPTION

Test the Existance of a Software Package or the Value of a given Property.

## PARAMETERS

### Target [String]

```powershell
[Parameter(
  Mandatory = $true,
  Position = 1,
  ParameterSetName = 'Set 1')]
```

### Property [String]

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

Be, BeExactly, Exist, Match, MatchExactly

## EXAMPLES

### -------------------------- EXAMPLE 1 --------------------------

```powershell
SoftwareProduct 'Microsoft .NET Framework 4.6.1' { Should Exist }
```

### -------------------------- EXAMPLE 2 --------------------------

```powershell
SoftwareProduct 'Microsoft SQL Server 2016' DisplayVersion { Should Be 13.0.1100.286  }
```

### -------------------------- EXAMPLE 3 --------------------------

```powershell
SoftwareProduct 'IIS 10.0 Express' InstallLocation { Should Match 'C:\Program Files (x86)' }  
```
