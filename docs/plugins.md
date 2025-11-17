# Jellyfin Plugin System

## Table of Contents
- [Overview](#overview)
- [Plugin Architecture](#plugin-architecture)
- [Plugin Structure](#plugin-structure)
- [Plugin Loading](#plugin-loading)
- [Extension Points](#extension-points)
- [Built-in Plugins](#built-in-plugins)
- [Plugin Repository](#plugin-repository)
- [Plugin Development](#plugin-development)

## Overview

Jellyfin's plugin system enables extending server functionality without modifying core code. Plugins are .NET assemblies that integrate seamlessly with the server through well-defined interfaces.

### Key Characteristics
- **Assembly-Based:** Plugins are compiled .NET DLLs
- **Isolated Loading:** Each plugin loads in its own AssemblyLoadContext
- **Hot-Reload:** Plugins can be installed/updated without server restart
- **Repository System:** Centralized plugin catalog with versioning
- **Configuration:** Per-plugin XML configuration
- **Web UI:** Plugin configuration pages embedded in dashboard

### Plugin Location
- **Storage:** `/config/plugins/`
- **Structure:** `/config/plugins/{PluginName}/{Version}/`
- **Manifest:** `meta.json` in each plugin directory

## Plugin Architecture

### Plugin Loading Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Plugin System                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ApplicationHost.FindParts()                                │
│       ↓                                                      │
│  PluginManager                                              │
│    ├─ Scan /config/plugins/ directory                       │
│    ├─ Discover plugins via meta.json                        │
│    ├─ Load plugin assemblies                                │
│    └─ Create PluginLoadContext per plugin                   │
│       ↓                                                      │
│  Plugin Assembly Loading                                    │
│    ├─ Load main plugin DLL                                  │
│    ├─ Load plugin dependencies                              │
│    └─ Isolate from other plugins                            │
│       ↓                                                      │
│  Plugin Initialization                                      │
│    ├─ Call plugin constructor                               │
│    ├─ Register services (if IPluginServiceRegistrator)      │
│    └─ Load configuration                                    │
│       ↓                                                      │
│  Plugin Activation                                          │
│    ├─ Discover extension points                             │
│    │   ├─ IMetadataProvider implementations                 │
│    │   ├─ IAuthenticationProvider implementations           │
│    │   ├─ ISubtitleProvider implementations                 │
│    │   └─ ... other extension points                        │
│    └─ Register with appropriate managers                    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### PluginManager

**Location:** `/Emby.Server.Implementations/Plugins/PluginManager.cs`

**Responsibilities:**
- Plugin discovery
- Version management
- Dependency resolution
- Update checking
- Plugin enable/disable

### PluginLoadContext

**Purpose:** Isolate plugin assemblies to avoid conflicts

**Benefits:**
- Plugins can use different versions of same dependency
- Plugin unloading support (with caveats)
- Namespace collision prevention

**Implementation:**
```csharp
public class PluginLoadContext : AssemblyLoadContext
{
    private readonly AssemblyDependencyResolver _resolver;

    public PluginLoadContext(string pluginPath)
        : base(name: $"PluginContext-{Path.GetFileName(pluginPath)}", isCollectible: true)
    {
        _resolver = new AssemblyDependencyResolver(pluginPath);
    }

    protected override Assembly? Load(AssemblyName assemblyName)
    {
        // Try to resolve from plugin directory
        var assemblyPath = _resolver.ResolveAssemblyToPath(assemblyName);
        if (assemblyPath != null)
        {
            return LoadFromAssemblyPath(assemblyPath);
        }

        // Fall back to default load context
        return null;
    }
}
```

## Plugin Structure

### Plugin Directory Layout

```
/config/plugins/
  └─ TMDb/                           # Plugin name
      └─ 6.0.0.0/                    # Plugin version
          ├─ Jellyfin.Plugin.TMDb.dll   # Main plugin assembly
          ├─ TMDbLib.dll                # Plugin dependencies
          ├─ meta.json                  # Plugin manifest
          └─ ... other DLLs
```

### Plugin Manifest (meta.json)

```json
{
  "category": "Metadata",
  "guid": "b8715cdb-b697-4f8a-b1c5-9c7b2c3e9f4a",
  "name": "TMDb",
  "description": "Get metadata from TheMovieDB",
  "owner": "jellyfin",
  "overview": "TheMovieDB metadata provider",
  "targetAbi": "10.8.0.0",
  "version": "6.0.0.0",
  "changelog": "Bug fixes and improvements",
  "sourceUrl": "https://github.com/jellyfin/jellyfin-plugin-tmdb",
  "imageUrl": "https://example.com/tmdb-logo.png"
}
```

**Field Descriptions:**
- **category:** Plugin category (Metadata, LiveTV, General, etc.)
- **guid:** Unique plugin identifier (GUID)
- **name:** Display name
- **description:** Short description
- **owner:** Plugin maintainer
- **targetAbi:** Minimum Jellyfin version (ABI version)
- **version:** Plugin version
- **changelog:** Version changelog
- **sourceUrl:** Source code repository
- **imageUrl:** Plugin icon/logo URL

### Base Plugin Interfaces

**IPlugin** (`/MediaBrowser.Common/Plugins/IPlugin.cs`):

```csharp
public interface IPlugin
{
    string Name { get; }
    string Description { get; }
    Guid Id { get; }
    Version Version { get; }
    string AssemblyFilePath { get; }
    string DataFolderPath { get; }

    void OnUnloading();
}
```

**BasePlugin** (`/MediaBrowser.Common/Plugins/BasePlugin.cs`):

```csharp
public abstract class BasePlugin : IPlugin
{
    protected BasePlugin(IApplicationPaths applicationPaths, IXmlSerializer xmlSerializer)
    {
        ApplicationPaths = applicationPaths;
        XmlSerializer = xmlSerializer;
    }

    public virtual string Name => GetType().Name;
    public abstract string Description { get; }
    public abstract Guid Id { get; }
    public Version Version => GetType().Assembly.GetName().Version;
    public string AssemblyFilePath => GetType().Assembly.Location;
    public string DataFolderPath { get; private set; }

    protected IApplicationPaths ApplicationPaths { get; }
    protected IXmlSerializer XmlSerializer { get; }

    public virtual void OnUnloading()
    {
        // Cleanup
    }
}
```

**BasePlugin<TConfigurationType>** (with configuration):

```csharp
public abstract class BasePlugin<TConfigurationType> : BasePlugin, IHasPluginConfiguration
    where TConfigurationType : BasePluginConfiguration
{
    private TConfigurationType _configuration;

    public TConfigurationType Configuration
    {
        get
        {
            if (_configuration == null)
            {
                LoadConfiguration();
            }
            return _configuration;
        }
        set
        {
            _configuration = value;
            SaveConfiguration();
        }
    }

    public void SaveConfiguration()
    {
        var path = Path.Combine(DataFolderPath, "config.xml");
        XmlSerializer.SerializeToFile(Configuration, path);
    }

    private void LoadConfiguration()
    {
        var path = Path.Combine(DataFolderPath, "config.xml");
        if (File.Exists(path))
        {
            _configuration = (TConfigurationType)XmlSerializer.DeserializeFromFile(typeof(TConfigurationType), path);
        }
        else
        {
            _configuration = Activator.CreateInstance<TConfigurationType>();
        }
    }
}
```

## Plugin Loading

### Plugin Discovery

**PluginManager.LoadPlugins():**

```
1. Scan /config/plugins/ directory
   ↓
2. For each plugin directory:
   ├─ Read meta.json
   ├─ Validate targetAbi version
   └─ Check if plugin enabled
   ↓
3. Load plugin assembly
   ├─ Create PluginLoadContext
   ├─ Load main DLL
   └─ Load dependencies
   ↓
4. Instantiate plugin
   ├─ Find type implementing IPlugin
   ├─ Call constructor with DI
   └─ Set DataFolderPath
   ↓
5. Register plugin
   ├─ Add to plugin list
   ├─ Fire PluginInstalled event
   └─ Make available to managers
```

### Service Registration

**IPluginServiceRegistrator:**

```csharp
public interface IPluginServiceRegistrator
{
    void RegisterServices(IServiceCollection serviceCollection);
}
```

**Example:**
```csharp
public class MyPlugin : BasePlugin, IPluginServiceRegistrator
{
    public void RegisterServices(IServiceCollection serviceCollection)
    {
        // Register plugin-specific services
        serviceCollection.AddSingleton<IMyService, MyServiceImplementation>();
    }
}
```

### Plugin Configuration

**BasePluginConfiguration:**

```csharp
public class BasePluginConfiguration
{
    // Common configuration properties
}
```

**Custom Configuration:**

```csharp
public class TMDbPluginConfiguration : BasePluginConfiguration
{
    public string ApiKey { get; set; }
    public string Language { get; set; } = "en-US";
    public bool IncludeAdult { get; set; } = false;
}

public class TMDbPlugin : BasePlugin<TMDbPluginConfiguration>
{
    public TMDbPlugin(IApplicationPaths applicationPaths, IXmlSerializer xmlSerializer)
        : base(applicationPaths, xmlSerializer)
    {
    }

    public override string Name => "TMDb";
    public override Guid Id => new Guid("b8715cdb-b697-4f8a-b1c5-9c7b2c3e9f4a");
    public override string Description => "Get metadata from TheMovieDB";

    public string GetApiKey() => Configuration.ApiKey;
}
```

**Configuration Storage:**
- Path: `/config/plugins/{PluginName}/config.xml`
- Format: XML serialization
- Auto-reload on change

## Extension Points

### Metadata Providers

**IMetadataProvider<T>:**

```csharp
public interface IMetadataProvider<TItemType>
    where TItemType : BaseItem
{
    string Name { get; }
    Task<MetadataResult<TItemType>> GetMetadata(MetadataRefreshOptions options);
}
```

**IRemoteMetadataProvider<T>:**

```csharp
public interface IRemoteMetadataProvider<TItemType> : IMetadataProvider<TItemType>
{
    Task<IEnumerable<RemoteSearchResult>> GetSearchResults(
        ItemLookupInfo searchInfo,
        CancellationToken cancellationToken);

    Task<MetadataResult<TItemType>> GetMetadata(
        ItemLookupInfo info,
        CancellationToken cancellationToken);
}
```

**Example Implementation:**

```csharp
public class TMDbMovieProvider : IRemoteMetadataProvider<Movie>
{
    private readonly TMDbPlugin _plugin;
    private readonly TMDbClient _client;

    public string Name => "TheMovieDB";

    public async Task<IEnumerable<RemoteSearchResult>> GetSearchResults(
        ItemLookupInfo searchInfo,
        CancellationToken cancellationToken)
    {
        var apiKey = _plugin.Configuration.ApiKey;
        var results = await _client.SearchMovieAsync(searchInfo.Name, searchInfo.Year);

        return results.Results.Select(m => new RemoteSearchResult
        {
            Name = m.Title,
            ProductionYear = m.ReleaseDate?.Year,
            ImageUrl = $"https://image.tmdb.org/t/p/w500{m.PosterPath}",
            SearchProviderName = Name,
            Overview = m.Overview
        });
    }

    public async Task<MetadataResult<Movie>> GetMetadata(
        ItemLookupInfo info,
        CancellationToken cancellationToken)
    {
        var movie = await _client.GetMovieAsync(info.ProviderIds["TMDb"]);

        return new MetadataResult<Movie>
        {
            Item = new Movie
            {
                Name = movie.Title,
                Overview = movie.Overview,
                PremiereDate = movie.ReleaseDate,
                OfficialRating = movie.ReleaseDate,
                CommunityRating = (float)movie.VoteAverage
            },
            HasMetadata = true
        };
    }
}
```

### Image Providers

**IImageProvider:**

```csharp
public interface IImageProvider
{
    string Name { get; }
    bool Supports(BaseItem item);
    IEnumerable<ImageType> GetSupportedImages(BaseItem item);
    Task<IEnumerable<RemoteImageInfo>> GetImages(BaseItem item, CancellationToken cancellationToken);
}
```

### Authentication Providers

**IAuthenticationProvider:**

```csharp
public interface IAuthenticationProvider
{
    string Name { get; }
    bool IsEnabled { get; }

    Task<ProviderAuthenticationResult> Authenticate(string username, string password);
    Task<bool> HasPassword(User user);
    Task ChangePassword(User user, string newPassword);
}
```

**Example LDAP Provider:**

```csharp
public class LdapAuthenticationProvider : IAuthenticationProvider
{
    public string Name => "LDAP";
    public bool IsEnabled => true;

    public async Task<ProviderAuthenticationResult> Authenticate(string username, string password)
    {
        // LDAP authentication logic
        var ldapConnection = new LdapConnection(ldapServer);
        ldapConnection.Bind(username, password);

        if (ldapConnection.IsBound)
        {
            return new ProviderAuthenticationResult { Username = username };
        }

        throw new AuthenticationException("Invalid credentials");
    }
}
```

### Subtitle Providers

**ISubtitleProvider:**

```csharp
public interface ISubtitleProvider
{
    string Name { get; }

    Task<IEnumerable<RemoteSubtitleInfo>> Search(SubtitleSearchRequest request, CancellationToken cancellationToken);
    Task<SubtitleResponse> GetSubtitles(string id, CancellationToken cancellationToken);
}
```

### Live TV Services

**ILiveTvService:**

```csharp
public interface ILiveTvService
{
    string Name { get; }
    string HomePageUrl { get; }

    Task<IEnumerable<ChannelInfo>> GetChannelsAsync(CancellationToken cancellationToken);
    Task<IEnumerable<ProgramInfo>> GetProgramsAsync(string channelId, DateTime startDateUtc, DateTime endDateUtc, CancellationToken cancellationToken);
    Task<MediaSourceInfo> GetChannelStream(string channelId, string streamId, CancellationToken cancellationToken);
}
```

### Scheduled Tasks

**IScheduledTask:**

```csharp
public interface IScheduledTask
{
    string Name { get; }
    string Description { get; }
    string Category { get; }
    string Key { get; }

    Task ExecuteAsync(IProgress<double> progress, CancellationToken cancellationToken);
    IEnumerable<TaskTriggerInfo> GetDefaultTriggers();
}
```

**Example Plugin Task:**

```csharp
public class MyPluginTask : IScheduledTask
{
    public string Name => "My Plugin Task";
    public string Description => "Does something useful";
    public string Category => "My Plugin";
    public string Key => "MyPluginTask";

    public async Task ExecuteAsync(IProgress<double> progress, CancellationToken cancellationToken)
    {
        progress.Report(0);

        // Do work
        await DoWorkAsync();

        progress.Report(100);
    }

    public IEnumerable<TaskTriggerInfo> GetDefaultTriggers()
    {
        return new[]
        {
            new TaskTriggerInfo
            {
                Type = TaskTriggerType.Daily,
                TimeOfDayTicks = TimeSpan.FromHours(2).Ticks
            }
        };
    }
}
```

## Built-in Plugins

### Metadata Plugins

**TMDb Plugin** (`MediaBrowser.Providers.Plugins.Tmdb`)
- Movie metadata from TheMovieDB
- TV show metadata
- Person information
- Images (posters, backdrops, logos)

**MusicBrainz Plugin** (`MediaBrowser.Providers.Plugins.MusicBrainz`)
- Artist metadata
- Album metadata
- Release information
- Recording IDs

**AudioDB Plugin** (`MediaBrowser.Providers.Plugins.AudioDb`)
- Artist images and biography
- Album cover art
- Music videos

**OMDB Plugin** (`MediaBrowser.Providers.Plugins.Omdb`)
- Movie metadata (alternative source)
- IMDb integration

**Studio Images Plugin** (`MediaBrowser.Providers.Plugins.StudioImages`)
- Studio/network logos
- Publisher logos

### External Plugins (Repository)

**Official Plugins:**
- LDAP Authentication
- OpenSubtitles
- Trakt
- Kodi Sync Queue
- Reports
- Fanart
- Notifications
- And many more...

**Plugin Categories:**
- Authentication
- Metadata
- Channels
- Live TV
- Notifications
- General

## Plugin Repository

### Repository System

**Repository Location:** https://repo.jellyfin.org/releases/plugin/manifest.json

**Manifest Format:**

```json
[
  {
    "guid": "b8715cdb-b697-4f8a-b1c5-9c7b2c3e9f4a",
    "name": "TMDb",
    "category": "Metadata",
    "overview": "TheMovieDB metadata provider",
    "owner": "jellyfin",
    "imageUrl": "https://repo.jellyfin.org/releases/plugin/images/tmdb.png",
    "versions": [
      {
        "version": "6.0.0.0",
        "changelog": "Improvements and bug fixes",
        "targetAbi": "10.8.0.0",
        "sourceUrl": "https://github.com/jellyfin/jellyfin-plugin-tmdb",
        "timestamp": "2023-12-01T00:00:00Z",
        "checksum": "sha256-hash-here",
        "downloadUrl": "https://repo.jellyfin.org/releases/plugin/tmdb/tmdb_6.0.0.0.zip"
      }
    ]
  }
]
```

### Plugin Installation

**PackageController** (`/Jellyfin.Api/Controllers/PackageController.cs`):

```csharp
// Get available plugins
[HttpGet("Packages")]
public ActionResult<PackageInfo[]> GetPackages();

// Install plugin
[HttpPost("Packages/Installed/{name}")]
public async Task<ActionResult> InstallPackage(
    [FromRoute] string name,
    [FromQuery] string? version);

// Cancel installation
[HttpDelete("Packages/Installing/{id}")]
public ActionResult CancelPackageInstallation([FromRoute] Guid id);
```

**Installation Flow:**

```
1. User selects plugin in dashboard
   ↓
2. POST /Packages/Installed/{name}?version=x.x.x
   ↓
3. PackageController.InstallPackage()
   ├─ Download plugin ZIP from repository
   ├─ Extract to /config/plugins/{PluginName}/{Version}/
   ├─ Validate checksum
   └─ Update meta.json
   ↓
4. Reload plugins
   ├─ ApplicationHost.NotifyPendingRestart()
   └─ Requires server restart (or hot-reload if supported)
   ↓
5. Server restart
   ↓
6. Plugin loaded and activated
```

### Plugin Updates

**Update Checking:**
- Periodic check against repository manifest
- Compare installed version vs. available version
- Notify user of available updates

**Update Installation:**
- Same as initial installation
- New version installed alongside old version
- Old version removed after successful restart

## Plugin Development

### Creating a Plugin

**Project Structure:**

```
MyPlugin/
  ├─ MyPlugin.csproj
  ├─ Plugin.cs
  ├─ Configuration/
  │   └─ PluginConfiguration.cs
  ├─ Providers/
  │   └─ MyMetadataProvider.cs
  └─ build.yaml (for CI)
```

**Plugin.cs:**

```csharp
using MediaBrowser.Common.Configuration;
using MediaBrowser.Common.Plugins;
using MediaBrowser.Model.Plugins;
using MediaBrowser.Model.Serialization;

namespace Jellyfin.Plugin.MyPlugin
{
    public class Plugin : BasePlugin<PluginConfiguration>, IHasWebPages
    {
        public Plugin(IApplicationPaths applicationPaths, IXmlSerializer xmlSerializer)
            : base(applicationPaths, xmlSerializer)
        {
            Instance = this;
        }

        public override string Name => "My Plugin";

        public override Guid Id => Guid.Parse("12345678-1234-1234-1234-123456789012");

        public override string Description => "My awesome plugin";

        public static Plugin? Instance { get; private set; }

        public IEnumerable<PluginPageInfo> GetPages()
        {
            return new[]
            {
                new PluginPageInfo
                {
                    Name = Name,
                    EmbeddedResourcePath = GetType().Namespace + ".Configuration.config.html"
                }
            };
        }
    }
}
```

**PluginConfiguration.cs:**

```csharp
using MediaBrowser.Model.Plugins;

namespace Jellyfin.Plugin.MyPlugin.Configuration
{
    public class PluginConfiguration : BasePluginConfiguration
    {
        public string ApiKey { get; set; } = string.Empty;
        public bool EnableFeature { get; set; } = true;
    }
}
```

**Project File (MyPlugin.csproj):**

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <AssemblyVersion>1.0.0.0</AssemblyVersion>
    <FileVersion>1.0.0.0</FileVersion>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Jellyfin.Controller" Version="10.8.0" />
    <PackageReference Include="Jellyfin.Model" Version="10.8.0" />
  </ItemGroup>

  <ItemGroup>
    <EmbeddedResource Include="Configuration\*.html" />
  </ItemGroup>
</Project>
```

### Building and Testing

**Build:**
```bash
dotnet build --configuration Release
```

**Output:** `bin/Release/net9.0/MyPlugin.dll`

**Installation for Testing:**

```bash
# Create plugin directory
mkdir -p /config/plugins/MyPlugin/1.0.0.0/

# Copy plugin files
cp bin/Release/net9.0/*.dll /config/plugins/MyPlugin/1.0.0.0/

# Create meta.json
cat > /config/plugins/MyPlugin/1.0.0.0/meta.json <<EOF
{
  "category": "General",
  "guid": "12345678-1234-1234-1234-123456789012",
  "name": "My Plugin",
  "version": "1.0.0.0",
  "targetAbi": "10.8.0.0"
}
EOF

# Restart Jellyfin
systemctl restart jellyfin
```

### Configuration UI

**HTML Configuration Page:**

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Plugin Configuration</title>
</head>
<body>
    <div data-role="page" class="page type-interior pluginConfigurationPage">
        <div data-role="content">
            <form class="myPluginConfigForm">
                <div class="inputContainer">
                    <label for="apiKey">API Key:</label>
                    <input type="text" id="apiKey" name="ApiKey" />
                </div>
                <div class="checkboxContainer">
                    <input type="checkbox" id="enableFeature" name="EnableFeature" />
                    <label for="enableFeature">Enable Feature</label>
                </div>
                <button type="submit" data-theme="b">Save</button>
            </form>
        </div>
    </div>

    <script type="text/javascript">
        var MyPluginConfig = {
            pluginId: "12345678-1234-1234-1234-123456789012",

            loadConfiguration: function() {
                ApiClient.getPluginConfiguration(MyPluginConfig.pluginId).then(function(config) {
                    $('#apiKey').val(config.ApiKey);
                    $('#enableFeature').prop('checked', config.EnableFeature);
                });
            },

            saveConfiguration: function() {
                var config = {
                    ApiKey: $('#apiKey').val(),
                    EnableFeature: $('#enableFeature').is(':checked')
                };

                ApiClient.updatePluginConfiguration(MyPluginConfig.pluginId, config).then(function() {
                    Dashboard.alert('Settings saved');
                });
            }
        };

        $('.myPluginConfigForm').on('submit', function(e) {
            e.preventDefault();
            MyPluginConfig.saveConfiguration();
            return false;
        });

        $(document).on('pageshow', function() {
            MyPluginConfig.loadConfiguration();
        });
    </script>
</body>
</html>
```

## Summary

Jellyfin's plugin system provides:

- **Flexible Architecture:** Assembly-based plugins with isolated loading
- **Rich Extension Points:** Metadata providers, authentication, subtitles, Live TV, and more
- **Configuration Management:** XML-based per-plugin configuration with web UI
- **Repository System:** Centralized plugin catalog with versioning and updates
- **Developer-Friendly:** Clear interfaces and base classes for plugin development
- **Hot-Reload Support:** Install plugins without server restart (where supported)
- **Built-in Plugins:** Comprehensive metadata providers (TMDb, MusicBrainz, AudioDB, OMDB)

The plugin system is production-ready, extensible, and enables the Jellyfin community to add features without modifying core code.
