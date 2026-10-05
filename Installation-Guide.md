# Installation Guide

## Overview

This guide explains how to install and configure Microsoft Teams Phone Block Manager.

## Prerequisites

### Development Workstation

- Windows 10 or Windows 11
- Visual Studio 2022
- .NET 8 SDK
- Node.js
- PowerShell 7
- Git
- Microsoft Teams PowerShell Module

### Microsoft 365 Requirements

- Microsoft Teams Phone
- Permission to create Microsoft Entra app registrations
- Permission to grant admin consent
- Permission to assign Teams Administrator role

---

## Clone the Repository

```powershell
git clone https://github.com/Curtisg890/TeamsPhoneBlockManager.git
cd TeamsPhoneBlockManager
```

---

## Install Backend Dependencies

```powershell
dotnet restore
```

---

## Install Frontend Dependencies

```powershell
cd frontend
npm install
cd ..
```

---

## Install PowerShell 7

Verify:

```powershell
Get-Command pwsh.exe
```

---

## Install Microsoft Teams PowerShell

Open PowerShell as Administrator:

```powershell
Install-Module MicrosoftTeams -Scope AllUsers -Force
```

Verify:

```powershell
Import-Module MicrosoftTeams
Get-Module MicrosoftTeams -ListAvailable
```

---

## Create Entra App Registration

1. Open Microsoft Entra Admin Centre.
2. Navigate to:

```text
Identity
> Applications
> App registrations
> New registration
```

3. Name the application.
4. Select:

```text
Accounts in this organisational directory only
```

5. Record:

- Tenant ID
- Application ID

---

## Add Permissions

Add:

```text
Organization.Read.All
```

Grant admin consent.

---

## Assign Role

Assign:

```text
Teams Administrator
```

to the application.

---

## Generate Certificate

Run PowerShell as Administrator:

```powershell
$certificate = New-SelfSignedCertificate `
    -Subject "CN=TeamsPhoneBlockManager" `
    -CertStoreLocation "Cert:\LocalMachine\My" `
    -KeyExportPolicy Exportable `
    -KeySpec Signature `
    -NotAfter (Get-Date).AddYears(3)
```

Verify:

```powershell
$certificate.HasPrivateKey
```

Expected:

```text
True
```

---

## Export Public Certificate

```powershell
Export-Certificate `
    -Cert $certificate `
    -FilePath C:\Temp\TeamsPhoneBlockManager.cer
```

Upload the .cer file to the Entra application.

---

## Create teamsauth.json

Copy:

```text
Settings\teamsauth.example.json
```

To:

```text
Settings\teamsauth.json
```

Populate:

```json
{
  "TenantId": "YOUR-TENANT-ID",
  "ApplicationId": "YOUR-APPLICATION-ID",
  "CertificateThumbprint": "YOUR-THUMBPRINT"
}
```

---

## Run the Application

### API

```powershell
dotnet run
```

### React Development Server

```powershell
cd frontend
npm run dev
```

---

## Build React

```powershell
cd frontend
npm run build
```

Copy the contents of:

```text
frontend\dist
```

into:

```text
wwwroot
```

---

## Publish

Use Visual Studio Publish or:

```powershell
dotnet publish -c Release -o publish
```

---

## IIS Deployment

1. Install IIS.
2. Install .NET Hosting Bundle.
3. Install PowerShell 7.
4. Install Microsoft Teams PowerShell Module.
5. Create an application pool.
6. Deploy files.
7. Import certificate into:

```text
LocalMachine\My
```

8. Grant the application pool identity Read access to the certificate private key.

---

## Verify

Open the application.

Check:

- Settings page loads.
- Test Connection succeeds.
- Block list loads.
- Add Number works.
- Delete Number works.
