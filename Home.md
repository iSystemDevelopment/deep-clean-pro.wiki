# 🌐 **Deep Clean Pro – Official Wiki**

### *Everything you need to know — Installation, Usage, Profiles, Tools, Troubleshooting*

Welcome to the Deep Clean Pro Wiki!
This documentation is designed to be clear, modern, and easy to navigate for:

* Beginners
* Power users
* Technicians
* Enterprise environments

---

# 📌 **Index**

1. [[System Requirements](https://chatgpt.com/c/6917275a-1528-8330-bebe-702148f1d05d?window_style=main_view#system-requirements)](#system-requirements)
2. [[Installation Methods](https://chatgpt.com/c/6917275a-1528-8330-bebe-702148f1d05d?window_style=main_view#installation-methods)](#installation-methods)
3. [[Profiles Explained](https://chatgpt.com/c/6917275a-1528-8330-bebe-702148f1d05d?window_style=main_view#profiles-explained)](#profiles-explained)
4. [[OneDrive Liberator](https://chatgpt.com/c/6917275a-1528-8330-bebe-702148f1d05d?window_style=main_view#onedrive-liberator)](#onedrive-liberator)
5. [[Deep Clean Pro Modes](https://chatgpt.com/c/6917275a-1528-8330-bebe-702148f1d05d?window_style=main_view#deep-clean-pro-modes)](#deep-clean-pro-modes)
6. [[Troubleshooting Guide](https://chatgpt.com/c/6917275a-1528-8330-bebe-702148f1d05d?window_style=main_view#troubleshooting-guide)](#troubleshooting-guide)
7. [[Validation & Logs](https://chatgpt.com/c/6917275a-1528-8330-bebe-702148f1d05d?window_style=main_view#validation--logs)](#validation--logs)
8. [[Enterprise Deployment](https://chatgpt.com/c/6917275a-1528-8330-bebe-702148f1d05d?window_style=main_view#enterprise-deployment)](#enterprise-deployment)
9. [[FAQ](https://chatgpt.com/c/6917275a-1528-8330-bebe-702148f1d05d?window_style=main_view#faq)](#faq)

---

# 📋 **System Requirements**

### ✔ Minimum

* Windows 10 version 1607+
* Windows 11 (all versions)
* PowerShell 5.1+
* Administrator access
* Internet connection
* 1GB free storage (for backups & logs)

### 🔧 Check Your System

Windows version:

```powershell
winver
```

PowerShell version:

```powershell
$PSVersionTable.PSVersion
```

---

# ⚙️ **Installation Methods**

Deep Clean Pro can be installed or executed in several ways.

---

## ⭐ **Method 1 — One-Click Install (Easiest!)**

1. Open **PowerShell as Administrator**
2. Run:

```powershell
irm 'https://raw.githubusercontent.com/iSystemDevelopment/deep-clean-pro/main/DeepCleanPro.ps1' | iex
```

✔ No downloads
✔ Runs instantly
✔ Most recommended

---

## 🖥️ **Method 2 — Desktop Shortcut Pack (Beginner Friendly)**

Download:
👉 [https://github.com/iSystemDevelopment/deep-clean-pro/releases/latest/download/DeepClean-Shortcuts.zip](https://github.com/iSystemDevelopment/deep-clean-pro/releases/latest/download/DeepClean-Shortcuts.zip)

Includes shortcuts:

* 🚀 Quick Fix
* 🎮 Gaming
* 💻 Development
* 🎵 Music
* 📹 Video
* 💼 Office
* 🧪 Test Mode
* 🔥 Full Optimization
* ☁️ OneDrive Liberator

Install:

1. Extract ZIP
2. Run **Install-Shortcuts.bat**
3. Icons appear on your Desktop
4. Double-click to run

Shortcuts auto-run as admin and load the correct profile.

---

## 🧩 **Method 3 — Git Clone (Advanced Users)**

```powershell
git clone https://github.com/iSystemDevelopment/deep-clean-pro.git
cd deep-clean-pro
.\DEPLOY.ps1 -CreateShortcuts -CreateScheduledTask
```

---

## 📦 **Method 4 — Manual Download**

1. Download release ZIP
2. Extract to `C:\DeepCleanPro`
3. Run:

```powershell
.\DeepCleanPro.ps1
```

---

# 🎛️ **Profiles Explained**

Deep Clean Pro includes workload-optimized profiles.

### 🎮 Gaming Profile

```powershell
.\DeepCleanPro.ps1 -Profile Gaming
```

* Disable Game Bar / DVR
* GPU mode tuned
* Reduced input latency
* Power plan: High Performance

### 💻 Development Profile

```powershell
.\DeepCleanPro.ps1 -Profile Development
```

* Long paths enabled
* Developer Mode
* Defender exclusions for dev folders
* Faster project indexing

### 🎵 Music Production

```powershell
.\DeepCleanPro.ps1 -Profile Music
```

* Disable system sounds
* Reduce DPC latency
* Audio enhancement off
* USB/audio stability tweaks

### 📹 Video Editing

```powershell
.\DeepCleanPro.ps1 -Profile Video
```

* Increase GPU render timeout
* Optimize disk caching
* Improve RAM use

### 💼 Office Profile

```powershell
.\DeepCleanPro.ps1 -Profile Office
```

* Balanced performance
* Battery/power optimization
* Fast startup

### 🚀 Quick Mode (Fast)

```powershell
.\DeepCleanPro.ps1 -QuickMode
```

### 🔥 Full Optimization (Deep Clean)

```powershell
.\DeepCleanPro.ps1
```

---

# ☁️ **OneDrive Liberator**

**Deep Clean Pro includes a complete OneDrive removal tool.**

Run via shortcut or:

```powershell
.\OneDriveNuke.ps1
```

### What It Does:

✔ Moves your OneDrive files to local storage
✔ Restores Desktop/Documents/Pictures locations
✔ Uninstalls OneDrive
✔ Deletes OneDrive leftovers
✔ Removes from File Explorer
✔ Prevents OneDrive from reinstalling
✔ Prompts for restart

Files are backed up to:

```
C:\Users\<You>\Documents\OneDrive-Backup-YYYY-MM-DD
```

---

# ⚙️ **Deep Clean Pro Modes**

### 🧪 Test Mode

Safe preview:

```powershell
.\DeepCleanPro.ps1 -WhatIf
```

### ✔ Quick Fix

5-minute cleanup:

```powershell
.\DeepCleanPro.ps1 -QuickMode
```

### ✔ Full Optimization

All modules (recommended monthly):

```powershell
.\DeepCleanPro.ps1
```

### ✔ Windows Update Maintenance

(NEW in v2.2+)

```powershell
.\DeepCleanPro.ps1 -RunWindowsUpdates
```

---

# 🛠️ **Troubleshooting Guide**

### ❗ Error: “Running scripts is disabled”

Fix:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser -Force
```

### ❗ Error: “Access denied”

Run PowerShell **as Administrator**.

### ❗ No internet

Ensure GitHub.com isn't blocked by:

* Firewall
* VPN
* Corporate policy

### ❗ PowerShell closes instantly

Run from:

* Existing PowerShell window
* Desktop shortcut pack

---

# 📑 **Validation & Logs**

### Logs

```
C:\DeepCleanPro\Logs
```

### Backups

```
C:\DeepCleanPro\Backups
```

### Validate installation

```powershell
C:\DeepCleanPro\Scripts\VALIDATE.ps1
```

---

# 🏢 **Enterprise Deployment**

### ✔ GPO Startup Script

```powershell
if (Test-NetConnection github.com -Port 443 -Quiet) {
    Start-Process powershell.exe -WindowStyle Hidden -ArgumentList "-ExecutionPolicy Bypass -Command `"irm 'https://raw.githubusercontent.com/iSystemDevelopment/deep-clean-pro/main/DeepCleanPro.ps1' | iex`""
}
```

### ✔ SCCM / Intune

```xml
powershell.exe -ExecutionPolicy Bypass -File DeepCleanPro.ps1 -Profile Office -QuickMode
```

### ✔ Domain-Wide Execution

```powershell
$pcs = Get-ADComputer -Filter * | Select -ExpandProperty Name
Invoke-Command -ComputerName $pcs -ScriptBlock {
    & "C:\DeepCleanPro\DeepCleanPro.ps1" -Profile Office -QuickMode
}
```

---

# ❓ **FAQ**

### Is Deep Clean Pro free?

**Yes. Forever.**
No ads, no paywall, no “Pro” version.

### Can it break my system?

It’s designed with:

* Backups
* WhatIf mode
* Temporary staging
* Safety checks

No risky operations are run without confirmation.

### Does it send data anywhere?

**No.**
Deep Clean Pro has **zero telemetry**.

### How often should I run it?

* Quick Fix: weekly
* Full Optimization: monthly

---

# 🎉 Done!

