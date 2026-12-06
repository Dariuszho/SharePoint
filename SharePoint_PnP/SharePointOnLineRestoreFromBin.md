## Commands and script to bulk restore items from Recycle Bin on SharePoint On-Line Document's list.
#### With PnPPowerShell

### Prerequisites
* PowerShell v7.4 or newer
  ```powershell
  # Check current version
  $PSVersionTable.PSVersion
  # Update if needed
  winget upgrade Microsoft.PowerShell
  ```
* PnP.PowerShell v3.5 or newer
  > If the installed version is lower than 3.5, install version 3.5 or later before continuing.
  > Older versions have different parameters and may not work with this guide.
  ```powershell
  # Check for current versions
  Get-Module PnP.PowerShell -ListAvailable | Select-Object Name, Version
  # If the version is lower than 3.5 (or the module is missing), install the latest
  Install-Module PnP.PowerShell -Scope CurrentUser -Force -SkipPublisherCheck
  # Import the module with version 3.5 or later
  # (replace 3.5.0 with the minimum version, or with your newest installed version)
  Import-Module PnP.PowerShell -MinimumVersion 3.5.0
  ```

### If not existing need create app registration for PnP Powershell

> Go to https://entra.microsoft.com, then Applications, then App registrations, then New registration.
> 
> Name it, for example "PnP PowerShell". Under Supported account types, choose single tenant.
> 
> Under Redirect URI, choose Public client/native and enter http://localhost.
> 
> Select Register. The Application (client) ID on the Overview page is the value you need.
> 
> Open API permissions, then Add a permission, then SharePoint, then Delegated permissions. Add AllSites.FullControl.
> 
> Select Grant admin consent

* Or install with following command via PWSH
  ```PowerShell
  Register-PnPEntraIDAppForInteractiveLogin -ApplicationName "PnP PowerShell" -Tenant "contoso.onmicrosoft.com" -SharePointDelegatePermissions "AllSites.FullControl"
  # Copy the AzureAppId/ClientId value from the output
  ```

### Requirements
* You must be a Site Collection Admin on the site you restore from. Add yourself as site admin before restoring items.
* Items deleted more than 93 days ago can't be restored.

### Connect to the site you need to restore.

### Option 1 is for up to 1000 items. If the count of all items is more than 1000, use Option 2 to restore with a script in batches.

#### Option 1 (up to 1000 items)
```PowerShell
# Connect to the site
Connect-PnPOnline -Url "https://contoso.sharepoint.com/sites/MySite" -Interactive -ClientId "<client-id>"
# Count all items in Recycle Bin
(Get-PnPRecycleBinItem -RowLimit 1000000).Count
# Restore up to 1000 items
Get-PnPRecycleBinItem -RowLimit 1000 | Restore-PnPRecycleBinItem -Force
```
#### Option 2 , use script with loop, copy and save as RestoreBinSP.ps1, save it as UTF-8 with BOM, so that non-English file names in the log come out correctly

```PowerShell
# This script restores in batches of 1000 and loops until the bin is empty.
# It records failed items and skips them in later batches,
# so a few stuck items can't make the loop run forever.
# Run it after Connect-PnPOnline.

$batchSize = 1000
$logPath   = "$env:USERPROFILE\restore-failed.csv"
$failedIds = New-Object 'System.Collections.Generic.HashSet[guid]'
$failedLog = New-Object System.Collections.Generic.List[object]
$restored  = 0
$round     = 0

while ($true) {
    $round++

    # Fetch enough items to fill a batch even after skipping known failures
    $batch = Get-PnPRecycleBinItem -RowLimit ($batchSize + $failedIds.Count) |
             Where-Object { -not $failedIds.Contains($_.Id) } |
             Select-Object -First $batchSize

    if (-not $batch) { break }

    Write-Host "Round $round : restoring $(@($batch).Count) items..." -ForegroundColor Cyan
    $i = 0
    foreach ($item in $batch) {
        $i++
        Write-Progress -Activity "Round $round" -Status "$i of $(@($batch).Count)" -PercentComplete ($i / @($batch).Count * 100)
        try {
            Restore-PnPRecycleBinItem -Identity $item -Force -ErrorAction Stop
            $restored++
        } catch {
            [void]$failedIds.Add($item.Id)
            $failedLog.Add([pscustomobject]@{
                Title       = $item.Title
                Path        = $item.DirName
                ItemType    = $item.ItemType
                DeletedDate = $item.DeletedDate
                DeletedBy   = $item.DeletedByEmail
                Error       = $_.Exception.Message
            })
        }
    }
    Write-Progress -Activity "Round $round" -Completed
    Write-Host "  Total restored: $restored   Total failed: $($failedIds.Count)"
}

Write-Host "Done. Restored: $restored  Failed: $($failedIds.Count)" -ForegroundColor Green
if ($failedLog.Count) {
    $failedLog | Export-Csv $logPath -NoTypeInformation -Encoding UTF8
    Write-Host "Failed items logged to $logPath" -ForegroundColor Yellow
}

```
#### Connect with Connect-PnPOnline (see Option 1), then run the script .\RestoreBinSP.ps1