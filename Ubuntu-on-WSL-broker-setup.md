# Broker authentication on Ubuntu in WSL

This guide configures broker-based authentication for AadAuthenticationFactory running in PowerShell 7 on Ubuntu under Windows Subsystem for Linux (WSL).

The instructions were verified with Ubuntu 26.04 on WSL. The module includes the MSAL native runtime, but Linux must provide the runtime libraries on which it depends.

## Prerequisites

- Windows 11 with WSL 2 and WSLg enabled
- Ubuntu installed as a WSL distribution
- PowerShell 7 for Linux
- AadAuthenticationFactory 4.0.0 or later
- An interactive desktop session; broker authentication is not intended for a headless WSL session

Update WSL from Windows PowerShell, then restart it:

```powershell
wsl --update
wsl --shutdown
```

Start Ubuntu again and verify that WSLg exported a display:

```bash
printf 'DISPLAY=%s\nWAYLAND_DISPLAY=%s\nXDG_RUNTIME_DIR=%s\n' \
  "$DISPLAY" "$WAYLAND_DISPLAY" "$XDG_RUNTIME_DIR"
```

At least `DISPLAY` or `WAYLAND_DISPLAY` should have a value.

## Install the Linux runtime dependency

The MSAL Linux runtime depends on WebKitGTK. Install it from Ubuntu:

```bash
sudo apt update
sudo apt install --yes libwebkit2gtk-4.1-0
```

If the runtime package is not available directly, install the development package, which also pulls in the runtime:

```bash
sudo apt install --yes libwebkit2gtk-4.1-dev
```

The native library is distributed with AadAuthenticationFactory. It is normally located under:

```text
~/.local/share/powershell/Modules/AadAuthenticationFactory/<version>/runtimes/linux-x64/native/libmsalruntime.so
```

## Verify native dependencies

Find the installed module and inspect the native runtime from PowerShell:

```powershell
$module = Get-Module -ListAvailable AadAuthenticationFactory |
    Sort-Object Version -Descending |
    Select-Object -First 1

$runtime = Join-Path $module.ModuleBase 'runtimes/linux-x64/native/libmsalruntime.so'
$runtime
Test-Path $runtime
```

Check the runtime's dynamic dependencies from Bash:

```bash
MSAL_RUNTIME="$HOME/.local/share/powershell/Modules/AadAuthenticationFactory/4.0.0/runtimes/linux-x64/native/libmsalruntime.so"
ldd "$MSAL_RUNTIME" | grep "not found" || echo "All native dependencies resolved"
```

Adjust `4.0.0` if a different module version is installed.

You can also test loading the library directly in PowerShell:

```powershell
$runtime = "$HOME/.local/share/powershell/Modules/AadAuthenticationFactory/4.0.0/runtimes/linux-x64/native/libmsalruntime.so"
[System.Runtime.InteropServices.NativeLibrary]::Load($runtime)
```

A non-zero handle means that the native runtime loaded successfully.

## Acquire a token through the broker

Create a named broker factory:

```powershell
Import-Module AadAuthenticationFactory -Force

New-AadAuthenticationFactory `
    -Name me `
    -TenantId mytenant.com `
    -AuthMode Broker `
    -UserNameHint Joe.Doek@mytenant.com `
    -DefaultScopes 'https://graph.microsoft.com/.default'
```

Request the token:

```powershell
$token = Get-AadToken -Factory me -Verbose
$token.AccessToken | Test-AadToken -PayloadOnly
```

The first request can show an interactive broker prompt. Later requests can use the account and token state maintained by the broker.

## Troubleshooting

### `libwebkit2gtk-4.1.so.0: cannot open shared object file`

Install the missing WebKitGTK runtime:

```bash
sudo apt update
sudo apt install --yes libwebkit2gtk-4.1-0
```

Open a new PowerShell process after installation and retry the command.

### Find other missing native libraries

```bash
ldd "$MSAL_RUNTIME" | grep "not found"
```

Install the Ubuntu packages that provide any listed libraries. Useful diagnostic commands include:

```bash
apt-file search path/to/missing-library.so
dpkg -S path/to/library.so
```

Install `apt-file` and update its index if needed:

```bash
sudo apt install --yes apt-file
sudo apt-file update
```

### No broker window appears

Confirm that the session has WSLg display variables:

```bash
env | grep -E '^(DISPLAY|WAYLAND_DISPLAY|XDG_RUNTIME_DIR)='
```

If they are absent, update and restart WSL from Windows:

```powershell
wsl --update
wsl --shutdown
```

Then reopen Ubuntu and PowerShell.

### Confirm WSL and architecture

```bash
grep -i microsoft /proc/version
uname -m
```

The module currently distributes the Linux broker runtime for `x86_64` (`linux-x64`). Linux ARM64 is not supported by the bundled MSAL native runtime.

## Security notes

- Do not place access tokens, refresh tokens, or client secrets in scripts or shell history.
- Broker authentication is intended for interactive user authentication. Use workload identity federation, a certificate, or a managed identity for unattended automation.
- Keep WSL, Ubuntu packages, PowerShell, and AadAuthenticationFactory updated.
