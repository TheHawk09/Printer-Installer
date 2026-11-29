# Enterprise Network Printer Deployment & Management Suite

Enterprise network printer deployment package for Microsoft Intune, Company Portal, and cross-platform administrative management across GTG. Supports automated deployment, self-healing diagnostics, multi-tier connection redundancy, and enterprise security hardening for Windows, traditional Linux, and NixOS.

---

## Repository File Manifest

| File | Platform | Role | Description |
| :--- | :--- | :--- | :--- |
| [`Install-Printers.ps1`](Install-Printers.ps1) | Windows | **Core Deployment Engine** | PowerShell deployment engine with dynamic CP437 box-drawing TUI, bracketless progress bars, 4-tier connection fallback, pre-flight diagnostics, automated self-healing, Company Portal popup unhiding, uninstallation, and 13 CLI operations. |
| [`Kopiator.bat`](Kopiator.bat) | Windows | **Zero-Config Launcher** | Double-clickable batch launcher with execution policy bypass. Automatically provisions and dynamically verifies `Install-Printers.ps1` against GitHub's authoritative Git object SHA if missing locally. |
| [`install-printers.sh`](install-printers.sh) | Linux | **Universal CUPS Engine** | Distro-agnostic Bash deployment and diagnostic engine for Arch Linux, Debian, Ubuntu, Fedora, openSUSE, and NixOS. Supports subcommands, on-demand printing, and CUPS queue configuration. |
| [`gtg-printers.nix`](gtg-printers.nix) | NixOS | **Declarative NixOS Module** | Declarative NixOS configuration module provisioning CUPS queues, enabling Samba backends, and configuring default copiers with zero state drift. |
| [`flake.nix`](flake.nix) | NixOS / Nix | **Flake Packaging** | Flake exposing the `gtg-printers` package, `nixosModules`, and `homeModules` for Flake-based systems. |
| [`Detect-Printers.ps1`](Detect-Printers.ps1) | Windows | **Intune Detection Rule** | Lightweight detection rule script for Microsoft Intune Win32 app deployment, validating active mapping of all required copiers in the user profile with spooler health guards. |
| [`LICENSE`](LICENSE) | All | **License** | MIT License. |
| [`.gitattributes`](.gitattributes) | All | **Git Normalization** | Enforces strict Windows line endings (`CRLF`) for PowerShell and Batch scripts, and `LF` for Bash scripts, Nix expressions, and Markdown documentation. |

---

## Microsoft Intune / Company Portal Deployment Guide

When packaging this repository as a Win32 App (`.intunewin`) in the Microsoft Intune Admin Center:

### 1. Win32 App Packaging (`IntuneWinAppUtil.exe`)

Place the repository files into a source directory (e.g., `C:\IntuneSource\GTG-Printers`) and package using the official Microsoft Win32 Content Prep Tool:

```cmd
IntuneWinAppUtil.exe -c "C:\IntuneSource\GTG-Printers" -s "Install-Printers.ps1" -o "C:\IntuneOutput" -q
```

### 2. App Information
* **Name**: GTG Kopiatorer (L, TB, PB)
* **Description**: Enterprise network copier deployment for GTG students and staff (`L-Kopiator`, `TB-Kopiator`, `PB-Kopiator`).
* **Publisher**: GTG IT
* **Category**: Productivity / Utilities

### 3. Program Configuration

| Property | Value | Notes |
| :--- | :--- | :--- |
| **Install command** | `powershell.exe -WindowStyle Hidden -NoProfile -ExecutionPolicy Bypass -File .\Install-Printers.ps1 -PauseOnError` | Per-user deployment: runs silently on success; pops up interactive diagnostic window on error. |
| **Uninstall command** | `powershell.exe -WindowStyle Hidden -NoProfile -ExecutionPolicy Bypass -File .\Install-Printers.ps1 -Uninstall -PauseOnError` | Clean removal from user profile (closes on success; pops up on error). |
| **Install behavior** | **User** | Network printer connections reside in `HKCU`, not machine-wide. |
| **Device restart behavior** | **Determine behavior based on return codes** | No system reboot required. |

> **Company Portal Failure Visibility**: When installed via Microsoft Company Portal using `-WindowStyle Hidden ... -PauseOnError`, the installer executes completely silently and invisibly in the background on success. If a deployment fails (e.g. student is at home and Port 445 is unreachable, or Point-and-Print policy blocks driver download), the installer automatically pops up an interactive visible error report window over Company Portal detailing the exact root cause, active Wi-Fi SSID, and remediation advice. As soon as the student presses any key, the popup window closes and reports the failure code to Intune.
>
> **Headless / Unattended Logging Alternative**: For machine automation or CI/CD pipelines where no interactive window should ever appear, replace `-PauseOnError` with `-NoPauseErrorVerbose` to capture full engine failure traces directly in Intune Management Extension (`IntuneManagementExtension.log`) without waiting for user input.

### 4. Return Codes (Exit Codes)

