# WebSite

## SYNOPSIS

WebSite Settings

## DESCRIPTION

Used To Determine if Website is Running Desired Settings

## PARAMETERS

### Target [String]

```powershell
[Parameter(
  Mandatory = $true,
  Position = 1,
  ParameterSetName = 'Set 1')]
```

### Property [String]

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

Match, Be

## EXAMPLES

### -------------------------- EXAMPLE 1 --------------------------

```powershell
WebSite TestSite state { Should be 'Started' }
```

### -------------------------- EXAMPLE 2 --------------------------

```powershell
Website TestSite physicalPath { Should be 'C:\IIS\Files\index.html' } 
```

### -------------------------- EXAMPLE 3 --------------------------

```powershell
Website TestSite binding { Should Match '*:80*' } 
```

### -------------------------- EXAMPLE 4 --------------------------

```powershell
Website TestSite name { Should be 'testsite' } 
```

### -------------------------- EXAMPLE 5 --------------------------

```powershell
Website TestSite ID { Should be 1 } 
```