# IIS Deployment

> **Applies to versions after V1.0.1**, which use .NET 10 and require Windows sign-in. V1.0.1 and earlier use .NET 8 and have no login of their own, so restrict access to them in IIS and upgrade when you can.

This guide explains how to deploy Microsoft Teams Phone Block Manager to IIS.

---

# Requirements

Install:

```text
IIS
IIS Windows Authentication
.NET 10 Hosting Bundle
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

# Enable Windows Authentication

The application requires users to sign in with their Windows account.

Install the IIS feature if it is missing. On Windows Server:

```powershell
Install-WindowsFeature Web-Windows-Auth
```

On Windows 10 or 11:

```powershell
Enable-WindowsOptionalFeature -Online -FeatureName IIS-WindowsAuthentication -All
```

Then in IIS Manager, select the site and open **Authentication**:

- Enable **Windows Authentication**
- Disable **Anonymous Authentication**

---

# Set The Access Group

Only members of one Windows group can use the application. It will not start until the group is set.

Create this file in the published folder:

```text
appsettings.Production.json
```

```json
{
  "Authorization": {
    "AdminGroup": "DOMAIN\\GroupName"
  }
}
```

Use two backslashes between the domain and the group name.

Everyone in the group can add and delete numbers for the whole tenant and open the Settings page, so use a small admin group rather than a wide one such as Domain Users.

Recycle the application pool after changing the group.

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

Everyone in the access group can then change these settings from the Settings page. Skip this step if you would rather edit the file by hand.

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

### Sign-In

```text
Members of the access group can open the site
Other users get a 403 error
```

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

When upgrading from V1.0.1 or earlier, first install the .NET 10 Hosting Bundle, enable Windows Authentication and set the access group as described above.

1. Publish new version.
2. Stop IIS Application Pool.
3. Replace application files.
4. Keep:

```text
Settings\teamsauth.json
appsettings.Production.json
```

5. Start IIS Application Pool.
6. Run:

```text
Test Connection
```

7. Verify block list functionality.

---

# Recommended Security

- Use a dedicated AD group, such as `Teams Phone Block Manager Admins`, as the access group.
- Only publish the site over HTTPS.
- Keep the site on your internal network.