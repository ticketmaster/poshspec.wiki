# Service

## SYNOPSIS
Test a Service.

## DESCRIPTION
Test the Status of a given Service.

## PARAMETERS

### Target [String]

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
Only validates the Status property. Assertions: Be

## EXAMPLES
### -------------------------- EXAMPLE 1 --------------------------

```powershell
Service w32time { Should Be Running }
```

### -------------------------- EXAMPLE 2 --------------------------

```powershell
Service bits { Should Be Stopped }
```