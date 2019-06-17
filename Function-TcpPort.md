# TcpPort

## SYNOPSIS

Test a a Tcp Port.

## DESCRIPTION

Test that a Tcp Port is listening and optionally validate any TestNetConnectionResult property.

## PARAMETERS

### Target [String]

```powershell
[Parameter(
  Mandatory = $true,
  Position = 2,
  ParameterSetName = 'Set 1')]
```

### Qualifier [String]

```powershell
[Parameter(
  Mandatory = $true,
  Position = 3,
  ParameterSetName = 'Set 1')]
```

### Property [String]

```powershell
[Parameter(
  Mandatory = $true,
  Position = 4,
  ParameterSetName = 'Set 1')]
```

### Should [ScriptBlock]

```powershell
[Parameter(
  Mandatory = $true,
  Position = 5,
  ParameterSetName = 'Set 1')]
```

## Assertions

 Be, BeExactly, Match, MatchExactly

## EXAMPLES

### -------------------------- EXAMPLE 1 --------------------------

```powershell
TcpPort localhost 80 PingSucceeded  { Should Be $true }
```

### -------------------------- EXAMPLE 2 --------------------------

```powershell
TcpPort localhost 80 TcpTestSucceeded { Should Be $true }
```
