# Jellyfin Authentication and Authorization

## Table of Contents
- [Overview](#overview)
- [Authentication System](#authentication-system)
- [Token-Based Authentication](#token-based-authentication)
- [Authentication Flow](#authentication-flow)
- [Authorization System](#authorization-system)
- [Permissions and Policies](#permissions-and-policies)
- [Parental Controls](#parental-controls)
- [API Keys](#api-keys)
- [Security Best Practices](#security-best-practices)

## Overview

Jellyfin implements a comprehensive authentication and authorization system that secures access to the media server while providing fine-grained control over user capabilities.

### Key Characteristics
- **Token-Based:** GUID tokens (not JWT) for session management
- **Device-Specific:** Each device receives its own authentication token
- **Pluggable:** Support for custom authentication providers
- **Granular:** 23+ individual permissions for fine-grained access control
- **Policy-Based:** ASP.NET Core policy-based authorization
- **Stateless:** Per-request token validation

### Architecture Location
- **API Layer:** `/Jellyfin.Api/Auth/`
- **Implementation:** `/Jellyfin.Server.Implementations/Security/`
- **Core Interfaces:** `/MediaBrowser.Controller/Authentication/`

## Authentication System

### Authentication Components

```
┌─────────────────────────────────────────────────────────────┐
│                  Authentication System                      │
├─────────────────────────────────────────────────────────────┤
│  Entry Point: UserController.AuthenticateByName()          │
│       ↓                                                      │
│  SessionManager.AuthenticateNewSession()                    │
│       ↓                                                      │
│  UserManager.AuthenticateUser()                             │
│       ├─→ IAuthenticationProvider (pluggable)               │
│       │     ├─ DefaultAuthenticationProvider               │
│       │     └─ Plugin Providers (LDAP, etc.)                │
│       ↓                                                      │
│  Token Generation (GUID)                                    │
│       ↓                                                      │
│  Device Table (database persistence)                        │
│                                                              │
│  Per-Request Validation:                                    │
│    CustomAuthenticationHandler                              │
│      ├─ Extract token from headers/query                    │
│      ├─ Validate against database                           │
│      ├─ Load user and permissions                           │
│      ├─ Create ClaimsPrincipal                              │
│      └─ Attach to HttpContext                               │
└─────────────────────────────────────────────────────────────┘
```

### Custom Authentication Handler

**Location:** `/Jellyfin.Api/Auth/CustomAuthenticationHandler.cs`

The `CustomAuthenticationHandler` is invoked for every HTTP request and validates authentication tokens:

```csharp
protected override async Task<AuthenticateResult> HandleAuthenticateAsync()
{
    // Get authentication attributes from endpoint
    var authenticatedAttribute = GetAuthenticatedAttribute();

    // Authenticate request
    var authorizationInfo = await _authService.Authenticate(Request);

    // Check if authenticated when required
    if (!authorizationInfo.IsAuthenticated && authenticatedAttribute != null)
    {
        return AuthenticateResult.Fail("Token required");
    }

    // Build claims for authenticated user
    var claims = new[]
    {
        new Claim(ClaimTypes.Name, authorizationInfo.User.Username),
        new Claim(ClaimTypes.Role, isAdmin ? "Administrator" : "User"),
        new Claim(InternalClaimTypes.UserId, userId.ToString()),
        new Claim(InternalClaimTypes.DeviceId, deviceId),
        new Claim(InternalClaimTypes.Device, device),
        new Claim(InternalClaimTypes.Client, client),
        new Claim(InternalClaimTypes.Version, version),
        new Claim(InternalClaimTypes.Token, token),
        new Claim(InternalClaimTypes.IsApiKey, isApiKey.ToString())
    };

    var identity = new ClaimsIdentity(claims, Scheme.Name);
    var principal = new ClaimsPrincipal(identity);

    return AuthenticateResult.Success(
        new AuthenticationTicket(principal, Scheme.Name));
}
```

### Authentication Service

**Interface:** `IAuthenticationService` (`/MediaBrowser.Controller/Authentication/IAuthenticationService.cs`)

**Implementation:** `AuthenticationService` (`/Jellyfin.Server.Implementations/Security/AuthenticationService.cs`)

**Key Methods:**
```csharp
// Authenticate HTTP request
Task<AuthorizationInfo> Authenticate(HttpRequest request);

// Authenticate user credentials
Task<User> AuthenticateUser(string username, string password,
    string passwordSha1, string remoteEndPoint, bool isUserSession);

// Change user password
Task ChangePassword(User user, string newPassword);
```

## Token-Based Authentication

### Token Types

Jellyfin uses two types of tokens:

1. **Device Tokens** - Standard user authentication tokens
2. **API Keys** - Server-to-server authentication

### Token Format

**Device Tokens:**
- Format: GUID (e.g., `a1b2c3d4-e5f6-7890-abcd-ef1234567890`)
- Not JWT - simple GUID identifiers
- Stored in database `Device` table
- Tied to specific user and device

**Characteristics:**
- 128-bit random GUID
- Unique per user/device combination
- No embedded claims or expiration
- Validated against database on each request
- Can be revoked by deleting database record

### Token Storage

**Database Table:** `Device`

**Schema:**
```sql
CREATE TABLE Device (
    DeviceId TEXT NOT NULL,
    AccessToken TEXT NOT NULL,
    UserId TEXT,
    AppName TEXT NOT NULL,
    AppVersion TEXT NOT NULL,
    DeviceName TEXT NOT NULL,
    IsActive INTEGER NOT NULL DEFAULT 1,
    DateCreated DATETIME NOT NULL,
    DateModified DATETIME NOT NULL,
    DateLastActivity DATETIME NOT NULL,
    PRIMARY KEY (DeviceId, UserId)
);
```

**Location:** `/Jellyfin.Data/Entities/Security/Device.cs`

## Authentication Flow

### Login Flow

```
1. Client → POST /Users/AuthenticateByName
   Headers:
     X-Emby-Authorization: MediaBrowser Client="ClientName",
                           Device="DeviceName", DeviceId="device-guid",
                           Version="1.0.0"
   Body:
     { "Username": "user", "Pw": "password" }

2. UserController.AuthenticateUserByName()
   ↓
3. SessionManager.AuthenticateNewSession()
   - Extract device information from headers
   - Validate required fields (Client, Device, DeviceId, Version)
   ↓
4. UserManager.AuthenticateUser()
   - Iterate through IAuthenticationProvider implementations
   - Check password against stored hash
   ↓
5. Password Validation
   - DefaultAuthenticationProvider checks password
   - Uses PBKDF2 with SHA512 for hashing
   - Compare submitted password hash with stored hash
   ↓
6. Token Generation
   - Generate new GUID token
   - Create or update Device record in database
   - Link token to user and device
   ↓
7. Session Creation
   - SessionManager creates new session
   - Track session in memory
   - Set DateLastActivity
   ↓
8. Response
   {
     "User": { userId, username, permissions, ... },
     "SessionInfo": { sessionId, deviceId, ... },
     "AccessToken": "generated-guid-token",
     "ServerId": "server-guid"
   }
```

### Subsequent Request Authentication

```
1. Client → GET /Users/Me
   Headers:
     X-Emby-Authorization: MediaBrowser Token="guid-token",
                           Client="ClientName", DeviceId="device-guid"

2. CustomAuthenticationHandler.HandleAuthenticateAsync()
   ↓
3. AuthenticationService.Authenticate(request)
   - Extract token from header/query string
   - Extract device information
   ↓
4. Token Validation
   - Query Device table for matching token
   - Verify IsActive = true
   - Verify UserId is valid
   ↓
5. User Loading
   - Load User entity from database
   - Load user permissions and policies
   ↓
6. Update Activity
   - Set Device.DateLastActivity = NOW
   - Update session in SessionManager
   ↓
7. Build ClaimsPrincipal
   - Create claims from user data
   - Add role (User/Administrator)
   - Add permissions as claims
   ↓
8. Attach to Request
   - HttpContext.User = ClaimsPrincipal
   - Request proceeds to controller action
```

### Token Extraction Methods

Tokens can be provided in multiple ways (checked in order):

1. **Authorization Header (Preferred):**
   ```
   Authorization: MediaBrowser Token="abc123", DeviceId="...", ...
   ```

2. **Custom Headers (Legacy):**
   ```
   X-Emby-Token: abc123
   X-MediaBrowser-Token: abc123
   ```

3. **Query String:**
   ```
   ?ApiKey=abc123
   ?api_key=abc123
   ```

**Code Location:** `/Jellyfin.Api/Auth/CustomAuthenticationHandler.cs`

## Authorization System

### Authorization Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                   Authorization System                      │
├─────────────────────────────────────────────────────────────┤
│  ASP.NET Core Policy-Based Authorization                    │
│                                                              │
│  Policies (in Jellyfin.Api/Auth/):                          │
│    ├─ DefaultAuthorizationPolicy                            │
│    │    └─ DefaultAuthorizationHandler                      │
│    │        ├─ Check remote access permission               │
│    │        ├─ Validate parental schedule                   │
│    │        └─ API keys bypass checks                       │
│    │                                                         │
│    ├─ UserPermissionPolicy                                  │
│    │    └─ UserPermissionHandler                            │
│    │        ├─ Check specific PermissionKind                │
│    │        └─ API keys auto-succeed                        │
│    │                                                         │
│    ├─ SyncPlayAccessPolicy                                  │
│    │    └─ SyncPlayAccessHandler                            │
│    │        └─ Check SyncPlay permissions                   │
│    │                                                         │
│    └─ ... additional policy handlers                        │
└─────────────────────────────────────────────────────────────┘
```

### Policy Definitions

**Location:** `/MediaBrowser.Common/Api/Policies.cs`

```csharp
public static class Policies
{
    public const string RequiresElevation = "RequiresElevation";
    public const string Download = "Download";
    public const string LiveTvAccess = "LiveTvAccess";
    public const string LiveTvManagement = "LiveTvManagement";
    public const string SubtitleManagement = "SubtitleManagement";
    public const string LyricManagement = "LyricManagement";
    public const string SyncPlayHasAccess = "SyncPlayHasAccess";
    public const string SyncPlayCreateGroup = "SyncPlayCreateGroup";
    public const string SyncPlayJoinGroup = "SyncPlayJoinGroup";
    public const string SyncPlayIsInGroup = "SyncPlayIsInGroup";
    // ... more policies
}
```

### Policy Registration

**Location:** `/Jellyfin.Server/Extensions/ApiServiceCollectionExtensions.cs`

```csharp
services.AddAuthorization(options =>
{
    // Default policy
    options.AddPolicy(
        Policies.DefaultAuthorization,
        policy => policy.AddRequirements(new DefaultAuthorizationRequirement()));

    // Permission-based policies
    options.AddPolicy(
        Policies.Download,
        policy => policy.AddRequirements(
            new UserPermissionRequirement(PermissionKind.EnableContentDownloading)));

    options.AddPolicy(
        Policies.LiveTvAccess,
        policy => policy.AddRequirements(
            new UserPermissionRequirement(PermissionKind.EnableLiveTvAccess)));

    // ... more policy registrations
});
```

### Policy Handler Example

**DefaultAuthorizationHandler** (`/Jellyfin.Api/Auth/DefaultAuthorizationPolicy/DefaultAuthorizationHandler.cs`):

```csharp
protected override Task HandleRequirementAsync(
    AuthorizationHandlerContext context,
    DefaultAuthorizationRequirement requirement)
{
    var isApiKey = context.User.GetIsApiKey();
    var userId = context.User.GetUserId();

    // API keys bypass most authorization checks
    if (isApiKey)
    {
        context.Succeed(requirement);
        return Task.CompletedTask;
    }

    // Load user
    var user = _userManager.GetUserById(userId);

    // Check if user has remote access permission (if remote request)
    if (!_networkManager.IsInLocalNetwork(requestIp)
        && !user.HasPermission(PermissionKind.EnableRemoteAccess))
    {
        context.Fail();
        return Task.CompletedTask;
    }

    // Check parental control schedule
    if (!_userManager.IsParentalScheduleAllowed(user, DateTime.UtcNow))
    {
        context.Fail();
        return Task.CompletedTask;
    }

    context.Succeed(requirement);
    return Task.CompletedTask;
}
```

### Usage in Controllers

```csharp
// Require administrator role
[Authorize(Policy = Policies.RequiresElevation)]
[HttpDelete("Items/{itemId}")]
public ActionResult DeleteItem([FromRoute] Guid itemId)
{
    // Only administrators can delete items
}

// Require download permission
[Authorize(Policy = Policies.Download)]
[HttpGet("Items/{itemId}/Download")]
public ActionResult DownloadItem([FromRoute] Guid itemId)
{
    // User must have download permission
}

// Require Live TV access
[Authorize(Policy = Policies.LiveTvAccess)]
[HttpGet("LiveTv/Channels")]
public ActionResult GetChannels()
{
    // User must have Live TV access permission
}
```

## Permissions and Policies

### Permission Model

**PermissionKind Enum** (`/Jellyfin.Data/Enums/PermissionKind.cs`):

```csharp
public enum PermissionKind
{
    // Administration
    IsAdministrator = 0,
    IsHidden = 1,
    IsDisabled = 2,

    // Access Control
    EnableRemoteAccess = 3,
    EnableSharedDeviceControl = 4,
    EnableRemoteControlOfOtherUsers = 5,

    // Media Access
    EnableLiveTvAccess = 6,
    EnableLiveTvManagement = 7,
    EnableMediaPlayback = 8,
    EnableAudioPlaybackTranscoding = 9,
    EnableVideoPlaybackTranscoding = 10,
    EnablePlaybackRemuxing = 11,

    // Content Control
    ForceRemoteSourceTranscoding = 12,
    EnableContentDeletion = 13,
    EnableContentDownloading = 14,

    // Sync & SyncPlay
    EnableSyncTranscoding = 15,
    EnableMediaConversion = 16,
    EnableSyncPlayAccess = 17,

    // Sharing
    EnableAllDevices = 18,
    EnableAllChannels = 19,
    EnableAllFolders = 20,

    // Public Sharing
    EnablePublicSharing = 21,

    // Subtitle & Lyric Management
    EnableSubtitleManagement = 22,
    EnableLyricManagement = 23
}
```

### User Policy

**Class:** `UserPolicy` (`/MediaBrowser.Model/Users/UserPolicy.cs`)

**Properties:**
```csharp
public class UserPolicy
{
    // Access Control
    public bool EnableRemoteAccess { get; set; }
    public bool EnableLiveTvAccess { get; set; }
    public bool EnableMediaPlayback { get; set; }
    public bool EnableContentDeletion { get; set; }
    public bool EnableContentDownloading { get; set; }
    public bool EnableSubtitleManagement { get; set; }
    public bool EnableLyricManagement { get; set; }

    // Playback Control
    public bool EnableAudioPlaybackTranscoding { get; set; }
    public bool EnableVideoPlaybackTranscoding { get; set; }
    public bool EnablePlaybackRemuxing { get; set; }
    public bool ForceRemoteSourceTranscoding { get; set; }

    // SyncPlay
    public bool EnableSyncPlayAccess { get; set; }

    // Device & Sharing
    public bool EnableAllDevices { get; set; }
    public bool EnableAllChannels { get; set; }
    public bool EnableAllFolders { get; set; }
    public bool EnablePublicSharing { get; set; }

    // Device/Channel/Folder Restrictions
    public string[] EnabledDevices { get; set; }
    public string[] EnabledChannels { get; set; }
    public Guid[] EnabledFolders { get; set; }

    // Content Restrictions
    public string[] BlockedTags { get; set; }
    public string[] AllowedTags { get; set; }
    public string[] BlockedMediaFolders { get; set; }
    public int? MaxParentalRating { get; set; }
    public UnratedItem[] BlockUnratedItems { get; set; }

    // Remote Control
    public bool EnableRemoteControlOfOtherUsers { get; set; }
    public bool EnableSharedDeviceControl { get; set; }

    // Login
    public int LoginAttemptsBeforeLockout { get; set; }
    public int MaxActiveSessions { get; set; }

    // Parental Schedule (time-based access)
    public AccessSchedule[] AccessSchedules { get; set; }
}
```

### Permission Checking

**User Extensions** (`/Jellyfin.Data/Extensions/UserExtensions.cs`):

```csharp
public static bool HasPermission(this User user, PermissionKind permission)
{
    return user.Permissions
        .Any(p => p.Kind == permission && p.Value);
}

public static void SetPermission(this User user, PermissionKind kind, bool value)
{
    var existing = user.Permissions.FirstOrDefault(p => p.Kind == kind);
    if (existing != null)
    {
        existing.Value = value;
    }
    else
    {
        user.Permissions.Add(new Permission(kind, value));
    }
}
```

## Parental Controls

### Access Schedules

**Purpose:** Time-based access restrictions for parental control

**Class:** `AccessSchedule` (`/MediaBrowser.Model/Users/AccessSchedule.cs`)

```csharp
public class AccessSchedule
{
    // Day of week (0 = Sunday, 1 = Monday, etc.)
    public DayOfWeek DayOfWeek { get; set; }

    // Start time (hours since midnight)
    public double StartHour { get; set; }

    // End time (hours since midnight)
    public double EndHour { get; set; }
}
```

**Example Configuration:**
```json
{
  "AccessSchedules": [
    {
      "DayOfWeek": 1,  // Monday
      "StartHour": 16.0,  // 4:00 PM
      "EndHour": 21.0     // 9:00 PM
    },
    {
      "DayOfWeek": 6,  // Saturday
      "StartHour": 9.0,   // 9:00 AM
      "EndHour": 22.0     // 10:00 PM
    }
  ]
}
```

### Schedule Validation

**UserManager Method:**

```csharp
public bool IsParentalScheduleAllowed(User user, DateTime date)
{
    var schedules = user.Policy.AccessSchedules;

    if (schedules == null || schedules.Length == 0)
    {
        return true;  // No restrictions
    }

    var dayOfWeek = date.DayOfWeek;
    var hour = date.TimeOfDay.TotalHours;

    // Check if current time falls within any allowed schedule
    return schedules.Any(s =>
        s.DayOfWeek == dayOfWeek
        && hour >= s.StartHour
        && hour <= s.EndHour);
}
```

### Content Rating Restrictions

**Parental Rating:**
- `MaxParentalRating` - Maximum allowed content rating
- Ratings are numeric (e.g., PG = 5, PG-13 = 10, R = 15)
- Content with higher rating is hidden from user

**Unrated Content:**
- `BlockUnratedItems` - Array of media types to block if unrated
- Types: Movie, Trailer, Series, Music, Book, LiveTvChannel, etc.

## API Keys

### API Key Purpose

API keys provide server-to-server authentication without user credentials:
- Automation scripts
- Third-party integrations
- Server management tools
- Webhook handlers

### API Key Characteristics

- **Format:** Same as device tokens (GUID)
- **Permissions:** Full administrator access
- **Bypass:** Skip most authorization checks
- **No User:** Not tied to specific user account
- **Persistent:** Stored in database until revoked

### API Key Management

**Database Table:** `ApiKey`

**Schema:**
```sql
CREATE TABLE ApiKey (
    Id INTEGER PRIMARY KEY AUTOINCREMENT,
    Name TEXT NOT NULL,
    AccessToken TEXT NOT NULL UNIQUE,
    DateCreated DATETIME NOT NULL,
    DateLastActivity DATETIME
);
```

**Controller:** `ApiKeyController` (`/Jellyfin.Api/Controllers/ApiKeyController.cs`)

**Endpoints:**
```csharp
// Get all API keys
[HttpGet]
[Authorize(Policy = Policies.RequiresElevation)]
public ActionResult<QueryResult<AuthenticationInfo>> GetKeys();

// Create new API key
[HttpPost]
[Authorize(Policy = Policies.RequiresElevation)]
public ActionResult CreateKey([FromQuery] string app);

// Revoke API key
[HttpDelete]
[Authorize(Policy = Policies.RequiresElevation)]
public ActionResult RevokeKey([FromQuery] string key);
```

### API Key Usage

**Request Example:**
```http
GET /System/Info HTTP/1.1
Host: localhost:8096
X-Emby-Token: your-api-key-guid
```

**Authorization Behavior:**
- API keys automatically satisfy most policy requirements
- Treated as administrator-level access
- Bypass parental controls and access schedules
- Bypass remote access restrictions

## Security Best Practices

### Password Security

**Hashing Algorithm:** PBKDF2 with SHA512

**Implementation:** `DefaultAuthenticationProvider`

```csharp
// Hash new password
public string HashPassword(string password)
{
    using var rfc2898 = new Rfc2898DeriveBytes(
        password,
        saltSize: 16,
        iterations: 100000,
        HashAlgorithmName.SHA512);

    var salt = rfc2898.Salt;
    var hash = rfc2898.GetBytes(32);

    // Store as: $PBKDF2$SHA512$iterations$base64(salt)$base64(hash)
    return $"$PBKDF2$SHA512$100000${Convert.ToBase64String(salt)}${Convert.ToBase64String(hash)}";
}
```

**Legacy Support:**
- SHA1 password hashes supported for migration
- Automatically upgraded to PBKDF2 on next login

### Token Security

**Best Practices:**
- Tokens are randomly generated GUIDs (high entropy)
- Stored securely in database
- Can be revoked at any time
- Device-specific (limits impact of compromise)
- Activity tracked (DateLastActivity)

**Token Revocation:**
```csharp
// Revoke all tokens for user
_deviceManager.DeleteUserDevices(userId);

// Revoke specific device
_deviceManager.DeleteDevice(deviceId, userId);
```

### Network Security

**Remote Access Control:**
- `EnableRemoteAccess` permission required for non-local requests
- Local network detection via IP ranges
- Configurable trusted networks

**IP-Based Access:**
- `IPBasedAccessValidationMiddleware` validates request IP
- LAN/WAN distinction
- Remote access can be disabled per-user

### HTTPS Configuration

**Recommended Setup:**
- Use reverse proxy (nginx, Apache) for HTTPS termination
- Configure `X-Forwarded-Proto`, `X-Forwarded-For` headers
- Enable `ForwardedHeadersMiddleware`

**Direct HTTPS (Alternative):**
```json
{
  "Kestrel": {
    "Endpoints": {
      "Https": {
        "Url": "https://0.0.0.0:8920",
        "Certificate": {
          "Path": "/path/to/cert.pfx",
          "Password": "cert-password"
        }
      }
    }
  }
}
```

### Login Protection

**Brute Force Protection:**
- `LoginAttemptsBeforeLockout` - Maximum failed attempts
- Account locked after threshold reached
- Lockout tracked per user account
- Manual unlock required (administrator action)

**Session Limits:**
- `MaxActiveSessions` - Maximum concurrent sessions per user
- Oldest session removed when limit exceeded

## Summary

Jellyfin's authentication and authorization system provides:

- **Secure Authentication:** Token-based with strong password hashing
- **Granular Permissions:** 23+ individual permissions for fine control
- **Parental Controls:** Time-based access schedules and content ratings
- **Flexible Authorization:** Policy-based with custom handlers
- **API Key Support:** Server-to-server authentication
- **Pluggable Providers:** Support for LDAP, SSO, and custom auth
- **Network Security:** Remote access control and IP validation

The system is production-ready, secure by default, and extensible for custom authentication requirements.
