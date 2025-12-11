# PowerShell Scripting Foundations

![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-blue?logo=powershell&logoColor=white)
![Category](https://img.shields.io/badge/Focus-Automation%20%7C%20SOC%20Scripting-green)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

This repository exists as a fast, practical reference for writing clean, modern **PowerShell**, especially for automation, Windows administration, SOC tooling, and blue-team workflows. If you're like me and prefer **shortcuts, cleaner patterns, and “better ways”** to script from the beginning, this is for you.

Think of this as a cheat sheet for writing smarter, more expressive PowerShell.

---

## Table of Contents  
- [Variables](#variables)  
- [Arrays](#arrays)  
- [Hashtables](#hashtables)  
- [If / Else](#if--else)  
- [Loops](#loops)  
- [Functions](#functions)  
- [Error Handling](#error-handling)  
- [File I/O](#file-io)  
- [Modules and Importing](#modules-and-importing)  
- [Execution Policy](#execution-policy)  
- [Sample Script (Challenge)](#sample-script-challenge)  
- [SOC Automation Example](#soc-automation-example)  
- [Final Thoughts](#final-thoughts)

---

### “We start with humble beginnings…”

```powershell
Write-Output "Hello, world."
# Works fine, but not the most flexible.
```

Now, the improved versions:

```powershell
$name = "Michael"

Write-Output "Hello, $name"
# Simple variable interpolation.

"Hello, {0}" -f $name
# Format operator, great for structured text.

Write-Host "Hello, $name"
# Prints in color but not ideal for logging or scripting.
```

---

# Variables

```powershell
$x = 5
$y = 10
$z = 15
# PowerShell variables are typed dynamically.
```

**Multiple assignment (parallel assignment style)**

```powershell
$a, $b, $c = 5, 10, 15
```

**Command substitution (subexpression operator)**

```powershell
$now = (Get-Date)
```

**Automatic type casting**

```powershell
$total = $x + $y + $z
```

---

# Arrays

```powershell
$servers = @("splunk", "pfsense", "core-switch")
```

**Append items**

```powershell
$servers += "kali"
```

**Slicing**

```powershell
$subset = $servers[1..2]
```

**Iterate through arrays**

```powershell
foreach ($srv in $servers) {
    Write-Output $srv
}
```

---

# Hashtables

```powershell
$user = @{
    username = "michael"
    role     = "analyst"
}
```

**Add or modify keys**

```powershell
$user.privileges = @("read", "write")
```

**Looping through key/value pairs**

```powershell
foreach ($key in $user.Keys) {
    "$key = $($user[$key])"
}
```

---

# If / Else

```powershell
if ($x -gt 5) {
    Write-Output "Big number"
} else {
    Write-Output "Small number"
}
```

**One-line conditional**

```powershell
$x -gt 5 ? "Big" : "Small"
```

**Check if array has values**

```powershell
if ($servers.Count -gt 0) {
    "Servers exist"
}
```

---

# Loops

```powershell
foreach ($srv in $servers) {
    $srv
}
```

**Indexed loop**

```powershell
for ($i = 0; $i -lt $servers.Count; $i++) {
    "$i: $($servers[$i])"
}
```

**Parallel iteration (zip-like)**

```powershell
$ports = @(514, 443, 8000)

for ($i = 0; $i -lt $servers.Count; $i++) {
    "$($servers[$i]) on port $($ports[$i])"
}
```

**Filtering (Where-Object)**

```powershell
$critical = $servers | Where-Object { $_ -like "*splunk*" }
```

---

# Functions

```powershell
function Greet {
    param($Name)
    "Hello, $Name"
}
```

**Default parameter**

```powershell
function Greet {
    param($Name = "stranger")
    "Hello, $Name"
}
```

**Variadic parameters**

```powershell
function Audit {
    param([Parameter(ValueFromRemainingArguments=$true)] $Hosts)
    foreach ($h in $Hosts) {
        "Auditing $h"
    }
}
```

**Return multiple values**

```powershell
function Bounds {
    return 10, 20
}

$low, $high = Bounds
```

---

# Error Handling

```powershell
try {
    $risky = 1 / 0
}
catch {
    "Math said no."
}
```

**Catching specific exceptions**

```powershell
try {
    risky
}
catch [System.FormatException] {
    "Formatting error"
}
```

**Rethrow errors**

```powershell
try {
    risky
}
catch {
    throw "Something exploded: $($_.Exception.Message)"
}
```

---

# File I/O

```powershell
"Document everything." | Out-File -FilePath notes.txt
```

**Append**

```powershell
"Another line" | Add-Content notes.txt
```

**Read file**

```powershell
$lines = Get-Content notes.txt
```

---

# Modules and Importing

```powershell
Import-Module ActiveDirectory
```

```powershell
Get-Module -ListAvailable
```

---

# Execution Policy

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

---

# Sample Script (Challenge)

Before running, try to guess:
1. What it prints  
2. What file it creates  
3. Where the error happens  
4. What the report contains  

```powershell
$servers = "splunk","pfsense","kali"

$config = @{
    mode    = "secure"
    retries = 3
    timeout = 10
}

function Audit {
    param($Hosts)

    $i = 1
    foreach ($host in $Hosts) {
        "$i. Auditing $host..."
        $i++
    }
    "Finished auditing $($Hosts.Count) host(s)."
}

function Generate-Report {
    param($Action, $Targets, $Config)

    $timestamp = (Get-Date).ToString("o")
    return "$timestamp REPORT action=$Action targets=[$($Targets -join ', ')] config=$($Config.Keys -join ', ')"
}

function Risky-Operation {
    throw "Simulated failure"
}

"=== Demo Script Starting ==="

$statuses = $servers | ForEach-Object { "Pinging $_..." }
"Statuses generated: $($statuses -join ', ')"

Audit -Hosts $servers

if ($servers.Count -gt 0) { "Server list is not empty." }

$logPath = "automation_log.txt"
Generate-Report -Action "audit" -Targets $servers -Config $config | Out-File $logPath
"Report written to: $(Resolve-Path $logPath)"

try {
    Risky-Operation
}
catch {
    "Error caught: $($_.Exception.Message)"
}

"=== Demo Script Complete ==="
```

---

# SOC Automation Example

This script simulates a lightweight SOC tool that:

- Reads a log file  
- Detects multiple failed logins from the same IP  
- Flags potential brute-force activity  
- Generates a report  

```powershell
$logFile = "auth.log"

@"
2025-01-01 10:10:01 Failed login from 192.168.1.10
2025-01-01 10:10:02 Failed login from 192.168.1.10
2025-01-01 10:10:05 Failed login from 10.0.0.5
2025-01-01 10:10:07 Failed login from 192.168.1.10
"@ | Out-File $logFile -Force

$failures = @{}

foreach ($line in Get-Content $logFile) {
    if ($line -like "*Failed login*") {
        $ip = $line.Split(" ")[-1]

        if (-not $failures.ContainsKey($ip)) {
            $failures[$ip] = 0
        }
        $failures[$ip]++
    }
}

$alerts = foreach ($ip in $failures.Keys) {
    if ($failures[$ip] -ge 3) {
        "Brute force suspected from $ip ($($failures[$ip]) failures)"
    }
}

$report = "soc_report.txt"
if ($alerts.Count -gt 0) {
    $alerts | Out-File $report
} else {
    "No threats detected." | Out-File $report
}

"SOC Report Generated: $(Resolve-Path $report)"
```

### Why this matters  
This demonstrates real SOC scripting fundamentals:

- Log parsing  
- Pattern extraction  
- Counting and aggregation  
- Threshold alerting  
- Automated reporting  

The same PowerShell skills you learned above directly power real-world detection workflows.

---

# Final Thoughts

This guide doesn’t try to teach PowerShell from scratch.  
It’s designed to make you **dangerous quickly** by giving you the expressive tools used every day in operational environments.

Use these patterns as your baseline.  
Everything from here becomes more scalable, readable, and maintainable.

---

# Next Steps

This repo is part of a broader scripting foundation series.  
Check out the [**Python**](https://github.com/VenalityXT/Python-Fundamentals) and [**Bash**](https://github.com/VenalityXT/Bash-Fundamentals) versions for matching automation patterns across languages.
