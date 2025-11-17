# Jellyfin Internal Services and Modules

## Table of Contents
- [Overview](#overview)
- [LibraryManager](#librarymanager)
- [ProviderManager](#providermanager)
- [SessionManager](#sessionmanager)
- [TaskManager](#taskmanager)
- [NetworkManager](#networkmanager)
- [ActivityManager](#activitymanager)
- [Configuration Management](#configuration-management)
- [Logging System](#logging-system)

## Overview

Jellyfin's internal services provide the core functionality of the media server. These services are registered in the dependency injection container and orchestrate all major operations.

### Core Services Location
- **Interfaces:** `/MediaBrowser.Controller/`
- **Implementations:** `/Emby.Server.Implementations/`
- **Additional:** `/Jellyfin.Server.Implementations/`

### Service Registration

Services are registered in `ApplicationHost.RegisterServices()`:

```csharp
// Core managers
services.AddSingleton<ILibraryManager, LibraryManager>();
services.AddSingleton<IProviderManager, ProviderManager>();
services.AddSingleton<ISessionManager, SessionManager>();
services.AddSingleton<IUserManager, UserManager>();
services.AddSingleton<ITaskManager, TaskManager>();
services.AddSingleton<INetworkManager, NetworkManager>();
services.AddSingleton<IActivityManager, ActivityManager>();

// Encoding and media
services.AddSingleton<IMediaEncoder, MediaEncoder>();
services.AddSingleton<IMediaSourceManager, MediaSourceManager>();
services.AddSingleton<ISubtitleManager, SubtitleManager>();

// Configuration and logging
services.AddSingleton<IConfigurationManager, ServerConfigurationManager>();
services.AddSingleton<ILoggerFactory, SerilogLoggerFactory>();
```

## LibraryManager

### Overview

**Interface:** `ILibraryManager` (`/MediaBrowser.Controller/Library/ILibraryManager.cs`)
**Implementation:** `LibraryManager` (`/Emby.Server.Implementations/Library/LibraryManager.cs`)
**Size:** ~3,000 lines

**Purpose:** Central orchestrator for all media library operations including scanning, organization, metadata management, and file monitoring.

### Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     LibraryManager                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Virtual Folders (Library Sections)                         │
│    ├─ Movies                                                 │
│    ├─ TV Shows                                               │
│    ├─ Music                                                  │
│    └─ Photos                                                 │
│                                                              │
│  LibraryMonitor (File System Watcher)                       │
│    ├─ Detect new files                                      │
│    ├─ Detect file changes                                   │
│    ├─ Detect deletions                                      │
│    └─ Trigger incremental scans                             │
│                                                              │
│  Resolvers (Type Detection)                                 │
│    ├─ MovieResolver                                         │
│    ├─ SeriesResolver / EpisodeResolver                      │
│    ├─ AudioResolver / MusicAlbumResolver                    │
│    ├─ PhotoResolver                                         │
│    └─ ... more resolvers                                    │
│                                                              │
│  Item Cache (FastConcurrentLru)                             │
│    └─ 10,000 items (configurable)                           │
│                                                              │
│  Provider Integration                                       │
│    └─ Coordinates with ProviderManager                      │
│                                                              │
│  Event Notifications                                        │
│    ├─ LibraryChanged                                        │
│    ├─ ItemAdded                                             │
│    ├─ ItemUpdated                                           │
│    └─ ItemRemoved                                           │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Key Responsibilities

**Library Organization:**
- Manage virtual folders (library sections)
- Map physical paths to library items
- Maintain library hierarchy
- Support multiple content types per library

**Item Resolution:**
- Scan file system for media files
- Resolve files to typed items (Movie, Episode, Audio, Photo)
- Parse file names using naming conventions
- Build item hierarchy (Series → Season → Episode)

**File Monitoring:**
- Real-time file system watching
- Automatic library updates on file changes
- Debouncing to avoid excessive scans
- Ignore temporary files and system files

**Metadata Coordination:**
- Trigger metadata refresh
- Coordinate with ProviderManager
- Cache metadata results
- Manage metadata refresh queue

### Core Methods

```csharp
// Library scanning
Task ValidateMediaLibrary(IProgress<double> progress, CancellationToken cancellationToken);
Task<BaseItem> ResolvePath(FileSystemMetadata fileInfo, Folder parent);

// Item retrieval
BaseItem GetItemById(Guid id);
BaseItem FindByPath(string path, bool? isFolder);
IEnumerable<BaseItem> GetItemList(InternalItemsQuery query);
QueryResult<BaseItem> GetItems(InternalItemsQuery query);

// Virtual folders
void AddVirtualFolder(string name, CollectionTypeOptions? collectionType, LibraryOptions options);
void RemoveVirtualFolder(string name);
IEnumerable<Folder> GetVirtualFolders();

// Item management
Task CreateItem(BaseItem item, BaseItem parent);
Task UpdateItem(BaseItem item, BaseItem parent, ItemUpdateType updateType);
Task DeleteItem(BaseItem item);

// User data
Task UpdateUserData(User user, BaseItem item, UserItemData data);
```

### Library Scanning Flow

```
1. Trigger Scan
   - User initiates: POST /Library/Refresh
   - Scheduled task: Library Scan Task
   - File monitor: Automatic on file changes
   ↓
2. LibraryManager.ValidateMediaLibrary()
   ↓
3. For Each Virtual Folder:
   ├─ Scan file system recursively
   ├─ Detect new/changed/deleted files
   └─ Build file list
   ↓
4. For Each File:
   ├─ Determine parent folder
   ├─ Call ResolvePath(file, parent)
   └─ Resolver chain determines item type
   ↓
5. Item Resolution:
   ├─ MovieResolver → Movie
   ├─ EpisodeResolver → Episode
   ├─ AudioResolver → Audio
   └─ ... more resolvers
   ↓
6. Create or Update Item:
   ├─ Check if item exists (by path)
   ├─ Create new if not found
   └─ Update existing if found
   ↓
7. Metadata Refresh:
   ├─ Queue item for metadata refresh
   ├─ ProviderManager handles fetch
   └─ Update item with metadata
   ↓
8. Save to Database
   ↓
9. Notify Clients:
   ├─ WebSocket: LibraryChanged event
   └─ Update session info
```

### LibraryMonitor

**Class:** `LibraryMonitor` (`/Emby.Server.Implementations/IO/LibraryMonitor.cs`)

**Purpose:** Monitor file system for changes and trigger incremental library updates.

**Features:**
- `FileSystemWatcher` integration
- Debouncing (wait for file operations to complete)
- Ignore patterns (temporary files, system files)
- Change batching (multiple changes grouped)

**Ignored Patterns:**
```csharp
private readonly string[] _alwaysIgnoreFiles =
{
    "thumbs.db",
    "Thumbs.db",
    ".DS_Store",
    "desktop.ini",
    ".@__thumb",
    "extrathumbs"
};

private readonly string[] _alwaysIgnoreExtensions =
{
    ".tmp",
    ".bak",
    ".part",
    ".!ut",
    ".bc!",
    ".partial"
};
```

### Item Cache

**Implementation:** `FastConcurrentLru<Guid, BaseItem>`

**Configuration:**
- Default Size: 10,000 items
- Thread-safe concurrent access
- LRU eviction policy

**Benefits:**
- Fast item lookups by ID
- Reduced database queries
- Improved UI responsiveness

**Invalidation:**
- Item updated → cache invalidated
- Item deleted → cache invalidated
- Metadata refreshed → cache invalidated

## ProviderManager

### Overview

**Interface:** `IProviderManager` (`/MediaBrowser.Controller/Providers/IProviderManager.cs`)
**Implementation:** `ProviderManager` (`/MediaBrowser.Providers/Manager/ProviderManager.cs`)
**Size:** ~2,000 lines

**Purpose:** Orchestrate metadata fetching from local and remote providers.

### Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    ProviderManager                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Metadata Providers                                         │
│    ├─ Local Providers (NFO files, images)                   │
│    │    ├─ NfoMetadataProvider                              │
│    │    ├─ LocalImageProvider                               │
│    │    └─ EmbeddedImageProvider                            │
│    │                                                         │
│    └─ Remote Providers (online databases)                   │
│         ├─ TMDB (The Movie Database)                        │
│         ├─ MusicBrainz                                      │
│         ├─ AudioDB                                          │
│         ├─ OMDB                                             │
│         └─ ... plugin providers                             │
│                                                              │
│  Image Providers                                            │
│    ├─ FanArt.tv                                             │
│    ├─ TMDB Images                                           │
│    ├─ Local Image Provider                                  │
│    └─ ... more providers                                    │
│                                                              │
│  Subtitle Providers                                         │
│    └─ Plugin-based (OpenSubtitles, etc.)                    │
│                                                              │
│  Lyric Providers                                            │
│    └─ Plugin-based                                          │
│                                                              │
│  Refresh Queue                                              │
│    └─ Priority-based metadata refresh queue                 │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Provider Types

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
        ItemLookupInfo searchInfo, CancellationToken cancellationToken);

    Task<MetadataResult<TItemType>> GetMetadata(
        ItemLookupInfo info, CancellationToken cancellationToken);
}
```

**IImageProvider:**
```csharp
public interface IImageProvider
{
    string Name { get; }
    IEnumerable<ImageType> GetSupportedImages(BaseItem item);
    Task<IEnumerable<RemoteImageInfo>> GetImages(
        BaseItem item, CancellationToken cancellationToken);
}
```

### Metadata Refresh Flow

```
1. Trigger Refresh
   - Library scan (new item)
   - User request: POST /Items/{id}/Refresh
   - Scheduled task: Metadata refresh
   ↓
2. ProviderManager.RefreshFullItem()
   ↓
3. Determine Applicable Providers:
   ├─ Get all IMetadataProvider<T> for item type
   ├─ Order by priority
   └─ Filter by enabled status
   ↓
4. Execute Local Providers First:
   ├─ NfoMetadataProvider (read .nfo file)
   │   └─ Parse XML metadata
   ├─ LocalImageProvider (folder.jpg, poster.png)
   └─ EmbeddedImageProvider (cover art in media file)
   ↓
5. Execute Remote Providers (if needed):
   ├─ Search for item (by name, year, IMDb ID)
   ├─ Select best match
   └─ Fetch metadata
   ↓
6. Merge Metadata:
   ├─ Combine results from all providers
   ├─ Local metadata takes precedence
   └─ Fill missing fields from remote
   ↓
7. Download Images:
   ├─ Query image providers
   ├─ Download to metadata folder
   └─ Cache image URLs
   ↓
8. Save Item:
   ├─ Update item properties
   ├─ Save to database
   └─ Update cache
   ↓
9. Notify Completion:
   ├─ Fire ItemUpdated event
   └─ WebSocket notification
```

### Built-in Metadata Providers

**TMDB Provider** (`/MediaBrowser.Providers/Plugins/Tmdb/`)
- Movies metadata
- TV shows metadata
- Person information
- Images (posters, backdrops, logos)

**MusicBrainz Provider** (`/MediaBrowser.Providers/Plugins/MusicBrainz/`)
- Artist metadata
- Album metadata
- Release information
- Recording metadata

**AudioDB Provider** (`/MediaBrowser.Providers/Plugins/AudioDb/`)
- Artist images
- Album images
- Artist biography

**OMDB Provider** (`/MediaBrowser.Providers/Plugins/Omdb/`)
- Movie metadata (alternative to TMDB)
- IMDb integration

### Provider Priority

Providers are ordered by priority:
1. **Local providers** (highest priority)
2. **Primary remote provider** (TMDB for movies/TV)
3. **Secondary providers** (OMDB, etc.)
4. **Plugin providers** (lowest priority)

Local metadata always takes precedence over remote.

## SessionManager

### Overview

**Interface:** `ISessionManager` (`/MediaBrowser.Controller/Session/ISessionManager.cs`)
**Implementation:** `SessionManager` (`/Emby.Server.Implementations/Session/SessionManager.cs`)

**Purpose:** Track user sessions, playback state, and client connections.

### Session Tracking

```
┌─────────────────────────────────────────────────────────────┐
│                    SessionManager                           │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Session Storage (In-Memory)                                │
│    ├─ Session 1: User A, Device "Phone", App "Mobile"      │
│    ├─ Session 2: User A, Device "TV", App "AndroidTV"      │
│    ├─ Session 3: User B, Device "Browser", App "Web"       │
│    └─ ...                                                    │
│                                                              │
│  Session Information:                                       │
│    ├─ SessionId (GUID)                                      │
│    ├─ User                                                   │
│    ├─ Device (name, ID)                                     │
│    ├─ Client (app name, version)                            │
│    ├─ Playback State (playing, paused, stopped)            │
│    ├─ Now Playing Item                                      │
│    ├─ Playback Position                                     │
│    ├─ Remote Endpoint (IP address)                          │
│    ├─ Capabilities (supported codecs, controls)             │
│    └─ Last Activity Time                                    │
│                                                              │
│  WebSocket Connections                                      │
│    └─ Map session → WebSocket connection                    │
│                                                              │
│  Remote Control                                             │
│    ├─ Send play commands                                    │
│    ├─ Send pause/stop commands                              │
│    ├─ Send seek commands                                    │
│    └─ Send messages                                         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Key Methods

```csharp
// Session lifecycle
Task<SessionInfo> GetSession(string sessionId);
IEnumerable<SessionInfo> Sessions { get; }
Task<AuthenticationResult> AuthenticateNewSession(AuthenticationRequest request);
void OnSessionEnded(SessionInfo session);

// Playback reporting
Task OnPlaybackStart(PlaybackStartInfo info);
Task OnPlaybackProgress(PlaybackProgressInfo info);
Task OnPlaybackStopped(PlaybackStopInfo info);

// Remote control
Task SendGeneralCommand(string sessionId, GeneralCommand command);
Task SendPlayCommand(string sessionId, PlayRequest command);
Task SendMessageCommand(string sessionId, MessageCommand command);

// Capabilities
Task ReportCapabilities(string sessionId, ClientCapabilities capabilities);
```

### Session Lifecycle

```
1. Client Authentication
   POST /Users/AuthenticateByName
   ↓
2. SessionManager.AuthenticateNewSession()
   ├─ Create new SessionInfo
   ├─ Generate SessionId (GUID)
   ├─ Store session in memory
   └─ Return session info
   ↓
3. Client Activity (playback, navigation)
   ├─ POST /Sessions/Playing (playback start)
   ├─ POST /Sessions/Playing/Progress (progress updates)
   └─ POST /Sessions/Playing/Stopped (playback stop)
   ↓
4. Session Updates
   ├─ Update NowPlayingItem
   ├─ Update PlayState (position, paused)
   ├─ Update LastActivityDate
   └─ Notify other clients (WebSocket)
   ↓
5. Session End
   ├─ User logout: POST /Sessions/Logout
   ├─ Inactivity timeout
   └─ Remove from session list
```

### ClientCapabilities

```csharp
public class ClientCapabilities
{
    // Supported playback methods
    public bool SupportsMediaControl { get; set; }
    public bool SupportsPersistentIdentifier { get; set; }
    public bool SupportsSync { get; set; }

    // Supported codecs
    public string[] PlayableMediaTypes { get; set; }  // "Video", "Audio"
    public string[] SupportedCommands { get; set; }

    // Device profile
    public DeviceProfile DeviceProfile { get; set; }

    // Icon URL
    public string IconUrl { get; set; }
}
```

## TaskManager

### Overview

**Interface:** `ITaskManager` (`/MediaBrowser.Controller/ScheduledTasks/ITaskManager.cs`)
**Implementation:** `TaskManager` (`/Emby.Server.Implementations/ScheduledTasks/TaskManager.cs`)

**Purpose:** Schedule and execute background tasks.

### Task Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      TaskManager                            │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Scheduled Tasks:                                           │
│    ├─ Library Scan Task                                     │
│    ├─ Metadata Refresh Task                                 │
│    ├─ Chapter Image Extraction                              │
│    ├─ People Image Extraction                               │
│    ├─ Clean Transcodes Directory                            │
│    ├─ Clean Activity Log                                    │
│    ├─ Optimize Database                                     │
│    └─ ... plugin tasks                                      │
│                                                              │
│  Task Triggers:                                             │
│    ├─ Interval Trigger (every N hours)                      │
│    ├─ Daily Trigger (specific time)                         │
│    ├─ Weekly Trigger (specific day/time)                    │
│    ├─ Startup Trigger (on server start)                     │
│    └─ System Event Trigger                                  │
│                                                              │
│  Task Execution:                                            │
│    ├─ Queue management                                      │
│    ├─ Concurrent execution control                          │
│    ├─ Progress reporting                                    │
│    └─ Error handling                                        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### IScheduledTask Interface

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

### Built-in Tasks

**Library Tasks:**
- `LibraryScanTask` - Scan all libraries
- `MetadataRefreshTask` - Refresh all metadata
- `ChapterImageExtractionTask` - Extract chapter thumbnails
- `PeopleImageExtractionTask` - Download person images

**Maintenance Tasks:**
- `CleanTranscodesTask` - Delete old transcode files
- `ActivityLogCleanupTask` - Prune old activity log entries
- `OptimizeDatabaseTask` - SQLite VACUUM and ANALYZE

**Media Tasks:**
- `TrickplayTask` - Generate thumbnail previews (trickplay)
- `MediaSegmentTask` - Detect intros/credits

### Task Triggers

```csharp
public class TaskTriggerInfo
{
    // Trigger type
    public TaskTriggerType Type { get; set; }

    // For interval triggers
    public long? IntervalTicks { get; set; }

    // For time-based triggers
    public long? TimeOfDayTicks { get; set; }
    public DayOfWeek? DayOfWeek { get; set; }

    // Maximum runtime
    public long? MaxRuntimeTicks { get; set; }
}
```

**Example Triggers:**
```csharp
// Every 6 hours
new TaskTriggerInfo
{
    Type = TaskTriggerType.IntervalTrigger,
    IntervalTicks = TimeSpan.FromHours(6).Ticks
}

// Daily at 2:00 AM
new TaskTriggerInfo
{
    Type = TaskTriggerType.DailyTrigger,
    TimeOfDayTicks = TimeSpan.FromHours(2).Ticks
}

// Weekly on Sunday at 3:00 AM
new TaskTriggerInfo
{
    Type = TaskTriggerType.WeeklyTrigger,
    DayOfWeek = DayOfWeek.Sunday,
    TimeOfDayTicks = TimeSpan.FromHours(3).Ticks
}
```

## NetworkManager

### Overview

**Interface:** `INetworkManager` (`/MediaBrowser.Common/Net/INetworkManager.cs`)
**Implementation:** `NetworkManager` (`/Jellyfin.Networking/Manager/NetworkManager.cs`)

**Purpose:** Network discovery, configuration, and access control.

### Responsibilities

**Network Detection:**
- Enumerate network interfaces
- Detect local IP addresses
- Identify LAN vs WAN connections
- Support IPv4 and IPv6

**UPnP/DLNA:**
- UPnP device discovery
- DLNA media server advertisement
- Port mapping (if enabled)

**Access Control:**
- LAN/WAN distinction
- Trusted network configuration
- IP-based allow/deny lists

### Key Methods

```csharp
// Network information
IEnumerable<IPAddress> GetLocalIpAddresses();
bool IsInLocalNetwork(string address);
bool IsInPrivateAddressSpace(string address);

// UPnP
Task<bool> CreatePortMap(int publicPort, int privatePort, string protocol);
```

### Network Configuration

**File:** `/config/network.xml`

```xml
<NetworkConfiguration>
    <EnableIPV4>true</EnableIPV4>
    <EnableIPV6>false</EnableIPV6>
    <RequireHttps>false</RequireHttps>
    <BaseUrl>/jellyfin</BaseUrl>
    <PublicHttpsPort>8920</PublicHttpsPort>
    <HttpServerPortNumber>8096</HttpServerPortNumber>
    <HttpsPortNumber>8920</HttpsPortNumber>
    <EnableUPnP>false</EnableUPnP>
    <KnownProxies>
        <string>192.168.1.1</string>
    </KnownProxies>
    <LocalNetworkAddresses>
        <string>192.168.0.0/16</string>
        <string>10.0.0.0/8</string>
    </LocalNetworkAddresses>
</NetworkConfiguration>
```

## ActivityManager

### Overview

**Interface:** `IActivityManager` (`/MediaBrowser.Controller/Activity/IActivityManager.cs`)
**Implementation:** `ActivityManager` (`/Jellyfin.Server.Implementations/Activity/ActivityManager.cs`)

**Purpose:** Audit logging for user and system activities.

### Activity Logging

```
┌─────────────────────────────────────────────────────────────┐
│                    ActivityManager                          │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  Activity Log Database Table                                │
│    ├─ User actions (login, logout, playback)                │
│    ├─ Library changes (item added, updated, deleted)        │
│    ├─ System events (server start, plugin install)          │
│    └─ Administrative actions (user created, settings)       │
│                                                              │
│  Activity Entry:                                            │
│    ├─ Id                                                     │
│    ├─ Name (e.g., "User Login")                             │
│    ├─ Type (UserActivity, SystemActivity)                   │
│    ├─ UserId                                                 │
│    ├─ Date                                                   │
│    ├─ Severity (Info, Warning, Error)                       │
│    └─ ShortOverview, Overview                               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Logged Activities

**User Activities:**
- User authentication (login/logout)
- Playback start/stop
- Item rating/favoriting
- User creation/deletion
- Password changes

**System Activities:**
- Server startup/shutdown
- Plugin installation/uninstallation
- Library scans
- Metadata refreshes
- Scheduled task execution

**Administrative Activities:**
- Configuration changes
- User management
- API key creation/revocation
- Device authorization/revocation

### Activity Querying

```csharp
// Get recent activity
QueryResult<ActivityLog> GetActivityLogs(ActivityLogQuery query);

// Create activity entry
Task CreateAsync(ActivityLog entry);
```

**ActivityLogController** provides API access:
```
GET /System/ActivityLog/Entries
```

## Configuration Management

### ServerConfigurationManager

**Class:** `ServerConfigurationManager` (`/Emby.Server.Implementations/Configuration/ServerConfigurationManager.cs`)

**Purpose:** Manage XML-based server configuration.

### Configuration Files

**Main Configuration:** `/config/system.xml`

```xml
<ServerConfiguration>
    <IsStartupWizardCompleted>true</IsStartupWizardCompleted>
    <ServerName>My Jellyfin Server</ServerName>
    <UICulture>en-US</UICulture>
    <MetadataCountryCode>US</MetadataCountryCode>
    <PreferredMetadataLanguage>en</PreferredMetadataLanguage>
    <EnableMetrics>false</EnableMetrics>
    <EnableAutomaticRestart>true</EnableAutomaticRestart>
    <LibraryMonitorDelay>60</LibraryMonitorDelay>
    <CachePath>/cache</CachePath>
    <MetadataPath>/data/metadata</MetadataPath>
</ServerConfiguration>
```

**Encoding Configuration:** `/config/encoding.xml`

```xml
<EncodingOptions>
    <TranscodingTempPath>/data/transcodes</TranscodingTempPath>
    <EncoderAppPath>/usr/bin/ffmpeg</EncoderAppPath>
    <HardwareAccelerationType>nvenc</HardwareAccelerationType>
    <EnableHardwareEncoding>true</EnableHardwareEncoding>
    <EnableTonemapping>true</EnableTonemapping>
    <EnableDecodingColorDepth10Hevc>true</EnableDecodingColorDepth10Hevc>
    <EnableDecodingColorDepth10Vp9>true</EnableDecodingColorDepth10Vp9>
    <VaapiDevice>/dev/dri/renderD128</VaapiDevice>
    <EnableEnhancedNvdecDecoder>true</EnableEnhancedNvdecDecoder>
</EncodingOptions>
```

**Network Configuration:** `/config/network.xml` (see NetworkManager above)

### Configuration API

**ConfigurationController:**
```csharp
// Get configuration
[HttpGet("System/Configuration")]
public ActionResult<ServerConfiguration> GetConfiguration();

// Update configuration
[HttpPost("System/Configuration")]
public ActionResult UpdateConfiguration([FromBody] ServerConfiguration configuration);

// Get specific configuration
[HttpGet("System/Configuration/{name}")]
public ActionResult GetNamedConfiguration([FromRoute] string name);

// Update specific configuration
[HttpPost("System/Configuration/{name}")]
public ActionResult UpdateNamedConfiguration([FromRoute] string name, [FromBody] object configuration);
```

## Logging System

### Serilog Integration

**Logger:** Serilog with multiple sinks

**Configuration:** `/config/logging.json`

```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.AspNetCore": "Warning",
        "System": "Warning"
      }
    },
    "WriteTo": [
      {
        "Name": "File",
        "Args": {
          "path": "/log/log_.txt",
          "rollingInterval": "Day",
          "retainedFileCountLimit": 3,
          "outputTemplate": "[{Timestamp:yyyy-MM-dd HH:mm:ss.fff zzz}] [{Level:u3}] [{SourceContext}] {Message}{NewLine}{Exception}"
        }
      },
      {
        "Name": "Console",
        "Args": {
          "outputTemplate": "[{Timestamp:HH:mm:ss}] [{Level:u3}] [{SourceContext}] {Message}{NewLine}{Exception}"
        }
      }
    ],
    "Enrich": ["FromLogContext", "WithThreadId"]
  }
}
```

### Log Levels

- **Verbose** - Detailed diagnostic information
- **Debug** - Debug information
- **Information** - General information
- **Warning** - Warning messages
- **Error** - Error messages
- **Fatal** - Critical failures

### Logging in Code

```csharp
public class MyService
{
    private readonly ILogger<MyService> _logger;

    public MyService(ILogger<MyService> logger)
    {
        _logger = logger;
    }

    public void DoWork()
    {
        _logger.LogInformation("Starting work");

        try
        {
            // ... work
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error during work");
        }
    }
}
```

### Log File Access

**SystemController:**
```
GET /System/Logs
GET /System/Logs/Query
```

**Log Rotation:**
- Rolling interval: Daily
- Retained files: 3 days
- Automatic cleanup

## Summary

Jellyfin's internal services provide:

- **LibraryManager:** Comprehensive media library management with real-time file monitoring
- **ProviderManager:** Flexible metadata fetching from local and remote sources
- **SessionManager:** Session tracking and remote control capabilities
- **TaskManager:** Scheduled background task execution
- **NetworkManager:** Network configuration and access control
- **ActivityManager:** Comprehensive audit logging
- **Configuration:** XML-based configuration with API access
- **Logging:** Structured logging with Serilog

These services work together to provide a robust, maintainable media server platform.
