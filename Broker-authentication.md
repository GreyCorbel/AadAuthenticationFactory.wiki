# Authentication broker support (Windows WAM / Linux / macOS)

This module supports **broker-based authentication** for interactive user sign-in. Brokers integrate with the operating system to provide a more seamless sign-in experience, for example by reusing existing OS accounts and showing an account picker where available.

> **Fallback behavior:** Windows and Linux broker flows can use the MSAL interactive fallback where available. The macOS broker helper does not fall back to a browser; failures are returned to the caller. Interactive, device-code, and system-browser authentication are available as alternate public-client modes.

---

## Prerequisites (by OS)

Broker availability depends on OS components and enrollment state:

### Windows (WAM broker)
- On Windows, broker authentication uses **Web Account Manager (WAM)**, a Windows platform component available on supported Windows versions.  
- WAM integrates with accounts known to Windows and can provide an account picker experience and SSO benefits where applicable.  

### Linux (Microsoft SSO for Linux broker)
- Linux broker authentication requires the **Microsoft identity broker** package installed (e.g., `sudo apt install microsoft-identity-broker` or `sudo dnf install microsoft-identity-broker`). [4](https://self-issued.info/?p=1561)  
- MSAL broker support on Linux is introduced with **Microsoft.Identity.Client v4.69.1+**. [4](https://self-issued.info/?p=1561)  
- For WSL-specific prerequisites, WebKitGTK installation, validation, and troubleshooting, see [Broker authentication on Ubuntu in WSL](https://github.com/greycorbel/AadAuthenticationFactory/wiki/Ubuntu-on-WSL-broker-setup).

### macOS (Company Portal broker)
- On macOS, the broker comes with the **Company Portal** app. [5](https://learn.microsoft.com/en-us/entra/msal/dotnet/acquiring-tokens/desktop-mobile/acquiring-tokens-interactively)  
- Microsoft recommends enrolling the macOS device with Company Portal and ensuring the SSO extension integration is working. [5](https://learn.microsoft.com/en-us/entra/msal/dotnet/acquiring-tokens/desktop-mobile/acquiring-tokens-interactively)  
- MSAL broker support on macOS requires **Microsoft.Identity.Client v4.73.1+**. [5](https://learn.microsoft.com/en-us/entra/msal/dotnet/acquiring-tokens/desktop-mobile/acquiring-tokens-interactively)  

---

## WAM-based authentication (Windows)

This option provides transparent SSO with accounts available through Windows WAM. It is **Windows-only**. [1](https://github.com/AzureAD/microsoft-authentication-library-for-objc/issues/2380)[3](https://www.rfc-editor.org/info/rfc7800)  

```powershell
New-AadAuthenticationFactory -TenantId 'mytenant.com' -AuthMode WAM
Get-AadToken -Scopes 'https://management.azure.net/.default' | Test-AadToken -PayloadOnly
```

## macOS broker behavior

Broker authentication on macOS requires PowerShell 7.4 or later on macOS 12 or later, the Company Portal app, an enrolled device, and an active Enterprise SSO extension configuration. The module starts its bundled helper to run broker operations on the native macOS main thread; no separate .NET runtime or SDK is required.

When `-ClientId` is omitted for a macOS Broker/WAM factory, the module uses the broker-compatible Azure PowerShell client ID `04b07795-8ddb-461a-bbee-02f9e1bf7b46`. An explicitly supplied client ID must support the redirect URI `msauth.com.msauth.unsignedapp://auth`. The general default returned by `Get-AadDefaultClientId` is unchanged.

The macOS broker helper tries silent acquisition first and opens broker UI only when interaction is required. It does not silently switch to browser authentication. B2C policies and an explicit `-Proxy` are not supported with macOS broker factories. Conditional Access, consent, or MFA can still require interaction.

Use `Get-AadAccount` to discover broker-cached accounts. `Get-AadToken` returns an MSAL `AuthenticationResult` and supports `-AsHashTable`, `-ForceRefresh`, claims challenges, and SSH certificate requests on supported flows. See [Broker authentication on Ubuntu in WSL](https://github.com/greycorbel/AadAuthenticationFactory/wiki/Ubuntu-on-WSL-broker-setup) for Linux runtime prerequisites.