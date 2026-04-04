# Authentication broker support

The module supports **broker-based authentication** for interactive user sign-in. Brokers provide a more integrated user experience (account picker / SSO) and enable advanced protections such as token protection and, where supported, Proof-of-Possession (PoP) tokens. [1](https://learn.microsoft.com/en-us/entra/msal/dotnet/acquiring-tokens/desktop-mobile/wam)[5](https://learn.microsoft.com/en-us/entra/msal/dotnet/advanced/proof-of-possession-tokens)

## Prerequisites

Broker availability depends on the operating system:

- **Windows (WAM)**: Uses **Web Account Manager (WAM)**, a Windows component available on Windows 10+ and Windows Server 2019+. WAM integrates with accounts known to Windows (work/school and Microsoft accounts) and provides an account picker experience. [1](https://learn.microsoft.com/en-us/entra/msal/dotnet/acquiring-tokens/desktop-mobile/wam)[2](https://learn.microsoft.com/en-us/entra/identity-platform/scenario-desktop-acquire-token-wam)
- **Linux**: Requires the **Microsoft identity broker** to be installed (for example `sudo apt install microsoft-identity-broker` or `sudo dnf install microsoft-identity-broker`). [3](https://learn.microsoft.com/en-us/entra/msal/dotnet/acquiring-tokens/desktop-mobile/linux-dotnet-sdk)
- **macOS**: Requires the **Company Portal** broker and typically device enrollment. Microsoft recommends enrolling the macOS device using Company Portal and ensuring SSO extension integration is working. [4](https://learn.microsoft.com/en-us/entra/msal/dotnet/acquiring-tokens/desktop-mobile/macos-broker-dotnet-sdk)

> Note: If the broker is not available or cannot be used in the current host environment, the module can fall back to other flows (system browser, device code). MSAL can also fall back to a browser when WAM cannot be used. [1](https://learn.microsoft.com/en-us/entra/msal/dotnet/acquiring-tokens/desktop-mobile/wam)[2](https://learn.microsoft.com/en-us/entra/identity-platform/scenario-desktop-acquire-token-wam)

## WAM-based authentication (Windows)

This option provides transparent SSO with accounts available in Windows through WAM. It is **Windows-only**. [1](https://learn.microsoft.com/en-us/entra/msal/dotnet/acquiring-tokens/desktop-mobile/wam)[2](https://learn.microsoft.com/en-us/entra/identity-platform/scenario-desktop-acquire-token-wam)

```powershell
New-AadAuthenticationFactory -TenantId 'mytenant.com' -AuthMode WAM
Get-AadToken -Scopes 'https://management.azure.net/.default' | Test-AadToken -PayloadOnly