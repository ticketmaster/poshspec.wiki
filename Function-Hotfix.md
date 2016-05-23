# Hotfix

## SYNOPSIS
Test if a Hotfix is installed.

## DESCRIPTION
Test if a Hotfix is installed.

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
BeNullOrEmpty

## EXAMPLES
### -------------------------- EXAMPLE 1 --------------------------

```powershell
Hotfix KB3116900 { Should Not BeNullOrEmpty}
```

### -------------------------- EXAMPLE 2 --------------------------

```powershell
Hotfix KB1112233 { Should BeNullOrEmpty}
```