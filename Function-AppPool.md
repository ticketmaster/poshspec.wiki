# AppPool

## SYNOPSIS

Test an IIS Application Pool.

## DESCRIPTION

Use To determine if an IIS Application Pool is Running and validate various properties.

## PARAMETERS

### Target [String]

The name of the App Pool to be Tested.

```powershell
[Parameter(Mandatory, Position=1, ParameterSetName="Default")]
[Parameter(Mandatory, Position=1, ParameterSetName="Property")]
[Alias("Path")]
```

### Property [String]

The Property to be expanded. If ommitted, Property will default to status. Can handle nested objects within properties.

```powershell
[Parameter(Position=2, ParameterSetName="Property")]
```

### Should [ScriptBlock]

A Script Block defining a Pester Assertion.

```powershell
[Parameter(Mandatory, Position=2, ParameterSetName="Default")]
[Parameter(Mandatory, Position=3, ParameterSetName="Property")]
```

## Assertions

Assertions: -Be

## EXAMPLES

### -------------------------- EXAMPLE 1 --------------------------

```powershell
AppPool TestSite { Should -Be Started }
```

### -------------------------- EXAMPLE 2 --------------------------

```powershell
AppPool TestSite ManagedPipelineMode { Should -Be 'Integrated' }
```

### -------------------------- EXAMPLE 3 --------------------------

```powershell
AppPool TestSite ProcessModel.IdentityType { Should -Be 'ApplicationPoolIdentity' }
```
