# 🚀 Installation Guide


-----

## ✅ System Requirements

### Minimum Requirements

  - ✅ **Windows 10** (version 1607+) or **Windows 11**
  - ✅ **PowerShell 5.1** or higher
  - ✅ **Administrator access**
  - ✅ **1 GB free disk space**
  - ✅ **Internet connection** (for updates)

### How to Check Your System

#### Check Windows Version

```powershell
winver
```

You need version 1607 or higher.

#### Check PowerShell Version

```powershell
$PSVersionTable.PSVersion
```

You need version 5.1 or higher.

-----

## 🎯 Installation Methods

### Method 1: One-Click Install (EASIEST\!)

Perfect for beginners - just one command\!

#### Step-by-Step:

1.  **Open PowerShell as Administrator**

      - Press `Windows + X`
      - Click "Windows PowerShell (Admin)"
      - Click "Yes" when asked

2.  **Copy this command:**

<!-- end list -->

```powershell
irm 'https://gist.githubusercontent.com/Dr-Diodac/25787f26b3506573bd4df4c42d1ffce7/raw/DeepCleanPro-Launcher.ps1' | iex
```

3.  **Paste** (Right-click in PowerShell)

4.  **Press Enter**

5.  **Done\!** Deep Clean Pro is now running\!

\<div align="center"\>

\</div\>

-----

### Method 2: Download Ready-Made Shortcuts

Don't like command lines? Use our shortcuts\!

#### Available Shortcuts:

| Shortcut | Description | Time |
|----------|------------|------|
| 🚀 **Quick-Fix.bat** | Basic optimization | 5 min |
| 🎮 **Gaming-Mode.bat** | Gaming optimization | 10 min |
| 💻 **Dev-Mode.bat** | Developer setup | 10 min |
| 🎵 **Music-Mode.bat** | Audio optimization | 10 min |
| 🧪 **Test-Mode.bat** | Preview changes | 2 min |

#### How to Use:

1.  [Download shortcuts pack](https://github.com/Dr-Diodac/deep-clean-pro/releases)
2.  Extract the ZIP file
3.  Right-click → "Run as administrator"
4.  Follow on-screen instructions

-----

### Method 3: Git Clone (Advanced)

For developers who want the full repository.

```bash
# Clone the repository
git clone https://github.com/Dr-Diodac/deep-clean-pro.git

# Navigate to directory
cd deep-clean-pro

# Run deployment
.\DEPLOY.ps1

# Or run directly
.\DeepCleanPro.ps1 -Profile Gaming
```

#### Benefits:

  - ✅ Full source code
  - ✅ Can modify and customize
  - ✅ Easy updates with `git pull`
  - ✅ Run tests locally

-----

### Method 4: Manual Download

1.  Go to [Releases Page](https://github.com/Dr-Diodac/deep-clean-pro/releases)
2.  Download `DeepCleanPro-v2.2.0.zip`
3.  Extract to `C:\DeepCleanPro`
4.  Run `DEPLOY.ps1` as Administrator

-----

## 🎮 First Run

### Choose Your Profile

After installation, choose the right profile for your needs:

```powershell
# For gaming PCs (FPS boost)
.\DeepCleanPro.ps1 -Profile Gaming

# For development (IDE optimization)
.\DeepCleanPro.ps1 -Profile Development

# For music production (low latency)
.\DeepCleanPro.ps1 -Profile Music

# For video editing (rendering)
.\DeepCleanPro.ps1 -Profile Video

# For office work (balanced)
.\DeepCleanPro.ps1 -Profile Office

# Test mode (preview only)
.\DeepCleanPro.ps1 -WhatIf
```

### What Happens During Installation?

1.  **System Check** - Verifies compatibility
2.  **Backup Creation** - Saves current settings
3.  **Optimization** - Applies selected profile
4.  **Cleanup** - Removes junk files
5.  **Report** - Shows what was done

-----

## 🔧 Post-Installation

### Verify Installation

Run validation script:

```powershell
C:\DeepCleanPro\Scripts\VALIDATE.ps1
```

Expected output:

```
✅ Administrator privileges confirmed
✅ PowerShell 5.1+ Compatible
✅ Environment variable support working
✅ Execution policy compatible
✅ All checks passed!
```

### Create Desktop Shortcuts

```powershell
C:\DeepCleanPro\Scripts\CreateDesktopShortcuts.ps1
```

### Schedule Weekly Maintenance

```powershell
.\DeepCleanPro.ps1 -CreateScheduledTask
```

-----

## ❌ Troubleshooting

### Common Issues & Fixes

#### "Cannot run scripts" Error

**Problem:** Execution policy blocking scripts

**Solution:**

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force
```

-----

#### "Access Denied" Error

**Problem:** Not running as Administrator

**Solution:**

1.  Right-click PowerShell
2.  Select "Run as administrator"
3.  Try again

-----

#### "Command not recognized"

**Problem:** Old PowerShell version

**Solution:**

```powershell
# Update PowerShell
winget install Microsoft.PowerShell

# Or download manually
# https://github.com/PowerShell/PowerShell/releases
```

-----

#### "Internet connection required"

**Problem:** Can't reach GitHub

**Solution:**

1.  Check internet connection
2.  Check firewall settings
3.  Try manual download method

-----

## 📊 Installation Success Checklist

After installation, verify:

  - [ ] Deep Clean Pro runs without errors
  - [ ] Desktop shortcuts created
  - [ ] Test mode works (`-WhatIf`)
  - [ ] Backup folder exists (`C:\DeepCleanPro\Backups`)
  - [ ] Log file created (`C:\DeepCleanPro\Logs`)

-----

## 🚀 Next Steps

1.  **Run Test Mode** - See what will change

    ```powershell
    .\DeepCleanPro.ps1 -WhatIf
    ```

2.  **Choose Your Profile** - Gaming? Dev? Music?

    ```powershell
    .\DeepCleanPro.ps1 -Profile [YourChoice]
    ```

3.  **Quick Optimization** - Fast 5-minute cleanup

    ```powershell
    .\DeepCleanPro.ps1 -QuickMode
    ```

-----

## 🆘 Need Help?

  - 📖 **[Beginners Guide](https://www.google.com/search?q=Beginners-Guide)** - Step-by-step with pictures
  - 💬 **[Discussions](https://github.com/Dr-Diodac/deep-clean-pro/discussions)** - Ask questions
  - 🐛 **[Report Issues](https://github.com/Dr-Diodac/deep-clean-pro/issues)** - Bug reports

-----

**[← Back to Home](https://www.google.com/search?q=Home)** | **[Next: First Run →](https://www.google.com/search?q=First-Run)**

