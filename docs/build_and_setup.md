# Jellyfin Build System and Setup

## Table of Contents
- [Overview](#overview)
- [Development Environment](#development-environment)
- [Build System](#build-system)
- [Solution Structure](#solution-structure)
- [Building from Source](#building-from-source)
- [Running the Server](#running-the-server)
- [Testing](#testing)
- [Code Quality](#code-quality)
- [Debugging](#debugging)

## Overview

Jellyfin is built using the .NET 9.0 SDK and MSBuild. The project uses modern .NET tooling including Central Package Management, StyleCop analyzers, and comprehensive testing frameworks.

### Build Requirements
- **.NET 9.0 SDK** - Required for building
- **FFmpeg** - Required for runtime media processing
- **Git** - Version control
- **IDE:** Visual Studio 2022, Rider, or VS Code (optional)

### Supported Platforms
- **Linux** - Primary development platform
- **Windows** - Fully supported
- **macOS** - Fully supported

## Development Environment

### Installing .NET 9.0 SDK

**Linux (Ubuntu/Debian):**
```bash
# Download Microsoft package repository
wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb

# Install .NET 9.0 SDK
sudo apt-get update
sudo apt-get install -y dotnet-sdk-9.0
```

**Windows:**
```powershell
# Download and run installer from:
# https://dotnet.microsoft.com/download/dotnet/9.0

# Or via winget:
winget install Microsoft.DotNet.SDK.9
```

**macOS:**
```bash
# Via Homebrew:
brew install dotnet@9

# Or download installer from:
# https://dotnet.microsoft.com/download/dotnet/9.0
```

**Verify Installation:**
```bash
dotnet --version
# Output: 9.0.0 (or higher)
```

### Installing FFmpeg

**Linux (Ubuntu/Debian):**
```bash
sudo apt-get install ffmpeg
```

**Windows:**
```powershell
# Via Chocolatey:
choco install ffmpeg

# Or download from:
# https://ffmpeg.org/download.html
```

**macOS:**
```bash
brew install ffmpeg
```

**Verify Installation:**
```bash
ffmpeg -version
```

### Cloning the Repository

```bash
# Clone main repository
git clone https://github.com/jellyfin/jellyfin.git
cd jellyfin

# Clone web UI (optional, for development)
git clone https://github.com/jellyfin/jellyfin-web.git ../jellyfin-web
```

## Build System

### MSBuild

Jellyfin uses **MSBuild** as its build system, integrated into the .NET SDK.

**Key Build Files:**
- `Jellyfin.sln` - Solution file (40+ projects)
- `Directory.Build.props` - Common build properties
- `Directory.Packages.props` - Central Package Management
- `*.csproj` - Individual project files

### Directory.Build.props

**Location:** `/Directory.Build.props`

**Purpose:** Shared build configuration across all projects

```xml
<Project>
  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <LangVersion>latest</LangVersion>
    <Nullable>enable</Nullable>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <EnableNETAnalyzers>true</EnableNETAnalyzers>
    <AnalysisLevel>latest</AnalysisLevel>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
  </PropertyGroup>

  <PropertyGroup>
    <Company>Jellyfin Project</Company>
    <Copyright>Copyright © 2024 Jellyfin Contributors</Copyright>
    <Product>Jellyfin Server</Product>
    <RepositoryUrl>https://github.com/jellyfin/jellyfin</RepositoryUrl>
  </PropertyGroup>

  <!-- Code analysis -->
  <ItemGroup>
    <PackageReference Include="StyleCop.Analyzers" Version="1.2.0-beta.556">
      <PrivateAssets>all</PrivateAssets>
      <IncludeAssets>runtime; build; native; contentfiles; analyzers</IncludeAssets>
    </PackageReference>
  </ItemGroup>
</Project>
```

**Key Settings:**
- **TargetFramework:** net9.0
- **LangVersion:** Latest C# language features
- **Nullable:** Nullable reference types enabled
- **TreatWarningsAsErrors:** Strict compilation
- **EnableNETAnalyzers:** Built-in code analyzers

### Central Package Management

**Directory.Packages.props** (`/Directory.Packages.props`):

**Purpose:** Centralize package version management

```xml
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>

  <ItemGroup>
    <!-- Core frameworks -->
    <PackageVersion Include="Microsoft.EntityFrameworkCore.Sqlite" Version="9.0.10" />
    <PackageVersion Include="Microsoft.EntityFrameworkCore.Design" Version="9.0.10" />

    <!-- ASP.NET Core -->
    <PackageVersion Include="Microsoft.AspNetCore.Authentication" Version="2.2.0" />
    <PackageVersion Include="Microsoft.AspNetCore.Authorization" Version="9.0.10" />

    <!-- Logging -->
    <PackageVersion Include="Serilog.Extensions.Logging" Version="8.0.0" />
    <PackageVersion Include="Serilog.Sinks.Console" Version="6.0.0" />
    <PackageVersion Include="Serilog.Sinks.File" Version="6.0.0" />

    <!-- Testing -->
    <PackageVersion Include="xunit" Version="2.9.3" />
    <PackageVersion Include="xunit.runner.visualstudio" Version="2.8.2" />
    <PackageVersion Include="Moq" Version="4.20.72" />

    <!-- Code quality -->
    <PackageVersion Include="StyleCop.Analyzers" Version="1.2.0-beta.556" />

    <!-- External APIs -->
    <PackageVersion Include="TMDbLib" Version="2.3.0" />
    <PackageVersion Include="MetaBrainz.MusicBrainz" Version="7.1.1" />

    <!-- Utilities -->
    <PackageVersion Include="SkiaSharp" Version="2.88.9" />
    <PackageVersion Include="Jellyfin.XmlTv" Version="10.10.2" />

    <!-- ... 100+ more packages -->
  </ItemGroup>
</Project>
```

**Benefits:**
- Single source of truth for package versions
- Easier dependency updates
- Consistent versions across projects
- Reduced merge conflicts

**Project Files Reference:**
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <ItemGroup>
    <!-- No version specified - managed centrally -->
    <PackageReference Include="Microsoft.EntityFrameworkCore.Sqlite" />
    <PackageReference Include="Serilog.Extensions.Logging" />
  </ItemGroup>
</Project>
```

## Solution Structure

### Jellyfin.sln

**Projects:** 40+ C# projects organized by layer

**Solution Layout:**
```
Jellyfin.sln
├─ Core Projects
│   ├─ Jellyfin.Server (executable)
│   ├─ Jellyfin.Api
│   ├─ MediaBrowser.Controller
│   ├─ MediaBrowser.Model
│   └─ MediaBrowser.Common
│
├─ Implementation Projects
│   ├─ Emby.Server.Implementations
│   ├─ Jellyfin.Server.Implementations
│   ├─ MediaBrowser.Providers
│   ├─ MediaBrowser.MediaEncoding
│   └─ ... more implementations
│
├─ Data Projects
│   ├─ Jellyfin.Data
│   ├─ Jellyfin.Database.Implementations
│   └─ Jellyfin.Database.Providers.Sqlite
│
├─ Specialized Projects
│   ├─ Jellyfin.Drawing.Skia
│   ├─ Jellyfin.MediaEncoding.Hls
│   ├─ Jellyfin.LiveTv
│   ├─ Jellyfin.Networking
│   └─ ... more specialized
│
└─ Test Projects
    ├─ Jellyfin.Server.Tests
    ├─ Jellyfin.Api.Tests
    ├─ MediaBrowser.Controller.Tests
    └─ ... more test projects
```

### Project Dependencies

**Dependency Flow:**
```
Jellyfin.Server
  → Jellyfin.Api
  → Emby.Server.Implementations
  → Jellyfin.Server.Implementations
    → MediaBrowser.Controller
    → MediaBrowser.Providers
    → MediaBrowser.MediaEncoding
      → MediaBrowser.Common
      → MediaBrowser.Model
        → Jellyfin.Data
```

## Building from Source

### Full Build

```bash
# Navigate to repository root
cd jellyfin

# Restore dependencies
dotnet restore

# Build all projects
dotnet build

# Build in Release mode
dotnet build --configuration Release
```

**Build Output:**
- Debug: `bin/Debug/net9.0/`
- Release: `bin/Release/net9.0/`

### Build Specific Project

```bash
# Build only Jellyfin.Server
dotnet build Jellyfin.Server

# Build with specific configuration
dotnet build Jellyfin.Server --configuration Release

# Build without restoring
dotnet build --no-restore
```

### Clean Build

```bash
# Clean build artifacts
dotnet clean

# Clean and rebuild
dotnet clean && dotnet build
```

### Publish for Deployment

```bash
# Publish self-contained executable
dotnet publish Jellyfin.Server \
  --configuration Release \
  --output /publish \
  --self-contained true \
  --runtime linux-x64

# Publish framework-dependent
dotnet publish Jellyfin.Server \
  --configuration Release \
  --output /publish \
  --self-contained false
```

**Runtime Identifiers:**
- `linux-x64` - Linux 64-bit
- `linux-arm64` - Linux ARM 64-bit
- `win-x64` - Windows 64-bit
- `osx-x64` - macOS 64-bit (Intel)
- `osx-arm64` - macOS 64-bit (Apple Silicon)

## Running the Server

### Development Mode

```bash
# Run from source
dotnet run --project Jellyfin.Server

# Run with specific configuration
dotnet run --project Jellyfin.Server --configuration Release

# Run with arguments
dotnet run --project Jellyfin.Server -- --datadir /custom/data --webdir /custom/web
```

### Command-Line Arguments

**Common Arguments:**
```bash
dotnet run --project Jellyfin.Server -- \
  --datadir /path/to/data \        # Data directory
  --configdir /path/to/config \    # Configuration directory
  --cachedir /path/to/cache \      # Cache directory
  --webdir /path/to/web \          # Web UI directory
  --ffmpeg /path/to/ffmpeg \       # FFmpeg path
  --service \                      # Run as service
  --noautorunwebapp \              # Don't auto-open browser
  --port 8096                      # HTTP port
```

### Default Paths

**Linux:**
- Config: `/etc/jellyfin`
- Data: `/var/lib/jellyfin`
- Cache: `/var/cache/jellyfin`
- Logs: `/var/log/jellyfin`

**Windows:**
- Config: `%ProgramData%\Jellyfin\Server\config`
- Data: `%ProgramData%\Jellyfin\Server\data`
- Cache: `%ProgramData%\Jellyfin\Server\cache`
- Logs: `%ProgramData%\Jellyfin\Server\log`

**macOS:**
- All: `~/.config/jellyfin/`

### First Run Setup

```
1. Start server: dotnet run --project Jellyfin.Server
   ↓
2. Navigate to: http://localhost:8096
   ↓
3. Setup Wizard
   ├─ Select language
   ├─ Create administrator account
   ├─ Add media libraries
   ├─ Set metadata preferences
   └─ Configure remote access
   ↓
4. Complete setup
   ↓
5. Server ready
```

## Testing

### Test Projects

**Test Framework:** xUnit
**Mocking:** Moq
**Coverage:** Coverlet

**Test Projects:**
- `Jellyfin.Server.Tests`
- `Jellyfin.Api.Tests`
- `Jellyfin.Naming.Tests`
- `MediaBrowser.Controller.Tests`
- `MediaBrowser.MediaEncoding.Tests`
- ... and more

### Running Tests

```bash
# Run all tests
dotnet test

# Run tests with detailed output
dotnet test --verbosity detailed

# Run tests in specific project
dotnet test Jellyfin.Server.Tests

# Run tests with code coverage
dotnet test --collect:"XPlat Code Coverage"

# Run tests matching filter
dotnet test --filter "FullyQualifiedName~Jellyfin.Api.Tests.Controllers"
```

### Test Structure

**Example Test:**

```csharp
using Xunit;
using Moq;
using Jellyfin.Api.Controllers;

namespace Jellyfin.Api.Tests.Controllers
{
    public class UserControllerTests
    {
        [Fact]
        public async Task GetUsers_ReturnsAllUsers()
        {
            // Arrange
            var mockUserManager = new Mock<IUserManager>();
            mockUserManager.Setup(m => m.Users)
                .Returns(new List<User> { new User { Username = "test" } });

            var controller = new UserController(mockUserManager.Object);

            // Act
            var result = controller.GetUsers();

            // Assert
            Assert.NotNull(result);
            Assert.Single(result.Value);
        }

        [Theory]
        [InlineData("testuser")]
        [InlineData("admin")]
        public async Task GetUserByName_ValidName_ReturnsUser(string username)
        {
            // Test with multiple inputs
        }
    }
}
```

### Code Coverage

```bash
# Generate coverage report
dotnet test --collect:"XPlat Code Coverage"

# Install ReportGenerator tool
dotnet tool install -g dotnet-reportgenerator-globaltool

# Generate HTML report
reportgenerator \
  -reports:"**/coverage.cobertura.xml" \
  -targetdir:"coveragereport" \
  -reporttypes:Html

# View report
open coveragereport/index.html
```

## Code Quality

### StyleCop Analyzers

**Configuration:** `.editorconfig`

**Rules Enforced:**
- Naming conventions
- Documentation requirements
- Spacing and formatting
- File organization
- Code structure

**Example `.editorconfig`:**

```ini
root = true

[*]
charset = utf-8
indent_style = space
indent_size = 4
insert_final_newline = true
trim_trailing_whitespace = true

[*.cs]
# Naming conventions
dotnet_naming_rule.interface_should_be_begins_with_i.severity = warning
dotnet_naming_rule.interface_should_be_begins_with_i.symbols = interface
dotnet_naming_rule.interface_should_be_begins_with_i.style = begins_with_i

# Code style
csharp_prefer_braces = true:warning
csharp_prefer_simple_using_statement = true:suggestion
csharp_style_namespace_declarations = file_scoped:warning

# Documentation
dotnet_diagnostic.SA1600.severity = warning  # Elements should be documented
dotnet_diagnostic.SA1633.severity = none     # File should have header

[*.{csproj,props,targets}]
indent_size = 2
```

### Roslyn Analyzers

**Enabled Analyzers:**
- Microsoft.CodeAnalysis.NetAnalyzers
- Microsoft.VisualStudio.Threading.Analyzers
- StyleCop.Analyzers

**Build Integration:**
```xml
<PropertyGroup>
  <EnableNETAnalyzers>true</EnableNETAnalyzers>
  <AnalysisLevel>latest</AnalysisLevel>
  <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
</PropertyGroup>
```

### Code Formatting

**Format Code:**
```bash
# Format entire solution
dotnet format

# Format and verify
dotnet format --verify-no-changes

# Format specific project
dotnet format Jellyfin.Server
```

**Pre-commit Hook:**
```bash
#!/bin/bash
# .git/hooks/pre-commit

dotnet format --verify-no-changes
if [ $? -ne 0 ]; then
  echo "Code formatting issues detected. Run 'dotnet format' to fix."
  exit 1
fi
```

## Debugging

### Visual Studio Code

**launch.json:**

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": ".NET Core Launch (web)",
      "type": "coreclr",
      "request": "launch",
      "preLaunchTask": "build",
      "program": "${workspaceFolder}/Jellyfin.Server/bin/Debug/net9.0/jellyfin.dll",
      "args": [],
      "cwd": "${workspaceFolder}/Jellyfin.Server",
      "stopAtEntry": false,
      "env": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      },
      "sourceFileMap": {
        "/Views": "${workspaceFolder}/Views"
      }
    },
    {
      "name": ".NET Core Attach",
      "type": "coreclr",
      "request": "attach"
    }
  ]
}
```

**tasks.json:**

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "build",
      "command": "dotnet",
      "type": "process",
      "args": [
        "build",
        "${workspaceFolder}/Jellyfin.Server/Jellyfin.Server.csproj",
        "/property:GenerateFullPaths=true",
        "/consoleloggerparameters:NoSummary"
      ],
      "problemMatcher": "$msCompile"
    }
  ]
}
```

### Visual Studio 2022

1. Open `Jellyfin.sln`
2. Set `Jellyfin.Server` as startup project
3. Press F5 to debug
4. Set breakpoints in code
5. Use debugging tools (Watch, Immediate, Call Stack)

### JetBrains Rider

1. Open `Jellyfin.sln`
2. Configure run configuration for `Jellyfin.Server`
3. Set breakpoints
4. Run with debugger (Shift+F9)

### Debugging Tips

**Enable Verbose Logging:**

Edit `/config/logging.json`:
```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Debug",
      "Override": {
        "Microsoft": "Information",
        "System": "Information"
      }
    }
  }
}
```

**Attach to Running Process:**
```bash
# Find process ID
ps aux | grep jellyfin

# Attach with VS Code or Visual Studio
# Debug → Attach to Process → Select jellyfin process
```

**Remote Debugging:**
```bash
# Install SSH extension in VS Code
# Connect to remote server
# Attach to remote process
```

## Summary

Jellyfin's build system provides:

- **.NET 9.0 SDK:** Modern .NET platform with latest features
- **MSBuild:** Industry-standard build system
- **Central Package Management:** Simplified dependency management
- **StyleCop & Analyzers:** Enforced code quality
- **xUnit Testing:** Comprehensive test framework
- **Cross-Platform:** Build and run on Linux, Windows, macOS
- **Developer-Friendly:** Clear build process and excellent debugging support

The build system is production-ready, well-maintained, and designed for both contributors and deployment scenarios.