| Return Code | Type | Meaning in Intune |
| :--- | :--- | :--- |
| **`0`** | **Success** | All requested copiers mapped and verified successfully. |
| **`1`** | **Hard Error** | One or more printer connections failed to configure. |
| **`2`** | **Fast-Fail / Retry** | Device is off-campus (SMB 445 unreachable). Intune schedules retry on next network sync. |

### 5. Detection Rule
* **Rules format**: Use a custom script
* **Script file**: Select [`Detect-Printers.ps1`](Detect-Printers.ps1)
* **Run script as 32-bit process on 64-bit clients**: No
* **Enforce script signature check and display**: No
* *(Detects whether `L-Kopiator`, `TB-Kopiator`, and `PB-Kopiator` are all active in the user profile)*.

### 6. Requirements
* **Operating system architecture**: 64-bit (`x64`, `ARM64`) and 32-bit (`x86`)
* **Minimum operating system**: Windows 10 1607 (Build 14393) or later / Windows 11
* **Disk space required**: 15 MB
* **Prerequisites**: Windows PowerShell 5.1 (`powershell.exe`) and local Print Spooler service

### 7. Assignment Strategies
* **Available for enrolled devices (Recommended for Company Portal)**:
  * Target user groups (e.g. `All-Students`, `All-Staff`).
  * Enables self-service installation through Company Portal. Users click "Install" at their convenience when on campus.
  * Thanks to `-PauseOnError`, the installation completes silently when successful, and automatically pops up the diagnostic failure notice if attempted off-campus or if a policy block occurs.
* **Required deployments**:
  * Target device or user groups for mandatory deployment.
  * When off-campus, the pre-flight check returns exit code `2`, causing Intune to automatically schedule a retry on the next policy sync without reporting a permanent failure.

### 8. Intune Win32 App Lifecycle Architecture

```text
[ Microsoft Intune Admin Center ]
  │
  ├─► Packages repository files into .intunewin via IntuneWinAppUtil.exe
  └─► Deploys Win32 App targeted to Student/Staff Azure AD groups
        │
        ▼ (Intune Management Extension sync)
[ Client Workstation: Detect-Printers.ps1 ]
  │
  ├──► All 3 copiers mapped in user profile ──► Exit 0 (App marked as Installed)
  │
  └──► One or more copiers missing ──────────► Exit 1 (Triggers installation)
        │
        ▼ (User clicks "Install" in Company Portal)
[ Execution: Install-Printers.ps1 -PauseOnError ]
        │
        ├──► Port 445 Reachable (On-Campus / VPN):
        │      ├─ 1. Verifies local Print Spooler & clears corrupt caches
        │      ├─ 2. Auto-provisions Point-and-Print server trust (if Admin)
        │      ├─ 3. Maps queues via 4-tier engine fallback (WMI/Cmdlet/COM/API)
        │      ├─ 4. Locks offline-safe default printer (0ms PDF dialogs)
        │      └─ 5. Closes silently with Exit 0 ──► Company Portal: Installed
        │
        └──► Port 445 Blocked (Off-Campus / Untrusted Wi-Fi):
               ├─ 1. Detects non-interactive / hidden console host
               ├─ 2. Pops up visible interactive error notice window on desktop
               ├─ 3. Explains root cause: "Connect to GTC Student/Staff Wi-Fi"
               └─ 4. User presses key ──► Closes and exits with Exit 2 (Retry scheduled)
```

### 9. Intune Return Code Mapping
Configure the return codes below under the **Program** configuration step in the Microsoft Intune Admin Center to ensure Intune correctly interprets script exit codes:

| Return Code | Code Type | Description | Intune Agent Behavior |
| :--- | :--- | :--- | :--- |
| **`0`** | **Success** | All copiers mapped successfully and offline-safe default set | Marks Win32 app as **Installed** in Company Portal and Endpoint Manager. |
| **`2`** | **Fast Retry** | Pre-flight SMB/RPC Port 445 check failed (client off-campus or disconnected) | Intune marks deployment as pending retry on next policy sync without reporting failure to administrator. |
| **`1`** | **Failed** | General failure (spooler stopped, RPC failure, or unhandled exception) | Reports failure in Company Portal; administrator can inspect diagnostic log for root cause. |
| **`1707`** | **Success** | Standard Win32 success code (no reboot required) | Marks Win32 app as **Installed**. |

### 10. Intune Management Extension (IME) Log Correlation
When diagnosing Win32 app deployments, correlate Intune's client agent log with the installer's local diagnostic log:

* **Intune Agent Log**: `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\IntuneManagementExtension.log`
  * Contains Win32 app detection status (`Detect-Printers.ps1`), command execution lines, process exit codes, and retry scheduling.
  * Search for `[Win32App]` or `Detect-Printers.ps1` to view detection output (`Installed` -> exit 0; empty/error -> exit 1).
* **Installer Diagnostic Log**: `%LOCALAPPDATA%\GTG-Printers\PrinterInstaller.log`
  * Contains timestamped multi-tier engine fallback traces (WMI, Add-Printer, COM, API), network pre-flight status, Point-and-Print policy checks, and Spooler telemetry.
  * Can be opened directly on the client workstation by running `.\Install-Printers.ps1 -ShowLog`.

