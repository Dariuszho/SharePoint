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
* PowerShellPNP v3.5 or newer
  ```powershell
  # Check for current versions
  Get-Module PnP.PowerShell -ListAvailable | Select-Object Name, Version
  # If needed, install lastes
  Install-Module PnP.PowerShell -Scope CurrentUser -Force -SkipPublisherCheck
  # Import New Module - replace 3.5.0 with your lastes version
  Import-Module PnP.PowerShell -RequiredVersion 3.5.0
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
  Register-PnPEntraIDAppForInteractiveLogin -ApplicationName "PnP PowerShell" -Tenant "nioi.gov.il/" -SharePointDelegatePermissions "AllSites.FullControl"
  # Note the AzureAppID/ClientID
  AzureAppId/ClientId
  ```
### Connect to site you need to restore, add yourself as site admin when restoring items.

### If count of all items is more than 1000, use the second option, to restore with script in batches.

#### Option 1
```PowerShell
# Connect to list 
Connect-PnPOnline -Url "https://contoso.sharepoint.com/sites/MySite" -Interactive -ClientId "<client-id>"
# Count all items in Recacle Bin
(Get-PnPRecycleBinItem -RowLimit 1000000).Count
# Restore Items
Get-PnPRecycleBinItem -RowLimit 1000 | Restore-PnPRecycleBinItem -Force
```
#### Option 2 , use script with loop, copy and save as RestoreBinSP.ps1, sve it as UTF-8 with BOM, so that non-English file names in the log come out correctly

```PowerShell
# This script restores in batches of 1000 and loops until the bin is empty. It records failed items and skips them in later batches, so a few stuck items can't make the loop run forever. Run it after Connect-PnPOnline.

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
#### Then run the script .\RestoreBinSP.ps1