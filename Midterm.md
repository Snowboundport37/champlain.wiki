<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>IOC PowerShell Challenge Report - Andrei</title>
<style>
  body {
    background-color: #0d1117;
    color: #e6edf3;
    font-family: Consolas, monospace;
    padding: 25px;
    line-height: 1.6;
  }
  h1, h2, h3 {
    color: #58a6ff;
    font-family: Segoe UI, sans-serif;
  }
  pre, code {
    background-color: #161b22;
    color: #e6edf3;
    border-radius: 8px;
    border: 1px solid #30363d;
    padding: 12px;
    display: block;
    white-space: pre;
    overflow-x: auto;
    margin-bottom: 20px;
  }
  hr {
    border: none;
    border-top: 1px solid #30363d;
    margin: 30px 0;
  }
  .section {
    margin-bottom: 40px;
  }
  .screenshot {
    border: 1px solid #30363d;
    border-radius: 8px;
    padding: 10px;
    background-color: #161b22;
    text-align: center;
    margin-top: 10px;
  }
  .goal {
    color: #7ee787;
    font-weight: bold;
  }
</style>
</head>
<body>

<h1>🔍 IOC Detection Automation Project</h1>

<p>
This project automates the detection of Indicators of Compromise (IOCs) from a live web source and correlates them against Apache access logs.  
It completes three PowerShell challenges that progressively extract IOC data, parse log files, and identify malicious activity.
</p>

<hr>

<div class="section">
<h2>🧩 Challenge 1 – Extract IOC Patterns</h2>

<p class="goal">Goal:</p>
<p>Parse IOC indicators from the <code>IOC-1.html</code> webpage and return them as structured PowerShell objects.</p>

<pre><code class="language-powershell">
function Get-IOC {
    param(
        [string]$Path = "C:\Users\Andrei\Desktop\IOC\IOC-1.html"
    )

    Write-Host "`n[+] Extracting IOC Patterns..." -ForegroundColor Cyan
    $html = Get-Content $Path -Raw

    $matches = Select-String -InputObject $html -Pattern '&lt;tr&gt;\s*&lt;td&gt;(.*?)&lt;\/td&gt;\s*&lt;td&gt;(.*?)&lt;\/td&gt;' -AllMatches

    $results = foreach ($m in $matches.Matches) {
        [PSCustomObject]@{
            Pattern     = $m.Groups[1].Value
            Explanation = $m.Groups[2].Value
        }
    }

    Write-Host "[+] IOC Patterns loaded successfully.`n" -ForegroundColor Green
    return $results
}
</code></pre>

</div>

<hr>

<div class="section">
<h2>🧾 Challenge 2 – Parse Apache Access Logs</h2>

<p class="goal">Goal:</p>
<p>Read Apache access logs, extract IP, timestamp, method, path, protocol, and response code.</p>

<pre><code class="language-powershell">
function Get-ApacheLogs {
    param(
        [string]$Path = "C:\Users\Andrei\Desktop\IOC\access.log"
    )

    Write-Host "[+] Parsing Apache Access Logs..." -ForegroundColor Cyan
    $pattern = '^(?&lt;IP&gt;\S+)\s+\S+\s+\S+\s+\[(?&lt;Time&gt;[^\]]+)\]\s+"(?&lt;Method&gt;\S+)\s+(?&lt;Page&gt;\S+)\s+(?&lt;Protocol&gt;[^"]+)"\s+(?&lt;Response&gt;\d+)'

    $lines = Get-Content $Path

    $results = foreach ($line in $lines) {
        if ($line -match $pattern) {
            [PSCustomObject]@{
                IP       = $matches['IP']
                Time     = $matches['Time']
                Method   = $matches['Method']
                Page     = $matches['Page']
                Protocol = $matches['Protocol']
                Response = $matches['Response']
            }
        }
    }

    Write-Host "[+] Apache logs parsed successfully.`n" -ForegroundColor Green
    return $results
}
</code></pre>

</div>

<hr>

<div class="section">
<h2>⚔️ Challenge 3 – Match IOCs Against Log Entries</h2>

<p class="goal">Goal:</p>
<p>Match IOC patterns against parsed Apache log entries and display any suspicious activity.</p>

<pre><code class="language-powershell">
function Find-MatchedIOCs {
    param(
        [array]$Iocs,
        [array]$Logs
    )

    Write-Host "[+] Matching IOCs against logs..." -ForegroundColor Cyan
    $matches = foreach ($log in $Logs) {
        foreach ($ioc in $Iocs) {
            if ($log.Page.ToLower().Contains($ioc.Pattern.ToLower())) {
                [PSCustomObject]@{
                    IP          = $log.IP
                    Time        = $log.Time
                    Method      = $log.Method
                    Page        = $log.Page
                    Protocol    = $log.Protocol
                    Response    = $log.Response
                    IOCPattern  = $ioc.Pattern
                    Explanation = $ioc.Explanation
                }
            }
        }
    }

    Write-Host "[+] Matching complete.`n" -ForegroundColor Green
    return $matches
}
</code></pre>

<h3>Execution:</h3>
<pre><code class="language-powershell">
Write-Host "=== IOC Detection Script Started ===`n" -ForegroundColor Yellow

$IOCs = Get-IOC
$Logs = Get-ApacheLogs
$Matches = Find-MatchedIOCs -Iocs $IOCs -Logs $Logs

Write-Host "`n=== IOC Matches Found ===`n" -ForegroundColor Yellow
$Matches | Format-Table -AutoSize

Write-Host "`n=== Script Completed Successfully ===`n" -ForegroundColor Green
</code></pre>

</div>

<hr>

<h2>✅ Results Summary</h2>
<p>
The script successfully automates the entire IOC detection pipeline:
</p>
<ul>
  <li>Extracts IOC patterns from an HTML source.</li>
  <li>Parses Apache web access logs into structured objects.</li>
  <li>Matches known IOC patterns against real log data.</li>
</ul>

<p>
<strong>Detected Threat Examples:</strong>
</p>
<ul>
  <li>🔓 <code>/etc/passwd</code> – Linux user list access attempt</li>
  <li>🧰 <code>cmd=</code> – Windows reverse shell attempt</li>
  <li>🐧 <code>/bin/bash</code>, <code>/bin/sh</code> – Linux shell attempts</li>
  <li>💉 <code>1=1--</code> – SQL injection attempt</li>
</ul>

<p>All outputs confirmed in PowerShell with formatted tables and visual feedback colors.</p>

<hr>

<p><strong>Author:</strong> Andrei<br>
<strong>Course:</strong> SEC350<br>
<strong>Project:</strong> IOC Detection Automation</p>

</body>
</html>
