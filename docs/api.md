# Jellyfin API Architecture

## Table of Contents
- [Overview](#overview)
- [API Structure](#api-structure)
- [Routing System](#routing-system)
- [Controllers](#controllers)
- [Request Pipeline](#request-pipeline)
- [Authentication](#authentication)
- [Authorization](#authorization)
- [WebSocket Support](#websocket-support)
- [OpenAPI Documentation](#openapi-documentation)
- [Client Integration](#client-integration)

## Overview

Jellyfin's API is built on **ASP.NET Core MVC** and provides a comprehensive REST API for all client applications. The API layer is completely separate from business logic, following clean architecture principles.

### Key Facts
- **Framework:** ASP.NET Core 9.0
- **Architecture:** RESTful with WebSocket support
- **Controllers:** 60+ controller classes
- **Project Location:** `/Jellyfin.Api/`
- **Lines of Code:** ~21,000+ lines
- **Documentation:** Auto-generated OpenAPI/Swagger

### Design Philosophy
- RESTful resource-based endpoints
- Consistent JSON response format (camelCase/PascalCase support)
- Comprehensive error handling
- Stateless authentication (token-based)
- Real-time updates via WebSockets

## API Structure

### Base Controller

All controllers inherit from `BaseJellyfinApiController`:

```csharp
[ApiController]
[Route("[controller]")]
[Produces(
    MediaTypeNames.Application.Json,
    JsonDefaults.CamelCaseMediaType,
    JsonDefaults.PascalCaseMediaType)]
public class BaseJellyfinApiController : ControllerBase
{
    // Base functionality for all controllers
}
```

**Features:**
- Automatic model validation
- Consistent response formats
- Content negotiation (JSON with multiple casing options)
- Unified error handling via middleware

### Content Negotiation

**Supported Formats:**
- `application/json` - Default (PascalCase)
- `application/json; profile="CamelCase"` - Camel casing
- `application/json; profile="PascalCase"` - Pascal casing
- `application/xml` - XML format (limited endpoints)
- `text/css` - CSS files (branding endpoints)

## Routing System

### Route Configuration

Routes are configured using attribute routing:

```csharp
[Route("Users")]
public class UserController : BaseJellyfinApiController
{
    [HttpGet("{userId}")]
    public ActionResult<UserDto> GetUserById([FromRoute] Guid userId)

    [HttpPost("AuthenticateByName")]
    public async Task<ActionResult<AuthenticationResult>> AuthenticateUserByName(
        [FromBody] AuthenticateUserByName request)
}
```

### Routing Patterns

**Convention-Based:**
- `[Route("[controller]")]` - Uses controller name (e.g., UserController → /Users)
- Supports route templates with parameters

**Common Patterns:**
- `/Users/{userId}` - User-specific resources
- `/Items/{itemId}` - Media item operations
- `/Videos/{itemId}/stream.m3u8` - Streaming endpoints
- `/Sessions/{sessionId}` - Session management

### Base URL Support

Jellyfin supports hosting at a custom base path:

```csharp
// Configure via:
// - Command line: --baseurl /jellyfin
// - Environment: JELLYFIN_BASEURL=/jellyfin
// - Config: system.xml <BaseUrl>/jellyfin</BaseUrl>

app.Map(config.BaseUrl, mainApp => {
    // All middleware and routing configured here
});
```

**Example:**
- Default: `http://localhost:8096/Users/Me`
- With base URL: `http://localhost:8096/jellyfin/Users/Me`

### Legacy Route Support

Middleware provides backwards compatibility:

```csharp
// LegacyEmbyRouteRewriteMiddleware
// Rewrites /emby/* and /mediabrowser/* to standard routes
/emby/Users/Me → /Users/Me
/mediabrowser/Sessions → /Sessions
```

## Controllers

### Major Controllers

**Media & Library (File: Jellyfin.Api/Controllers/)**

**ItemsController** (`ItemsController.cs`)
- Primary query endpoint for all media
- Advanced filtering and sorting
- Resume items, latest items
- Endpoint: `/Items`

**LibraryController** (`LibraryController.cs`)
- Library scanning and refresh
- File organization
- Media deletion
- Physical path queries
- Endpoint: `/Library`

**UserLibraryController** (`UserLibraryController.cs`)
- User-specific library views
- Favorites, ratings, playstates
- Latest media for user
- Endpoint: `/UserLibrary`

**VideosController** (`VideosController.cs`)
- Video-specific operations
- Additional parts (DVD multi-part)
- Endpoint: `/Videos`

**AudioController** (`AudioController.cs`)
- Audio streaming
- Endpoint: `/Audio`

**ImageController** (`ImageController.cs`)
- Image retrieval and manipulation
- Thumbnail generation
- Image by index/type
- Endpoint: `/Items/{itemId}/Images`

**Streaming**

**DynamicHlsController** (`DynamicHlsController.cs` - 2,106 lines)
- HLS adaptive streaming
- Master and variant playlists
- Audio/video HLS streams
- Endpoint: `/Videos/{itemId}/master.m3u8`

**HlsSegmentController** (`HlsSegmentController.cs`)
- HLS segment delivery
- Segment files (.ts, .mp4)
- Endpoint: `/Videos/{itemId}/hls/{playlistId}/{segmentId}`

**UniversalAudioController** (`UniversalAudioController.cs`)
- Universal audio streaming
- Container detection
- Endpoint: `/Audio/{itemId}/universal`

**MediaInfoController** (`MediaInfoController.cs`)
- Playback information
- Stream selection
- Device profile matching
- Endpoint: `/Items/{itemId}/PlaybackInfo`

**User Management**

**UserController** (`UserController.cs` - 659 lines)
- User CRUD operations
- Authentication endpoints
- Password management
- Public user list
- Endpoint: `/Users`

**SessionController** (`SessionController.cs`)
- Active session management
- Remote control
- Session capabilities
- Message sending
- Endpoint: `/Sessions`

**PlaystateController** (`PlaystateController.cs`)
- Watch status tracking
- Progress reporting
- Mark as played/unplayed
- Endpoint: `/UserPlayedItems/{itemId}`, `/UserPlayingItems/{itemId}`

**Live TV**

**LiveTvController** (`LiveTvController.cs` - 1,206 lines)
- EPG data
- Channel management
- Recording scheduling
- Timer management
- Endpoint: `/LiveTv`

**Organization**

**CollectionController** (`CollectionController.cs`)
- Collection/box set management
- Add/remove items from collections
- Endpoint: `/Collections`

**PlaylistsController** (`PlaylistsController.cs` - 567 lines)
- Playlist CRUD
- Add/remove items
- Reorder items
- Endpoint: `/Playlists`

**Aggregated Views**

**ArtistsController**, **MusicGenresController**, **GenresController**, **StudiosController**, **PersonsController**, **YearsController**
- Aggregated views of media
- Counts and filtering

**System & Configuration**

**SystemController** (`SystemController.cs`)
- System information
- Logs
- Server endpoints
- Shutdown/restart
- Endpoint: `/System`

**ConfigurationController** (`ConfigurationController.cs`)
- Server configuration CRUD
- Named configurations
- Endpoint: `/System/Configuration`

**ScheduledTasksController** (`ScheduledTasksController.cs`)
- Background task management
- Task execution
- Task triggers
- Endpoint: `/ScheduledTasks`

**DashboardController** (`DashboardController.cs`)
- Dashboard configuration pages
- Plugin pages
- Endpoint: `/web/ConfigurationPage`

**StartupController** (`StartupController.cs`)
- First-time setup wizard
- Initial user creation
- Remote access configuration
- Endpoint: `/Startup`

**Metadata & Discovery**

**SearchController** (`SearchController.cs`)
- Universal search
- Filtered search
- Endpoint: `/Search/Hints`

**SuggestionsController** (`SuggestionsController.cs`)
- Personalized recommendations
- Endpoint: `/Users/{userId}/Suggestions`

**RemoteImageController** (`RemoteImageController.cs`)
- Remote image provider search
- Image downloads
- Endpoint: `/Items/{itemId}/RemoteImages`

**ItemLookupController** (`ItemLookupController.cs`)
- External metadata lookup
- Provider search
- Endpoint: `/Items/RemoteSearch`

**SubtitleController** (`SubtitleController.cs` - 580 lines)
- Subtitle search
- Subtitle downloads
- Encoding conversion
- Endpoint: `/Videos/{itemId}/Subtitles`

**Administration**

**PluginsController** (`PluginsController.cs`)
- Plugin management
- Plugin configuration
- Enable/disable plugins
- Endpoint: `/Plugins`

**PackageController** (`PackageController.cs`)
- Plugin repository
- Package installation
- Update checks
- Endpoint: `/Packages`

**DevicesController** (`DevicesController.cs`)
- Device management
- Device options
- Device deletion
- Endpoint: `/Devices`

**ApiKeyController** (`ApiKeyController.cs`)
- API key management
- Create/revoke keys
- Endpoint: `/Auth/Keys`

**BackupController** (`BackupController.cs`)
- Full system backup
- Backup restoration
- Endpoint: `/System/Backup`

**Activity & Monitoring**

**ActivityLogController** (`ActivityLogController.cs`)
- Activity log queries
- Paginated log entries
- Endpoint: `/System/ActivityLog`

**Specialized**

**TrickplayController** (`TrickplayController.cs`)
- Thumbnail previews (trickplay)
- Preview generation
- Endpoint: `/Videos/{itemId}/Trickplay`

**MediaSegmentsController** (`MediaSegmentsController.cs`)
- Intro/credits segments
- Segment management
- Endpoint: `/MediaSegments/{itemId}`

**SyncPlayController** (`SyncPlayController.cs`)
- Synchronized playback
- Group management
- Playback coordination
- Endpoint: `/SyncPlay`

**LyricsController** (`LyricsController.cs`)
- Music lyrics
- Lyric providers
- Endpoint: `/Audio/{itemId}/Lyrics`

## Request Pipeline

### Middleware Configuration

The request pipeline is configured in `/Jellyfin.Server/Startup.cs`:

```
Client Request
    ↓
1.  BaseUrlRedirectionMiddleware - Redirect to base URL if needed
    ↓
2.  ForwardedHeadersMiddleware - Process X-Forwarded-* headers
    ↓
3.  ExceptionMiddleware - Global exception handling
    ↓
4.  ResponseTimeMiddleware - Track request duration
    ↓
5.  WebSocketMiddleware - Upgrade to WebSocket if requested
    ↓
6.  ResponseCompression - GZIP compression
    ↓
7.  CORS - Cross-origin resource sharing
    ↓
8.  HttpsRedirection - Redirect HTTP to HTTPS (if configured)
    ↓
9.  LegacyEmbyRouteRewriteMiddleware - Rewrite /emby and /mediabrowser paths
    ↓
10. StaticFiles - Serve web client files
    ↓
11. Authentication - CustomAuthenticationHandler
    ↓
12. SwaggerUI / ReDoc - API documentation (if accessing /api-docs)
    ↓
13. QueryStringDecodingMiddleware - Decode query string values
    ↓
14. Routing - Map request to controller action
    ↓
15. Authorization - Policy-based authorization
    ↓
16. IPBasedAccessValidationMiddleware - Network access control
    ↓
17. WebSocketHandlerMiddleware - Handle WebSocket connections
    ↓
18. ServerStartupMessageMiddleware - Handle startup state
    ↓
19. HttpMetrics - Prometheus metrics (if enabled)
    ↓
20. Endpoints - Controller action execution
    ↓
21. Response Formatting - JSON/XML serialization
    ↓
Response to Client
```

### Error Handling

**ExceptionMiddleware** (`Jellyfin.Server/Middleware/ExceptionMiddleware.cs`):

```csharp
try {
    await _next(httpContext).ConfigureAwait(false);
}
catch (Exception ex) {
    // Log exception
    // Determine status code based on exception type
    // Return JSON error response
}
```

**Exception Mapping:**
- `SecurityException` → 401 Unauthorized
- `ArgumentException` → 400 Bad Request
- `FileNotFoundException` → 404 Not Found
- Generic exceptions → 500 Internal Server Error

**Error Response Format:**
```json
{
  "message": "Error message",
  "errorCode": "SpecificErrorType"
}
```

## Authentication

### Authentication Handler

**CustomAuthenticationHandler** (`Jellyfin.Api/Auth/CustomAuthenticationHandler.cs`):

```csharp
protected override async Task<AuthenticateResult> HandleAuthenticateAsync()
{
    var authenticatedAttribute = GetAuthenticatedAttribute();

    var authorizationInfo = await _authService.Authenticate(Request);

    if (!authorizationInfo.IsAuthenticated && authenticatedAttribute != null)
    {
        return AuthenticateResult.Fail("Token required");
    }

    // Create claims principal
    var claims = new[]
    {
        new Claim(ClaimTypes.Name, authorizationInfo.User?.Username),
        new Claim(ClaimTypes.Role, role),
        new Claim(InternalClaimTypes.UserId, userId),
        // ... more claims
    };

    var identity = new ClaimsIdentity(claims, Scheme.Name);
    var principal = new ClaimsPrincipal(identity);

    return AuthenticateResult.Success(
        new AuthenticationTicket(principal, Scheme.Name));
}
```

### Token Extraction

Tokens can be provided via:

1. **Authorization Header** (preferred):
   ```
   Authorization: MediaBrowser Token="abc123", DeviceId="device-id",
                  Device="Device Name", Client="Client Name", Version="1.0.0"
   ```

2. **Custom Headers** (legacy):
   ```
   X-Emby-Token: abc123
   X-MediaBrowser-Token: abc123
   ```

3. **Query String**:
   ```
   ?ApiKey=abc123
   ?api_key=abc123
   ```

### Authentication Configuration

Registered in `/Jellyfin.Server/Extensions/ApiServiceCollectionExtensions.cs`:

```csharp
services.AddAuthentication(AuthenticationSchemes.CustomAuthentication)
    .AddScheme<AuthenticationSchemeOptions, CustomAuthenticationHandler>(
        AuthenticationSchemes.CustomAuthentication, null);
```

## Authorization

### Authorization Policies

Defined in `/MediaBrowser.Common/Api/Policies.cs`:

```csharp
public const string RequiresElevation = "RequiresElevation";
public const string Download = "Download";
public const string LiveTvAccess = "LiveTvAccess";
public const string LiveTvManagement = "LiveTvManagement";
public const string SubtitleManagement = "SubtitleManagement";
public const string LyricManagement = "LyricManagement";
public const string SyncPlayHasAccess = "SyncPlayHasAccess";
// ... more policies
```

### Policy Handlers

**DefaultAuthorizationHandler** (`Jellyfin.Api/Auth/DefaultAuthorizationPolicy/DefaultAuthorizationHandler.cs`):
- Validates remote access permission
- Checks parental schedules
- API keys bypass most checks

**UserPermissionHandler** (`Jellyfin.Api/Auth/UserPermissionPolicy/UserPermissionHandler.cs`):
- Checks specific PermissionKind requirements
- API keys automatically succeed

**SyncPlayAccessHandler**:
- Validates SyncPlay permissions
- Group membership checks

### Usage in Controllers

```csharp
[Authorize(Policy = Policies.RequiresElevation)]
[HttpDelete("Items/{itemId}")]
public ActionResult DeleteItem([FromRoute] Guid itemId)
{
    // Only administrators can delete
}

[Authorize(Policy = Policies.Download)]
[HttpGet("Items/{itemId}/Download")]
public ActionResult DownloadItem([FromRoute] Guid itemId)
{
    // Requires download permission
}
```

### Role-Based Authorization

```csharp
[Authorize(Roles = "Administrator")]
public class PackageController : BaseJellyfinApiController
{
    // All endpoints require administrator role
}
```

## WebSocket Support

### WebSocket Middleware

**WebSocketHandlerMiddleware** (`Jellyfin.Api/Middleware/WebSocketHandlerMiddleware.cs`):

```csharp
public async Task Invoke(HttpContext httpContext, IWebSocketManager webSocketManager)
{
    if (!httpContext.WebSockets.IsWebSocketRequest)
    {
        await _next(httpContext);
        return;
    }

    await webSocketManager.WebSocketRequestHandler(httpContext);
}
```

### WebSocket Manager

**WebSocketManager** (`Emby.Server.Implementations/HttpServer/WebSocketManager.cs`):

1. **Accept Connection:**
   ```csharp
   var authorizationInfo = await _authService.Authenticate(context.Request);
   var webSocket = await context.WebSockets.AcceptWebSocketAsync();
   var connection = new WebSocketConnection(authorizationInfo, webSocket, remoteEndPoint);
   ```

2. **Notify Listeners:**
   ```csharp
   foreach (var listener in _webSocketListeners)
   {
       await listener.ProcessWebSocketConnectedAsync(connection, context);
   }
   ```

3. **Message Loop:**
   ```csharp
   while (webSocket.State == WebSocketState.Open)
   {
       var message = await ReceiveAsync();

       foreach (var listener in _webSocketListeners)
       {
           await listener.ProcessMessageAsync(connection, message);
       }
   }
   ```

### WebSocket Listeners

**SessionInfoWebSocketListener** (`Jellyfin.Api/WebSocketListeners/SessionInfoWebSocketListener.cs`):
- Broadcasts session updates
- Playback state changes
- Session start/end notifications

**ActivityLogWebSocketListener**:
- Streams activity log entries

**ScheduledTasksWebSocketListener**:
- Task progress updates

### Message Types

```csharp
public enum SessionMessageType
{
    Sessions,              // Session list updates
    SessionsStart,         // Session started
    SessionsEnd,           // Session ended
    Play,                  // Play command
    Playstate,             // Playback state change
    RefreshProgress,       // Metadata refresh progress
    ForceKeepAlive,        // Keep connection alive
    GeneralCommand,        // Generic command
    UserDataChanged,       // User data updates
    LibraryChanged,        // Library changes
    // ... more types
}
```

### WebSocket URL

```
ws://localhost:8096/socket?api_key=your-api-key&deviceId=device-id
wss://example.com/jellyfin/socket?api_key=your-api-key&deviceId=device-id
```

## OpenAPI Documentation

### Swagger Configuration

Configured in `/Jellyfin.Server/Extensions/ApiServiceCollectionExtensions.cs`:

```csharp
services.AddSwaggerGen(c =>
{
    c.SwaggerDoc("api-docs", new OpenApiInfo
    {
        Title = "Jellyfin API",
        Version = version
    });

    // Security definition
    c.AddSecurityDefinition(AuthenticationSchemes.CustomAuthentication,
        new OpenApiSecurityScheme
        {
            Type = SecuritySchemeType.ApiKey,
            In = ParameterLocation.Header,
            Name = "Authorization",
            Description = "API key header parameter"
        });

    // Include XML comments
    foreach (var xmlFile in xmlFiles)
    {
        c.IncludeXmlComments(xmlFile);
    }

    // Custom operation IDs
    c.CustomOperationIds(description =>
        description?.ActionDescriptor.AttributeRouteInfo?.Name
        ?? methodInfo?.Name);

    // Filters
    c.OperationFilter<SecurityRequirementsOperationFilter>();
    c.OperationFilter<FileResponseFilter>();
    c.SchemaFilter<IgnoreEnumSchemaFilter>();
});
```

### Documentation Endpoints

- **OpenAPI JSON:** `http://localhost:8096/api-docs/openapi.json`
- **Swagger UI:** `http://localhost:8096/api-docs/swagger`
- **ReDoc UI:** `http://localhost:8096/api-docs/redoc`

### XML Documentation

Controllers and actions use XML doc comments:

```csharp
/// <summary>
/// Gets items based on a query.
/// </summary>
/// <param name="userId">The user id supplied as query parameter.</param>
/// <param name="maxOfficialRating">Optional filter by maximum official rating.</param>
/// <response code="200">Items returned.</response>
/// <returns>A <see cref="QueryResult{BaseItemDto}"/> with the items.</returns>
[HttpGet]
public ActionResult<QueryResult<BaseItemDto>> GetItems(
    [FromQuery] Guid? userId,
    [FromQuery] string? maxOfficialRating)
```

## Client Integration

### Standard Request Flow

1. **Authentication:**
   ```http
   POST /Users/AuthenticateByName HTTP/1.1
   Content-Type: application/json
   X-Emby-Authorization: MediaBrowser Client="MyClient", Device="PC",
                          DeviceId="unique-id", Version="1.0.0"

   {
     "Username": "user",
     "Pw": "password"
   }
   ```

2. **Response:**
   ```json
   {
     "User": { ... },
     "SessionInfo": { ... },
     "AccessToken": "abc123def456",
     "ServerId": "server-guid"
   }
   ```

3. **Authenticated Requests:**
   ```http
   GET /Users/Me HTTP/1.1
   X-Emby-Authorization: MediaBrowser Token="abc123def456",
                          Client="MyClient", DeviceId="unique-id"
   ```

### Client Libraries

Official clients (web, mobile, TV) use:
- HTTP client with automatic token inclusion
- WebSocket client for real-time updates
- Playback state reporting
- Device capability reporting

### API Versioning

**Current State:** No explicit API versioning

**Compatibility Strategy:**
- Deprecated endpoints kept with `[Obsolete]` attribute
- Marked `[ApiExplorerSettings(IgnoreApi = true)]` to hide from docs
- Breaking changes avoided when possible
- New properties added as optional

### Rate Limiting

**Current State:** No built-in rate limiting

**Protection:**
- Login attempt limiting per user account
- Configurable lockout after failed attempts
- IP-based access control

## Model Binding

### Custom Model Binders

**CommaDelimitedArrayModelBinder** (`Jellyfin.Api/ModelBinders/CommaDelimitedArrayModelBinder.cs`):
- Binds `?ids=1,2,3` to `Guid[]`

**PipeDelimitedArrayModelBinder**:
- Binds `?types=Movie|Series` to `string[]`

**NullableEnumModelBinder**:
- Handles nullable enum query parameters

**LegacyDateTimeModelBinder**:
- Backwards-compatible date parsing

### Usage

```csharp
public ActionResult GetItems(
    [FromQuery, ModelBinder(typeof(CommaDelimitedArrayModelBinder))]
    Guid[] ids)
```

## Response Formatting

### Output Formatters

**JSON:**
- Default: `PascalCaseJsonProfileFormatter`
- Camel case: `CamelCaseJsonProfileFormatter`
- Based on Accept header profile

**XML:**
- `XmlOutputFormatter` for XML responses
- Limited endpoints support XML

**CSS:**
- `CssOutputFormatter` for branding endpoints

### Response Codes

**Success:**
- `200 OK` - Standard success
- `204 No Content` - Successful delete/update with no content
- `206 Partial Content` - Range requests (video streaming)

**Client Errors:**
- `400 Bad Request` - Validation failure
- `401 Unauthorized` - Authentication required
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Resource not found

**Server Errors:**
- `500 Internal Server Error` - Unhandled exception
- `503 Service Unavailable` - Server starting up

## Performance Considerations

### Async/Await
- All controller actions return `Task<ActionResult<T>>`
- Non-blocking I/O throughout
- Efficient resource utilization

### Pagination
- Large result sets support pagination
- `StartIndex` and `Limit` parameters
- `TotalRecordCount` in response

### Compression
- GZIP compression via ResponseCompression middleware
- Configured for JSON and XML responses

### Caching
- `Cache-Control` headers for static resources
- ETags for image endpoints
- Client-side caching encouraged

## Summary

Jellyfin's API provides:
- **Comprehensive REST API** covering all functionality
- **Real-time updates** via WebSockets
- **Flexible authentication** with pluggable providers
- **Granular authorization** with policy-based access control
- **Excellent documentation** with OpenAPI/Swagger
- **Client-friendly design** with consistent patterns
- **Extensibility** through well-defined endpoints

The API is production-ready, well-documented, and designed for both official and third-party client development.
