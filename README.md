# ActiveDC Engineer — Web Console for AD Administrators

A web-based operations console for Active Directory administrators and Domain Controller engineers. It consolidates day-to-day DC health checks, replication monitoring, and directory maintenance into a single browser GUI.

## Who This Is For

- **AD Administrators** managing one or more forests/domains
- **Domain Controller engineers** responsible for replication, DNS, and SYSVOL health
- **Helpdesk / tier-1 ops** who need read-only visibility into directory state

## Features

- **DC Health Dashboard** — uptime, NTDS/DFSRS/NETLOGON service status, clock skew, and secure-channel checks
- **Replication Monitor** — `repadmin`-style inbound/outbound partner status, pending queues, and last-success timestamps
- **DNS & SRV Record Audit** — verifies locator records (`_ldap._tcp.dc._msdcs`, Kerberos, Global Catalog) per site
- **SYSVOL / DFSR Share Check** — confirms SYSVOL replication state and GPO folder consistency across DCs
- **User & Group Operations** — search, unlock, reset password, and move objects (with RBAC controls)
- **Change Audit Log** — every administrative action is attributed and exportable

## Requirements

| Component        | Minimum                                      |
|------------------|----------------------------------------------|
| OS               | Windows Server 2019/2022 (management host)   |
| Directory access | Read: any domain user; Write: delegated OU admin |
| PowerShell       | 5.1+ with RSAT / ActiveDirectory module      |
| Browser          | Chrome, Edge, or Firefox (current)           |
| Network          | LDAPS (636) or Kerberos to at least one DC   |

## Quick Start (Administrator)

```powershell
# 1. Clone the repository
git clone https://github.com/activedcengineer-web/activedcengineer-web.git
cd activedcengineer-web

# 2. Install RSAT if not already present
Install-WindowsFeature RSAT-AD-PowerShell

# 3. Configure your forest/domain
Copy-Path .\config\ad-settings.example.json .\config\ad-settings.json
# Edit ad-settings.json: forest FQDN, base DN, LDAP port, bind account

# 4. Launch the console
.\scripts\start-web.ps1 -Port 8443 -UseHttps
```

Open `https://localhost:8443` and sign in with your domain credentials.

## Configuration

`config/ad-settings.json`:

```json
{
  "forest": "corp.example.com",
  "baseDN": "DC=corp,DC=example,DC=com",
  "ldap": { "useLdaps": true, "port": 636, "timeoutSeconds": 15 },
  "bind": { "mode": "kerberos" },
  "replication": { "refreshIntervalSeconds": 300, "partners": [] },
  "features": { "userWrite": true, "gpoEdit": false, "auditExport": true }
}
```

| Key                  | Description                                                        |
|----------------------|--------------------------------------------------------------------|
| `forest`             | Forest root FQDN used for discovery                                |
| `baseDN`             | Default search base                                                |
| `ldap.useLdaps`      | Always `true` in production — simple bind over 389 is refused      |
| `bind.mode`          | `kerberos` (recommended), `ntlm`, or `certificate`                 |
| `replication.partners` | Explicit DC list; empty = auto-discover via `Get-ADDomainController` |
| `features.userWrite` | Set `false` for read-only deployments                              |

## Administrator Roles

| Role            | Permissions                                                     |
|-----------------|-----------------------------------------------------------------|
| `ReadOnly`      | Dashboard, replication status, search                            |
| `OUAdmin`       | Read + write objects within delegated OUs only                   |
| `ForestAdmin`   | Full user/group operations, replication config, audit export     |

Access is granted by AD group membership:

- `ADWeb-ReadOnly`
- `ADWeb-OUAdmin`
- `ADWeb-ForestAdmin`

Create them in the `Users` OU of the management domain before first login:

```powershell
New-ADGroup -Name "ADWeb-ReadOnly" -GroupScope Global -GroupCategory Security
New-ADGroup -Name "ADWeb-OUAdmin"  -GroupScope Global -GroupCategory Security
New-ADGroup -Name "ADWeb-ForestAdmin" -GroupScope Global -GroupCategory Security
```

## Common Administrative Tasks

### Check replication health across all DCs
Dashboard → **Replication** → *Run Full Sweep*. Any partner with `lastSuccess` older than the warning threshold is flagged.

### Unlock a locked account
**Directory** → search user → *Unlock Account*. Requires `OUAdmin` or above and write permission on the object's OU.

### Verify DNS locator records
Dashboard → **DNS Audit** → *Verify SRV Records*. Missing `_ldap._tcp` or `_kerberos._tcp` entries per site are reported with the owning DC.

### Export an audit report
**Audit** → *Export CSV*. Exports all logged administrative actions for the selected date range.

## Security Notes for Administrators

- Run the console over **HTTPS only**; the launcher refuses plain HTTP unless `-AllowInsecure` is explicitly passed.
- Prefer **Kerberos bind** — it avoids storing directory credentials in configuration.
- The service account needs only the rights its role requires; do not use a Domain Admin account for the bind.
- Restrict the web listener to a management subnet or jump host (`-BindAddress 10.0.0.50`).
- All password resets and unlocks are written to the audit log with the operator's identity.

## Troubleshooting

| Symptom | Cause / Fix |
|---|---|
| `Login failed: no matching ADWeb-* group` | Add your account to one of the three groups listed above |
| `LDAP handshake failed` | Confirm port 636 is open to a DC and the DC certificate is trusted by the management host |
| Replication panel shows no partners | Run discovery: `.\scripts\discover-dcs.ps1 -Forest corp.example.com` |
| Clock skew warnings | Fix domain time hierarchy; the console warns at >5 minutes drift |

## Support

- File issues: https://github.com/activedcengineer-web/activedcengineer-web/issues
- Include the DC name, forest, and audit-log entry ID when reporting a fault.

## License

See [LICENSE](LICENSE) for terms.
