# ServerFeature

## SYNOPSIS

Test if a Windows Server feature is installed.

## DESCRIPTION

Uses the `Get-WindowsFeature` cmdlet to test if a Windows feature is installed.

This cmdlet does not work on a desktop operating system to retieve the list of locally installed features and as such is not currently supported on the desktop.

## PARAMETERS

### Target [String]

The Windows Server feature name to test.

```powershell
[Parameter(Mandatory, Position=1)]
```

### Property [String]

The optional property on the feature to test for. If not specified, will default to the 'Installed' property.

```powershell
[Parameter(Position=2, ParameterSetName='prop')]
        [ValidateSet(
            'BestPracticesModelId',
            'DependsOn',
            'Depth',
            'DisplayName',
            'FeatureType',
            'Installed',
            'InstallState',
            'Name',
            'Notification',
            'Parent',
            'Path',
            'ServerComponentDescriptor',
            'SubFeatures',
            'SystemService'
        )]
```

### Should [ScriptBlock]

A Script Block defining a Pester Assertion.

```powershell
[Parameter(Mandatory, Position=2, ParameterSetName='noprop')]
[Parameter(Mandatory, Position=3, ParameterSetName='prop')]
```

## Assertions

Assertions: -Be, -BeNullOrEmpty

## EXAMPLES

### -------------------------- EXAMPLE 1 --------------------------

```powershell
ServerFeature Web-Server { Should be $true }
```

### -------------------------- EXAMPLE 2 --------------------------

```powershell
ServerFeature TelnetClient { Should -Be $false }
```

### -------------------------- EXAMPLE 3 --------------------------

```powershell
ServerFeature Web-Server InstallState { Should -Be 'Installed' }
```

### -------------------------- EXAMPLE 4 --------------------------

```powershell
ServerFeature Remote-Access InstallState { Should -Be 'Available' }
```
