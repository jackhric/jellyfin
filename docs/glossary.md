# Jellyfin Terminology Glossary

## Table of Contents
- [Core Concepts](#core-concepts)
- [Architecture Terms](#architecture-terms)
- [Media Terms](#media-terms)
- [Streaming Terms](#streaming-terms)
- [Authentication & Authorization](#authentication--authorization)
- [Development Terms](#development-terms)
- [Database Terms](#database-terms)
- [Plugin Terms](#plugin-terms)

## Core Concepts

### Jellyfin
Free and open-source media server software descended from Emby 3.5.2, completely rewritten in .NET for cross-platform support.

### Media Server
Software that organizes, manages, and streams media content (videos, music, photos) to client devices.

### Library
A virtual folder containing media of a specific type (Movies, TV Shows, Music, Photos). Each library can have multiple physical paths mapped to it.

### Virtual Folder
A logical collection of one or more physical filesystem paths, presented as a single library to users.

### Base Item
The fundamental entity type in Jellyfin representing any item that can appear in the library (Movie, Episode, Audio, Photo, etc.). All media items inherit from `BaseItem`.

### Item Type
The specific type of media item (Movie, Series, Season, Episode, Audio, MusicAlbum, MusicArtist, Photo, etc.).

### Media Source
A physical file or stream that provides media content. A single item may have multiple media sources (e.g., different quality versions).

### Session
An active connection between a client and the server, tracking the user, device, playback state, and capabilities.

### Play Session
A specific playback instance with a unique session ID, used to track transcoding jobs and playback progress.

## Architecture Terms

### Layered Monolith
An architectural pattern where the application is divided into layers (presentation, business logic, implementation, data) but deployed as a single unit.

### Dependency Injection (DI)
A design pattern where dependencies are provided to a class rather than created within it, managed by the IoC container.

### Repository Pattern
A design pattern that abstracts data access logic, providing a collection-like interface for accessing domain entities.

### Provider Pattern
A design pattern allowing pluggable implementations (e.g., metadata providers, authentication providers) to be swapped or extended.

### ApplicationHost
The main application host class that initializes all services, manages the application lifecycle, and coordinates startup/shutdown.

### Service Manager
A component that manages a collection of related services (e.g., SessionManager manages all active sessions).

### Event Manager
A pub/sub system for application events, allowing decoupled communication between components.

## Media Terms

### Metadata
Information about media content (title, description, release date, cast, genres, ratings, etc.) obtained from local files or remote providers.

### Provider
A component that supplies metadata or images from a specific source (TMDB, MusicBrainz, AudioDB, local NFO files).

### NFO File
An XML file containing metadata for a media item, following Kodi's NFO format specification.

### Resolver
A component that examines a filesystem path and determines what type of media item it represents (Movie, Episode, Audio, etc.).

### Naming Convention
Rules for how media files should be named to enable proper identification and metadata matching (e.g., "Movie Name (2020).mkv").

### Library Scan
The process of examining filesystem paths to discover new or changed media files and update the library.

### Metadata Refresh
The process of fetching updated metadata and images for library items from configured providers.

### Parental Rating
A content rating (G, PG, PG-13, R, etc.) used to restrict access based on user age or permissions.

### Provider ID
An identifier linking a library item to an external metadata database (e.g., TMDb ID, IMDb ID, MusicBrainz ID).

### Image Type
A category of image for a media item (Primary/Poster, Backdrop, Logo, Thumbnail, Banner, Art, Disc, etc.).

## Streaming Terms

### Direct Play
Streaming the original media file directly to the client with no server-side processing. Requires full client compatibility.

### Direct Stream
Remuxing (rewrapping) media into a different container format without re-encoding the video/audio streams.

### Transcoding
Converting media from one format to another, typically involving re-encoding video and/or audio to ensure client compatibility.

### Remuxing
Changing the container format of media (e.g., MKV to MP4) while copying the video/audio streams without re-encoding.

### Container
The file format that holds video, audio, and subtitle streams (MP4, MKV, AVI, etc.).

### Codec
A compression algorithm for video or audio (H264, HEVC, AAC, MP3, etc.).

### Bitrate
The amount of data processed per unit of time, typically measured in kilobits per second (Kbps) or megabits per second (Mbps).

### HLS (HTTP Live Streaming)
An adaptive bitrate streaming protocol that delivers media in small segments with a playlist manifest.

### Master Playlist
An M3U8 file listing available quality variants (resolutions/bitrates) for adaptive streaming.

### Variant Playlist
An M3U8 file listing the individual segments for a specific quality level.

### Segment
A small chunk of media (typically 2-10 seconds) in HLS streaming, usually a .ts (transport stream) file.

### Device Profile
A configuration describing a client device's capabilities (supported codecs, containers, resolutions, bitrates).

### Transcoding Profile
Settings defining how media should be transcoded for a specific device or scenario.

### FFmpeg
An open-source multimedia framework used by Jellyfin for transcoding, format conversion, and media analysis.

### Hardware Acceleration
Using dedicated hardware (GPU) to accelerate video encoding/decoding (NVENC, QSV, VA-API, VideoToolbox).

### Kill Timer
A timeout that automatically stops a transcode session if the client stops requesting segments.

## Authentication & Authorization

### Token
A unique identifier (GUID) used for authenticating requests, stored in the database and tied to a specific user and device.

### Device Token
An authentication token associated with a specific device and user, created during login.

### API Key
A special token for server-to-server authentication, providing full administrator access without being tied to a user.

### Authentication Provider
A pluggable component that validates user credentials (default, LDAP, plugin-based).

### Session Manager
A service that tracks active user sessions, including device information, playback state, and connection details.

### Permission
A specific capability granted to a user (e.g., EnableRemoteAccess, EnableContentDownloading, IsAdministrator).

### Policy
A named set of authorization requirements (e.g., RequiresElevation, Download, LiveTvAccess).

### Parental Control
Restrictions on user access based on content ratings, time-based schedules, and blocked tags/folders.

### Access Schedule
A time-based restriction defining when a user can access the server (specific days and hours).

### Claims Principal
An ASP.NET Core security object representing the authenticated user with their claims (username, role, permissions).

### Authorization Handler
A component that evaluates whether a user meets the requirements of a specific policy.

## Development Terms

### .NET 9.0
The target framework for Jellyfin, providing cross-platform runtime and modern C# language features.

### ASP.NET Core
The web framework used for Jellyfin's REST API, WebSocket support, and middleware pipeline.

### Entity Framework Core (EF Core)
The Object-Relational Mapper (ORM) used to interact with the SQLite database.

### MSBuild
The build system for .NET projects, integrated into the .NET SDK.

### Solution (.sln)
A Visual Studio solution file containing multiple related projects.

### Project (.csproj)
A .NET project file defining build configuration, dependencies, and output settings.

### NuGet Package
A .NET library package distributed via NuGet, the .NET package manager.

### Central Package Management
A feature where package versions are defined centrally in Directory.Packages.props rather than in individual project files.

### StyleCop
A code analysis tool that enforces C# style and consistency rules.

### Roslyn Analyzer
A code analysis tool built on the Roslyn compiler platform, checking for code quality issues.

### xUnit
A testing framework for .NET, used for Jellyfin's unit and integration tests.

### Moq
A mocking library for creating test doubles in unit tests.

### Dependency Injection Container
A service locator that manages object creation and lifetime (singleton, scoped, transient).

### Controller
An ASP.NET Core MVC class that handles HTTP requests and returns responses.

### Middleware
A component in the ASP.NET Core pipeline that processes HTTP requests and responses.

### OpenAPI/Swagger
A specification and tooling for documenting REST APIs, providing interactive API documentation.

## Database Terms

### SQLite
A lightweight, file-based relational database used by Jellyfin for data persistence.

### JellyfinDbContext
The Entity Framework Core database context representing the Jellyfin database.

### Migration
A versioned database schema change, applied automatically on startup to keep the database up to date.

### Entity
A class representing a database table, mapped by Entity Framework Core.

### DbSet
A collection property in the DbContext representing a database table.

### Repository
A class that encapsulates data access logic for a specific entity type.

### Connection Pooling
Reusing database connections to improve performance and reduce overhead.

### WAL Mode (Write-Ahead Logging)
A SQLite journaling mode that allows concurrent readers while writing, improving performance.

### VACUUM
A SQLite command that reclaims unused space and defragments the database file.

### ANALYZE
A SQLite command that updates table statistics to improve query planner performance.

### Optimistic Concurrency
A concurrency control strategy where conflicts are detected when saving changes (using row versions).

### DbContext Factory
A factory pattern for creating database context instances, typically used with connection pooling.

## Plugin Terms

### Plugin
A .NET assembly that extends Jellyfin's functionality without modifying core code.

### Plugin Assembly
A compiled .NET DLL containing plugin code.

### AssemblyLoadContext
An isolated context for loading plugin assemblies, preventing dependency conflicts between plugins.

### Plugin Manifest (meta.json)
A JSON file describing a plugin's metadata (name, version, GUID, target ABI).

### Target ABI
The Application Binary Interface version a plugin is built against, indicating minimum Jellyfin version compatibility.

### Extension Point
An interface or base class that plugins can implement to add functionality (IMetadataProvider, IAuthenticationProvider, etc.).

### Plugin Repository
A centralized catalog of available plugins with version information and download URLs.

### Plugin Configuration
Settings specific to a plugin, stored as XML in the plugin's data folder.

### Plugin Web UI
An embedded HTML page providing a configuration interface for a plugin in the Jellyfin dashboard.

### BasePlugin
An abstract base class for plugins, providing common functionality like configuration management.

### IPluginServiceRegistrator
An interface allowing plugins to register services in the dependency injection container.

### Hot-Reload
The ability to install or update plugins without restarting the server (limited support).

## Streaming & Encoding Terms

### Stream Builder
A component that analyzes device capabilities and media properties to determine the optimal streaming method.

### PlaybackInfo
Information about available playback options, including media sources, stream URLs, and transcoding parameters.

### Media Info
Technical details about a media file (codecs, resolution, bitrate, duration, streams) obtained via FFprobe.

### Subtitle Delivery Method
How subtitles are provided to the client (External file, Embedded in container, Burned into video, HLS playlist).

### Tone Mapping
Converting HDR (High Dynamic Range) video to SDR (Standard Dynamic Range) during transcoding.

### Keyframe
An I-frame in video encoding, a complete frame that doesn't depend on other frames, used for seeking.

### Segment Container
The format of HLS segments, either MPEG-TS (.ts) or fragmented MP4 (.m4s).

### Adaptive Bitrate Streaming
A technique where the client automatically switches between quality levels based on network conditions.

### Bandwidth Probing
The process where a client tests available bandwidth to select the appropriate quality level.

## System Terms

### Kestrel
The web server built into ASP.NET Core, used by Jellyfin to serve HTTP/HTTPS requests.

### Serilog
The structured logging framework used by Jellyfin.

### Task Manager
A component that schedules and executes background tasks (library scans, metadata refreshes, cleanup).

### Scheduled Task
A background job that runs on a schedule (interval, daily, weekly, on startup).

### Task Trigger
A rule defining when a scheduled task should execute (time-based, interval-based, event-based).

### Activity Log
An audit trail of user and system events, stored in the database.

### Library Monitor
A component that watches filesystem paths for changes and triggers incremental library updates.

### Configuration Manager
A service that loads, saves, and manages XML configuration files.

### Network Manager
A service handling network detection, UPnP/DLNA, and access control.

### WebSocket
A bidirectional communication protocol used for real-time updates between server and clients.

### Base URL
An optional path prefix for hosting Jellyfin at a subdirectory (e.g., /jellyfin).

## Client Terms

### Client
An application that connects to Jellyfin to browse and play media (web app, mobile app, TV app, etc.).

### Device
A specific instance of a client, identified by a unique DeviceId.

### Client Capabilities
The codecs, containers, and features supported by a client, reported during session creation.

### Remote Control
The ability to send playback commands to a client from another client or the server.

### SyncPlay
A feature allowing multiple users to watch the same content in sync, with coordinated playback.

### Now Playing
The currently playing item in a session, tracked by the session manager.

### Playback State
The current state of playback (playing, paused, stopped) and position within the media.

### User Data
Per-user information about media items (watched status, play count, position, favorite status, rating).

### Display Preferences
User preferences for how library views are displayed (sort order, view type, filters).

## Metadata Terms

### TMDB (The Movie Database)
A community-driven movie and TV show database used as a primary metadata source.

### MusicBrainz
An open music encyclopedia for music metadata (artists, albums, recordings).

### AudioDB
A community-driven database for music artist and album images.

### OMDB (Open Movie Database)
An alternative movie metadata source with IMDb integration.

### IMDb (Internet Movie Database)
A comprehensive database of movie, TV, and celebrity information.

### External ID
An identifier from an external database (e.g., IMDb ID: tt1234567, TMDB ID: 12345).

### Metadata Provider Priority
The order in which metadata providers are consulted, with local providers taking precedence.

### Forced Metadata Refresh
A metadata refresh that ignores cached results and re-fetches from providers.

## Performance Terms

### Item Cache
An in-memory cache (FastConcurrentLru) of recently accessed library items for fast lookups.

### Memory Cache
A general-purpose in-memory cache for temporary data (metadata, images, configuration).

### Async/Await
A programming pattern for non-blocking asynchronous operations, used throughout Jellyfin.

### ConfigureAwait(false)
A method to avoid capturing synchronization context in async methods, improving performance in library code.

### Lazy Loading
Deferring the loading of data until it's actually needed, reducing upfront overhead.

### Query Optimization
Techniques to improve database query performance (indexes, AsNoTracking, projection, eager loading).

## Abbreviations

- **ABI** - Application Binary Interface
- **API** - Application Programming Interface
- **ASP** - Active Server Pages
- **CORS** - Cross-Origin Resource Sharing
- **CRUD** - Create, Read, Update, Delete
- **CSS** - Cascading Style Sheets
- **DI** - Dependency Injection
- **DLNA** - Digital Living Network Alliance
- **DTO** - Data Transfer Object
- **DVR** - Digital Video Recorder
- **EF** - Entity Framework
- **EPG** - Electronic Program Guide
- **FFmpeg** - Fast Forward MPEG
- **GUID** - Globally Unique Identifier
- **HDR** - High Dynamic Range
- **HLS** - HTTP Live Streaming
- **HTTP** - Hypertext Transfer Protocol
- **HTTPS** - HTTP Secure
- **JWT** - JSON Web Token
- **LDAP** - Lightweight Directory Access Protocol
- **MVC** - Model-View-Controller
- **NFO** - iNFOrmation file
- **ORM** - Object-Relational Mapping
- **REST** - Representational State Transfer
- **SDK** - Software Development Kit
- **SDR** - Standard Dynamic Range
- **SQL** - Structured Query Language
- **SQLite** - SQL Lite (embedded database)
- **SSL** - Secure Sockets Layer
- **SSO** - Single Sign-On
- **TMDB** - The Movie Database
- **UPnP** - Universal Plug and Play
- **URL** - Uniform Resource Locator
- **UUID** - Universally Unique Identifier
- **WAL** - Write-Ahead Logging
- **XML** - Extensible Markup Language

## Summary

This glossary provides definitions for the key terms and concepts used throughout the Jellyfin codebase and documentation. Understanding these terms is essential for:

- **Developers:** Contributing to the codebase
- **Plugin Authors:** Creating plugins and extensions
- **Administrators:** Configuring and managing Jellyfin servers
- **Advanced Users:** Understanding how Jellyfin works internally

For more detailed information on any topic, refer to the corresponding documentation files:
- [Overview](overview.md)
- [Architecture](architecture.md)
- [API](api.md)
- [Authentication](auth.md)
- [Streaming](streaming.md)
- [Services](services.md)
- [Database](database.md)
- [Plugins](plugins.md)
- [Build & Setup](build_and_setup.md)