---

## Standalone / Manual Usage (Windows)

Administrators, students, and technicians can run [`Install-Printers.ps1`](Install-Printers.ps1) directly using command-line tags or double-clicking [`Kopiator.bat`](Kopiator.bat):

> **Auto-Provisioning Launcher**: If [`Kopiator.bat`](Kopiator.bat) is executed in an environment without `Install-Printers.ps1` (e.g. distributed standalone or copied to Desktop), it automatically fetches `Install-Printers.ps1` from the official repository and enforces a 4-phase integrity and security verification:
> 1. **Size Guard**: Verifies file size exceeds 10 KB to prevent truncated or empty downloads.
> 2. **PowerShell AST Parsing**: Invokes `[System.Management.Automation.Language.Parser]` to guarantee zero syntax or script parsing errors.
> 3. **Content Signature**: Validates authentic GTG script tokens (`ENTERPRISE NETWORK PRINTER MANAGER`, `L-Kopiator`) to reject captive portal HTML intercepts.
> 4. **Dynamic Cryptographic Git SHA**: Dynamically queries GitHub's REST API (`/contents/Install-Printers.ps1`) to verify that the downloaded payload's Git blob SHA bit-for-bit matches GitHub's authoritative repository object hash on `main`. No hardcoded hash files needed.
>
> **Automation-Aware Execution**: Passing `-NoPause` to [`Kopiator.bat`](Kopiator.bat) suppresses the terminal pause prompt for headless task runners. Passing `-NoPauseErrorVerbose` ensures non-blocking automation while dumping comprehensive engine error traces if a deployment fails. Passing `-PauseOnError` closes automatically on success but pauses on error for interactive troubleshooting.
>
> **Winget-Style Multi-Progress Dashboard**: Displays a pinned, 4-bar dynamic progress dashboard (1 overall deployment bar + 3 per-copier status bars) that updates live in-place using ANSI terminal codes, replacing PowerShell's default progress pane with clean, zero-flicker animations.

### 1. Default Run (Install All Copiers)
Installs and maps all three GTG network copiers (`L-Kopiator`, `TB-Kopiator`, `PB-Kopiator`) for the current user:
```powershell
.\Install-Printers.ps1
```
* Runs automated pre-flight self-healing (verifies Print Spooler, checks Point-and-Print driver policies, flushes stale spool cache).
* Resolves print server via internal DNS (`172.16.0.7`/`8`) or direct IP (`172.16.0.32`).
* Maps queues with 4-tier engine fallback (WMI, PowerShell, COM, Windows C API).

### 2. Install Specific Queues Only (`-Printers` / `-DefaultPrinter`)
Allows installing only the copier for a specific building or campus department, and optionally setting it as default:
```powershell
# Install L-Kopiator only and set as default:
.\Install-Printers.ps1 -Printers @("L-Kopiator") -DefaultPrinter "L-Kopiator"

# Install TB and PB copiers only:
.\Install-Printers.ps1 -Printers @("TB-Kopiator", "PB-Kopiator")
```

### 3. Install and Send Physical Test Page (`-PrintTestPage`)
Connects the queues and immediately sends a native Windows test page via `rundll32 printui.dll,PrintUIEntry /k` to verify physical printing and driver rendering on the hardware:
```powershell
.\Install-Printers.ps1 -PrintTestPage
```

### 4. Clean Uninstallation Mode (`-Uninstall`)
Unmaps and removes the GTG copier connections from the current user profile. Useful during student offboarding, computer reallocation, or troubleshooting corrupted printer user-profiles:
```powershell
.\Install-Printers.ps1 -Uninstall
```
*(Can also be invoked via `Kopiator.bat -Uninstall`)*.

### 5. Check Installed Queues (`-ListInstalled`)
Queries both the Windows Print Spooler and WMI `Win32_Printer` subsystem to display which network copiers are currently active in the user profile, marking which one is the system default:
```powershell
.\Install-Printers.ps1 -ListInstalled
```

### 6. Discover Available Server Queues (`-ListAvailable`)
Queries the remote print server (`gtcps001.gtc.local` / `172.16.0.32`) to dynamically list all publicly visible shared print queues:
```powershell
.\Install-Printers.ps1 -ListAvailable
```

### 7. Fix Point-and-Print Driver Policy (`-FixPointAndPrint`)
Windows 10 and 11 block non-administrative users from downloading shared printer drivers from remote servers (PrintNightmare security mitigation). This command whitelists `gtcps001.gtc.local` and `172.16.0.32` in `HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\Printers\PointAndPrint` and suppresses driver installation elevation prompts:
```powershell
.\Install-Printers.ps1 -FixPointAndPrint
```
> **Self-Elevation**: Automatically requests a Windows UAC prompt if executed in a standard user terminal.

