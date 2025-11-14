<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🚀 Installation Guide</h1>
&lt;div align="center"&gt;
<p><img src="https://img.shields.io/badge/Setup_Time-2_minutes-green?style=for-the-badge" alt="Installation">
<img src="https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge" alt="Difficulty"></p>
&lt;/div&gt;
<hr>
<h2>📋 Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/be543b46-55cc-468a-9a7a-65a1215f3e76#-system-requirements">System Requirements</a></li>
<li><a href="https://claude.ai/chat/be543b46-55cc-468a-9a7a-65a1215f3e76#-installation-methods">Installation Methods</a>
<ul>
<li><a href="https://claude.ai/chat/be543b46-55cc-468a-9a7a-65a1215f3e76#method-1-one-click-install-easiest">Method 1: One-Click Install</a></li>
<li><a href="https://claude.ai/chat/be543b46-55cc-468a-9a7a-65a1215f3e76#method-2-download-ready-made-shortcuts">Method 2: Download Shortcuts</a></li>
<li><a href="https://claude.ai/chat/be543b46-55cc-468a-9a7a-65a1215f3e76#method-3-git-clone-advanced">Method 3: Git Clone</a></li>
<li><a href="https://claude.ai/chat/be543b46-55cc-468a-9a7a-65a1215f3e76#method-4-manual-download">Method 4: Manual Download</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/be543b46-55cc-468a-9a7a-65a1215f3e76#-first-run">First Run</a></li>
<li><a href="https://claude.ai/chat/be543b46-55cc-468a-9a7a-65a1215f3e76#-troubleshooting">Troubleshooting</a></li>
</ul>
<hr>
<h2>✅ System Requirements</h2>
<h3>Minimum Requirements</h3>
<ul>
<li>✅ <strong>Windows 10</strong> (version 1607+) or <strong>Windows 11</strong></li>
<li>✅ <strong>PowerShell 5.1</strong> or higher</li>
<li>✅ <strong>Administrator access</strong></li>
<li>✅ <strong>1 GB free disk space</strong></li>
<li>✅ <strong>Internet connection</strong> (for updates)</li>
</ul>
<h3>How to Check Your System</h3>
<h4>Check Windows Version</h4>
<pre><code class="language-powershell">winver
</code></pre>
<p>You need version 1607 or higher.</p>
<h4>Check PowerShell Version</h4>
<pre><code class="language-powershell">$PSVersionTable.PSVersion
</code></pre>
<p>You need version 5.1 or higher.</p>
<hr>
<h2>🎯 Installation Methods</h2>
<h3>Method 1: One-Click Install (EASIEST!)</h3>
<p>Perfect for beginners - just one command!</p>
<h4>Step-by-Step:</h4>
<ol>
<li>
<p><strong>Open PowerShell as Administrator</strong></p>
<ul>
<li>Press <code>Windows + X</code></li>
<li>Click "Windows PowerShell (Admin)"</li>
<li>Click "Yes" when asked</li>
</ul>
</li>
<li>
<p><strong>Copy this command:</strong></p>
</li>
</ol>
<pre><code class="language-powershell">irm 'https://gist.githubusercontent.com/Dr-Diodac/25787f26b3506573bd4df4c42d1ffce7/raw/DeepCleanPro-Launcher.ps1' | iex
</code></pre>
<ol start="3">
<li>
<p><strong>Paste</strong> (Right-click in PowerShell)</p>
</li>
<li>
<p><strong>Press Enter</strong></p>
</li>
<li>
<p><strong>Done!</strong> Deep Clean Pro is now running!</p>
</li>
</ol>
&lt;div align="center"&gt;
<p><img src="https://img.shields.io/badge/Status-Installed-success?style=for-the-badge" alt="Success"></p>
&lt;/div&gt;
<hr>
<h3>Method 2: Download Ready-Made Shortcuts</h3>
<p>Don't like command lines? Use our shortcuts!</p>
<h4>Available Shortcuts:</h4>

Shortcut | Description | Time
-- | -- | --
🚀 Quick-Fix.bat | Basic optimization | 5 min
🎮 Gaming-Mode.bat | Gaming optimization | 10 min
💻 Dev-Mode.bat | Developer setup | 10 min
🎵 Music-Mode.bat | Audio optimization | 10 min
🧪 Test-Mode.bat | Preview changes | 2 min


