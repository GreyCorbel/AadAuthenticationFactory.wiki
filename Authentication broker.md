Windows Authentication Broker (WAM) is currently available on Windows platform only, and supports additional features, such as:
- tranparent user authentication in AAD-joined machines
- issuance of Proof-of-Possession tokens
## WAM based authentication
This option provides transparent SSO with currently logged-in user account.  
_Note_: This option Works only on Windows platform and on AAD-joined machines.

```powershell
New-AadAuthenticationFactory -TenantId 'mytenant.com' -AuthMode WAM
Get-AadToken -Scopes 'https://management.azure.net/.default' | Test-AadToken -PayloadOnly
```
## Support from Proof-of-Possession (PoP) tokens
Starting with version 3.2.0, module supports retrieval of PoP tokens in addition to Bearer tokens. For PoP tokens details, see [RFC7800](https://tools.ietf.org/html/rfc7800).  
PoP token support is limited to public client with WAM flow. Also, resource server is required to support PoP for PoP token to be issued.  
For details, see [MSAL PoP support](https://learn.microsoft.com/en-us/entra/msal/dotnet/advanced/proof-of-possession-tokens) details.  
Sample below shows hot to authenticate to MS Graph API with PoP token:
```powershell
New-AadAuthenticationFactory -DefaultScopes 'https://graph.microsoft.com/.default' -TenantId 'mytenant.com' -AuthMode WAM
$uri = 'https://graph.microsoft.com/v1.0/me/directReports'
#ask for PoP token by specifying PoPRequestUri - PoP token is alwaays bound to Uri and http method
#when specifying PopRequestUri and optionally PopHttpHethod (defaults to Get when not specified)
#this indicates interes in getting PoP token
#we reach the uri behind the scenes to retrieve a nonce from resource server - nonce is needed to create a PoP token
$h = Get-AadToken -Verbose -PoPRequestUri $uri -PopHttpMethod Get -AsHashTable
#check out the token issued - it is not Bearer but PoP
$h | Test-AadToekn
#use the token for authentication with Graph API
Invoke-RestMethod -uri $uri -Method Get -Headers $h | select -expand value
```