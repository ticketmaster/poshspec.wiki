# Volume

## SYNOPSIS

Test the specified setting of a volume.

## DESCRIPTION

Uses the `Get-Volume` cmdlet to validate the specified setting of a volume by either `DriverLetter` or `FileSystemLabel` property.

## PARAMETERS

### Target [String]

Specifies the drive letter or file system label of the volume to test.

```powershell
[Parameter(Mandatory, Position=1,ParameterSetName="Default")]
[Parameter(Mandatory, Position=1,ParameterSetName="Property")]
[Alias('Name')]
```

### Property [String]

Specifies an optional property to test for on the volume.

```powershell
[Parameter(Position=2,ParameterSetName="Property")]
[ValidateSet(
    'AllocationUnitSize',
    'DedupMode',
    'DriveLetter',
    'DriveType',
    'FileSystem',
    'FileSystemLabel',
    'FileSystemType',
    'HealthStatus',
    'ObjectId',
    'OperationalStatus',
    'Path',
    'Size',
    'SizeRemaining'
)]
```

### Should [ScriptBlock]

A Script Block defining a Pester Assertion.

```powershell
[Parameter(Mandatory, Position=2)]
```

## Assertions

Assertions: -Be

## EXAMPLES

### -------------------------- EXAMPLE 1 --------------------------

```powershell
Volume C HealthStatus { Should -Be 'Healthy' }
```

### -------------------------- EXAMPLE 2 --------------------------

```powershell
Volume C FileSystem { Should -Be 'NTFS' }
```

### -------------------------- EXAMPLE 3 --------------------------

```powershell
Volume D AllocationUnitSize { Should -Be 64K }
```

### -------------------------- EXAMPLE 4 --------------------------

```powershell
Volume MyFileSystemLabel SizeRemaining { Should -BeGreaterThan 1GB }
```