<h4>How to Use:</h4>
<ol>
<li><a href="https://github.com/Dr-Diodac/deep-clean-pro/releases">Download shortcuts pack</a></li>
<li>Extract the ZIP file</li>
<li>Right-click → "Run as administrator"</li>
<li>Follow on-screen instructions</li>
</ol>
<hr>
<h3>Method 3: Git Clone (Advanced)</h3>
<p>For developers who want the full repository.</p>
<pre><code class="language-bash"># Clone the repository
git clone https://github.com/Dr-Diodac/deep-clean-pro.git

# Navigate to directory
cd deep-clean-pro

# Run deployment
.\DEPLOY.ps1

# Or run directly
.\DeepCleanPro.ps1 -Profile Gaming
</code></pre>
<h4>Benefits:</h4>
<ul>
<li>✅ Full source code</li>
<li>✅ Can modify and customize</li>
<li>✅ Easy updates with <code>git pull</code></li>
<li>✅ Run tests locally</li>
</ul>
<hr>
<h3>Method 4: Manual Download</h3>
<ol>
<li>Go to <a href="https://github.com/Dr-Diodac/deep-clean-pro/releases">Releases Page</a></li>
<li>Download <code>DeepCleanPro-v2.2.0.zip</code></li>
<li>Extract to <code>C:\DeepCleanPro</code></li>
<li>Run <code>DEPLOY.ps1</code> as Administrator</li>
</ol>
<hr>
<h2>🎮 First Run</h2>
<h3>Choose Your Profile</h3>
<p>After installation, choose the right profile for your needs:</p>
<pre><code class="language-powershell"># For gaming PCs (FPS boost)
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
</code></pre>
<h3>What Happens During Installation?</h3>
<ol>
<li><strong>System Check</strong> - Verifies compatibility</li>
<li><strong>Backup Creation</strong> - Saves current settings</li>
<li><strong>Optimization</strong> - Applies selected profile</li>
<li><strong>Cleanup</strong> - Removes junk files</li>
<li><strong>Report</strong> - Shows what was done</li>
</ol>
<hr>
<h2>🔧 Post-Installation</h2>
<h3>Verify Installation</h3>
<p>Run validation script:</p>
<pre><code class="language-powershell">C:\DeepCleanPro\Scripts\VALIDATE.ps1
</code></pre>
<p>Expected output:</p>
<pre><code>✅ Administrator privileges confirmed
✅ PowerShell 5.1+ Compatible
✅ Environment variable support working
✅ Execution policy compatible
✅ All checks passed!
</code></pre>
<h3>Create Desktop Shortcuts</h3>
<pre><code class="language-powershell">C:\DeepCleanPro\Scripts\CreateDesktopShortcuts.ps1
</code></pre>
<h3>Schedule Weekly Maintenance</h3>
<pre><code class="language-powershell">.\DeepCleanPro.ps1 -CreateScheduledTask
</code></pre>
<hr>
<h2>❌ Troubleshooting</h2>
<h3>Common Issues &amp; Fixes</h3>
<h4>"Cannot run scripts" Error</h4>
<p><strong>Problem:</strong> Execution policy blocking scripts</p>
<p><strong>Solution:</strong></p>
<pre><code class="language-powershell">Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force
</code></pre>
<hr>
<h4>"Access Denied" Error</h4>
<p><strong>Problem:</strong> Not running as Administrator</p>
<p><strong>Solution:</strong></p>
<ol>
<li>Right-click PowerShell</li>
<li>Select "Run as administrator"</li>
<li>Try again</li>
</ol>
<hr>
<h4>"Command not recognized"</h4>
<p><strong>Problem:</strong> Old PowerShell version</p>
<p><strong>Solution:</strong></p>
<pre><code class="language-powershell"># Update PowerShell
winget install Microsoft.PowerShell

