# Interface

## SYNOPSIS
Test a local network interface.

## DESCRIPTION
Test a local network interface and optionally and specific property.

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
interface ethernet0 { should not BeNullOrEmpty }
```

### -------------------------- EXAMPLE 2 --------------------------

```powershell
interface ethernet0 status { should be 'up' }
```

### -------------------------- EXAMPLE 3 --------------------------

```powershell
Interface Ethernet0 linkspeed { should be '1 gbps' }
```

### -------------------------- EXAMPLE 4 --------------------------

```powershell
Interface Ethernet0 macaddress { should be '00-0C-29-F2-69-DD' }
```