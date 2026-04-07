This module supports the Resource Owner Password Credential (ROPC) flow for legacy or test scenarios, but this flow is not recommended for new applications.  
ROPC is commonly incompatible with modern identity protections such as MFA, Conditional Access, passwordless authentication, and many federated sign-in configurations. Prefer interactive, broker-based, device code, managed identity, or on-behalf-of flows whenever possible.  
This sample uses ROPC to get token to access Azure Key Vault. `Get-AadToken` uses implicit authentication factory cached by most recent call of `New-AadAuthenticationFactory`.

```powershell
$creds = Get-Credential
#create app registration in Microsoft Entra ID and allow ROPC on it only if it is explicitly required
$clientId = 'your custom client id'
New-AadAuthenticationFactory `
    -TenantId 'mytenant.com' `
    -ClientId $clientId `
    -ResourceOwnerCredential $creds `
    -DefaultScopes 'https://vault.azure.net/.default' `
| Get-AadToken `
| Test-AadToken
```