# Or download manually
# https://github.com/PowerShell/PowerShell/releases
</code></pre>
<hr>
<h4>"Internet connection required"</h4>
<p><strong>Problem:</strong> Can't reach GitHub</p>
<p><strong>Solution:</strong></p>
<ol>
<li>Check internet connection</li>
<li>Check firewall settings</li>
<li>Try manual download method</li>
</ol>
<hr>
<h2>📊 Installation Success Checklist</h2>
<p>After installation, verify:</p>
<ul>
<li>[ ] Deep Clean Pro runs without errors</li>
<li>[ ] Desktop shortcuts created</li>
<li>[ ] Test mode works (<code>-WhatIf</code>)</li>
<li>[ ] Backup folder exists (<code>C:\DeepCleanPro\Backups</code>)</li>
<li>[ ] Log file created (<code>C:\DeepCleanPro\Logs</code>)</li>
</ul>
<hr>
<h2>🚀 Next Steps</h2>
<ol>
<li>
<p><strong>Run Test Mode</strong> - See what will change</p>
<pre><code class="language-powershell">.\DeepCleanPro.ps1 -WhatIf
</code></pre>
</li>
<li>
<p><strong>Choose Your Profile</strong> - Gaming? Dev? Music?</p>
<pre><code class="language-powershell">.\DeepCleanPro.ps1 -Profile [YourChoice]
</code></pre>
</li>
<li>
<p><strong>Quick Optimization</strong> - Fast 5-minute cleanup</p>
<pre><code class="language-powershell">.\DeepCleanPro.ps1 -QuickMode
</code></pre>
</li>
</ol>
<hr>
<h2>🆘 Need Help?</h2>
<ul>
<li>📖 <strong><a href="https://claude.ai/chat/Beginners-Guide">Beginners Guide</a></strong> - Step-by-step with pictures</li>
<li>💬 <strong><a href="https://github.com/Dr-Diodac/deep-clean-pro/discussions">Discussions</a></strong> - Ask questions</li>
<li>🐛 <strong><a href="https://github.com/Dr-Diodac/deep-clean-pro/issues">Report Issues</a></strong> - Bug reports</li>
</ul>
<hr>
&lt;div align="center"&gt;
<p><strong><a href="https://claude.ai/chat/Home">← Back to Home</a></strong> | <strong><a href="https://claude.ai/chat/First-Run">Next: First Run →</a></strong></p>
&lt;/div&gt;</body></html><!--EndFragment-->
</body>
</html># 🚀 Installation Guide

<div align="center">

