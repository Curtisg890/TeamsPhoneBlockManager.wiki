# IIS Deployment

This guide explains how to deploy Microsoft Teams Phone Block Manager to IIS.

---

# Requirements

Install:

```text
IIS
.NET 8 Hosting Bundle
PowerShell 7
Microsoft Teams PowerShell Module
```

---

# Publish The Application

In Visual Studio:

```text
Right Click Project
→ Publish
→ Folder
```

Example output:

```text
C:\Publish\TeamsPhoneBlockManager
```

---

# Verify Published Content

The published folder should contain:

```text
web.config
TeamsBlockManager.dll

Scripts\
Settings\
wwwroot\
```

---

# Create IIS Application Pool

Open:

```text
IIS Manager
```

Create:

```text
Application Pools
→ Add Application Pool
```

Name:

```text
TeamsPhoneBlockManager
```

Settings:

```text
.NET CLR Version:
No Managed Code

Pipeline Mode:
Integrated
```

---

# Create Website

Create:

```text
Sites
→ Add Website
```

Example:

```text
Site Name:
TeamsPhoneBlockManager

Physical Path:
C:\inetpub\TeamsPhoneBlockManager
```

Select:

```text
Application Pool:
TeamsPhoneBlockManager
```

---

# Configure HTTPS

Create a HTTPS binding:

```text
Type:
https

Port:
443
```

Select the desired certificate.

---

# Install Certificate For Teams Authentication

The authentication certificate must be installed under:

```text
Local Computer
→ Personal
→ Certificates
```

Open:

```text
certlm.msc
```

Import the certificate.

Verify:

```text
You have a private key
that corresponds to this certificate.
```

---

# Grant IIS Access To Private Key

This is one of the most important steps.

Open:

```text
certlm.msc
```

Navigate:

```text
Personal
→ Certificates
```

Right click certificate:

```text
All Tasks
→ Manage Private Keys
```

Add:

```text
IIS APPPOOL\TeamsPhoneBlockManager
```

Grant:

```text
Read
```

permission.

---

# Configure teamsauth.json

Create:

```text
Settings\teamsauth.json
```

Example:

```json
{
  "TenantId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "ApplicationId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
  "CertificateThumbprint": "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
}
```

---

# Ensure IIS Can Save Settings

Grant Modify permission on:

```text
Settings\teamsauth.json
```

to:

```text
IIS APPPOOL\TeamsPhoneBlockManager
```

---

# Install Microsoft Teams PowerShell

Open PowerShell as Administrator:

```powershell
Install-Module `
    MicrosoftTeams `
    -Scope AllUsers `
    -Force
```

Verify:

```powershell
Get-Module `
    MicrosoftTeams `
    -ListAvailable
```

---

# Install PowerShell 7

Verify:

```powershell
Get-Command pwsh.exe
```

If not installed:

```text
Install PowerShell 7
```

before proceeding.

---

# First Startup Checks

Open:

```text
https://yourserver
```

Verify:

### Block List

```text
Loads successfully
```

### Settings

```text
Loads current values
```

### Test Connection

```text
Returns success
```

### Add Number

```text
Works correctly
```

### Delete Number

```text
Works correctly
```

---

# Troubleshooting

## Keyset Does Not Exist

Cause:

```text
IIS cannot access certificate
private key.
```

Resolution:

```text
Manage Private Keys
→ Grant Read
```

to:

```text
IIS APPPOOL\TeamsPhoneBlockManager
```

---

## Application Works In Visual Studio But Not IIS

Cause:

```text
Certificate only available to
the developer account.
```

Resolution:

```text
Install certificate into:

LocalMachine\My
```

and grant IIS access.

---

## Certificate Not Found

Verify:

```powershell
Get-ChildItem `
Cert:\LocalMachine\My
```

Confirm:

```text
Thumbprint matches settings.
```

---

## Teams Authentication Fails

Verify:

```text
Tenant ID
Application ID
Certificate Thumbprint
```

are correct.

Run:

```text
Settings
→ Test Connection
```

to confirm.

---

# Updating The Application

1. Publish new version.
2. Stop IIS Application Pool.
3. Replace application files.
4. Keep:

```text
teamsauth.json
```

5. Start IIS Application Pool.
6. Run:

```text
Test Connection
```

7. Verify block list functionality.

---

# Recommended Security

Enable:

```text
Windows Authentication
```

Disable:

```text
Anonymous Authentication
```

Restrict access to:

```text
Teams Phone Block Manager Admins
```

or equivalent AD Group.