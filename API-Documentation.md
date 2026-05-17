# DXRP API Documentation

> [!NOTE]
> This documentation covers programmatic access to the DXRP network portal. All requests must be authenticated.

---
 
## Creating an API Key
 
Go to your portal **Network → API Keys**, then click **+ New Key**.
<img alt="image" src="https://github.com/user-attachments/assets/164f6f4c-863a-4356-9fc5-a8899023503b" />

 
**Step 1 : Fill in the details**
 
| Field | Description |
|-------|-------------|
| **Description** | A label to identify what uses this key (e.g. `Discord bot`, `whitelist sync`) |
| **Expiry date** | Optional. Leave as `Never` for a permanent key, or set a date to auto-expire it |
| **Permissions** | Select only the scopes your integration needs, see [Permissions](#permissions) below |
 
> [!TIP]
> Use `Grant all permissions (wildcard)` only for fully trusted internal tools. For bots and third-party integrations, grant only the minimum required scopes.
 
**Step 2 : Click Create**  
<img alt="image" src="https://github.com/user-attachments/assets/c10e6f44-4132-4d4c-b6af-88f94d53395a" />
 
**Step 3 : Copy your key immediately**  
<img alt="image" src="https://github.com/user-attachments/assets/eb3b77cd-97ff-4371-b174-11a18a19d2be" />
 
> [!CAUTION]
> Your API key is displayed **only once** and cannot be retrieved after you close the dialog. Store it in a secure location (password manager, secrets vault, `.env` file) right away.
 
To revoke a single key, use the **Revoke** action next to it. To invalidate all keys at once, use **Revoke All** on the API Keys page.

---
 
## Authentication
 
Every request needs two headers:
 
| Header | Description |
|--------|-------------|
| `X-Api-Key` | Your API key from the portal |
| `X-Tenant` | Your network's tenant ID see below |
 
```http
GET /api/v1/players HTTP/1.1
X-Api-Key: your_key_here
X-Tenant: your_tenant_here
```
 
> [!TIP]
> **Finding your Tenant ID** : Open the portal, press `F12`, go to the **Network** tab, then do anything (load a page, click around). Look at one of the requests going to the API and check its request headers. The `X-Tenant` value there is your tenant ID.
 
> [!IMPORTANT]
> Don't put your API key in a public repo or client-side code. If it leaks, revoke it immediately from the portal.
 
---

 
## Rate Limiting
 
10 requests per 10 seconds per key. Go over that and you get a `429`.
 
```http
HTTP/1.1 429 Too Many Requests
Retry-After: 5
```
 
Check the `Retry-After` header, it tells you exactly how many seconds to wait.
 
> [!TIP]
> Batch calls where you can. If you hit a 429, back off exponentially rather than hammering the same endpoint.

---
 
## Permissions
 
A key can only grant what you already have access to, it can't escalate your own permissions. Revoke anytime from the portal.
 
### Available Scopes
 
| Scope | Description |
|-------|-------------|
| `*` | Wildcard, grants everything |
| `portal.access` | Portal Access |
| `servers.view` | View Servers |
| `servers.edit` | Edit Servers |
| `ranks.view` | View Ranks |
| `ranks.edit` | Edit Ranks |
| `maps.view` | View Maps |
| `maps.edit` | Edit Maps |
| `rulesets.view` | View Rulesets |
| `rulesets.edit` | Edit Rulesets |
| `factions.view` | View Factions |
| `sanctions.view` | View Sanctions |
| `sanctions.issue` | Issue Sanctions |
| `sanctions.pardon` | Pardon Sanctions |
| `audit.view` | View Audit Logs |
| `network.settings.edit` | Edit Network Settings |
| `announcements.edit` | Edit Announcements |
| `items.view` | View Items |
| `items.manage` | Manage Items |
| `addons.view` | View Addons |
| `addons.edit` | Edit Addons |
| `gamemodes.view` | View Game Modes |
| `gamemodes.edit` | Edit Game Modes |
| `snapshots.manage` | Manage Snapshots |
| `players.view` | View Players |
| `players.view_incognito` | View Incognito Players |
| `player.view` | View a Single Player |
| `player.alts.view` | View Player Alts |
| `player.notes.manage` | Manage Player Notes |
| `ranks.assign` | Assign Ranks |
| `store.manage` | Manage Store |
| `backups.manage` | Manage Backups |
| `apikeys.manage` | Manage API Keys |
 
> [!WARNING]
> The `*` wildcard overrides every individual scope below it. Only use it when you fully trust whatever is holding the key.
 
---
 
## Endpoints
 
> [!NOTE]
> The full endpoint schema isn't documented yet. In the meantime, open the portal in your browser, press `F12`, go to the **Network** tab and browse around, you'll see every API call the portal makes. That's your best reference for now.
 
---

## Error Reference
 
| Code | Badge | Meaning |
|------|-------|---------|
| `200` | ![200](https://img.shields.io/badge/200-OK-brightgreen?style=flat-square) | All good |
| `201` | ![201](https://img.shields.io/badge/201-Created-brightgreen?style=flat-square) | Resource created |
| `400` | ![400](https://img.shields.io/badge/400-Bad_Request-orange?style=flat-square) | Bad request body or missing fields |
| `401` | ![401](https://img.shields.io/badge/401-Unauthorized-red?style=flat-square) | Missing or wrong `X-Api-Key` / `X-Tenant` |
| `403` | ![403](https://img.shields.io/badge/403-Forbidden-red?style=flat-square) | Your key doesn't have the required scope |
| `404` | ![404](https://img.shields.io/badge/404-Not_Found-lightgrey?style=flat-square) | That resource doesn't exist |
| `429` | ![429](https://img.shields.io/badge/429-Too_Many_Requests-yellow?style=flat-square) | Rate limit hit, check `Retry-After` |
| `500` | ![500](https://img.shields.io/badge/500-Server_Error-critical?style=flat-square) | Something broke on the server side |
 
---

## Examples
 
### List players
 
**cURL**
```bash
curl -X GET https://api.dxrp.net/api/v1/players \
  -H "X-Api-Key: your_key_here" \
  -H "X-Tenant: your_tenant_here"
```
 
**Node.js** (fetch)
```js
const res = await fetch("https://api.dxrp.net/api/v1/players", {
  headers: {
    "X-Api-Key": "your_key_here",
    "X-Tenant": "your_tenant_here",
  },
});
const data = await res.json();
console.log(data);
```
 
**Python** (requests)
```python
import requests
 
r = requests.get(
    "https://api.dxrp.net/api/v1/players",
    headers={
        "X-Api-Key": "your_key_here",
        "X-Tenant": "your_tenant_here",
    },
)
print(r.json())
```
 
**.NET** (HttpClient)
```csharp
using var client = new HttpClient();
client.DefaultRequestHeaders.Add("X-Api-Key", "your_key_here");
client.DefaultRequestHeaders.Add("X-Tenant", "your_tenant_here");
 
var response = await client.GetAsync("https://api.dxrp.net/api/v1/players");
var body = await response.Content.ReadAsStringAsync();
Console.WriteLine(body);
```
 
**PHP** (cURL)
```php
$ch = curl_init("https://api.dxrp.net/api/v1/players");
curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
curl_setopt($ch, CURLOPT_HTTPHEADER, [
    "X-Api-Key: your_key_here",
    "X-Tenant: your_tenant_here",
]);
$response = curl_exec($ch);
curl_close($ch);
echo $response;
```
 
---
 
> [!CAUTION]
> Endpoint paths and field names here are based on the portal's permission structure. Double-check them against your actual running instance they can vary between versions.
 