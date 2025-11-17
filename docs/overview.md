# Jellyfin Server - Technical Overview

## Introduction

Jellyfin is a free and open-source media server system that enables users to manage and stream their personal media collections. This documentation provides a comprehensive technical overview of the Jellyfin server architecture for developers who want to understand and contribute to the codebase.

## What is Jellyfin?

Jellyfin is descended from Emby's 3.5.2 release and has been completely ported to .NET to enable full cross-platform support. It serves as an alternative to proprietary systems like Plex and Emby, with no premium licenses, feature restrictions, or hidden agendas.

**Key Characteristics:**
- **Language:** C# targeting .NET 9.0
- **Architecture:** Layered monolith with plugin extensibility
- **Primary Function:** Media server with transcoding, streaming, and metadata management
- **Cross-Platform:** Runs on Windows, Linux, macOS
- **License:** GPL 2.0

## High-Level System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      Client Layer                           │
│  (Web, Mobile, TV Apps, API Consumers)                      │
└─────────────────────────────────────────────────────────────┘
                            ↓ HTTP/HTTPS
┌─────────────────────────────────────────────────────────────┐
│                    API Layer (Jellyfin.Api)                 │
│  • REST Controllers (60+)                                   │
│  • WebSocket Endpoints                                      │
│  • Authentication Middleware                                │
│  • OpenAPI/Swagger Documentation                            │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│         Business Logic (MediaBrowser.Controller)            │
│  • Interfaces & Contracts                                   │
│  • Core Domain Models                                       │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│     Implementation Layer (Emby.Server.Implementations)      │
│  • Library Management    • Session Management               │
│  • Metadata Providers    • Transcoding Manager              │
│  • Authentication        • Task Scheduler                   │
│  • Plugin System         • Activity Logging                 │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│              Data Layer (Jellyfin.Data + EF Core)           │
│  • SQLite Database (jellyfin.db)                            │
│  • Repository Pattern                                       │
│  • Entity Framework Core 9.0                                │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                  External Dependencies                      │
│  • FFmpeg (transcoding)  • TMDB/MusicBrainz (metadata)      │
│  • SkiaSharp (imaging)   • File System (media storage)      │
└─────────────────────────────────────────────────────────────┘
```

## Major Components

### 1. Server Core
- **Entry Point:** `Jellyfin.Server` - ASP.NET Core application host
- **Configuration:** XML-based configuration management
- **Startup:** Application initialization, DI container setup, middleware configuration
- **Hosting:** Kestrel web server (default port 8096)

### 2. API Layer
- **Framework:** ASP.NET Core MVC with attribute routing
- **Controllers:** 60+ REST controllers covering all functionality
- **Authentication:** Custom authentication handler with token-based auth
- **Real-time:** WebSocket support for live updates
- **Documentation:** Auto-generated OpenAPI/Swagger docs

### 3. Media Library System
- **Library Manager:** Central orchestrator for media operations
- **File Monitoring:** Real-time file system watching
- **Resolvers:** Type-specific item resolution (movies, TV shows, music)
- **Metadata:** Multi-provider metadata fetching and caching
- **Scanning:** Scheduled and on-demand library scanning

### 4. Streaming & Transcoding
- **Direct Play:** Stream original file without modification
- **Direct Stream:** Remux container without re-encoding
- **Transcoding:** On-the-fly encoding with FFmpeg
- **HLS/DASH:** Adaptive bitrate streaming support
- **Device Profiles:** Client capability matching

### 5. User Management
- **Authentication:** Pluggable authentication providers
- **Authorization:** Granular permission system (23+ permissions)
- **Sessions:** In-memory session tracking
- **User Data:** Play state, favorites, watch history

### 6. Plugin System
- **Architecture:** Assembly-based plugins with isolated loading contexts
- **Extension Points:** Metadata providers, authentication, subtitles, live TV
- **Repository:** Centralized plugin catalog with versioning
- **Configuration:** Per-plugin XML configuration

### 7. Database
- **Technology:** SQLite with Entity Framework Core 9.0
- **Schema:** 27+ tables covering users, media, metadata, activity
- **Migrations:** Code-first with 74+ migrations
- **Repositories:** Repository pattern for data access

### 8. Background Services
- **Task Scheduler:** Scheduled and triggered background tasks
- **Library Scanning:** Periodic metadata refresh
- **Database Maintenance:** VACUUM, ANALYZE, cleanup tasks
- **Activity Logging:** Audit trail of user and system events

## Directory Structure

```
jellyfin/
├── Jellyfin.Server/              # Application entry point
├── Jellyfin.Api/                 # REST API controllers
├── Jellyfin.Data/                # Entity models and DTOs
├── Jellyfin.Server.Implementations/  # Additional implementations
├── MediaBrowser.Controller/      # Business logic interfaces
├── MediaBrowser.Model/           # Data models and DTOs
├── MediaBrowser.Common/          # Common utilities
├── Emby.Server.Implementations/  # Core implementations
├── MediaBrowser.Providers/       # Metadata provider plugins
├── MediaBrowser.MediaEncoding/   # FFmpeg integration
├── Jellyfin.MediaEncoding.Hls/   # HLS streaming support
├── Jellyfin.Drawing.Skia/        # Image processing
├── Jellyfin.Networking/          # Network utilities
├── Jellyfin.LiveTv/              # Live TV functionality
├── src/                          # Modern modular components
│   ├── Jellyfin.Database/        # Database implementations
│   ├── Jellyfin.Extensions/      # Extension methods
│   └── ...
├── tests/                        # Unit and integration tests
└── deployment/                   # Deployment configurations
```

## Technology Stack

### Core Technologies
- **.NET 9.0** - Runtime platform
- **ASP.NET Core** - Web framework
- **Entity Framework Core 9.0** - ORM
- **Serilog** - Structured logging
- **SQLite** - Embedded database

### Key Dependencies
- **FFmpeg** - Media transcoding and encoding
- **SkiaSharp** - Image manipulation and thumbnail generation
- **TMDbLib** - The Movie Database API client
- **MetaBrainz.MusicBrainz** - MusicBrainz API client
- **Swashbuckle** - OpenAPI/Swagger documentation
- **Prometheus-net** - Metrics collection

### Build & Quality
- **MSBuild** - Build system
- **xUnit** - Unit testing
- **Moq** - Mocking framework
- **StyleCop** - Code style enforcement
- **Roslyn Analyzers** - Code quality analysis

## Key Design Patterns

### 1. Layered Architecture
- **Presentation Layer:** Controllers and API endpoints
- **Business Logic Layer:** Interfaces and domain logic
- **Implementation Layer:** Concrete implementations
- **Data Access Layer:** Repositories and EF Core

### 2. Dependency Injection
- All major services registered in DI container
- Constructor injection throughout
- Scoped, transient, and singleton lifetimes

### 3. Repository Pattern
- Abstracted data access through interfaces
- Concrete implementations using EF Core
- Complex queries encapsulated in repositories

### 4. Provider Pattern
- Pluggable authentication providers
- Extensible metadata providers
- Multiple image providers

### 5. Plugin Architecture
- Assembly-based plugin loading
- Service registration hooks
- Configuration management
- Web UI integration

### 6. Event-Driven Communication
- IEventManager for pub/sub
- Event consumers for cross-cutting concerns
- WebSocket notifications for real-time updates

## Data Flow Examples

### Media Playback Request
```
1. Client → POST /Items/{id}/PlaybackInfo (with device profile)
2. MediaInfoController → MediaInfoHelper
3. MediaSourceManager → Get available media sources
4. StreamBuilder → Analyze device capabilities
5. Determine: Direct Play | Direct Stream | Transcode
6. Return PlaybackInfo with TranscodingUrl (if needed)
7. Client → GET /Videos/{id}/stream.m3u8 (HLS)
8. DynamicHlsController → Start FFmpeg process
9. FFmpeg → Generate HLS segments
10. Client → GET /Videos/{id}/hls/{segmentId}.ts
11. HlsSegmentController → Return video segment
```

### Library Scan
```
1. User triggers scan OR scheduled task
2. LibraryManager.ValidateMediaLibrary()
3. For each library path:
   - FileSystem scan for files/folders
   - LibraryMonitor detects changes
   - Resolvers determine item types
