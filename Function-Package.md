# Package

## SYNOPSIS
Test for installed package.

## DESCRIPTION
Test that a specified package is installed.

## PARAMETERS

### Target [String]

```powershell
[Parameter(
  Mandatory = $true,
  Position = 2)]
```

### Property [String]

```powershell
[Parameter(
  Position = 3,
  ParameterSetName = 'Set 2')]
```

### Should [ScriptBlock]

```powershell
[Parameter(
  Mandatory = $true,
  Position = 3,
  ParameterSetName = 'Set 1')]
[Parameter(
  Mandatory = $true,
  Position = 4,
  ParameterSetName = 'Set 2')]
```

## Assertions
Be, BeNullOrEmpty

## EXAMPLES
### -------------------------- EXAMPLE 1 --------------------------

```powershell
package 'Microsoft Visual Studio Code' { should not BeNullOrEmpty }
```

### -------------------------- EXAMPLE 2 --------------------------

```powershell
package 'Microsoft Visual Studio Code' version { should be '1.1.0' }
```

### -------------------------- EXAMPLE 3 --------------------------

```powershell
package 'NonExistentPackage' { should BeNullOrEmpty }
```
