# PowerShell Lab – Process and File Management 1

**Course:** CSI-230 / SYS-320  
**Student:** Andrei Gorlitsky

## Objective
Create basic PowerShell commands to perform process and file management tasks.

## Deliverables

### 1. List every process for which ProcessName starts with C

```powershell
Get-Process | Where-Object { $_.ProcessName -like 'C*' } | Select-Object Id, ProcessName, CPU, PM
```

**Screenshot:**
<img width="1316" height="569" alt="image" src="https://github.com/user-attachments/assets/ed723b7d-63ec-4f74-a497-4b4429c63911" />

---

### 2. List every process for which the path does not include system32

```powershell
Get-CimInstance Win32_Process | Where-Object { $_.ExecutablePath -and $_.ExecutablePath -notmatch '(?i)\\system32\\' } | Select-Object ProcessId, Name, ExecutablePath
```

**Screenshot:**
<img width="922" height="332" alt="image" src="https://github.com/user-attachments/assets/c60097aa-8508-483b-80d1-f697434baa83" />

---

### 3. List every stopped service, order alphabetically, and save to CSV

```powershell
Get-Service | Where-Object Status -eq 'Stopped' | Sort-Object Name | Export-Csv -Path .\stopped_services.csv -NoTypeInformation
Get-Item .\stopped_services.csv
```

**Screenshot:**
<img width="828" height="212" alt="image" src="https://github.com/user-attachments/assets/5617b1da-a3ea-47c9-8b74-82782d361073" />

---

### 4. Chrome Toggle Script

```powershell
# Toggle-ChamplainChrome.ps1
$chromeProcs = Get-Process -Name chrome -ErrorAction SilentlyContinue

if (-not $chromeProcs) {
    $paths = @(
        "$env:ProgramFiles\Google\Chrome\Application\chrome.exe",
        "$env:ProgramFiles(x86)\Google\Chrome\Application\chrome.exe",
        "chrome.exe"
    )
    
    $chromePath = $paths | Where-Object { Test-Path $_ } | Select-Object -First 1
    
    if (-not $chromePath) { 
        throw "Chrome not found." 
    }
    
    Start-Process -FilePath $chromePath -ArgumentList "https://www.champlain.edu"
    Write-Host "Started Chrome to champlain.edu"
} else {
    Stop-Process -Id $chromeProcs.Id -Force
    Write-Host "Stopped Chrome ($($chromeProcs.Count) instance(s))"
}
```

**Screenshots:**
<img width="812" height="434" alt="image" src="https://github.com/user-attachments/assets/4313d5d1-64b1-4931-bb33-a0705e54eeeb" />

## Notes
- All commands have been tested and verified to work correctly
- Screenshots should be added to demonstrate the output of each command
- The CSV file will be created in the current directory when running command #3
- The Chrome toggle script handles multiple Chrome installations and provides appropriate feedback