### 8. Flush Stuck Spool Queues & Restart Spooler (`-RestartSpooler`)
Fixes hung printing by safely stopping the local Spooler service, purging corrupted or abandoned `.SPL` and `.SHD` spool files from `C:\Windows\System32\spool\PRINTERS`, and restarting the service:
```powershell
.\Install-Printers.ps1 -RestartSpooler
```
> **Self-Elevation**: Automatically requests a Windows UAC prompt if executed in a standard user terminal.

### 9. Open Windows Printers & Scanners GUI (`-OpenSettings`)
Directly launches the modern Windows 10/11 Settings app to the "Printers & Scanners" page (`ms-settings:printers`) for quick visual verification:
```powershell
.\Install-Printers.ps1 -OpenSettings
```

### 10. Interactive Terminal Menu (`-Menu`)
Presents a user-friendly numbered console menu to let technicians or students select operations without memorizing flags:
```powershell
.\Install-Printers.ps1 -Menu
```
```text
  === INSTALLATION OPTIONS ===
  [1]  Install All Copiers (L-Kopiator, TB-Kopiator, PB-Kopiator)
  [2]  Install L-Kopiator only
  [3]  Install TB-Kopiator only
  [4]  Install PB-Kopiator only
  [5]  Install All & Print Test Page

  === MANAGEMENT & TOOLS ===
  [6]  List Installed Network Printers
  [7]  Discover Available Shares on Server
  [8]  Uninstall All Copiers
  [9]  Flush Queue & Restart Print Spooler (Requires Admin)
  [10] Fix Point-and-Print Driver Policy (Requires Admin)
  [11] Open Windows Printers & Scanners Settings
  [12] Open Diagnostic Log
  [13] Check / Launch PaperCut MF Client
  [14] Lock Offline-Safe Default (Microsoft Print to PDF)
  [0]  Exit
```

### 11. View Diagnostic Log (`-ShowLog`)
Opens the timestamped log file (`%LOCALAPPDATA%\GTG-Printers\PrinterInstaller.log`) directly in Notepad for instant review. The log automatically archives and rotates when exceeding 2 MB:
```powershell
.\Install-Printers.ps1 -ShowLog
```

### 12. Offline Crash Guard & Zero-Lag Print Dialogs (`-SetSafeDefault`)
When network copiers are set as the Windows default printer, opening print dialogs (`Ctrl+P`) or clicking "Export as PDF" while off-campus triggers a synchronous 30-60 second SMB/RPC timeout that freezes or crashes applications (Word, Chrome, Edge, Acrobat). Furthermore, Windows 10/11 auto-manages the default printer by default, silently promoting the school copier to default after on-campus printing.

`Install-Printers.ps1` automatically eliminates this issue during installation by:
1. Locking `LegacyDefaultPrinterMode = 1` in the user registry to disable automatic default printer hijacking.
2. Setting `Microsoft Print to PDF` (or a local virtual printer) as the persistent default so print dialogs and PDF exports initialize instantly in 0 ms offline.

To enforce this crash-guard policy manually at any time:
```powershell
.\Install-Printers.ps1 -SetSafeDefault
```

### 13. Dynamic Cryptographic Audit (Git Object SHA)
To manually audit and verify that your local copy of `Install-Printers.ps1` matches GitHub's authoritative blob SHA without relying on static files:
```powershell
# 1. Fetch remote authoritative SHA dynamically from GitHub API:
$wc = New-Object System.Net.WebClient
$wc.Headers['User-Agent'] = 'PrinterInstaller/1.0'
$remoteSha = ($wc.DownloadString('https://api.github.com/repos/TheHawk09/Printer-Installer/contents/Install-Printers.ps1') | ConvertFrom-Json).sha

# 2. Compute Git blob SHA of local file:
$bytes = [System.IO.File]::ReadAllBytes('.\Install-Printers.ps1')
$header = [System.Text.Encoding]::ASCII.GetBytes("blob $($bytes.Length)`0")
$all = New-Object byte[] ($header.Length + $bytes.Length)
[Buffer]::BlockCopy($header, 0, $all, 0, $header.Length)
[Buffer]::BlockCopy($bytes, 0, $all, $header.Length, $bytes.Length)
$localSha = -join ([System.Security.Cryptography.SHA1]::Create().ComputeHash($all) | ForEach-Object { '{0:x2}' -f $_ })

