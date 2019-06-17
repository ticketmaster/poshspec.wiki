# LocalUser

## SYNOPSIS

Test if a local user exists and is enabled.

## DESCRIPTION

Uses the `Win32_UserAccount` class to test if a local user exists and is enabled.

## PARAMETERS

### Target [String]

The local user name to test for. Eg 'Guest'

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
LocalUser 'Guest' { Should -Not -BeNullOrEmpty }
```

### -------------------------- EXAMPLE 2 --------------------------

```powershell
LocalUser 'Guest' Disabled { Should -Be $true }
```

### -------------------------- EXAMPLE 3 --------------------------

```powershell
LocalUser 'Administrator' Enabled { Should -Be $true }
```