4. ProviderManager → Fetch metadata
   - Local metadata providers (NFO files)
   - Remote metadata providers (TMDB, MusicBrainz)
   - Image providers
5. Save items to database
6. LibraryChangedNotifier → WebSocket update to clients
```

### User Authentication
```
1. Client → POST /Users/AuthenticateByName
2. SessionManager.AuthenticateNewSession()
3. UserManager.AuthenticateUser()
4. AuthenticationProvider.Authenticate() (password validation)
5. Generate device token (GUID)
6. Save token to database
7. Create session in SessionManager
8. Return AuthenticationResult with token
9. Subsequent requests include token in Authorization header
10. CustomAuthenticationHandler validates token per request
```

## Configuration & Storage

### Application Data Paths
- **Configuration:** `/config` (or `%ProgramData%\Jellyfin\Server` on Windows)
  - `system.xml` - Main server configuration
  - `network.xml` - Network settings
  - `encoding.xml` - Transcoding configuration
  - `logging.json` - Logging configuration

- **Data:** `/data`
  - `jellyfin.db` - SQLite database
  - `data/metadata` - Downloaded metadata and images

- **Plugins:** `/config/plugins`
  - Each plugin in its own versioned folder

- **Transcodes:** `/data/transcodes`
  - Temporary transcoding files and HLS segments

- **Logs:** `/log`
  - Rolling log files (3-day retention)

## Performance Characteristics

### Scalability
- **Concurrent Users:** Supports multiple simultaneous users
- **Library Size:** Handles libraries with 100,000+ items
- **Transcoding:** Limited by CPU/GPU hardware
- **Database:** SQLite suitable for single-server deployments

### Optimization Strategies
- **Caching:** FastConcurrentLru for library items, IMemoryCache for metadata
- **Connection Pooling:** DbContext factory pattern
- **Async/Await:** Non-blocking I/O throughout
- **Lazy Loading:** On-demand configuration and metadata loading
- **Indexed Queries:** Comprehensive database indexing

### Resource Usage
- **CPU:** Variable (low idle, high during transcoding)
- **Memory:** ~200-500MB base, additional per transcode session
- **Disk I/O:** High during library scans, moderate streaming
- **Network:** Dependent on concurrent streams

## Security Model

### Authentication
- Token-based (non-JWT, GUID tokens)
- Device-specific tokens stored in database
- API keys for server-to-server authentication
- Pluggable authentication providers

### Authorization
- Role-based (User/Administrator)
- 23+ granular permissions
- Policy-based authorization
- Parental controls with time-based access schedules

### Network Security
- HTTPS support (configurable)
- Local/remote access distinction
- IP-based access control
- Reverse proxy support (X-Forwarded headers)

## Extensibility Points

### For Developers
- **Plugin Development:** Custom metadata providers, authentication, etc.
- **API Extensions:** Custom controllers (not recommended, use plugins)
- **Provider Implementation:** Custom metadata sources
- **Authentication Providers:** External auth systems

### For Administrators
- **Configuration:** Extensive XML configuration
- **Plugins:** Official repository with 20+ plugins
- **Transcoding Profiles:** Device capability customization
- **Network Configuration:** Reverse proxy, SSL, base URL

## Related Documentation

- **[Architecture](architecture.md)** - Detailed component architecture
- **[API](api.md)** - REST API reference and design
- **[Authentication](auth.md)** - Authentication and authorization deep dive
- **[Streaming](streaming.md)** - Media streaming and transcoding pipeline
- **[Services](services.md)** - Internal services and modules
- **[Database](database.md)** - Database schema and implementation
- **[Plugins](plugins.md)** - Plugin system architecture
- **[Build & Setup](build_and_setup.md)** - Building and running from source
- **[Glossary](glossary.md)** - Terminology reference

## Quick Reference

### Key Files
- `/Jellyfin.Server/Program.cs` - Application entry point
- `/Jellyfin.Server/Startup.cs` - ASP.NET Core configuration
- `/Emby.Server.Implementations/ApplicationHost.cs` - Main application host
- `/Jellyfin.Api/Controllers/` - All REST endpoints
- `/src/Jellyfin.Database/` - Database implementations

### Key Interfaces
- `ILibraryManager` - Library operations
- `IUserManager` - User management
- `ISessionManager` - Session tracking
- `IMediaEncoder` - FFmpeg interface
- `IProviderManager` - Metadata operations

### Entry Points for Common Tasks
- **Add API Endpoint:** Create controller in `Jellyfin.Api/Controllers/`
- **Add Metadata Provider:** Implement `IRemoteMetadataProvider<T>` as plugin
- **Modify Database:** Add EF Core migration in `Jellyfin.Database.Providers.Sqlite`
- **Add Background Task:** Implement `IScheduledTask`
- **Extend Authentication:** Implement `IAuthenticationProvider` as plugin

## Version Information

This documentation is based on:
- **Target Framework:** .NET 9.0
- **SDK Version:** 9.0.0
- **Entity Framework Core:** 9.0.10
- **Database Migrations:** 74 migrations (latest schema)

## Contributing

To contribute to Jellyfin development:
1. Read the [Build & Setup](build_and_setup.md) guide
2. Understand the [Architecture](architecture.md)
3. Review component-specific docs for your area of interest
4. Follow the [Contributing Guidelines](https://jellyfin.org/docs/general/contributing/)

## Resources

- **Official Website:** https://jellyfin.org
- **Documentation:** https://jellyfin.org/docs
- **GitHub Repository:** https://github.com/jellyfin/jellyfin
- **Community Chat:** https://matrix.to/#/#jellyfinorg:matrix.org
- **API Documentation:** http://localhost:8096/api-docs/swagger (when running)