if ($remoteSha -eq $localSha) {
    Write-Host "Integrity Verified: Local file matches GitHub main blob ($localSha)" -ForegroundColor Green
} else {
    Write-Host "Notice: Local file differs from GitHub main (Remote: $remoteSha, Local: $localSha)" -ForegroundColor Yellow
}
```

### 14. PaperCut MF Client Integration (`-StartPaperCut`)
GTG network copiers require the PaperCut MF Client (`pc-client.exe`) to be running on the user's workstation in order to release print jobs at physical copier terminals. If stopped or not installed, users cannot authenticate at the badge reader or release their print queue.
The installer automatically inspects the status of `pc-client` in Step 1. Passing `-StartPaperCut` (or `--start-papercut` on Linux) will automatically detect installed client paths and launch it:
```powershell
.\Install-Printers.ps1 -StartPaperCut
```

### 15. Duplex Long-Edge Policy Enforcement (`-Duplex`)
To minimize paper waste and ensure eco-friendly school operations, print tickets are automatically configured for two-sided (duplex) long-edge printing upon queue creation.
* Enabled by default (`-Duplex:$true` on Windows, `--duplex` on Linux).
* Can be overridden by passing `-Duplex:$false` on Windows or `--no-duplex` on Linux.

### 16. Terminal Pause & Automation Flags (`-NoPause`, `-NoPauseErrorVerbose`, `-PauseOnError`)
To support diverse automation, CI/CD runners, and student self-service scenarios:
* **`-NoPause`**: Standard non-blocking flag. Never pauses for user input upon completion or failure.
* **`-NoPauseErrorVerbose`**: Non-blocking automated mode. Never pauses for user input, but if an installation fails or the server is unreachable, it dumps full verbose error diagnostics (per-engine exception messages, WMI codes, Point-and-Print policy states, network diagnostics, and recent log traces) directly to standard output/standard error. Ideal for CI/CD runners, Intune packaging logs, and headless scheduled tasks.
* **`-PauseOnError`**: Interactive troubleshooting mode. Automatically closes without prompting on success. If launched from a visible console, it pauses in-place; if launched with a hidden or redirected console (e.g. from Microsoft Company Portal via `-WindowStyle Hidden`), it automatically unhides and pops up an interactive visible error report window over the desktop so the user is directly informed of why the installation failed.

```powershell
# Headless automation with full verbose failure diagnostics:
.\Install-Printers.ps1 -NoPauseErrorVerbose

# Interactive self-service (close on success, pause on failure):
.\Install-Printers.ps1 -PauseOnError
```

---

## Linux Deployment: Deployment Paths

Linux systems support three deployment paths depending on user requirements:

1. **On-Demand Printing via Flake (`nix run`)**: Direct printing and diagnostics without root privileges or modifying system configurations.
2. **Declarative NixOS Module (`gtg-printers.nix`)**: System-wide configuration module for NixOS workstations.
3. **Shell Script (`install-printers.sh`)**: Direct CLI script for Arch, Debian, Ubuntu, Fedora, openSUSE, and other distributions.

---

### Approach 1: On-Demand Printing via Nix Flake (`nix run`)

Running via `nix run` packages the deployment engine into an isolated Nix environment without modifying system options:

```bash
# Print a document directly via Nix Flake (no host changes, no root):
nix run "github:TheHawk09/Printer-Installer#print" -- document.pdf --user <gtg_username>

# Specify target copier (e.g. TB-Kopiator):
nix run "github:TheHawk09/Printer-Installer#print" -- document.pdf --default "TB-Kopiator" --user <gtg_username>

# Open interactive diagnostics menu:
nix run github:TheHawk09/Printer-Installer

# Query local CUPS inventory:
nix run github:TheHawk09/Printer-Installer -- list

# Format Nix files:
nix fmt
```

* **Zero System Mutation**: Sends print jobs directly to the print server without altering `/etc/nixos/configuration.nix`.
* **Isolated Closure**: Wraps required dependencies (`cups`, `samba`) directly from the Nix store.
* **PaperCut Account Association**: Passes domain credentials so print jobs are correctly queued under your student account for badge release at physical copiers.

---

### Approach 2: NixOS Declarative Module (`gtg-printers.nix`)

For users who want permanent, declarative queue configuration in NixOS:

#### 1. Architecture Details
* **Isolated SMB Backend**: Packages `smbspool` into a store derivation loaded via `services.printing.drivers = [ smbBackend ];`, avoiding full Samba server daemons.
* **Offline-Safe Raw Queues (`model = "raw"`)**: Uses raw queues to ensure `nixos-rebuild switch` does not block on live network discovery when off-campus.
* **Input Assertions**: Validates queue names and print server settings at Nix evaluation time.

#### 2. Standard NixOS (`/etc/nixos/configuration.nix`)
Copy [`gtg-printers.nix`](gtg-printers.nix) into `/etc/nixos/`:
```bash
sudo cp ./gtg-printers.nix /etc/nixos/
```
Then import and enable it in `/etc/nixos/configuration.nix`:
```nix
{ config, pkgs, ... }:

