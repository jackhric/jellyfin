# Jellyfin Architecture

## Table of Contents
- [Architectural Overview](#architectural-overview)
- [Project Structure](#project-structure)
- [Layer Architecture](#layer-architecture)
- [Major Components](#major-components)
- [Dependency Graph](#dependency-graph)
- [Subsystems](#subsystems)
- [Design Patterns](#design-patterns)

## Architectural Overview

Jellyfin follows a **layered monolithic architecture** with clear separation of concerns. The codebase is organized into multiple .NET projects that form distinct architectural layers.

### Architectural Style
- **Type:** Layered Monolith with Plugin Extensions
- **Total Projects:** 40+ C# projects
- **Lines of Code:** ~500,000+ lines
- **Target:** .NET 9.0

### Core Architectural Principles

1. **Separation of Concerns:** Clear boundaries between API, business logic, and data access
2. **Dependency Inversion:** Upper layers depend on abstractions, not implementations
3. **Interface Segregation:** Business logic defined as interfaces in Controller layer
4. **Pluggability:** Extension points via plugins
5. **Testability:** Extensive test coverage with dependency injection

## Project Structure

### Layered Organization

```
┌─────────────────────────────────────────────────────────────────┐
│                    PRESENTATION LAYER                           │
├─────────────────────────────────────────────────────────────────┤
│  Jellyfin.Server          - Application host & entry point      │
│  Jellyfin.Api             - REST API controllers                │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                    BUSINESS LOGIC LAYER                         │
├─────────────────────────────────────────────────────────────────┤
│  MediaBrowser.Controller  - Interfaces & contracts              │
│  MediaBrowser.Model       - DTOs and data models                │
│  MediaBrowser.Common      - Common utilities & abstractions     │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                   IMPLEMENTATION LAYER                          │
├─────────────────────────────────────────────────────────────────┤
│  Emby.Server.Implementations       - Core implementations       │
│  Jellyfin.Server.Implementations   - Additional implementations │
│  MediaBrowser.Providers            - Metadata providers         │
│  MediaBrowser.MediaEncoding        - FFmpeg integration         │
│  MediaBrowser.LocalMetadata        - Local metadata reading     │
│  Emby.Naming                       - File naming conventions    │
│  Emby.Photos                       - Photo processing           │
│  Jellyfin.Drawing.Skia             - Image processing           │
│  Jellyfin.MediaEncoding.Hls        - HLS streaming              │
│  Jellyfin.LiveTv                   - Live TV functionality      │
│  Jellyfin.Networking               - Network management         │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                      DATA LAYER                                 │
├─────────────────────────────────────────────────────────────────┤
│  Jellyfin.Data                      - Entity models             │
│  Jellyfin.Database.Implementations  - Repositories              │
│  Jellyfin.Database.Providers.Sqlite - SQLite provider           │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                   EXTERNAL DEPENDENCIES                         │
├─────────────────────────────────────────────────────────────────┤
│  SQLite Database  |  FFmpeg  |  SkiaSharp  |  File System      │
└─────────────────────────────────────────────────────────────────┘
```

### Project Breakdown

#### Core Projects

**Jellyfin.Server** (Entry Point)
- `Program.cs` - Application main entry point
- `Startup.cs` - ASP.NET Core middleware configuration
- `CoreAppHost.cs` - Application host implementation
- Command-line argument parsing
- Web server configuration
- Initial setup wizard

**Jellyfin.Api** (REST API)
- 60+ controller classes
- WebSocket middleware
- Authentication handlers
- Model binders (comma/pipe-delimited)
- Output formatters (JSON, XML, CSS)
- ~21,000 lines of API code

**MediaBrowser.Controller** (Business Logic Interfaces)
- Defines all major service interfaces
- ~50+ interface definitions:
  - `ILibraryManager` - Media library operations
  - `IUserManager` - User management
  - `ISessionManager` - Session tracking
  - `IMediaEncoder` - FFmpeg operations
  - `IProviderManager` - Metadata operations
  - `IAuthenticationService` - Authentication
  - etc.

**MediaBrowser.Model** (Data Models)
- DTOs for API responses
- Enums and constants
- Client-shareable models
- No business logic

#### Implementation Projects

**Emby.Server.Implementations** (Core Implementations)
- `ApplicationHost.cs` - Main host (~2,200 lines)
- `Library/LibraryManager.cs` - Library management (~3,000 lines)
- `Session/SessionManager.cs` - Session management
- `HttpServer/` - HTTP handling
- `Plugins/PluginManager.cs` - Plugin system
- `ScheduledTasks/` - Background task system
- `Localization/` - Multi-language support

**Jellyfin.Server.Implementations**
- Activity logging
- Device management
- Security implementations
- Full system backup
- Media segments (intro/credits detection)
- Trickplay (thumbnail preview generation)

**MediaBrowser.Providers**
- TMDB metadata provider (movies, TV shows)
- MusicBrainz (music metadata)
- AudioDB (music metadata)
- OMDB (movie metadata)
- Local metadata readers (NFO files)
- Image providers
- ~20,000 lines for metadata handling

**MediaBrowser.MediaEncoding**
- `EncodingHelper.cs` - FFmpeg command building
- `TranscodeManager.cs` - Transcoding job management
- Subtitle extraction and conversion
- Keyframe extraction
- ~15,000 lines of encoding logic

#### Database Projects

**Jellyfin.Database.Implementations**
- `JellyfinDbContext.cs` - EF Core context
- Entity configurations (27 tables)
- Model configurations
- Concurrency handling

**Jellyfin.Database.Providers.Sqlite**
- SQLite-specific provider
- 74 EF Core migrations
- Database optimization routines
- Connection management

## Layer Architecture

### Presentation Layer

**Responsibilities:**
- HTTP request handling
- Request validation
- Response formatting
- WebSocket connections
- Authentication & authorization

**Key Components:**
- ASP.NET Core MVC controllers
- Custom middleware (exception, logging, authentication)
- Model binding
- Content negotiation

**Dependencies:**
- Depends on Business Logic Layer (Controller interfaces)
- Uses Implementation Layer via DI

### Business Logic Layer

**Responsibilities:**
- Define contracts and interfaces
- Business rules and validation
- Domain models
- Service abstractions

**Key Components:**
- Interface definitions (ILibraryManager, IUserManager, etc.)
- DTO models
- Enums and constants
- Provider interfaces

**Dependencies:**
- No dependencies on upper layers
- Only references MediaBrowser.Model and MediaBrowser.Common

### Implementation Layer

**Responsibilities:**
- Concrete implementations of business interfaces
- Third-party integrations (FFmpeg, TMDB, etc.)
- File system operations
- Image processing
- Network management

**Key Components:**
- LibraryManager implementation
- SessionManager implementation
- Metadata providers
- FFmpeg wrapper
- Plugin system

**Dependencies:**
- Implements interfaces from Business Logic Layer
- References Data Layer
- External libraries (FFmpeg, SkiaSharp, TMDbLib)

### Data Layer

**Responsibilities:**
- Database operations
- Entity models
- Migrations
- Repository pattern implementation

**Key Components:**
- EF Core DbContext
- Entity configurations
- Repositories
- Database providers

**Dependencies:**
- EF Core libraries
- SQLite provider
- No knowledge of upper layers

## Major Components

### 1. Application Host

**Class:** `ApplicationHost` (`Emby.Server.Implementations/ApplicationHost.cs`)

**Responsibilities:**
- Application lifecycle management
- Dependency injection container configuration
- Service registration
- Plugin discovery and loading
- Configuration management

**Key Methods:**
```csharp
- Task InitAsync() - Initializes all services
- void RegisterServices(IServiceCollection) - DI registration
- void FindParts() - Discovers plugins and providers
- Task<IEnumerable<IPlugin>> GetInstalledPlugins() - Plugin access
- Task Shutdown() - Graceful shutdown
```

**Initialization Flow:**
1. Load configuration
2. Initialize logging
3. Register core services
4. Discover and load plugins
5. Initialize database
6. Start background services
7. Configure HTTP server

### 2. Library Manager

**Interface:** `ILibraryManager` (`MediaBrowser.Controller/Library/ILibraryManager.cs`)
**Implementation:** `LibraryManager` (`Emby.Server.Implementations/Library/LibraryManager.cs`)

**Responsibilities:**
- Media library organization
- Item resolution (files → media items)
- Library scanning
- Metadata coordination
- Virtual folder management

**Key Features:**
- FastConcurrentLru cache for items (10,000 item default)
- Resolver chain pattern for item type detection
- Event notifications for library changes
- Recursive hierarchy walking
- Provider coordination

### 3. Session Manager

**Interface:** `ISessionManager` (`MediaBrowser.Controller/Session/ISessionManager.cs`)
**Implementation:** `SessionManager` (`Emby.Server.Implementations/Session/SessionManager.cs`)

**Responsibilities:**
- User session tracking
- Playback state management
- Device management
- WebSocket connection management
- Remote control

**Session Lifecycle:**
```
Login → Create Session → Track Activity → Send Messages → Logout → End Session
```

### 4. Provider Manager

**Interface:** `IProviderManager` (`MediaBrowser.Controller/Providers/IProviderManager.cs`)
**Implementation:** `ProviderManager` (`MediaBrowser.Providers/Manager/ProviderManager.cs`)

**Responsibilities:**
- Metadata refresh orchestration
- Provider priority management
- Image downloading
- Metadata caching
- Refresh queue management

**Provider Types:**
- Local metadata providers (NFO, images)
- Remote metadata providers (TMDB, MusicBrainz)
- Image providers
- Subtitle providers
- Lyric providers

### 5. Media Encoder

**Interface:** `IMediaEncoder` (`MediaBrowser.Controller/MediaEncoding/IMediaEncoder.cs`)
**Implementation:** `MediaEncoder` (`MediaBrowser.MediaEncoding/Encoder/MediaEncoder.cs`)

**Responsibilities:**
- FFmpeg process management
- Media file probing (codec, resolution, etc.)
- Thumbnail extraction
- Audio/video encoding
- Hardware acceleration detection

**Key Operations:**
- `GetMediaInfo()` - Extract media properties
- `ExtractVideoImage()` - Thumbnail generation
- `GetHwaccelType()` - Hardware acceleration support
- Version detection and validation

### 6. Transcode Manager

**Class:** `TranscodeManager` (`MediaBrowser.MediaEncoding/Transcoding/TranscodeManager.cs`)

**Responsibilities:**
- Transcoding job lifecycle
- Active transcode tracking
- Progress monitoring
- Kill timer management
- Segment cleanup

**Job States:**
```
Created → Running → Progress Updates → Completed/Stopped → Cleanup
```

## Dependency Graph

### Project Dependencies (Simplified)

```
Jellyfin.Server
  ├─→ Jellyfin.Api
  ├─→ Emby.Server.Implementations
  ├─→ Jellyfin.Server.Implementations
  ├─→ Jellyfin.Drawing.Skia
  ├─→ Jellyfin.LiveTv
  ├─→ Jellyfin.MediaEncoding.Hls
  └─→ Jellyfin.Database.Implementations

Jellyfin.Api
  ├─→ MediaBrowser.Controller
  ├─→ MediaBrowser.Common
  └─→ MediaBrowser.Model

Emby.Server.Implementations
  ├─→ MediaBrowser.Controller
  ├─→ MediaBrowser.Common
  ├─→ MediaBrowser.Model
  ├─→ Jellyfin.Data
  ├─→ MediaBrowser.MediaEncoding
  └─→ MediaBrowser.Providers

MediaBrowser.Controller
  ├─→ MediaBrowser.Model
  └─→ MediaBrowser.Common

Jellyfin.Database.Implementations
  ├─→ Jellyfin.Data
  └─→ EF Core libraries
```

## Subsystems

### Library Subsystem

```
┌─────────────────────────────────────────────────────────────┐
│                    Library Subsystem                        │
├─────────────────────────────────────────────────────────────┤
│  LibraryManager                                             │
│    ├─ LibraryMonitor (file watching)                        │
│    ├─ Resolvers (item type detection)                       │
│    │   ├─ MovieResolver                                     │
│    │   ├─ SeriesResolver / EpisodeResolver                  │
│    │   ├─ AudioResolver / MusicAlbumResolver                │
│    │   └─ PhotoResolver                                     │
│    ├─ ProviderManager (metadata)                            │
│    │   ├─ Local Providers (NFO files)                       │
│    │   ├─ Remote Providers (TMDB, MusicBrainz)             │
│    │   └─ Image Providers                                   │
│    └─ Repository (database persistence)                     │
└─────────────────────────────────────────────────────────────┘
```

### Streaming Subsystem

```
┌─────────────────────────────────────────────────────────────┐
│                   Streaming Subsystem                       │
├─────────────────────────────────────────────────────────────┤
│  MediaInfoController (entry point)                          │
│    ↓                                                         │
│  StreamBuilder (decision logic)                             │
│    ├─ Direct Play (no processing)                           │
│    ├─ Direct Stream (remux only)                            │
│    └─ Transcode (full re-encode)                            │
│       ↓                                                      │
│  DynamicHlsController (HLS streaming)                       │
│    ├─ Master playlist generation                            │
│    ├─ Variant playlist creation                             │
│    └─ Segment delivery                                      │
│       ↓                                                      │
│  TranscodeManager                                            │
│    ├─ FFmpeg process launch                                 │
│    ├─ Progress tracking                                     │
│    ├─ Kill timer management                                 │
│    └─ Segment cleanup                                       │
└─────────────────────────────────────────────────────────────┘
```

### Authentication Subsystem

```
┌─────────────────────────────────────────────────────────────┐
│                Authentication Subsystem                     │
├─────────────────────────────────────────────────────────────┤
│  UserController (/Users/AuthenticateByName)                 │
│    ↓                                                         │
│  SessionManager.AuthenticateNewSession()                    │
│    ↓                                                         │
│  UserManager.AuthenticateUser()                             │
│    ├─ IAuthenticationProvider (pluggable)                   │
│    │   ├─ DefaultAuthenticationProvider (local)             │
│    │   └─ Plugin Providers (LDAP, etc.)                     │
│    ↓                                                         │
│  Token Generation (GUID)                                    │
│    ↓                                                         │
│  Device Table (token storage)                               │
│                                                              │
│  Per-Request Authentication:                                │
│    CustomAuthenticationHandler                              │
│      ├─ Extract token from headers                          │
│      ├─ Validate against database                           │
│      ├─ Create ClaimsPrincipal                              │
│      └─ Attach to HttpContext                               │
└─────────────────────────────────────────────────────────────┘
```

## Design Patterns

### 1. Dependency Injection

**Usage:** Pervasive throughout the codebase

**Registration:** `ApplicationHost.RegisterServices()`

**Lifetimes:**
- **Singleton:** Managers, configuration, caches
- **Scoped:** DbContext, per-request services
- **Transient:** Providers, builders

**Example:**
```csharp
services.AddSingleton<ILibraryManager, LibraryManager>();
services.AddSingleton<ISessionManager, SessionManager>();
services.AddPooledDbContextFactory<JellyfinDbContext>();
```

### 2. Repository Pattern

**Purpose:** Abstract data access from business logic

**Interfaces:** `IItemRepository`, `IUserRepository`, etc.

**Implementation:** Uses EF Core underneath

**Benefits:**
- Testability (mock repositories)
- Encapsulation of complex queries
- Consistent data access patterns

### 3. Provider Pattern

**Purpose:** Pluggable implementations

**Types:**
- `IAuthenticationProvider` - Custom authentication
- `IMetadataProvider<T>` - Metadata sources
- `IImageProvider` - Image sources
- `ISubtitleProvider` - Subtitle sources

**Selection:** Priority-based with fallback

### 4. Factory Pattern

**Usage:** Object creation abstraction

**Examples:**
- `IDbContextFactory<JellyfinDbContext>` - Database contexts
- `IHttpClientFactory` - HTTP clients
- `ILoggerFactory` - Loggers

### 5. Observer Pattern

**Implementation:** Event-driven architecture

**Event Manager:** `IEventManager`

**Consumers:** `IEventConsumer<TEvent>`

**Examples:**
- Library changed events
- User data changed events
- Playback events
- Session events

### 6. Strategy Pattern

**Usage:** Interchangeable algorithms

**Examples:**
- Stream selection (DirectPlay/DirectStream/Transcode)
- Metadata provider selection
- Image provider selection
- Resolution strategy based on device profile

### 7. Decorator Pattern

**Usage:** Extend behavior without modification

**Examples:**
- Caching decorators around providers
- Logging decorators
- Async decorators for file operations

### 8. Chain of Responsibility

**Usage:** Request handling through chain

**Examples:**
- Resolver chain (file → item type)
- Middleware pipeline (ASP.NET Core)
- Authentication provider chain

## Communication Patterns

### Synchronous Communication

**API Calls:**
- REST API (HTTP/HTTPS)
- JSON serialization
- Request/response pattern

**Internal:**
- Direct method calls
- Dependency injection
- Synchronous interfaces

### Asynchronous Communication

**WebSockets:**
- Real-time client updates
- Bidirectional messaging
- Session-based connections

**Events:**
- Publish/subscribe via `IEventManager`
- Event consumers for cross-cutting concerns
- Decoupled components

**Background Processing:**
- Task scheduler
- Queue-based processing
- Async/await pattern

## Scalability Considerations

### Current Limitations

- **Single Server:** No built-in clustering or load balancing
- **SQLite:** Single-write database, limited to one server
- **In-Memory Sessions:** Sessions lost on restart
- **Transcode Limits:** Hardware-dependent concurrent transcodes

### Scalability Strategies

- **Hardware Acceleration:** GPU transcoding support
- **Caching:** Aggressive caching of metadata and images
- **Async I/O:** Non-blocking operations throughout
- **Connection Pooling:** Database connection reuse
- **CDN Integration:** Static file delivery offloading

## Modularity

### Plugin System

Provides modularity through:
- Assembly-based plugin loading
- Isolated AssemblyLoadContext per plugin
- Service registration hooks
- Configuration management

### Separation of Concerns

- Clean layer boundaries
- Interface-based abstractions
- Minimal coupling between modules
- High cohesion within modules

## Extension Points

### For Plugin Developers

- `IPlugin` - Base plugin interface
- `IMetadataProvider<T>` - Custom metadata sources
- `IAuthenticationProvider` - Custom authentication
- `ISubtitleProvider` - Subtitle sources
- `ILiveTvService` - Live TV backends
- `IScheduledTask` - Background tasks

### For Core Developers

- New controllers in Jellyfin.Api
- New resolvers in Emby.Server.Implementations
- New metadata providers in MediaBrowser.Providers
- Database migrations in Jellyfin.Database.Providers.Sqlite

## Performance Optimizations

### Caching Strategy

**Library Items:**
- `FastConcurrentLru<Guid, BaseItem>` - 10,000 items
- Item lookup by ID cached
- Invalidation on metadata changes

**Metadata:**
- `IMemoryCache` for downloaded images
- Provider result caching
- Configuration caching

**Database:**
- Connection pooling
- Query result caching (application level)
- Covering indexes for common queries

### Async/Await

- All I/O operations async
- Database queries async
- HTTP calls async
- File operations async
- `ConfigureAwait(false)` in library code

### Lazy Loading

- Configuration loaded on first access
- Plugins loaded on demand
- DbContext created per operation (factory pattern)
- Metadata loaded on demand

## Summary

Jellyfin's architecture demonstrates:
- **Clean separation** between API, business logic, and data
- **Extensibility** through plugins and providers
- **Modularity** via layered project structure
- **Maintainability** through interface-based design
- **Performance** via caching and async operations
- **Testability** through dependency injection

The architecture balances complexity with pragmatism, providing a solid foundation for a feature-rich media server while remaining approachable for contributors.
