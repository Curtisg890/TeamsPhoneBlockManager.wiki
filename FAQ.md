# Frequently Asked Questions

## What Does This Application Do?

Microsoft Teams Phone Block Manager is a web interface for managing the tenant-wide Microsoft Teams inbound PSTN blocked-number list.

It allows administrators to:

- View blocked numbers
- Add blocked numbers
- Remove blocked numbers
- Configure Teams authentication

without manually managing Teams PowerShell.

---

## Who Can Use The Application?

Members of one Windows group, which you set during deployment. Users sign in with their Windows account.

Everyone in the group can add and delete numbers for the whole tenant and open the Settings page.

---

## What Number Formats Can I Enter?

- UK numbers starting with 0, such as `01234 567890`. These are saved with `+44`.
- International numbers with a `+`, such as `+33123456789`.
- International numbers starting with `00`.

Spaces, dashes and brackets are ignored. The page shows the exact number that will be blocked before you add it.

---

## Why Is A Recent Change Not Shown?

The list is kept for up to one minute so that it loads quickly. Changes made in this application show straight away. For changes made directly in Teams, click **Refresh**.

---

## Is This A Microsoft Product?

No.

This is an independent community project and is not endorsed, maintained, or supported by Microsoft.

---

## Does This Require Teams Phone?

Yes.

The tenant must support Teams Phone features such as:

- Calling Plans
- Operator Connect
- Direct Routing

---

## Does This Modify Individual User Block Lists?

No.

This manages the tenant-wide blocked caller list.

User-level blocked callers are separate.

---

## Does This Use Microsoft Graph?

The application authenticates through Microsoft Entra and uses Microsoft Teams PowerShell to manage blocked numbers.

The actual block list operations are performed through Teams PowerShell cmdlets.

---

## Why Not Use A Client Secret?

Certificate authentication was chosen because:

- More secure
- No secret expiry
- Better suited for unattended services
- Microsoft-recommended approach for Teams PowerShell app authentication

---

## Does The Certificate Need A Private Key?

Yes.

If the certificate does not contain a private key, authentication will fail.

Verify:

```text
HasPrivateKey = True
```

---

## Where Should The Certificate Be Installed?

Recommended location:

```text
LocalMachine\My
```

This allows IIS to access the certificate more easily.

---

## What Account Should IIS Run As?

Recommended options:

### Development

```text
ApplicationPoolIdentity
```

### Production

```text
Dedicated Service Account
```

Example:

```text
svc-teamsblockmanager
```

---

## Do I Need PowerShell 7?

Yes.

The application calls:

```text
pwsh.exe
```

PowerShell 7 must be installed.

---

## Do I Need The Microsoft Teams Module?

Yes.

Install:

```powershell
Install-Module MicrosoftTeams `
    -Scope AllUsers `
    -Force
```

---

## Does This Support Linux?

No.

The solution currently relies on:

- IIS
- Windows Certificate Store
- PowerShell
- Teams PowerShell

It is designed for Windows.

---

## Does This Work With Azure App Service?

Not currently.

The application expects:

- Local certificate store
- Teams PowerShell module
- PowerShell scripts

and therefore is intended for on-premises Windows deployments.

---

## Can I Use SQL Server?

Currently no database is required.

Configuration is stored in:

```text
Settings\teamsauth.json
```

Teams itself stores the blocked numbers.

---

## Can I Deploy Multiple Instances?

Yes.

Each deployment can point to a different tenant by using different:

```text
Tenant ID
Application ID
Certificate Thumbprint
```

settings.

---

## How Often Does Microsoft Teams Update The Block List?

This behavior is controlled by Microsoft Teams.

Changes may not become effective immediately after being added or removed.

---

## Can I Bulk Import Numbers?

Not currently.

This is a planned enhancement.

---

## Can I Export Numbers?

Not currently.

This is a planned enhancement.

---

## Planned Features

- Enable / Disable patterns
- CSV Import
- CSV Export
- Audit Logging
- Improved Diagnostics
- Role-Based Access
- Pattern Testing
- Enhanced Search

---

## I Found A Bug

Please create an Issue on GitHub.

Include:

- Screenshot
- Error message
- Teams PowerShell version
- .NET version
- IIS version
- Steps to reproduce

Avoid sharing:

- Tenant IDs
- Certificate thumbprints
- Personal information
- Customer information

in public issues.