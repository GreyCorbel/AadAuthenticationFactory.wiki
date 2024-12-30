Module can be used behind the proxy. Sample below shows how to configure proxy support explicitly.
```powershell
$proxy = 'http://myproxy.mycompany.com'
$port = '8080'

$proxy = new-object System.Net.WebProxy("$proxy`:$port")
$proxy.UseDefaultCredentials = $true

New-AadAuthenticationFactory `
    -TenantId 'mytenant.com' `
    -DefaultScopes 'https://graph.microsoft.com/.default' `
    -AuthMode WAM `
    -Proxy $proxy

Get-AadToken
```