{
  imports = [
    ./hardware-configuration.nix
    ./gtg-printers.nix
  ];

  # Enable the GTG printers module:
  services.gtg-printers = {
    enable = true;
    printers = [ "L-Kopiator" "TB-Kopiator" "PB-Kopiator" ];
    defaultPrinter = "L-Kopiator";
    duplex = true;
    useDirectIp = true; # Fallback to 172.16.0.32
  };
}
```
Apply the configuration:
```bash
sudo nixos-rebuild switch
```

#### 3. Flake-Based NixOS (`flake.nix`)
```nix
{
  inputs = {
    nixpkgs.url = "github:NixOS/nixpkgs/nixos-unstable";
    gtg-printers.url = "github:TheHawk09/Printer-Installer";
  };

  outputs = { self, nixpkgs, gtg-printers, ... }: {
    nixosConfigurations.my-laptop = nixpkgs.lib.nixosSystem {
      system = "x86_64-linux";
      modules = [
        ./configuration.nix
        gtg-printers.nixosModules.default
        {
          services.gtg-printers.enable = true;
        }
      ];
    };
  };
}
```

#### 4. Home Manager Preferences (`gtg-home.nix`)
For users managing CUPS user options via Home Manager:
```nix
imports = [ ./gtg-home.nix ];
programs.gtg-printers = {
  enable = true;
  defaultPrinter = "L-Kopiator";
  duplex = true;
  autostartPaperCut = false;
};
```

---

### Linux CLI Deployment (`install-printers.sh`)

[`install-printers.sh`](install-printers.sh) provides a native Bash deployment engine across Linux distributions.

#### 1. Distribution Packages

| Distribution Family | Package Installation | Backend Path | CUPS Group | Daemon Service |
| :--- | :--- | :--- | :--- | :--- |
| **Arch Linux / Manjaro** | `sudo pacman -S --needed cups samba` | `/usr/lib/cups/backend/smb` | `lp` | `cups.service` |
| **Debian / Ubuntu / Mint** | `sudo apt update && sudo apt install -y cups smbclient` | `/usr/lib/cups/backend/smb` | `lpadmin` | `cups` |
| **Fedora / RHEL** | `sudo dnf install -y cups samba-client` | `/usr/libexec/cups/backend/smb` | `wheel` / `sys` | `cups` |
| **openSUSE / SLES** | `sudo zypper install -y cups samba-client` | `/usr/lib/cups/backend/smb` | `lp` | `cups` |

#### 2. Linux CLI Usage

Make the script executable:
```bash
chmod +x ./install-printers.sh
```

**Subcommands:**
```bash
# Interactive menu (default when run in terminal with no options):
./install-printers.sh
# or explicitly:
./install-printers.sh menu

# Direct operations:
./install-printers.sh install               # Install all copiers
./install-printers.sh uninstall             # Remove copiers
./install-printers.sh list                  # List installed CUPS printers
./install-printers.sh print document.pdf    # Direct on-demand printing
./install-printers.sh restart-cups          # Restart CUPS daemon
./install-printers.sh log                   # View diagnostic log
```

**Options & Flags:**
```bash
# Direct print with GTG Active Directory / PaperCut credentials:
./install-printers.sh print document.pdf --user <username>
./install-printers.sh print document.pdf --user <username> --password <password>

# Specific printer and target server:
./install-printers.sh --printers "L-Kopiator" --default "L-Kopiator" --server "gtcps001.gtc.local"

# Custom Samba credentials file or domain:
./install-printers.sh print document.pdf --credentials ~/.config/GTG-Printers/credentials --domain GTC

# Plain machine-parseable output (disables TUI boxes):
./install-printers.sh --plain list

# Suppress ANSI colors (also respects NO_COLOR env var):
./install-printers.sh --no-color install

# Force imperative installation on NixOS or bypass network check:
./install-printers.sh --force-install

# Non-blocking automation with verbose failure diagnostics:
./install-printers.sh --no-pause-error-verbose install

# Close on success, pause only if errors occur:
./install-printers.sh --pause-on-error install