![Installation](https://img.shields.io/badge/Setup_Time-2_minutes-green?style=for-the-badge)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)

</div>

---

## 📋 Table of Contents
- [[System Requirements](https://claude.ai/chat/be543b46-55cc-468a-9a7a-65a1215f3e76#-system-requirements)](#-system-requirements)
- [[Installation Methods](https://claude.ai/chat/be543b46-55cc-468a-9a7a-65a1215f3e76#-installation-methods)](#-installation-methods)
  - [[Method 1: One-Click Install](https://claude.ai/chat/be543b46-55cc-468a-9a7a-65a1215f3e76#method-1-one-click-install-easiest)](#method-1-one-click-install-easiest)
  - [[Method 2: Download Shortcuts](https://claude.ai/chat/be543b46-55cc-468a-9a7a-65a1215f3e76#method-2-download-ready-made-shortcuts)](#method-2-download-ready-made-shortcuts)
  - [[Method 3: Git Clone](https://claude.ai/chat/be543b46-55cc-468a-9a7a-65a1215f3e76#method-3-git-clone-advanced)](#method-3-git-clone-advanced)
  - [[Method 4: Manual Download](https://claude.ai/chat/be543b46-55cc-468a-9a7a-65a1215f3e76#method-4-manual-download)](#method-4-manual-download)
- [[First Run](https://claude.ai/chat/be543b46-55cc-468a-9a7a-65a1215f3e76#-first-run)](#-first-run)
- [[Troubleshooting](https://claude.ai/chat/be543b46-55cc-468a-9a7a-65a1215f3e76#-troubleshooting)](#-troubleshooting)

---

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

---

## 🎯 Installation Methods

### Method 1: One-Click Install (EASIEST!)

Perfect for beginners - just one command!

#### Step-by-Step:

1. **Open PowerShell as Administrator**
   - Press `Windows + X`
   - Click "Windows PowerShell (Admin)"
   - Click "Yes" when asked

2. **Copy this command:**
```powershell
irm 'https://gist.githubusercontent.com/Dr-Diodac/25787f26b3506573bd4df4c42d1ffce7/raw/DeepCleanPro-Launcher.ps1' | iex
```

3. **Paste** (Right-click in PowerShell)

4. **Press Enter**

5. **Done!** Deep Clean Pro is now running!

<div align="center">

![Success](https://img.shields.io/badge/Status-Installed-success?style=for-the-badge)

</div>

---

### Method 2: Download Ready-Made Shortcuts

Don't like command lines? Use our shortcuts!

#### Available Shortcuts:

| Shortcut | Description | Time |
|----------|------------|------|
| 🚀 **Quick-Fix.bat** | Basic optimization | 5 min |
| 🎮 **Gaming-Mode.bat** | Gaming optimization | 10 min |
| 💻 **Dev-Mode.bat** | Developer setup | 10 min |
| 🎵 **Music-Mode.bat** | Audio optimization | 10 min |
| 🧪 **Test-Mode.bat** | Preview changes | 2 min |

#### How to Use:
1. [[Download shortcuts pack](https://github.com/Dr-Diodac/deep-clean-pro/releases)](https://github.com/Dr-Diodac/deep-clean-pro/releases)
2. Extract the ZIP file
3. Right-click → "Run as administrator"
4. Follow on-screen instructions

---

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

---

### Method 4: Manual Download

1. Go to [[Releases Page](https://github.com/Dr-Diodac/deep-clean-pro/releases)](https://github.com/Dr-Diodac/deep-clean-pro/releases)
2. Download `DeepCleanPro-v2.2.0.zip`
3. Extract to `C:\DeepCleanPro`
4. Run `DEPLOY.ps1` as Administrator

---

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

1. **System Check** - Verifies compatibility
2. **Backup Creation** - Saves current settings
3. **Optimization** - Applies selected profile
4. **Cleanup** - Removes junk files
5. **Report** - Shows what was done

---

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

---

## ❌ Troubleshooting

### Common Issues & Fixes

#### "Cannot run scripts" Error

**Problem:** Execution policy blocking scripts

**Solution:**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force
```

---

#### "Access Denied" Error

**Problem:** Not running as Administrator

**Solution:**
1. Right-click PowerShell
2. Select "Run as administrator"
3. Try again

---

#### "Command not recognized"

**Problem:** Old PowerShell version

**Solution:**
```powershell
# Update PowerShell
winget install Microsoft.PowerShell

# Or download manually
# https://github.com/PowerShell/PowerShell/releases
```

---

#### "Internet connection required"

**Problem:** Can't reach GitHub

**Solution:**
1. Check internet connection
2. Check firewall settings
3. Try manual download method

---

## 📊 Installation Success Checklist

After installation, verify:

- [ ] Deep Clean Pro runs without errors
- [ ] Desktop shortcuts created
- [ ] Test mode works (`-WhatIf`)
- [ ] Backup folder exists (`C:\DeepCleanPro\Backups`)
- [ ] Log file created (`C:\DeepCleanPro\Logs`)

---

## 🚀 Next Steps

1. **Run Test Mode** - See what will change
   ```powershell
   .\DeepCleanPro.ps1 -WhatIf
   ```

2. **Choose Your Profile** - Gaming? Dev? Music?
   ```powershell
   .\DeepCleanPro.ps1 -Profile [YourChoice]
   ```

3. **Quick Optimization** - Fast 5-minute cleanup
   ```powershell
   .\DeepCleanPro.ps1 -QuickMode
   ```

---

## 🆘 Need Help?

- 📖 **[[Beginners Guide](https://claude.ai/chat/Beginners-Guide)](Beginners-Guide)** - Step-by-step with pictures
- 💬 **[[Discussions](https://github.com/Dr-Diodac/deep-clean-pro/discussions)](https://github.com/Dr-Diodac/deep-clean-pro/discussions)** - Ask questions
- 🐛 **[[Report Issues](https://github.com/Dr-Diodac/deep-clean-pro/issues)](https://github.com/Dr-Diodac/deep-clean-pro/issues)** - Bug reports

---

<div align="center">

**[[← Back to Home](https://claude.ai/chat/Home)](Home)** | **[[Next: First Run →](https://claude.ai/chat/First-Run)](First-Run)**

</div>
