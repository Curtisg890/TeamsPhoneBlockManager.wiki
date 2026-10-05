# Certificate Setup

This guide explains how to configure certificate-based authentication for Microsoft Teams Phone Block Manager.

The application uses:

- Microsoft Entra App Registration
- Certificate Authentication
- Microsoft Teams PowerShell

This removes the need for interactive login prompts and is recommended for both IIS and production deployments.

---

# Overview

Authentication flow:

```text
Teams Phone Block Manager
        |
        v
Microsoft Entra Application
        |
        v
Certificate Authentication
        |
        v
Microsoft Teams PowerShell
        |
        v
Microsoft Teams Tenant
```

---

# Create an Entra App Registration

Open:

```text
Microsoft Entra Admin Centre
```

Navigate to:

```text
Identity
→ Applications
→ App registrations
→ New registration
```

Name:

```text
Teams Phone Block Manager
```

Account Type:

```text
Accounts in this organisational directory only
```

Create the application.

---

# Record Important Values

On the Overview page record:

```text
Application (client) ID

Directory (tenant) ID
```

These values will later be configured inside:

```text
Settings → Teams Authentication
```

---

# Add Microsoft Graph Permission

Open:

```text
API Permissions
→ Add Permission
→ Microsoft Graph
→ Application Permissions
```

Add:

```text
Organization.Read.All
```

Select:

```text
Grant Admin Consent
```

---

# Assign Teams Administrator Role

Open:

```text
Identity
→ Roles and Administrators
→ Teams Administrator
```

Assign the application.

This allows the application to execute Teams PowerShell commands.

---

# Generate A Certificate

Open PowerShell as Administrator.

Run:

```powershell
$certificate = New-SelfSignedCertificate `
    -Subject "CN=TeamsPhoneBlockManager" `
    -CertStoreLocation "Cert:\LocalMachine\My" `
    -KeyExportPolicy Exportable `
    -KeySpec Signature `
    -NotAfter (Get-Date).AddYears(3)
```

---

# Verify Private Key Exists

Run:

```powershell
$certificate |
Select Subject,
       Thumbprint,
       HasPrivateKey
```

Expected:

```text
HasPrivateKey : True
```

If this returns:

```text
False
```

do not continue.

---

# Export The Public Certificate

Create a folder:

```powershell
New-Item `
    -Path "C:\Temp" `
    -ItemType Directory `
    -Force
```

Export:

```powershell
Export-Certificate `
    -Cert $certificate `
    -FilePath `
    "C:\Temp\TeamsPhoneBlockManager.cer"
```

This exports only the public key.

The private key remains on the machine.

---

# Upload Certificate To Entra

Navigate to:

```text
Certificates & Secrets
→ Certificates
→ Upload Certificate
```

Upload:

```text
C:\Temp\TeamsPhoneBlockManager.cer
```

---

# Configure Teams Phone Block Manager

Open:

```text
Settings
```

Populate:

### Tenant ID

```text
Directory (tenant) ID
```

### Application ID

```text
Application (client) ID
```

### Certificate Thumbprint

Retrieve using:

```powershell
$certificate.Thumbprint
```

Paste the value into:

```text
Certificate Thumbprint
```

Save settings.

---

# Test Authentication

Click:

```text
Settings
→ Test Connection
```

Expected:

```text
Teams connection successful
```

---

# Troubleshooting

## AADSTS700027

Example:

```text
The certificate identifier
used to sign the client assertion
is not registered on application.
```

Cause:

```text
Certificate uploaded to Entra
does not match local certificate.
```

Resolution:

1. Export the installed certificate again.
2. Remove existing Entra certificate.
3. Upload the newly exported .CER.
4. Verify thumbprint.

---

## Certificate Cannot Be Found

Verify:

```powershell
Get-ChildItem `
    Cert:\LocalMachine\My
```

Confirm the thumbprint matches:

```text
Certificate Thumbprint
```

configured in the application.

---

## Private Key Missing

Open:

```text
certlm.msc
```

Open the certificate.

Expected:

```text
You have a private key that
corresponds to this certificate.
```

If missing:

```text
Generate a new certificate.
```

---

## Test Connection Fails

Verify:

```powershell
Import-Module MicrosoftTeams
```

and ensure:

```text
Microsoft Teams PowerShell
```

is installed.

---

# Certificate Renewal

When the certificate expires:

1. Generate a replacement certificate.
2. Export the public certificate.
3. Upload to Entra.
4. Update thumbprint in Settings.
5. Test Connection.
6. Remove old certificates once confirmed working.