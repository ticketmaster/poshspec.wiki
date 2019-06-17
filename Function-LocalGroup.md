# LocalGroup

## SYNOPSIS

Test if a local group exists.

## DESCRIPTION

Test if a local group exists.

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
LocalGroup 'Administrators' { should not BeNullOrEmpty }
```

### -------------------------- EXAMPLE 2 --------------------------

```powershell
LocalGroup 'BadGroup' { should BeNullOrEmpty }
```
