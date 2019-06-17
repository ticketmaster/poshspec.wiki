# Share

## SYNOPSIS

Test if a share exists.

## DESCRIPTION

Uses the `Win32_Share` WMI class to test if a share exists.

## PARAMETERS

### Target [String]

The share name to test for. Eg 'C$' or 'MyShare'.

```powershell
[Parameter(Mandatory, Position=1)]
[Alias('Name')]
```

### Should [ScriptBlock]

A Script Block defining a Pester Assertion.

```powershell
[Parameter(Mandatory, Position=2)]
```

## Assertions

Assertions: -BeNullOrEmpty

## EXAMPLES

### -------------------------- EXAMPLE 1 --------------------------

```powershell
Share 'MyShare' { Should -Not -BeNullOrEmpty }
```

### -------------------------- EXAMPLE 2 --------------------------

```powershell
Share 'BadShare' { Should -BeNullOrEmpty }
```
