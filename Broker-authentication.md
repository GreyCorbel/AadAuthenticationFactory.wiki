# Authentication broker support (WAM / Linux broker / macOS broker)

This module supports **broker-based authentication** for interactive user sign-in. Brokers integrate with the operating system to provide a more seamless sign-in experience (for example, reusing existing OS accounts and showing an account picker where available), and enable advanced protections such as **token protection** and **Proof-of-Possession (PoP)** tokens when supported by the platform and resource server. [1](https://github.com/AzureAD/microsoft-authentication-library-for-objc/issues/2380)[2](https://learn.microsoft.com/en-us/entra/msal/dotnet/advanced/exceptions/wam-errors)

> **Fallback behavior:** If a broker is not available or cannot be used in the current environment, MSAL can fall back to a browser-based flow; this module also supports alternate flows such as system browser and device code. [1](https://github.com/AzureAD/microsoft-authentication-library-for-objc/issues/2380)

---

## Prerequisites (by OS)

Broker availability depends on OS components and enrollment state:

### Windows (WAM broker)
- On Windows, broker authentication uses **Web Account Manager (WAM)**, a Windows component available on Windows 10+ and Windows Server 2019+. [1](https://github.com/AzureAD/microsoft-authentication-library-for-objc/issues/2380)[3](https://www.rfc-editor.org/info/rfc7800)  
- WAM integrates with accounts known to Windows and can provide an account picker experience and SSO benefits where applicable. [1](https://github.com/AzureAD/microsoft-authentication-library-for-objc/issues/2380)[3](https://www.rfc-editor.org/info/rfc7800)  

### Linux (Microsoft SSO for Linux broker)
- Linux broker authentication requires the **Microsoft identity broker** package installed (e.g., `sudo apt install microsoft-identity-broker` or `sudo dnf install microsoft-identity-broker`). [4](https://self-issued.info/?p=1561)  
- MSAL broker support on Linux is introduced with **Microsoft.Identity.Client v4.69.1+**. [4](https://self-issued.info/?p=1561)  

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