# Display full command help:
./install-printers.sh -h
```

#### 3. GTG Active Directory & PaperCut Authentication

GTG campus print servers require authentication so that PaperCut can track print jobs and release them at physical copier badge readers. When printing directly on Linux:
* **Interactive Prompt & Auto-Save**: If credentials are not specified and the server rejects unauthenticated access (`NT_STATUS_ACCESS_DENIED`), the script interactively prompts for your GTG username and password, retries transmission immediately, and offers to save credentials to `~/.config/GTG-Printers/credentials` with secure `0600` permissions.
* **Environment Variables**: Credentials can be configured in your shell environment:
  ```bash
  export GTG_USER="student.username"
  export GTG_PASSWORD="student.password"
  export GTG_DOMAIN="GTC"
  ```
* **Credentials File**: Alternatively, populate `~/.config/GTG-Printers/credentials`:
  ```ini
  username = student.username
  password = student.password
  domain = GTC
  ```
  Ensure permissions are locked: `chmod 600 ~/.config/GTG-Printers/credentials`.

#### 3. CUPS 3-Tier Driver Fallback Architecture

Linux handles print drivers through CUPS filters and PPDs. When mapping queues, [`install-printers.sh`](install-printers.sh) tests candidate target servers (`active_server`, then `FALLBACK_IP`) with an intelligent 3-tier driver fallback:

```
[ Queue Connection Attempt ]
             │
             ├──► Tier 1: Driverless IPP Everywhere (-m everywhere)
             │      Query queue directly for hardware capabilities (no local PPD)
             │
             ├──► Tier 2: Generic PostScript (-m drv:///sample.drv/generic.ppd)
             │      Standard Adobe PostScript PPD bundled with CUPS
             │
             └──► Tier 3: Raw Spool Queue (-m raw)
                    Offload rendering & paper accounting to server-side Windows Spooler
```

---

## Cross-Platform Architecture & Redundancy Matrix

| Feature | Windows (`Install-Printers.ps1`) | Linux (`install-printers.sh`) | NixOS (`gtg-printers.nix`) |
| :--- | :--- | :--- | :--- |
| **Paradigm** | Imperative / Scripted | Imperative / FHS Scripted | Declarative / Immutable Module |
| **Target Print Servers** | Dual: `gtcps001.gtc.local` $\rightarrow$ `172.16.0.32` | Dual: `gtcps001.gtc.local` $\rightarrow$ `172.16.0.32` | Dual: Direct IP or FQDN option |
| **DNS Resolution Fallback** | Primary DNS $\rightarrow$ Internal DCs (`172.16.0.7/8`) $\rightarrow$ Direct IP | Primary `getent` $\rightarrow$ Internal DCs (`dig @172.16.0.7/8`) $\rightarrow$ Direct IP | System `services.resolved` or Direct IP |
| **Pre-Flight Network Probe** | .NET `TcpClient.ConnectAsync` on Port 445 (SMB) | Native `/dev/tcp/$host/445` socket test with 2s timeout | Systemd socket activation |
| **Network Failure Retry Loop** | Interactive `R` retry with `Clear-DnsClientCache` | Interactive `R` retry with `resolvectl flush-caches` | Handled at rebuild / network online |
| **Driver Fallback Tiers** | **4 Tiers**: WMI $\rightarrow$ PowerShell $\rightarrow$ COM $\rightarrow$ `printui.dll` | **3 Tiers**: IPP Everywhere $\rightarrow$ Generic PostScript $\rightarrow$ Raw Queue | Offline-safe `model = "raw"` with duplex PPD options |
| **Spooler Auto-Recovery** | Inspects `Spooler` service; restarts if stopped | Inspects `cups.service`; starts via systemctl if stopped | Managed declaratively via systemd |
| **Backend Self-Healing** | Purges stuck `.SPL` / `.SHD` spool files | Detects missing `smb` backend; auto-links `smbspool` | `environment.systemPackages = [ pkgs.samba ]` |
| **Execution Logging** | `%LOCALAPPDATA%\GTG-Printers\PrinterInstaller.log` | `~/.local/share/GTG-Printers/PrinterInstaller.log` | Systemd journal (`journalctl -u cups`) |
| **Exit Codes** | `0` = Success, `1` = Hard Error, `2` = Offline/Fast-Fail | `0` = Success, `1` = Hard Error, `2` = Offline/Fast-Fail | Nix rebuild exit status |

---

## Enterprise Security & CWE Compliance Matrix

All scripts implement rigorous defenses against common software vulnerabilities (CWEs) and enterprise attack vectors:

| Vulnerability / CWE | Mitigation Architecture | Platforms |
| :--- | :--- | :--- |
| **CWE-200 / CWE-300 / CWE-918**<br>(NetNTLM Hash Coercion / SMB Leak) | Rejects public IP addresses in `-FallbackIP`, `-InternalDNSServers`, and DNS resolution. All SMB and RPC target addresses must strictly belong to private RFC 1918 subnets (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) or loopback. Prevents coerced authentication relay attacks. | Windows & Linux |
| **CWE-426 / CWE-427**<br>(Untrusted Search Path / Binary Planting) | Pins absolute executable paths to `%SystemRoot%\System32` for `notepad.exe`, `rundll32.exe`, `net.exe`, and `powershell.exe`. Prevents local binary hijacking from the current working directory. | Windows |
| **CWE-829 / CWE-250**<br>(Untrusted Elevation Sphere / UAC Escalation) | Restricts self-elevation (`-Verb RunAs`) to scripts residing on local fixed drives (`DriveType.Fixed`), blocking elevated execution from untrusted network shares (UNC) or removable USB media. | Windows |
| **CWE-732**<br>(Insecure Resource Permissions) | Hardens NTFS ACLs on `%LOCALAPPDATA%\GTG-Printers` with inheritance disabled, granting full control exclusively to the current user, local Administrators, and SYSTEM. On Linux, creates `~/.local/share/GTG-Printers` with `0700` mode. | Windows & Linux |
| **CWE-59 / CWE-367**<br>(Symlink Traversal & TOCTOU Attacks) | Verifies that log files, destination script caches, and spooler files are not Windows Reparse Points / junctions or Linux symlinks before writing, rotating, or purging. | Windows & Linux |
| **CWE-494 / CWE-353 / CWE-377 / CWE-330**<br>(Code Provisioning, Dynamic Git SHA Verification & Temp Files) | In `Kopiator.bat`, auto-downloaded scripts are staged in a cryptographically unique GUID temp file, validated for minimum size (> 10 KB), parsed via PowerShell AST for 0 syntax errors, checked for authentic GTG code tokens, and dynamically verified against GitHub's authoritative Git object SHA via the GitHub REST API on the fly without requiring any hardcoded checksum files. | Windows |
| **CWE-400 / CWE-404 / CWE-775**<br>(Resource Starvation & COM Leaks) | Disables socket linger (`LingerState = ($true, 0)`) on SMB pre-flight checks, explicitly releases COM subsystem objects (`[Marshal]::ReleaseComObject`), and triggers garbage collection to prevent handle exhaustion. | Windows |
| **CWE-642 / CWE-73**<br>(Registry Type Confusion & Injection) | Enforces explicit `REG_SZ` and `REG_DWORD` types in `HKLM` policies, purging any pre-existing values to neutralize `REG_EXPAND_SZ` environment variable injection. | Windows |
| **CWE-88 / CWE-78 / CWE-20**<br>(Argument Injection & Command Safety) | Sanitizes printer paths against embedded quotation marks and control characters before passing to native binaries, validates CLI parameters with strict regex, and isolates batch parameters using delayed expansion (`!RAW_ARGS!`). | Windows & Linux |
| **CWE-1188**<br>(Insecure Protocol Negotiation) | Safe, fault-tolerant TLS 1.2 / TLS 1.3 protocol configuration with proxy auto-discovery (`DefaultWebProxy` & `DefaultNetworkCredentials`) for seamless execution behind corporate firewalls. | Windows |

---

## Troubleshooting & Error Translation Matrix

| Error Pattern | Friendly Translation | Root Cause | Solution |
| :--- | :--- | :--- | :--- |
| **`0x80070005`** | **ACCESS DENIED** | Windows Point-and-Print policy blocked driver download (PrintNightmare). | Run `.\Install-Printers.ps1 -FixPointAndPrint` as Admin to whitelist server policies. |
| **`0x80070035`** | **NETWORK PATH NOT FOUND** | Print server is offline or unreachable on Port 445 (SMB). | Connect to GTG Wi-Fi (`GTC Student` / `GTC Staff`) or school VPN. |
| **`0x8007007B`** | **INVALID SHARE SYNTAX** | Printer share name is malformed or invalid. | Check copier name spelling in `-Printers` parameter. |
| **`0x800706BA`** | **RPC SERVER UNAVAILABLE** | The Print Spooler service on client or server is not responding. | Run `.\Install-Printers.ps1 -RestartSpooler` to reset the local Spooler. |
| **`0x800706BE`** | **RPC CALL FAILED** | Remote print spooler crashed or terminated during negotiation. | Retry installation; if persistent, contact IT to verify server spooler. |
| **`0x80070034`** | **NAME NOT FOUND** | Hostname cannot be resolved on local network segment. | Script automatically falls back to internal DCs (`172.16.0.7/8`) and IP (`172.16.0.32`). |
| **`0x800704C7`** | **OPERATION CANCELED** | Driver installation prompt was dismissed or canceled by the user. | Re-run script and allow driver installation, or run `-FixPointAndPrint`. |
| **`0x80070002`** | **DRIVER/FILE NOT FOUND** | A required driver package or `.inf` is missing from the server share. | Contact IT administrator to refresh the driver package on the print server. |
| **`3012`** | **QUEUE NOT FOUND** | Printer queue does not exist on the specified server share. | Run `.\Install-Printers.ps1 -ListAvailable` to see valid shared queues. |
| **`CUPS SMB Missing`** | **BACKEND NOT FOUND** | Linux CUPS lacks the `smb` backend (`smbspool`). | Install `samba-client` / `smbclient`; on NixOS enable `services.gtg-printers.enable = true` (which provides `smbBackend` automatically). |
| **`NT_STATUS_ACCESS_DENIED`** | **AUTH REQUIRED** | Print server rejected unauthenticated access; local Linux user is not domain-joined. | Pass `--user <gtg_username>` / `-u` to prompt for password, set `GTG_USER` and `GTG_PASSWORD`, or save credentials to `~/.config/GTG-Printers/credentials` (`chmod 600`). |
| **`PaperCut Stopped`** | **JOB NOT RELEASING** | Printer mapped, but jobs do not release at the physical copier. | Launch the PaperCut client (`pc-client.exe` / `pc-client`) and sign in with GTG credentials. |
| **`Intune Exit Code 2`** | **PRE-FLIGHT RETRY** | Pre-flight SMB/RPC check failed (device off-campus or disconnected). | Connect to school Wi-Fi (`GTC Student` / `GTC Staff`) or school VPN. Intune automatically schedules a retry on next sync. |
| **`Intune Exit Code 1`** | **DEPLOYMENT FAILED** | Spooler service stopped, RPC failure, or policy execution error. | Open `%LOCALAPPDATA%\GTG-Printers\PrinterInstaller.log` or run `.\Install-Printers.ps1 -ShowLog` for root cause diagnostics. |
| **`Detection Fails`** | **COPIER MISSING** | One or more copiers (`L-Kopiator`, `TB-Kopiator`, `PB-Kopiator`) missing from user profile. | Run `.\Detect-Printers.ps1` to verify missing queues; re-run installer to complete profile mapping. |d