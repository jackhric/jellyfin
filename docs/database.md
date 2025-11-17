# Jellyfin Database Architecture

## Table of Contents
- [Overview](#overview)
- [Database Technology](#database-technology)
- [Schema Design](#schema-design)
- [Entity Framework Core](#entity-framework-core)
- [Migrations](#migrations)
- [Repository Pattern](#repository-pattern)
- [Database Optimization](#database-optimization)
- [Legacy Migration](#legacy-migration)

## Overview

Jellyfin uses SQLite with Entity Framework Core for data persistence. The database stores user information, authentication tokens, activity logs, and configuration data.

### Key Characteristics
- **Database:** SQLite 3
- **ORM:** Entity Framework Core 9.0
- **Location:** `/data/jellyfin.db`
- **Tables:** 27+ tables
- **Migrations:** 74 migrations (as of current version)
- **Pattern:** Repository pattern for data access

### What's Stored in the Database

**User Data:**
- User accounts and profiles
- User permissions
- Authentication tokens (device tokens, API keys)
- User preferences
- Display preferences

**Activity & Logs:**
- Activity log entries (audit trail)
- User data (watch history, favorites, ratings)

**Media Metadata (Partial):**
- Note: Most media metadata is cached in memory and resolved from filesystem
- Database primarily stores user-specific media data

## Database Technology

### SQLite

**Why SQLite:**
- Zero-configuration embedded database
- Cross-platform compatibility
- Single file storage
- ACID compliance
- Adequate for single-server deployments
- No separate database server required

**Limitations:**
- Single-write concurrency (writer lock)
- Not suitable for multi-server clustering
- Performance degrades with extremely large datasets (millions of rows)

**Database File:**
- Path: `/data/jellyfin.db`
- SQLite version: 3.x
- Typical size: 10-100 MB (depending on usage)
- Journal mode: WAL (Write-Ahead Logging)

### Entity Framework Core 9.0

**Benefits:**
- Type-safe database access
- LINQ query support
- Automatic migration generation
- Change tracking
- Connection pooling

**Provider:** Microsoft.EntityFrameworkCore.Sqlite

## Schema Design

### Database Context

**JellyfinDbContext** (`/Jellyfin.Database.Implementations/JellyfinDbContext.cs`)

```csharp
public class JellyfinDbContext : DbContext
{
    public DbSet<User> Users { get; set; }
    public DbSet<Permission> Permissions { get; set; }
    public DbSet<Preference> Preferences { get; set; }
    public DbSet<Device> Devices { get; set; }
    public DbSet<DeviceOptions> DeviceOptions { get; set; }
    public DbSet<ApiKey> ApiKeys { get; set; }
    public DbSet<ActivityLog> ActivityLogs { get; set; }
    public DbSet<DisplayPreferences> DisplayPreferences { get; set; }
    public DbSet<ImageInfo> ImageInfos { get; set; }
    public DbSet<CustomItemDisplayPreferences> CustomItemDisplayPreferences { get; set; }
    // ... more DbSets
}
```

### Core Tables

#### User Table

**Entity:** `User` (`/Jellyfin.Data/Entities/User.cs`)

```csharp
public class User
{
    public Guid Id { get; set; }
    public string Username { get; set; }
    public string Password { get; set; }  // PBKDF2 hash
    public string? EasyPassword { get; set; }
    public string? Salt { get; set; }
    public bool MustUpdatePassword { get; set; }
    public string? AudioLanguagePreference { get; set; }
    public string? AuthenticationProviderId { get; set; }
    public string? GroupedFolders { get; set; }
    public string? InvalidLoginAttemptCount { get; set; }
    public string? SubtitleLanguagePreference { get; set; }
    public bool? RememberAudioSelections { get; set; }
    public bool? RememberSubtitleSelections { get; set; }
    public bool? EnableAutoLogin { get; set; }
    public bool? EnableLocalPassword { get; set; }
    public int? LoginAttemptsBeforeLockout { get; set; }
    public int? MaxActiveSessions { get; set; }
    public int? MaxParentalAgeRating { get; set; }
    public DateTime? LastActivityDate { get; set; }
    public DateTime? LastLoginDate { get; set; }

    // Navigation properties
    public virtual ICollection<Permission> Permissions { get; set; }
    public virtual ICollection<Preference> Preferences { get; set; }
    public virtual ICollection<AccessSchedule> AccessSchedules { get; set; }
    public virtual ICollection<Device> Devices { get; set; }
    public virtual ICollection<DisplayPreferences> DisplayPreferences { get; set; }
}
```

**SQL Schema:**
```sql
CREATE TABLE "Users" (
    "Id" TEXT NOT NULL PRIMARY KEY,
    "Username" TEXT NOT NULL UNIQUE,
    "Password" TEXT,
    "EasyPassword" TEXT,
    "Salt" TEXT,
    "MustUpdatePassword" INTEGER NOT NULL DEFAULT 0,
    "AudioLanguagePreference" TEXT,
    "AuthenticationProviderId" TEXT,
    "InvalidLoginAttemptCount" INTEGER,
    "LastActivityDate" TEXT,
    "LastLoginDate" TEXT,
    "MaxActiveSessions" INTEGER,
    -- ... more columns
);

CREATE INDEX "IX_Users_Username" ON "Users" ("Username");
```

#### Permission Table

**Entity:** `Permission` (`/Jellyfin.Data/Entities/Security/Permission.cs`)

```csharp
public class Permission
{
    public int Id { get; set; }
    public PermissionKind Kind { get; set; }
    public bool Value { get; set; }

    // Foreign key
    public Guid UserId { get; set; }
    public virtual User User { get; set; }
}
```

**SQL Schema:**
```sql
CREATE TABLE "Permissions" (
    "Id" INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    "Kind" INTEGER NOT NULL,
    "Value" INTEGER NOT NULL,
    "UserId" TEXT NOT NULL,
    FOREIGN KEY ("UserId") REFERENCES "Users" ("Id") ON DELETE CASCADE
);

CREATE INDEX "IX_Permissions_UserId_Kind" ON "Permissions" ("UserId", "Kind");
```

#### Device Table

**Entity:** `Device` (`/Jellyfin.Data/Entities/Security/Device.cs`)

```csharp
public class Device
{
    public int Id { get; set; }
    public string DeviceId { get; set; }
    public string AccessToken { get; set; }
    public string AppName { get; set; }
    public string AppVersion { get; set; }
    public string DeviceName { get; set; }
    public bool IsActive { get; set; }
    public DateTime DateCreated { get; set; }
    public DateTime DateModified { get; set; }
    public DateTime DateLastActivity { get; set; }

    // Foreign key
    public Guid UserId { get; set; }
    public virtual User User { get; set; }
}
```

**SQL Schema:**
```sql
CREATE TABLE "Devices" (
    "Id" INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    "DeviceId" TEXT NOT NULL,
    "AccessToken" TEXT NOT NULL,
    "AppName" TEXT NOT NULL,
    "AppVersion" TEXT NOT NULL,
    "DeviceName" TEXT NOT NULL,
    "IsActive" INTEGER NOT NULL DEFAULT 1,
    "DateCreated" TEXT NOT NULL,
    "DateModified" TEXT NOT NULL,
    "DateLastActivity" TEXT NOT NULL,
    "UserId" TEXT NOT NULL,
    FOREIGN KEY ("UserId") REFERENCES "Users" ("Id") ON DELETE CASCADE
);

CREATE UNIQUE INDEX "IX_Devices_AccessToken" ON "Devices" ("AccessToken");
CREATE INDEX "IX_Devices_UserId_DeviceId" ON "Devices" ("UserId", "DeviceId");
```

#### ApiKey Table

**Entity:** `ApiKey` (`/Jellyfin.Data/Entities/Security/ApiKey.cs`)

```csharp
public class ApiKey
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string AccessToken { get; set; }
    public DateTime DateCreated { get; set; }
    public DateTime? DateLastActivity { get; set; }
}
```

**SQL Schema:**
```sql
CREATE TABLE "ApiKeys" (
    "Id" INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    "Name" TEXT NOT NULL,
    "AccessToken" TEXT NOT NULL UNIQUE,
    "DateCreated" TEXT NOT NULL,
    "DateLastActivity" TEXT
);

CREATE UNIQUE INDEX "IX_ApiKeys_AccessToken" ON "ApiKeys" ("AccessToken");
```

#### ActivityLog Table

**Entity:** `ActivityLog` (`/Jellyfin.Data/Entities/ActivityLog.cs`)

```csharp
public class ActivityLog
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Overview { get; set; }
    public string ShortOverview { get; set; }
    public string Type { get; set; }
    public LogLevel LogSeverity { get; set; }
    public DateTime DateCreated { get; set; }

    // Optional user reference
    public Guid? UserId { get; set; }
}
```

**SQL Schema:**
```sql
CREATE TABLE "ActivityLogs" (
    "Id" INTEGER NOT NULL PRIMARY KEY AUTOINCREMENT,
    "Name" TEXT NOT NULL,
    "Overview" TEXT,
    "ShortOverview" TEXT,
    "Type" TEXT NOT NULL,
    "LogSeverity" INTEGER NOT NULL,
    "DateCreated" TEXT NOT NULL,
    "UserId" TEXT
);

CREATE INDEX "IX_ActivityLogs_DateCreated" ON "ActivityLogs" ("DateCreated");
```

#### DisplayPreferences Table

**Entity:** `DisplayPreferences` (`/Jellyfin.Data/Entities/DisplayPreferences.cs`)

```csharp
public class DisplayPreferences
{
    public int Id { get; set; }
    public Guid UserId { get; set; }
    public Guid ItemId { get; set; }
    public string Client { get; set; }
    public ViewType? ViewType { get; set; }
    public string SortBy { get; set; }
    public SortOrder SortOrder { get; set; }
    public string IndexBy { get; set; }
    public bool RememberIndexing { get; set; }
    public bool RememberSorting { get; set; }
    public ScrollDirection ScrollDirection { get; set; }
    public ChromeCastVersion ChromecastVersion { get; set; }
    public bool SkipForwardLength { get; set; }
    public bool SkipBackwardLength { get; set; }

    public virtual User User { get; set; }
}
```

### Complete Table List

1. **Users** - User accounts
2. **Permissions** - User permissions
3. **Preferences** - User preferences
4. **AccessSchedules** - Parental control schedules
5. **Devices** - Authentication tokens/devices
6. **DeviceOptions** - Device-specific options
7. **ApiKeys** - API keys for server-to-server auth
8. **ActivityLogs** - Audit log entries
9. **DisplayPreferences** - UI display preferences
10. **ImageInfos** - Image metadata
11. **CustomItemDisplayPreferences** - Custom item preferences
12. **HomeSection** - Dashboard home sections
13. **HomeSectionType** - Home section types
14. **__EFMigrationsHistory** - EF Core migration tracking

**Additional Tables (from plugins/extensions):**
- Plugin-specific tables
- Metadata cache tables
- Statistics tables

## Entity Framework Core

### DbContext Configuration

**Location:** `/Jellyfin.Database.Implementations/JellyfinDbContext.cs`

```csharp
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
    optionsBuilder.UseSqlite($"Data Source={_dbPath}");
}

protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    base.OnModelCreating(modelBuilder);

    // Apply entity configurations
    modelBuilder.ApplyConfiguration(new UserConfiguration());
    modelBuilder.ApplyConfiguration(new PermissionConfiguration());
    modelBuilder.ApplyConfiguration(new DeviceConfiguration());
    // ... more configurations
}
```

### Entity Configurations

**UserConfiguration** (`/Jellyfin.Database.Implementations/EntityConfigurations/UserConfiguration.cs`):

```csharp
public class UserConfiguration : IEntityTypeConfiguration<User>
{
    public void Configure(EntityTypeBuilder<User> builder)
    {
        builder.HasKey(u => u.Id);

        builder.HasIndex(u => u.Username)
            .IsUnique();

        builder.Property(u => u.Username)
            .IsRequired()
            .HasMaxLength(255);

        builder.Property(u => u.Password)
            .HasMaxLength(65535);

        builder.HasMany(u => u.Permissions)
            .WithOne(p => p.User)
            .HasForeignKey(p => p.UserId)
            .OnDelete(DeleteBehavior.Cascade);

        builder.HasMany(u => u.Devices)
            .WithOne(d => d.User)
            .HasForeignKey(d => d.UserId)
            .OnDelete(DeleteBehavior.Cascade);

        // ... more relationships
    }
}
```

### Connection Pooling

**DbContext Factory:**

```csharp
services.AddPooledDbContextFactory<JellyfinDbContext>(
    options => options.UseSqlite($"Data Source={dbPath}"),
    poolSize: 128);
```

**Benefits:**
- Reuse DbContext instances
- Reduce overhead of context creation
- Improve performance under load
- Configurable pool size

### Concurrency Handling

**Options:**
- **Optimistic Concurrency:** Use row versions/timestamps
- **Pessimistic Locking:** Database-level locks (limited in SQLite)

**Example with Optimistic Concurrency:**
```csharp
public class User
{
    [Timestamp]
    public byte[] RowVersion { get; set; }
}

// Update with concurrency check
try
{
    _dbContext.Users.Update(user);
    await _dbContext.SaveChangesAsync();
}
catch (DbUpdateConcurrencyException)
{
    // Handle conflict
}
```

## Migrations

### Migration System

**Provider:** `/Jellyfin.Database.Providers.Sqlite/`
**Location:** `/Jellyfin.Database.Providers.Sqlite/Migrations/`
**Count:** 74+ migrations

### Migration Naming Convention

```
Jellyfin.Database.Providers.Sqlite/Migrations/
  ├─ 20200101120000_InitialCreate.cs
  ├─ 20200115143000_AddDeviceTable.cs
  ├─ 20200201100000_AddActivityLog.cs
  ├─ 20210315120000_AddApiKeys.cs
  └─ ... (74 total)
```

### Example Migration

**Initial Create Migration:**

```csharp
public partial class InitialCreate : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.CreateTable(
            name: "Users",
            columns: table => new
            {
                Id = table.Column<Guid>(nullable: false),
                Username = table.Column<string>(maxLength: 255, nullable: false),
                Password = table.Column<string>(maxLength: 65535, nullable: true),
                // ... more columns
            },
            constraints: table =>
            {
                table.PrimaryKey("PK_Users", x => x.Id);
            });

        migrationBuilder.CreateIndex(
            name: "IX_Users_Username",
            table: "Users",
            column: "Username",
            unique: true);
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        migrationBuilder.DropTable(name: "Users");
    }
}
```

### Migration Execution

**Automatic Migration on Startup:**

```csharp
public async Task InitializeAsync()
{
    await using var dbContext = await _dbContextFactory.CreateDbContextAsync();

    // Apply pending migrations
    await dbContext.Database.MigrateAsync();
}
```

**Manual Migration:**
```bash
# Create new migration
dotnet ef migrations add MigrationName --project Jellyfin.Database.Providers.Sqlite

# Update database
dotnet ef database update --project Jellyfin.Database.Providers.Sqlite
```

### Migration History

**Table:** `__EFMigrationsHistory`

```sql
CREATE TABLE "__EFMigrationsHistory" (
    "MigrationId" TEXT NOT NULL PRIMARY KEY,
    "ProductVersion" TEXT NOT NULL
);
```

**Tracks Applied Migrations:**
```
20200101120000_InitialCreate
20200115143000_AddDeviceTable
20200201100000_AddActivityLog
...
```

## Repository Pattern

### Repository Interfaces

**Location:** `/MediaBrowser.Controller/Entities/`

```csharp
public interface IRepository
{
    string Name { get; }
}

public interface IReadRepository<T> : IRepository
{
    Task<T?> GetByIdAsync(Guid id);
    Task<IEnumerable<T>> GetAllAsync();
}

public interface IWriteRepository<T> : IReadRepository<T>
{
    Task CreateAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(Guid id);
}
```

### User Repository

**Interface:** `IUserRepository`

```csharp
public interface IUserRepository
{
    Task<User?> GetUserByIdAsync(Guid id);
    Task<User?> GetUserByNameAsync(string username);
    Task<IEnumerable<User>> GetUsersAsync();
    Task CreateUserAsync(User user);
    Task UpdateUserAsync(User user);
    Task DeleteUserAsync(Guid id);
}
```

**Implementation:**

```csharp
public class UserRepository : IUserRepository
{
    private readonly IDbContextFactory<JellyfinDbContext> _dbContextFactory;

    public async Task<User?> GetUserByIdAsync(Guid id)
    {
        await using var dbContext = await _dbContextFactory.CreateDbContextAsync();

        return await dbContext.Users
            .Include(u => u.Permissions)
            .Include(u => u.Preferences)
            .FirstOrDefaultAsync(u => u.Id == id);
    }

    public async Task<User?> GetUserByNameAsync(string username)
    {
        await using var dbContext = await _dbContextFactory.CreateDbContextAsync();

        return await dbContext.Users
            .Include(u => u.Permissions)
            .FirstOrDefaultAsync(u => u.Username == username);
    }

    public async Task CreateUserAsync(User user)
    {
        await using var dbContext = await _dbContextFactory.CreateDbContextAsync();

        dbContext.Users.Add(user);
        await dbContext.SaveChangesAsync();
    }
}
```

### Benefits of Repository Pattern

- **Abstraction:** Business logic doesn't depend on EF Core
- **Testability:** Easy to mock repositories
- **Consistency:** Standardized data access patterns
- **Encapsulation:** Complex queries hidden in repository

## Database Optimization

### Indexing Strategy

**Key Indexes:**

```sql
-- User indexes
CREATE UNIQUE INDEX "IX_Users_Username" ON "Users" ("Username");

-- Device indexes
CREATE UNIQUE INDEX "IX_Devices_AccessToken" ON "Devices" ("AccessToken");
CREATE INDEX "IX_Devices_UserId_DeviceId" ON "Devices" ("UserId", "DeviceId");

-- Permission indexes
CREATE INDEX "IX_Permissions_UserId_Kind" ON "Permissions" ("UserId", "Kind");

-- Activity log indexes
CREATE INDEX "IX_ActivityLogs_DateCreated" ON "ActivityLogs" ("DateCreated");

-- API key indexes
CREATE UNIQUE INDEX "IX_ApiKeys_AccessToken" ON "ApiKeys" ("AccessToken");
```

### SQLite Optimization

**WAL Mode (Write-Ahead Logging):**

```csharp
protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
{
    optionsBuilder.UseSqlite(
        $"Data Source={_dbPath}",
        options => options.CommandTimeout(120));

    // Enable WAL mode
    optionsBuilder.UseSqlite($"Data Source={_dbPath};journal_mode=WAL");
}
```

**Benefits of WAL:**
- Concurrent readers while writing
- Better performance
- More robust crash recovery

### VACUUM and ANALYZE

**OptimizeDatabaseTask** (`/Emby.Server.Implementations/ScheduledTasks/OptimizeDatabaseTask.cs`):

```csharp
public async Task ExecuteAsync(IProgress<double> progress, CancellationToken cancellationToken)
{
    await using var dbContext = await _dbContextFactory.CreateDbContextAsync();

    // Optimize database
    await dbContext.Database.ExecuteSqlRawAsync("VACUUM");
    await dbContext.Database.ExecuteSqlRawAsync("ANALYZE");
}
```

**VACUUM:**
- Reclaim unused space
- Defragment database
- Rebuild indexes

**ANALYZE:**
- Update table statistics
- Improve query planner decisions

**Scheduled:** Weekly (typically Sunday 3:00 AM)

### Query Optimization

**Best Practices:**

```csharp
// Good: Use AsNoTracking for read-only queries
var users = await dbContext.Users
    .AsNoTracking()
    .ToListAsync();

// Good: Select only needed columns
var userNames = await dbContext.Users
    .Select(u => new { u.Id, u.Username })
    .ToListAsync();

// Good: Use explicit loading
var user = await dbContext.Users.FindAsync(id);
await dbContext.Entry(user)
    .Collection(u => u.Permissions)
    .LoadAsync();

// Bad: N+1 query problem
var users = await dbContext.Users.ToListAsync();
foreach (var user in users)
{
    var permissions = user.Permissions;  // Lazy loading query per user
}

// Good: Eager loading
var users = await dbContext.Users
    .Include(u => u.Permissions)
    .ToListAsync();
```

## Legacy Migration

### Migration from library.db

**Old System:** Custom SQLite database (`library.db`)
**New System:** EF Core database (`jellyfin.db`)

### Migration Process

**Migration Task:** Executed on first startup with new database system

```
1. Detect legacy library.db
   ↓
2. Read data from old database
   ├─ Users
   ├─ UserData (watch history, favorites)
   ├─ MediaStreams
   └─ Chapters
   ↓
3. Transform to new schema
   ├─ Map old User → new User entity
   ├─ Map old Permissions → new Permission entities
   └─ Convert data types
   ↓
4. Write to new database
   ↓
5. Backup old database
   ↓
6. Mark migration complete
```

### Data Mapping

**User Migration:**
```csharp
// Old format
var legacyUser = legacyDb.Query<LegacyUser>("SELECT * FROM Users WHERE Id = ?", userId);

// Transform
var newUser = new User
{
    Id = legacyUser.Id,
    Username = legacyUser.Name,
    Password = legacyUser.Password,
    // ... map other fields
};

// Migrate permissions
foreach (var permission in legacyUser.Policy.GetPermissions())
{
    newUser.Permissions.Add(new Permission
    {
        Kind = permission.Kind,
        Value = permission.Value
    });
}

// Save to new database
await dbContext.Users.AddAsync(newUser);
await dbContext.SaveChangesAsync();
```

## Summary

Jellyfin's database architecture provides:

- **Modern ORM:** Entity Framework Core 9.0 with type-safety
- **Embedded Database:** SQLite for zero-configuration deployment
- **Schema Management:** 74+ migrations for version tracking
- **Repository Pattern:** Clean separation between data access and business logic
- **Performance:** Connection pooling, indexing, and query optimization
- **Maintenance:** Automated VACUUM and ANALYZE tasks
- **Migration Support:** Smooth migration from legacy database

The database is production-ready, well-structured, and designed for maintainability and performance within the constraints of a single-server media system.
