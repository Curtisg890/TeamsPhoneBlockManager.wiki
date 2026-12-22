# Troubleshooting

This page covers the most common issues encountered when deploying and running Microsoft Teams Phone Block Manager.

---

# Application Will Not Start (HTTP 500.30)

## Cause

The access group is not set, Windows Authentication is not enabled in IIS, or the .NET 10 Hosting Bundle is missing.

## Resolution

Open Windows Event Viewer and check the Application log. If it says:

```text
Authorization:AdminGroup is not configured.
```

create `appsettings.Production.json` in the published folder:

```json
{
  "Authorization": {
    "AdminGroup": "DOMAIN\\GroupName"
  }
}
```

Then recycle the application pool.

---

# Browser Keeps Asking For A Username And Password

## Cause

The browser is not passing the Windows login to the site. Signing in with `DOMAIN\username` works, but you can avoid the prompt.

## Resolution

**Edge and Chrome:** add the site address to the **Local intranet** zone in Windows Internet Options, or through Group Policy.

**Firefox:** open `about:config` and add the site address to:

```text
network.automatic-ntlm-auth.trusted-uris
```

---

# Access Denied (HTTP 403)

## Cause

The user signed in, but is not in the access group, or the group name is wrong.

## Resolution

1. Check the group name in `appsettings.Production.json`.
2. Check the user is a member of the group.
3. If the user was added recently, have them sign out of Windows and back in.
4. Recycle the application pool if you changed the group name.

---

# A Number Is Refused

The message explains why:

- **Enter a UK number starting with 0, or an international number:** other numbers need a `+` and the country code, for example `+33123456789`.
- **Already blocked:** another entry already covers the number.
- **An entry already exists but is not blocking the number:** delete that entry, then add the number again.

---

# Entry Shows "Does not block"

## Cause

The entry's name is a phone number, but its pattern does not match that number. This usually comes from an entry added by an older version, or by hand.

## Resolution

Check the number is the one you want to block, delete the entry, then add the number again.

---

# Application Works In Visual Studio But Not IIS

## Symptoms

- Works perfectly in Visual Studio
- Fails after publishing to IIS
- Teams connection test fails

## Possible Causes

- Certificate not available to IIS
- Certificate private key permissions missing
- PowerShell 7 not installed
- Teams PowerShell module not installed
- Settings file missing

## Checks

Check which identity the site runs as:

```text
IIS Manager
→ Application Pools
→ Identity
```

Check that `Settings\teamsauth.json` exists in the published folder.

Verify certificate exists:

```powershell
Get-ChildItem Cert:\LocalMachine\My
```

---

# AADSTS700027

## Error

```text
AADSTS700027
The certificate identifier used to sign the client assertion is not registered on application.
```

## Cause

The certificate being presented by the application does not match the certificate uploaded to the Entra App Registration.

## Resolution

1. Export the public certificate currently installed.
2. Delete existing certificates from the App Registration.
3. Upload the new .CER file.
4. Confirm the thumbprint matches the thumbprint configured inside Teams Phone Block Manager.

Verify:

```json
{
  "CertificateThumbprint": "..."
}
```

matches the installed certificate exactly.

---

# Keyset Does Not Exist

## Error

```text
One or more errors occurred.
Keyset does not exist.
```

## Cause

The IIS Application Pool identity can see the certificate but cannot access the private key.

## Resolution

Open:

```text
certlm.msc
```

Navigate:

```text
Personal
→ Certificates
```

Right-click the certificate:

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

Recycle IIS.

---

# Certificate Not Found

## Error

```text
Certificate could not be found.
```

## Cause

The certificate is either:

- Missing
- Installed in the wrong certificate store
- Wrong thumbprint configured

## Resolution

Verify:

```powershell
Get-ChildItem Cert:\LocalMachine\My |
Select Subject,
       Thumbprint,
       HasPrivateKey
```

Confirm:

```text
HasPrivateKey = True
```

---

# Teams Sign-In Prompt Appears

## Symptoms

A Microsoft sign-in window appears when:

```text
Test Connection
```

is clicked.

## Cause

Interactive authentication is still being used.

## Resolution

Remove:

```powershell
Connect-MicrosoftTeams
```

Replace with:

```powershell
Connect-MicrosoftTeams `
    -TenantId $TenantId `
    -ApplicationId $ApplicationId `
    -CertificateThumbprint $Thumbprint
```

Application authentication should never prompt for login.

---

# Settings Will Not Save

## Symptoms

Changes revert after saving.

## Cause

IIS cannot write to:

```text
Settings\teamsauth.json
```

## Resolution

Grant Modify permission to the IIS application pool identity.

Example:

```text
IIS APPPOOL\TeamsPhoneBlockManager
```

---

# PowerShell Script Cannot Be Found

## Error

```text
File not found
```

## Cause

Relative paths are being used.

## Resolution

Use absolute paths:

```csharp
Path.Combine(
    _environment.ContentRootPath,
    "Scripts",
    scriptName)
```

---

# React Page Loads But No Data Appears

## Checks

Open browser developer tools:

```text
F12
```

Review:

```text
Console
Network
```

## Common Causes

- Backend API not running
- Teams authentication failure

Check:

```text
Settings
→ Test Connection
```

---

# Test Connection Fails

## Diagnostic Steps

Verify:

### Certificate Exists

```powershell
Get-ChildItem Cert:\LocalMachine\My
```

### Private Key Exists

Expected:

```text
HasPrivateKey : True
```

### Teams PowerShell Installed

```powershell
Get-Module MicrosoftTeams -ListAvailable
```

### Settings Loaded

```text
/api/settings
```

---

# IIS Returns HTTP 500

## Checks

Review:

```text
Windows Event Viewer
```

and:

```text
stdout logs
```

Confirm:

- Scripts folder exists
- Settings folder exists
- PowerShell 7 installed
- Certificate exists
- IIS can access certificate private key

---

# Finding The Cause Of An Error

1. Run **Settings → Test Connection**. It shows the error returned by Teams PowerShell.
2. Check the Application log in Windows Event Viewer.

The `whoami`, `diagnostics` and `certs` addresses in V1.0.1 and earlier have been removed, because they exposed server details.