# Falcon Vault - C# WinForms Example

> Official C# SDK and WinForms example for [Falcon Vault Auth](https://vault.falconx64.store) - the authentication platform built for cheat developers.

![C#](https://img.shields.io/badge/C%23-.NET%208-178600?style=flat&logo=csharp&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows-0078d4?style=flat&logo=windows&logoColor=white)
![NuGet](https://img.shields.io/badge/NuGet-System.Management-004880?style=flat)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat)

---

## What is Falcon Vault?

Falcon Vault is a KeyAuth-style authentication system built by Falcon Bytes. It gives your cheat or tool:

- **HWID Lock** - bind each user to one machine
- **License Keys** - generate, sell, and track keys from the dashboard
- **Live Sessions** - see who's online right now, kick them instantly
- **Blacklist** - ban HWIDs, IPs, or usernames with one click
- **Variables** - push values to your app at runtime without recompiling
- **Plan Gating** - free vs paid feature separation built in

---

## Files

| File | Purpose |
|---|---|
| `FLAuth.cs` | Core SDK - drop into **any** C# project |
| `LoginForm.cs` + `LoginForm.Designer.cs` | Login & Register form with live validation |
| `MainForm.cs` + `MainForm.Designer.cs` | Main cheat menu with plan-gated features |
| `Program.cs` | Entry point |
| `FalconVault-CSharp.sln` | Visual Studio solution - open this |
| `FalconVault-CSharp.csproj` | Project file (auto-restores NuGet) |

---

## Requirements

- Visual Studio 2022
- .NET 8 SDK - [download free at dot.net](https://dotnet.microsoft.com/download)
- NuGet: `System.Management` - **auto-restored on build, no manual install needed**

---

## Quick Start

**1. Open the solution**
```
FalconVault-CSharp.sln → Visual Studio 2022
```

**2. Set your App ID** - open `LoginForm.cs` and change line 11:
```csharp
private const string APP_ID = "YOUR_APP_ID_HERE";
```
Get your App ID from [vault.falconx64.store](https://vault.falconx64.store) → Manage Apps → Credentials.

**3. Build & Run**
```
Build → Rebuild Solution → F5
```
NuGet packages restore automatically on first build.

---

## What customers see

| Screen | Features |
|---|---|
| **Login tab** | Username + password, Enter key submits, live error clearing |
| **Register tab** | Live username validation, password strength meter, auto-formats license key as `SK-XXXX-XXXX-XXXX-XXXX` |
| **Main form** | Sidebar navigation, feature checkboxes, paid features locked for free users |

---

## Integrate FLAuth.cs into your own project

Copy `FLAuth.cs` into your project and add `System.Management` NuGet, then:

```csharp
// 1. Create auth object (once, at form load)
private FLAuth auth = new FLAuth("YOUR_APP_ID", "1.0");

// 2. Login button handler
var result = await auth.Login(txtUsername.Text, txtPassword.Text);
if (result.GetProperty("ok").GetBoolean()) {
    // auth.GetUsername() - logged in user
    // auth.GetPlan()     - "free" / "paid" / "vip" / "lifetime"
    // auth.IsPaid()      - true if paid plan
}

// 3. Gate features
if (auth.IsPaid()) {
    btnAimbot.Enabled = true;
} else {
    MessageBox.Show("Upgrade required.");
}
```

---

## Dashboard

Manage your users, keys, sessions, and blacklist at:
**[vault.falconx64.store](https://vault.falconx64.store)**

Buy keys or upgrade plans on our Discord:
**[discord.gg/daY4c6kkVP](https://discord.gg/daY4c6kkVP)**

---

## Other SDKs

| Language | Repo |
|---|---|
| C++ | [Falcon-Vault-CPP-Example](https://github.com/FalconVault/CPP-Example-main) |
| Python | [Falcon-Vault-Python-Example](https://github.com/FalconVault/Python-Example-main) |
