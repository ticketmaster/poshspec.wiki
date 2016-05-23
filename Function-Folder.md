# Folder

## SYNOPSIS
Test if a folder exists.

## DESCRIPTION
Test if a folder exists.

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
Exist

## EXAMPLES
### -------------------------- EXAMPLE 1 --------------------------

```powershell
folder $env:ProgramData { should exist }
```

### -------------------------- EXAMPLE 2 --------------------------

```powershell
folder C:\badfolder { should not exist }
```
