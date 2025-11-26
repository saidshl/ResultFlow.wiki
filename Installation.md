# Installation Guide

This guide covers installing all ResultFlow packages for different scenarios.

---

## 📦 Available Packages

### 1. ResultFlow (Core)
The core library with zero dependencies.

```bash
dotnet add package ResultFlow
```

**Use when:**
- You need basic Result pattern functionality
- Building domain/business logic layers
- You don't need ASP.NET Core or validation integration

**Targets:** .NET 8.0, 9.0, 10.0

---

### 2. ResultFlow.AspNetCore
ASP.NET Core integration with automatic HTTP status code mapping.

```bash
dotnet add package ResultFlow.AspNetCore
```

**Use when:**
- Building Web APIs
- You want automatic Result → IActionResult conversion
- You need HTTP status code mapping

**Targets:** .NET 8.0, 9.0, 10.0  
**Dependencies:** ResultFlow, Microsoft.AspNetCore.App

---

### 3. ResultFlow.FluentValidation
FluentValidation integration for seamless validation.

```bash
dotnet add package ResultFlow.FluentValidation
```

**Use when:**
- Using FluentValidation for input validation
- You want to convert ValidationResult → Result<T>
- Building validated service layers

**Targets:** .NET 8.0, 9.0, 10.0  
**Dependencies:** ResultFlow, FluentValidation 11.10.0

---

## 🎯 Installation Scenarios

### Scenario 1: Simple Console/Library Application

```bash
dotnet add package ResultFlow
```

**Example `.csproj`:**
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>
  
  <ItemGroup>
    <PackageReference Include="ResultFlow" Version="2.0.2" />
  </ItemGroup>
</Project>
```

---

### Scenario 2: ASP.NET Core Web API

```bash
dotnet add package ResultFlow.AspNetCore
```

**Example `.csproj`:**
```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>
  
  <ItemGroup>
    <PackageReference Include="ResultFlow.AspNetCore" Version="2.0.2" />
  </ItemGroup>
</Project>
```

> **Note:** ResultFlow.AspNetCore automatically includes ResultFlow as a dependency.

---

### Scenario 3: Web API with FluentValidation

```bash
dotnet add package ResultFlow.AspNetCore
dotnet add package ResultFlow.FluentValidation
```

**Example `.csproj`:**
```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
  </PropertyGroup>
  
  <ItemGroup>
    <PackageReference Include="ResultFlow.AspNetCore" Version="2.0.2" />
    <PackageReference Include="ResultFlow.FluentValidation" Version="2.0.2" />
  </ItemGroup>
</Project>
```

---

### Scenario 4: Multi-Layer Application

**Domain Layer:**
```bash
dotnet add package ResultFlow
```

**Application/Service Layer:**
```bash
dotnet add package ResultFlow
dotnet add package ResultFlow.FluentValidation
```

**Web API Layer:**
```bash
dotnet add package ResultFlow.AspNetCore
```

**Solution Structure:**
```
YourSolution/
├── src/
│   ├── Domain/              (ResultFlow only)
│   ├── Application/         (ResultFlow + FluentValidation)
│   └── WebApi/              (ResultFlow.AspNetCore)
└── tests/
    └── UnitTests/
```

---

## 🔧 Package Manager Console

Using Visual Studio Package Manager Console:

```powershell
# Core library
Install-Package ResultFlow

# ASP.NET Core integration
Install-Package ResultFlow.AspNetCore

# FluentValidation integration
Install-Package ResultFlow.FluentValidation
```

---

## 📋 Version Compatibility

| ResultFlow Version | .NET Versions | FluentValidation |
|-------------------|---------------|------------------|
| 2.0.2 | .NET 8.0, 9.0, 10.0 | 11.10.0 |
| 2.0.0 | .NET 8.0, 9.0, 10.0 | 11.10.0 |

---

## ✅ Verify Installation

After installation, verify the packages are installed:

```bash
dotnet list package
```

Expected output:
```
Project 'YourProject' has the following package references
   [net8.0]:
   Top-level Package                   Requested   Resolved
   > ResultFlow                        2.0.2       2.0.2
   > ResultFlow.AspNetCore             2.0.2       2.0.2
   > ResultFlow.FluentValidation       2.0.2       2.0.2
```

---

## 🚀 Next Steps

After installation:

1. **[Quick Start](Quick-Start)** - Write your first Result-based code
2. **[Core Concepts](Core-Concepts)** - Understand the fundamentals
3. **[Sample Projects](Sample-Projects)** - Explore working examples

---

## 🔄 Updating Packages

To update to the latest version:

```bash
dotnet add package ResultFlow --version 2.0.2
dotnet add package ResultFlow.AspNetCore --version 2.0.2
dotnet add package ResultFlow.FluentValidation --version 2.0.2
```

Or update all packages:

```bash
dotnet restore
dotnet list package --outdated
dotnet add package ResultFlow
```

---

## ⚠️ Troubleshooting

### Issue: Package not found

**Solution:** Ensure NuGet.org is in your package sources:

```bash
dotnet nuget list source
dotnet nuget add source https://api.nuget.org/v3/index.json -n nuget.org
```

### Issue: Version conflicts

**Solution:** Use specific versions:

```xml
<ItemGroup>
  <PackageReference Include="ResultFlow" Version="2.0.2" />
  <PackageReference Include="ResultFlow.AspNetCore" Version="2.0.2" />
</ItemGroup>
```

### Issue: Multi-targeting issues

For multi-target projects:

```xml
<PropertyGroup>
  <TargetFrameworks>net8.0;net9.0</TargetFrameworks>
</PropertyGroup>
```

---

## 📦 Source & Packages

- **NuGet Gallery:** [https://www.nuget.org/packages/ResultFlow](https://www.nuget.org/packages/ResultFlow)
- **GitHub Repository:** [https://github.com/saidshl/ResultFlow](https://github.com/saidshl/ResultFlow)

---

**Ready to start?** → [Quick Start Guide](Quick-Start)
