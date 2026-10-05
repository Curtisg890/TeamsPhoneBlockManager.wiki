# Troubleshooting

This page covers the most common issues encountered when deploying and running Microsoft Teams Phone Block Manager.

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

Verify IIS identity:

```text
/api/settings/whoami
```

Verify diagnostics:

```text
/api/settings/diagnostics
```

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
    -Certificate $Certificate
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
- CORS issue
- Teams authentication failure

Check:

```text
/api/settings/test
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

# Diagnostics Endpoint

Useful endpoints:

```text
/api/settings/whoami
/api/settings/diagnostics
/api/settings/test
```

These endpoints should normally provide enough information to identify deployment issues.