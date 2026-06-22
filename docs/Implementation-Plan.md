# Implementation Planning Document
## Workspace Booking Platform — Egypt

**Version:** 1.0  
**Status:** Draft — Pending Review  
**Phase:** Implementation Planning  
**Follows:** PRD v1.0 · UX Design System v1.0 · UX Wireframes v1.0

**Stack:** .NET 9 Web API · ASP.NET Core Identity · EF Core · SQL Server · Angular

---

## Table of Contents

1. [Solution Architecture](#1-solution-architecture)
2. [Backend Design](#2-backend-design)
3. [Database Design](#3-database-design)
4. [API Design](#4-api-design)
5. [Angular Architecture](#5-angular-architecture)
6. [Development Roadmap](#6-development-roadmap)

---

## 1. Solution Architecture

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT TIER                           │
│                                                             │
│   Angular SPA (Browser)                                     │
│   ┌──────────────────────────────────────────────────────┐  │
│   │  Feature Modules · Shared Components · Core Services │  │
│   │  Angular Material + Custom Design System             │  │
│   └────────────────────┬─────────────────────────────────┘  │
└────────────────────────┼────────────────────────────────────┘
                         │ HTTPS · REST · JWT Bearer
┌────────────────────────▼────────────────────────────────────┐
│                       API TIER                               │
│                                                             │
│   ASP.NET Core 9 Web API                                    │
│   ┌──────────────────────────────────────────────────────┐  │
│   │  Controllers → Services → Repositories               │  │
│   │  ASP.NET Core Identity · JWT · EF Core               │  │
│   │  AutoMapper · FluentValidation · Middleware Pipeline  │  │
│   └────────────────────┬─────────────────────────────────┘  │
└────────────────────────┼────────────────────────────────────┘
                         │ EF Core / ADO.NET
┌────────────────────────▼────────────────────────────────────┐
│                      DATA TIER                               │
│                                                             │
│   SQL Server                                                │
│   ┌──────────────────────────────────────────────────────┐  │
│   │  WorkspaceBookingDb                                   │  │
│   │  Tables · Indexes · Constraints · Migrations          │  │
│   └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────────┐
│                   STORAGE / SERVICES                         │
│                                                             │
│   Blob Storage (Azure Blob / AWS S3)  ← images             │
│   Email Service (SendGrid / SMTP)     ← transactional mail  │
│   Background Jobs (Hangfire or        ← booking expiry,     │
│   IHostedService)                       auto-complete       │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 Deployment Topology (MVP)

```
GitHub Repository
      │
      │ push / PR merge
      ▼
GitHub Actions (CI/CD)
      │
      ├── Backend Pipeline
      │   ├── dotnet restore
      │   ├── dotnet build
      │   ├── dotnet test
      │   └── deploy → Cloud Host (TBD)
      │
      └── Frontend Pipeline
          ├── npm ci
          ├── ng build --configuration production
          └── deploy → Static Hosting / CDN (TBD)
```

### 1.3 Security Boundary

- All API routes are HTTPS only. HTTP redirect enforced at the application layer.
- JWT Bearer tokens are validated on every authenticated request. No session state on the server.
- CORS policy is locked to the known Angular origin(s). Wildcard CORS is never used.
- File uploads are routed through the API, validated, and streamed to blob storage. The API never writes files to its own filesystem.
- SQL Server credentials are stored in environment variables / secrets manager — never in source code or `appsettings.json` committed to the repository.

---

## 2. Backend Design

### 2.1 Solution Structure

```
WorkspaceBooking.sln
│
├── src/
│   ├── WorkspaceBooking.API/              ← ASP.NET Core Web API project
│   │   ├── Controllers/
│   │   ├── Middleware/
│   │   ├── Extensions/                    ← IServiceCollection extension methods
│   │   ├── Filters/                       ← Action filters (validation, logging)
│   │   ├── appsettings.json
│   │   ├── appsettings.Development.json
│   │   └── Program.cs
│   │
│   ├── WorkspaceBooking.Application/      ← Business logic, use cases
│   │   ├── Common/
│   │   │   ├── Interfaces/                ← IRepository, ICurrentUser, IEmailService
│   │   │   ├── Models/                    ← Shared DTOs, PagedResult<T>
│   │   │   ├── Exceptions/                ← Domain exceptions
│   │   │   └── Mappings/                  ← AutoMapper profiles
│   │   ├── Features/
│   │   │   ├── Auth/
│   │   │   ├── Users/
│   │   │   ├── Workspaces/
│   │   │   ├── Bookings/
│   │   │   ├── Favorites/
│   │   │   ├── FloorPlans/
│   │   │   └── Admin/
│   │   └── Validators/                    ← FluentValidation validators
│   │
│   ├── WorkspaceBooking.Domain/           ← Entities, enums, domain logic
│   │   ├── Entities/
│   │   ├── Enums/
│   │   └── Events/                        ← Domain events (future)
│   │
│   └── WorkspaceBooking.Infrastructure/   ← EF Core, repositories, external services
│       ├── Persistence/
│       │   ├── AppDbContext.cs
│       │   ├── Configurations/            ← IEntityTypeConfiguration per entity
│       │   ├── Migrations/
│       │   ├── Repositories/
│       │   └── Seeders/
│       ├── Identity/                      ← ASP.NET Core Identity setup
│       ├── Services/
│       │   ├── EmailService.cs
│       │   ├── BlobStorageService.cs
│       │   └── TokenService.cs
│       └── BackgroundJobs/
│           ├── BookingExpiryJob.cs
│           └── BookingAutoCompleteJob.cs
│
└── tests/
    ├── WorkspaceBooking.UnitTests/
    └── WorkspaceBooking.IntegrationTests/
```

### 2.2 Feature Module Structure

Each feature in `Application/Features/` follows this consistent internal structure:

```
Features/Workspaces/
├── Commands/
│   ├── CreateWorkspace/
│   │   ├── CreateWorkspaceCommand.cs      ← Request DTO
│   │   ├── CreateWorkspaceHandler.cs      ← Business logic
│   │   └── CreateWorkspaceValidator.cs    ← FluentValidation rules
│   ├── UpdateWorkspace/
│   ├── SubmitForReview/
│   ├── ApproveWorkspace/                  ← Admin
│   ├── RejectWorkspace/                   ← Admin
│   └── DeactivateWorkspace/
├── Queries/
│   ├── GetWorkspaces/                     ← Browse with filters
│   ├── GetWorkspaceBySlug/
│   ├── GetWorkspacesByHost/
│   └── GetWorkspaceById/                  ← Admin
└── DTOs/
    ├── WorkspaceDto.cs                    ← Public-facing response
    ├── WorkspaceDetailDto.cs              ← Full detail response
    ├── WorkspaceSummaryDto.cs             ← Card-level response
    └── WorkspaceAdminDto.cs              ← Admin view response
```

This pattern is applied consistently across all features. Commands mutate state; queries read state. Handlers contain all business logic — controllers are thin routing layers only.

### 2.3 Domain Entities

```csharp
// Domain/Entities/User.cs
public class User : IdentityUser<Guid>
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string? Phone { get; set; }
    public string? AvatarUrl { get; set; }
    public bool IsActive { get; set; } = true;
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }

    // Navigation
    public ICollection<Workspace> OwnedWorkspaces { get; set; }
    public ICollection<Booking> Bookings { get; set; }
    public ICollection<Favorite> Favorites { get; set; }
    public ICollection<Notification> Notifications { get; set; }
}

// Domain/Entities/Workspace.cs
public class Workspace
{
    public Guid Id { get; set; }
    public Guid HostId { get; set; }
    public string Slug { get; set; }          // Immutable after creation
    public string Name { get; set; }
    public WorkspaceType Type { get; set; }
    public string Description { get; set; }
    public string? BestFor { get; set; }
    public string NotIdealFor { get; set; }   // Required per PRD
    public string? Headline { get; set; }
    public string Area { get; set; }
    public string City { get; set; }
    public string? Address { get; set; }      // Private — not in public DTOs
    public decimal? Latitude { get; set; }
    public decimal? Longitude { get; set; }
    public decimal PriceHourly { get; set; }
    public decimal? PriceHalfDay { get; set; }
    public decimal? PriceFullDay { get; set; }
    public decimal PriceWeekendMultiplier { get; set; } = 1.0m;
    public string Currency { get; set; } = "EGP";
    public int CapacityTotal { get; set; }
    public int MinBookingMinutes { get; set; } = 60;
    public int AdvanceNoticeHours { get; set; } = 2;
    public int ResponseWindowHours { get; set; } = 4;
    public CancellationPolicy CancellationPolicy { get; set; }
    public WorkspaceStatus Status { get; set; } = WorkspaceStatus.Draft;
    public string? RejectionNote { get; set; }
    public WiFiQuality? WiFiQuality { get; set; }
    public NoiseLevel? NoiseLevel { get; set; }
    public VibeLevel? VibeMorning { get; set; }
    public VibeLevel? VibeAfternoon { get; set; }
    public VibeLevel? VibeEvening { get; set; }
    public string? VibeWeekendNote { get; set; }
    public string AmenitiesJson { get; set; } = "[]";  // JSON array of strings
    public string? HouseRules { get; set; }
    public bool IsFeatured { get; set; } = false;
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }

    // Navigation
    public User Host { get; set; }
    public ICollection<WorkspaceImage> Images { get; set; }
    public ICollection<WorkspaceAvailability> AvailabilitySchedule { get; set; }
    public ICollection<AvailabilityOverride> AvailabilityOverrides { get; set; }
    public FloorPlan? FloorPlan { get; set; }
    public ICollection<Booking> Bookings { get; set; }
    public ICollection<Favorite> Favorites { get; set; }
}

// Domain/Entities/Booking.cs
public class Booking
{
    public Guid Id { get; set; }
    public Guid UserId { get; set; }
    public Guid WorkspaceId { get; set; }
    public Guid? DeskId { get; set; }
    public Guid? ZoneId { get; set; }
    public DateOnly Date { get; set; }
    public TimeOnly StartTime { get; set; }
    public TimeOnly EndTime { get; set; }
    public int DurationMinutes { get; set; }
    public decimal PriceTotal { get; set; }
    public string Currency { get; set; } = "EGP";
    public BookingStatus Status { get; set; } = BookingStatus.Pending;
    public string? UserNote { get; set; }
    public string? HostNote { get; set; }
    public CancelledBy? CancelledBy { get; set; }
    public DateTime? CancelledAt { get; set; }
    public string? CancellationReason { get; set; }
    public DateTime? ApprovedAt { get; set; }
    public DateTime? RejectedAt { get; set; }
    public DateTime? CompletedAt { get; set; }
    public DateTime? NoShowAt { get; set; }
    public DateTime? ExpiresAt { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime UpdatedAt { get; set; }

    // Navigation
    public User User { get; set; }
    public Workspace Workspace { get; set; }
    public Desk? Desk { get; set; }
    public Zone? Zone { get; set; }
}
```

### 2.4 Enums

```csharp
// Domain/Enums/
public enum UserRole { Freelancer, Host, Admin }
public enum WorkspaceType { Coworking, Cafe, Library, Rooftop, CreativeHub, StudyRoom, Other }
public enum WorkspaceStatus { Draft, PendingReview, Active, Rejected, Deactivated }
public enum CancellationPolicy { Flexible, Moderate, Strict }
public enum WiFiQuality { Basic, Fast, Fiber }
public enum NoiseLevel { Quiet, Moderate, Lively }
public enum VibeLevel { Quiet, Moderate, Busy }
public enum BookingStatus { Pending, Approved, Rejected, Cancelled, Completed, NoShow }
public enum CancelledBy { User, Host, Admin }
public enum DeskType { Desk, Lounge, BarStool, Booth, Standing, Outdoor, Other }
public enum ZoneAtmosphere { Quiet, Moderate, Collaborative, Social }
public enum ImageCategory { Hero, CommonArea, Detail, Outdoor, Other }
public enum NotificationType
{
    BookingReceived, BookingApproved, BookingRejected, BookingCancelled,
    BookingReminder, ListingApproved, ListingRejected, ListingChangesRequested
}
```

### 2.5 Repository / Service Pattern

**Pattern decision:** Generic repository + unit of work for data access, feature-specific services for business logic.

```
IRepository<T>           ← CRUD + query interface
IUnitOfWork              ← wraps DbContext, commits transactions
IWorkspaceRepository     ← extends IRepository<Workspace> with domain-specific queries
IBookingRepository       ← extends IRepository<Booking>
...

WorkspaceService         ← orchestrates repository + business rules
BookingService           ← booking lifecycle, expiry logic, conflict checking
AuthService              ← JWT generation, refresh token management
AdminService             ← approval workflows, platform management
```

**Decision rationale:** A pure CQRS/MediatR implementation adds overhead that isn't justified for MVP complexity. The handler-per-command structure in the feature folders provides the same logical separation without the MediatR registration ceremony. Services can be refactored to full MediatR in Phase 2 if command volume warrants it.

### 2.6 Authentication & Authorization Design

**Flow:**

```
POST /api/auth/register  →  Create IdentityUser + assign role
POST /api/auth/login     →  Validate credentials → issue AccessToken (JWT) + RefreshToken
POST /api/auth/refresh   →  Validate RefreshToken → issue new AccessToken
POST /api/auth/logout    →  Revoke RefreshToken (stored in DB)
```

**JWT Configuration:**
- Access token lifetime: 15 minutes
- Refresh token lifetime: 7 days, stored in `RefreshTokens` table (hashed)
- Token contains claims: `sub` (UserId), `email`, `roles[]`, `jti`
- Signing: HMAC-SHA256 with secret from environment variable

**Role management:**
- ASP.NET Core Identity roles: `Freelancer`, `Host`, `Admin`
- A user can hold multiple roles (IdentityUserRole<Guid>)
- Role assignment at registration. Host role added via `/api/host/register` endpoint.
- Admin role assigned only via direct database seed or admin promotion endpoint — no public registration.

**Authorization policies (defined in Program.cs):**
```csharp
options.AddPolicy("HostOnly",    p => p.RequireRole("Host", "Admin"));
options.AddPolicy("AdminOnly",   p => p.RequireRole("Admin"));
options.AddPolicy("Authenticated", p => p.RequireAuthenticatedUser());
```

**Resource ownership:** Enforced in the service layer using `ICurrentUserService` which exposes the authenticated user's ID from the JWT claim. Controllers pass this to services — services verify ownership before any mutation.

```csharp
public interface ICurrentUserService
{
    Guid UserId { get; }
    string Email { get; }
    IEnumerable<string> Roles { get; }
    bool IsInRole(string role);
}
```

### 2.7 Validation Strategy

**Tool:** FluentValidation, registered as a filter in the ASP.NET Core pipeline.

- Every command/request DTO has a corresponding `AbstractValidator<T>`
- Validators are registered automatically via assembly scanning
- Validation errors are caught by a global exception filter and returned as `400 Bad Request` with a structured error body
- Business rule violations (e.g. booking a slot that's already taken) are thrown as typed domain exceptions, caught by the global handler, and returned as `422 Unprocessable Entity`

```csharp
// Example validator structure
public class CreateBookingValidator : AbstractValidator<CreateBookingCommand>
{
    public CreateBookingValidator()
    {
        RuleFor(x => x.WorkspaceId).NotEmpty();
        RuleFor(x => x.Date).GreaterThanOrEqualTo(DateOnly.FromDateTime(DateTime.Today));
        RuleFor(x => x.DurationMinutes).GreaterThan(0).LessThanOrEqualTo(480);
        RuleFor(x => x.UserNote).MaximumLength(300).When(x => x.UserNote != null);
    }
}
```

### 2.8 Error Handling Strategy

**Global exception middleware** (`ExceptionHandlingMiddleware.cs`) catches all unhandled exceptions and maps them to RFC 7807 Problem Details responses.

```csharp
// Exception → HTTP Status mapping
NotFoundException           → 404 Not Found
ForbiddenException          → 403 Forbidden
ValidationException         → 400 Bad Request  (with field-level errors)
BusinessRuleException       → 422 Unprocessable Entity
ConflictException           → 409 Conflict     (e.g. slot already booked)
UnauthorizedException       → 401 Unauthorized
Exception (unhandled)       → 500 Internal Server Error (sanitized, no stack trace in prod)
```

**Standard error response body:**
```json
{
  "type": "https://workspacebooking.com/errors/not-found",
  "title": "Workspace not found",
  "status": 404,
  "detail": "No workspace with slug 'invalid-slug' was found.",
  "instance": "/api/workspaces/invalid-slug",
  "errors": {}
}
```

Validation errors include a populated `errors` object with field-level messages:
```json
{
  "status": 400,
  "title": "Validation failed",
  "errors": {
    "date": ["Booking date must be today or in the future"],
    "durationMinutes": ["Duration cannot exceed 480 minutes"]
  }
}
```

---

## 3. Database Design

### 3.1 SQL Server Schema Organization

All tables live in a single database `WorkspaceBookingDb`. Tables are organized into logical schema groups using the default `dbo` schema for MVP. A `identity` schema separation for ASP.NET Core Identity tables is recommended to keep platform tables visually distinct.

```
dbo schema (platform tables)
├── Workspaces
├── WorkspaceImages
├── WorkspaceAvailability
├── AvailabilityOverrides
├── FloorPlans
├── Zones
├── Desks
├── Bookings
├── Favorites
├── Reviews              ← defined, not surfaced in MVP UI
├── Notifications        ← defined, not surfaced in MVP UI
└── RefreshTokens

identity schema (ASP.NET Core Identity)
├── AspNetUsers          ← extended with custom columns
├── AspNetRoles
├── AspNetUserRoles
├── AspNetUserClaims
├── AspNetRoleClaims
└── AspNetUserLogins
```

### 3.2 Table Definitions

```sql
-- ─────────────────────────────────────────
-- WORKSPACES
-- ─────────────────────────────────────────
CREATE TABLE dbo.Workspaces (
    Id                      UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    HostId                  UNIQUEIDENTIFIER    NOT NULL,
    Slug                    NVARCHAR(200)       NOT NULL,
    Name                    NVARCHAR(200)       NOT NULL,
    Type                    TINYINT             NOT NULL,   -- WorkspaceType enum
    Description             NVARCHAR(MAX)       NOT NULL,
    BestFor                 NVARCHAR(MAX)       NULL,
    NotIdealFor             NVARCHAR(MAX)       NOT NULL,
    Headline                NVARCHAR(60)        NULL,
    Area                    NVARCHAR(100)       NOT NULL,
    City                    NVARCHAR(100)       NOT NULL DEFAULT 'Cairo',
    Address                 NVARCHAR(500)       NULL,
    Latitude                DECIMAL(10,8)       NULL,
    Longitude               DECIMAL(11,8)       NULL,
    PriceHourly             DECIMAL(10,2)       NOT NULL,
    PriceHalfDay            DECIMAL(10,2)       NULL,
    PriceFullDay            DECIMAL(10,2)       NULL,
    PriceWeekendMultiplier  DECIMAL(4,2)        NOT NULL DEFAULT 1.0,
    Currency                NVARCHAR(3)         NOT NULL DEFAULT 'EGP',
    CapacityTotal           INT                 NOT NULL,
    MinBookingMinutes       INT                 NOT NULL DEFAULT 60,
    AdvanceNoticeHours      INT                 NOT NULL DEFAULT 2,
    ResponseWindowHours     INT                 NOT NULL DEFAULT 4,
    CancellationPolicy      TINYINT             NOT NULL DEFAULT 0,
    Status                  TINYINT             NOT NULL DEFAULT 0,   -- Draft
    RejectionNote           NVARCHAR(MAX)       NULL,
    WiFiQuality             TINYINT             NULL,
    NoiseLevel              TINYINT             NULL,
    VibeMorning             TINYINT             NULL,
    VibeAfternoon           TINYINT             NULL,
    VibeEvening             TINYINT             NULL,
    VibeWeekendNote         NVARCHAR(500)       NULL,
    AmenitiesJson           NVARCHAR(MAX)       NOT NULL DEFAULT '[]',
    HouseRules              NVARCHAR(MAX)       NULL,
    IsFeatured              BIT                 NOT NULL DEFAULT 0,
    CreatedAt               DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),
    UpdatedAt               DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),

    CONSTRAINT PK_Workspaces PRIMARY KEY (Id),
    CONSTRAINT FK_Workspaces_Host FOREIGN KEY (HostId)
        REFERENCES identity.AspNetUsers(Id) ON DELETE RESTRICT,
    CONSTRAINT UQ_Workspaces_Slug UNIQUE (Slug)
);

-- ─────────────────────────────────────────
-- WORKSPACE IMAGES
-- ─────────────────────────────────────────
CREATE TABLE dbo.WorkspaceImages (
    Id              UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    WorkspaceId     UNIQUEIDENTIFIER    NOT NULL,
    Url             NVARCHAR(2000)      NOT NULL,
    Category        TINYINT             NOT NULL DEFAULT 4,  -- Other
    AltText         NVARCHAR(500)       NULL,
    SortOrder       INT                 NOT NULL DEFAULT 0,
    IsPrimary       BIT                 NOT NULL DEFAULT 0,
    CreatedAt       DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),

    CONSTRAINT PK_WorkspaceImages PRIMARY KEY (Id),
    CONSTRAINT FK_WorkspaceImages_Workspace FOREIGN KEY (WorkspaceId)
        REFERENCES dbo.Workspaces(Id) ON DELETE CASCADE
);

-- ─────────────────────────────────────────
-- WORKSPACE AVAILABILITY (weekly schedule)
-- ─────────────────────────────────────────
CREATE TABLE dbo.WorkspaceAvailability (
    Id              UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    WorkspaceId     UNIQUEIDENTIFIER    NOT NULL,
    DayOfWeek       TINYINT             NOT NULL,  -- 0=Sun..6=Sat
    OpenTime        TIME(0)             NOT NULL,
    CloseTime       TIME(0)             NOT NULL,
    IsOpen          BIT                 NOT NULL DEFAULT 1,
    CreatedAt       DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),

    CONSTRAINT PK_WorkspaceAvailability PRIMARY KEY (Id),
    CONSTRAINT FK_WorkspaceAvailability_Workspace FOREIGN KEY (WorkspaceId)
        REFERENCES dbo.Workspaces(Id) ON DELETE CASCADE,
    CONSTRAINT UQ_WorkspaceAvailability_Day UNIQUE (WorkspaceId, DayOfWeek)
);

-- ─────────────────────────────────────────
-- AVAILABILITY OVERRIDES (date exceptions)
-- ─────────────────────────────────────────
CREATE TABLE dbo.AvailabilityOverrides (
    Id              UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    WorkspaceId     UNIQUEIDENTIFIER    NOT NULL,
    Date            DATE                NOT NULL,
    IsBlocked       BIT                 NOT NULL DEFAULT 1,
    OpenTime        TIME(0)             NULL,
    CloseTime       TIME(0)             NULL,
    Reason          NVARCHAR(200)       NULL,
    CreatedAt       DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),

    CONSTRAINT PK_AvailabilityOverrides PRIMARY KEY (Id),
    CONSTRAINT FK_AvailabilityOverrides_Workspace FOREIGN KEY (WorkspaceId)
        REFERENCES dbo.Workspaces(Id) ON DELETE CASCADE,
    CONSTRAINT UQ_AvailabilityOverrides_Date UNIQUE (WorkspaceId, Date)
);

-- ─────────────────────────────────────────
-- FLOOR PLANS
-- ─────────────────────────────────────────
CREATE TABLE dbo.FloorPlans (
    Id              UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    WorkspaceId     UNIQUEIDENTIFIER    NOT NULL,
    Name            NVARCHAR(100)       NOT NULL DEFAULT 'Main Floor',
    Description     NVARCHAR(MAX)       NULL,
    ImageUrl        NVARCHAR(2000)      NULL,
    CreatedAt       DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),

    CONSTRAINT PK_FloorPlans PRIMARY KEY (Id),
    CONSTRAINT FK_FloorPlans_Workspace FOREIGN KEY (WorkspaceId)
        REFERENCES dbo.Workspaces(Id) ON DELETE CASCADE,
    CONSTRAINT UQ_FloorPlans_Workspace UNIQUE (WorkspaceId)
);

-- ─────────────────────────────────────────
-- ZONES
-- ─────────────────────────────────────────
CREATE TABLE dbo.Zones (
    Id              UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    FloorPlanId     UNIQUEIDENTIFIER    NOT NULL,
    Name            NVARCHAR(100)       NOT NULL,
    Description     NVARCHAR(500)       NULL,
    ColorCode       NVARCHAR(7)         NULL,
    Atmosphere      TINYINT             NOT NULL DEFAULT 0,
    SortOrder       INT                 NOT NULL DEFAULT 0,

    CONSTRAINT PK_Zones PRIMARY KEY (Id),
    CONSTRAINT FK_Zones_FloorPlan FOREIGN KEY (FloorPlanId)
        REFERENCES dbo.FloorPlans(Id) ON DELETE CASCADE
);

-- ─────────────────────────────────────────
-- DESKS
-- ─────────────────────────────────────────
CREATE TABLE dbo.Desks (
    Id              UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    ZoneId          UNIQUEIDENTIFIER    NOT NULL,
    Label           NVARCHAR(50)        NOT NULL,
    Type            TINYINT             NOT NULL DEFAULT 0,
    Notes           NVARCHAR(300)       NULL,
    IsAvailable     BIT                 NOT NULL DEFAULT 1,
    SortOrder       INT                 NOT NULL DEFAULT 0,

    CONSTRAINT PK_Desks PRIMARY KEY (Id),
    CONSTRAINT FK_Desks_Zone FOREIGN KEY (ZoneId)
        REFERENCES dbo.Zones(Id) ON DELETE CASCADE
);

-- ─────────────────────────────────────────
-- BOOKINGS
-- ─────────────────────────────────────────
CREATE TABLE dbo.Bookings (
    Id                  UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    UserId              UNIQUEIDENTIFIER    NOT NULL,
    WorkspaceId         UNIQUEIDENTIFIER    NOT NULL,
    DeskId              UNIQUEIDENTIFIER    NULL,
    ZoneId              UNIQUEIDENTIFIER    NULL,
    Date                DATE                NOT NULL,
    StartTime           TIME(0)             NOT NULL,
    EndTime             TIME(0)             NOT NULL,
    DurationMinutes     INT                 NOT NULL,
    PriceTotal          DECIMAL(10,2)       NOT NULL,
    Currency            NVARCHAR(3)         NOT NULL DEFAULT 'EGP',
    Status              TINYINT             NOT NULL DEFAULT 0,   -- Pending
    UserNote            NVARCHAR(300)       NULL,
    HostNote            NVARCHAR(300)       NULL,
    CancelledBy         TINYINT             NULL,
    CancelledAt         DATETIME2           NULL,
    CancellationReason  NVARCHAR(500)       NULL,
    ApprovedAt          DATETIME2           NULL,
    RejectedAt          DATETIME2           NULL,
    CompletedAt         DATETIME2           NULL,
    NoShowAt            DATETIME2           NULL,
    ExpiresAt           DATETIME2           NULL,
    CreatedAt           DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),
    UpdatedAt           DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),

    CONSTRAINT PK_Bookings PRIMARY KEY (Id),
    CONSTRAINT FK_Bookings_User FOREIGN KEY (UserId)
        REFERENCES identity.AspNetUsers(Id) ON DELETE RESTRICT,
    CONSTRAINT FK_Bookings_Workspace FOREIGN KEY (WorkspaceId)
        REFERENCES dbo.Workspaces(Id) ON DELETE RESTRICT,
    CONSTRAINT FK_Bookings_Desk FOREIGN KEY (DeskId)
        REFERENCES dbo.Desks(Id) ON DELETE SET NULL,
    CONSTRAINT FK_Bookings_Zone FOREIGN KEY (ZoneId)
        REFERENCES dbo.Zones(Id) ON DELETE SET NULL
);

-- ─────────────────────────────────────────
-- FAVORITES
-- ─────────────────────────────────────────
CREATE TABLE dbo.Favorites (
    Id              UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    UserId          UNIQUEIDENTIFIER    NOT NULL,
    WorkspaceId     UNIQUEIDENTIFIER    NOT NULL,
    CreatedAt       DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),

    CONSTRAINT PK_Favorites PRIMARY KEY (Id),
    CONSTRAINT FK_Favorites_User FOREIGN KEY (UserId)
        REFERENCES identity.AspNetUsers(Id) ON DELETE CASCADE,
    CONSTRAINT FK_Favorites_Workspace FOREIGN KEY (WorkspaceId)
        REFERENCES dbo.Workspaces(Id) ON DELETE CASCADE,
    CONSTRAINT UQ_Favorites_UserWorkspace UNIQUE (UserId, WorkspaceId)
);

-- ─────────────────────────────────────────
-- REVIEWS (future-ready, defined now)
-- ─────────────────────────────────────────
CREATE TABLE dbo.Reviews (
    Id              UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    BookingId       UNIQUEIDENTIFIER    NOT NULL,
    UserId          UNIQUEIDENTIFIER    NOT NULL,
    WorkspaceId     UNIQUEIDENTIFIER    NOT NULL,
    Rating          TINYINT             NOT NULL CHECK (Rating BETWEEN 1 AND 5),
    Body            NVARCHAR(MAX)       NULL,
    TagsJson        NVARCHAR(MAX)       NOT NULL DEFAULT '[]',
    IsVisible       BIT                 NOT NULL DEFAULT 1,
    CreatedAt       DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),
    UpdatedAt       DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),

    CONSTRAINT PK_Reviews PRIMARY KEY (Id),
    CONSTRAINT FK_Reviews_Booking FOREIGN KEY (BookingId)
        REFERENCES dbo.Bookings(Id) ON DELETE RESTRICT,
    CONSTRAINT FK_Reviews_User FOREIGN KEY (UserId)
        REFERENCES identity.AspNetUsers(Id) ON DELETE RESTRICT,
    CONSTRAINT FK_Reviews_Workspace FOREIGN KEY (WorkspaceId)
        REFERENCES dbo.Workspaces(Id) ON DELETE RESTRICT,
    CONSTRAINT UQ_Reviews_Booking UNIQUE (BookingId)
);

-- ─────────────────────────────────────────
-- NOTIFICATIONS (future-ready, defined now)
-- ─────────────────────────────────────────
CREATE TABLE dbo.Notifications (
    Id              UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    UserId          UNIQUEIDENTIFIER    NOT NULL,
    Type            TINYINT             NOT NULL,
    Title           NVARCHAR(200)       NOT NULL,
    Body            NVARCHAR(MAX)       NOT NULL,
    IsRead          BIT                 NOT NULL DEFAULT 0,
    ReferenceId     UNIQUEIDENTIFIER    NULL,
    ReferenceType   NVARCHAR(50)        NULL,
    CreatedAt       DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),

    CONSTRAINT PK_Notifications PRIMARY KEY (Id),
    CONSTRAINT FK_Notifications_User FOREIGN KEY (UserId)
        REFERENCES identity.AspNetUsers(Id) ON DELETE CASCADE
);

-- ─────────────────────────────────────────
-- REFRESH TOKENS
-- ─────────────────────────────────────────
CREATE TABLE dbo.RefreshTokens (
    Id              UNIQUEIDENTIFIER    NOT NULL DEFAULT NEWSEQUENTIALID(),
    UserId          UNIQUEIDENTIFIER    NOT NULL,
    TokenHash       NVARCHAR(500)       NOT NULL,
    ExpiresAt       DATETIME2           NOT NULL,
    IsRevoked       BIT                 NOT NULL DEFAULT 0,
    CreatedAt       DATETIME2           NOT NULL DEFAULT SYSUTCDATETIME(),

    CONSTRAINT PK_RefreshTokens PRIMARY KEY (Id),
    CONSTRAINT FK_RefreshTokens_User FOREIGN KEY (UserId)
        REFERENCES identity.AspNetUsers(Id) ON DELETE CASCADE
);
```

### 3.3 Index Recommendations

```sql
-- Workspace discovery (high-frequency public queries)
CREATE INDEX IX_Workspaces_Status        ON dbo.Workspaces (Status) INCLUDE (City, Area, Type, IsFeatured);
CREATE INDEX IX_Workspaces_City_Area     ON dbo.Workspaces (City, Area) WHERE Status = 2;  -- Active only
CREATE INDEX IX_Workspaces_HostId        ON dbo.Workspaces (HostId);
CREATE INDEX IX_Workspaces_Type_Status   ON dbo.Workspaces (Type, Status);
CREATE INDEX IX_Workspaces_Price         ON dbo.Workspaces (PriceHourly) WHERE Status = 2;

-- Booking availability checks (must be fast — affects UX)
CREATE INDEX IX_Bookings_Workspace_Date  ON dbo.Bookings (WorkspaceId, Date, Status)
    INCLUDE (StartTime, EndTime, DeskId);
CREATE INDEX IX_Bookings_UserId          ON dbo.Bookings (UserId, Status) INCLUDE (WorkspaceId, Date);
CREATE INDEX IX_Bookings_Status_Expires  ON dbo.Bookings (Status, ExpiresAt)
    WHERE Status = 0;  -- Pending only — for expiry job

-- Favorites
CREATE UNIQUE INDEX UQ_Favorites ON dbo.Favorites (UserId, WorkspaceId);

-- Floor plan structure
CREATE INDEX IX_Zones_FloorPlanId    ON dbo.Zones (FloorPlanId);
CREATE INDEX IX_Desks_ZoneId         ON dbo.Desks (ZoneId) WHERE IsAvailable = 1;

-- Primary image lookup (one per workspace)
CREATE UNIQUE INDEX UQ_WorkspaceImages_Primary
    ON dbo.WorkspaceImages (WorkspaceId)
    WHERE IsPrimary = 1;

-- Notifications (unread — badge count)
CREATE INDEX IX_Notifications_User_Unread
    ON dbo.Notifications (UserId, IsRead)
    WHERE IsRead = 0;

-- Refresh token validation
CREATE INDEX IX_RefreshTokens_User_Active
    ON dbo.RefreshTokens (UserId, IsRevoked)
    WHERE IsRevoked = 0;

-- Admin approval queue (sort by submission date)
CREATE INDEX IX_Workspaces_PendingReview
    ON dbo.Workspaces (CreatedAt)
    WHERE Status = 1;  -- PendingReview
```

### 3.4 EF Core Configuration Pattern

Each entity has its own `IEntityTypeConfiguration<T>` class in `Infrastructure/Persistence/Configurations/`. This keeps `AppDbContext` clean.

```csharp
// Infrastructure/Persistence/Configurations/WorkspaceConfiguration.cs
public class WorkspaceConfiguration : IEntityTypeConfiguration<Workspace>
{
    public void Configure(EntityTypeBuilder<Workspace> builder)
    {
        builder.ToTable("Workspaces");
        builder.HasKey(x => x.Id);

        builder.Property(x => x.Slug).HasMaxLength(200).IsRequired();
        builder.HasIndex(x => x.Slug).IsUnique();

        builder.Property(x => x.Name).HasMaxLength(200).IsRequired();
        builder.Property(x => x.NotIdealFor).IsRequired();
        builder.Property(x => x.PriceHourly).HasColumnType("decimal(10,2)");
        builder.Property(x => x.AmenitiesJson).HasDefaultValue("[]");

        // Slug is set once and never updated — enforced in service layer
        builder.Property(x => x.Slug).Metadata
            .SetAfterSaveBehavior(PropertySaveBehavior.Ignore);

        builder.HasOne(x => x.Host)
            .WithMany(u => u.OwnedWorkspaces)
            .HasForeignKey(x => x.HostId)
            .OnDelete(DeleteBehavior.Restrict);

        builder.HasOne(x => x.FloorPlan)
            .WithOne(f => f.Workspace)
            .HasForeignKey<FloorPlan>(f => f.WorkspaceId)
            .OnDelete(DeleteBehavior.Cascade);
    }
}
```

### 3.5 Migration Strategy

- EF Core Code-First migrations only. Raw SQL schema scripts (section 3.2) are for documentation and review — EF Core migrations are the source of truth.
- One migration per meaningful schema change. No bundling unrelated changes.
- Migrations are applied automatically on startup in `Development` environment only.
- In `Staging` and `Production`, migrations are applied via CI/CD pipeline step (`dotnet ef database update`) before the new API version is deployed — never on startup.
- Migration naming convention: `YYYYMMDD_ShortDescription` (e.g. `20260701_AddWorkspacesTable`)

### 3.6 Seed Data Strategy

```
Infrastructure/Persistence/Seeders/
├── RoleSeeder.cs          ← Seeds Freelancer, Host, Admin roles
├── AdminUserSeeder.cs     ← Seeds one admin user (credentials from env vars)
├── AreaSeeder.cs          ← Seeds Cairo neighborhoods lookup list
└── WorkspaceSeeder.cs     ← Seeds 5–10 demo workspaces for development only
```

- `RoleSeeder` and `AdminUserSeeder` run in all environments (idempotent).
- `WorkspaceSeeder` runs in `Development` only — never in production.
- All seeders check for existence before inserting (idempotent — safe to run on every startup).
- Admin user credentials (email + initial password) are read from environment variables, never hardcoded.

---

## 4. API Design

### 4.1 Request / Response Standards

**Base URL:** `/api/v1`  
**Content-Type:** `application/json` on all requests and responses  
**Authentication:** `Authorization: Bearer {accessToken}` header on all protected routes

**Successful response envelope:**
```json
{
  "data": { },
  "message": "Optional success message"
}
```

**Paginated response envelope:**
```json
{
  "data": [ ],
  "pagination": {
    "page": 1,
    "pageSize": 12,
    "totalCount": 87,
    "totalPages": 8,
    "hasNextPage": true,
    "hasPreviousPage": false
  }
}
```

**Error response** follows RFC 7807 Problem Details (defined in section 2.8).

### 4.2 Pagination / Filtering / Sorting Conventions

All list endpoints accept the following standard query parameters:

```
page        integer   default: 1
pageSize    integer   default: 12, max: 50
sortBy      string    field name, e.g. "priceHourly", "createdAt"
sortDir     string    "asc" | "desc", default: "desc"
```

Workspace browse additionally accepts:
```
q           string    keyword search (name, description, area)
city        string    filter by city
area        string    filter by neighborhood
type        string    WorkspaceType enum value
vibes       string[]  comma-separated vibe tags
amenities   string[]  comma-separated amenity keys
minPrice    decimal   minimum hourly price
maxPrice    decimal   maximum hourly price
```

Booking lists accept:
```
status      string    BookingStatus enum value
from        date      filter by date range start
to          date      filter by date range end
```

### 4.3 Endpoint Inventory

---

#### AUTH

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| POST | `/api/v1/auth/register` | Public | Register freelancer account |
| POST | `/api/v1/auth/register/host` | Public | Register host account |
| POST | `/api/v1/auth/login` | Public | Login, returns access + refresh tokens |
| POST | `/api/v1/auth/refresh` | Public | Exchange refresh token for new access token |
| POST | `/api/v1/auth/logout` | Auth | Revoke refresh token |
| POST | `/api/v1/auth/forgot-password` | Public | Send password reset email |
| POST | `/api/v1/auth/reset-password` | Public | Reset password with token |
| POST | `/api/v1/auth/verify-email` | Public | Confirm email with token |
| GET  | `/api/v1/auth/me` | Auth | Get current user profile + roles |

**Register request body:**
```json
{
  "firstName": "Sara",
  "lastName": "Kamal",
  "email": "sara@example.com",
  "password": "Str0ng!Pass",
  "phone": "01012345678"
}
```

**Login response:**
```json
{
  "data": {
    "accessToken": "eyJ...",
    "refreshToken": "abc123...",
    "expiresIn": 900,
    "user": {
      "id": "uuid",
      "firstName": "Sara",
      "lastName": "Kamal",
      "email": "sara@example.com",
      "roles": ["Freelancer"],
      "avatarUrl": null
    }
  }
}
```

---

#### USERS

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET    | `/api/v1/users/me` | Auth | Get own profile |
| PUT    | `/api/v1/users/me` | Auth | Update own profile (name, phone, avatar) |
| PUT    | `/api/v1/users/me/password` | Auth | Change password |
| POST   | `/api/v1/users/me/avatar` | Auth | Upload avatar image |

---

#### WORKSPACES (Public)

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET  | `/api/v1/workspaces` | Public | Browse active workspaces with filters |
| GET  | `/api/v1/workspaces/{slug}` | Public | Get full workspace detail by slug |
| GET  | `/api/v1/workspaces/{slug}/availability` | Public | Get time slot matrix for date range |
| GET  | `/api/v1/workspaces/{slug}/floor-plan` | Public | Get floor plan with zones and desks |

**GET /workspaces response (card summary):**
```json
{
  "data": [
    {
      "id": "uuid",
      "slug": "the-quiet-studio-maadi",
      "name": "The Quiet Studio",
      "type": "Coworking",
      "area": "Maadi",
      "city": "Cairo",
      "headline": "A quiet rooftop studio above the city noise",
      "primaryImageUrl": "https://...",
      "vibeTags": ["Quiet", "Natural Light", "WiFi"],
      "priceHourly": 80,
      "currency": "EGP",
      "noiseLevel": "Quiet",
      "isFeatured": false,
      "isOpenNow": true
    }
  ],
  "pagination": { ... }
}
```

**GET /workspaces/{slug} response (full detail — address excluded):**
```json
{
  "data": {
    "id": "uuid",
    "slug": "the-quiet-studio-maadi",
    "name": "The Quiet Studio",
    "type": "Coworking",
    "area": "Maadi",
    "city": "Cairo",
    "headline": "...",
    "description": "...",
    "bestFor": "...",
    "notIdealFor": "...",
    "amenities": ["wifi_fiber", "power_outlets", "ac", "coffee"],
    "wifiQuality": "Fiber",
    "noiseLevel": "Quiet",
    "vibeMorning": "Quiet",
    "vibeAfternoon": "Moderate",
    "vibeEvening": "Quiet",
    "vibeWeekendNote": "...",
    "priceHourly": 80,
    "priceHalfDay": 280,
    "priceFullDay": 500,
    "priceWeekendMultiplier": 1.0,
    "currency": "EGP",
    "cancellationPolicy": "Flexible",
    "responseWindowHours": 4,
    "minBookingMinutes": 60,
    "houseRules": "...",
    "images": [
      { "url": "...", "category": "Hero", "altText": "...", "isPrimary": true }
    ],
    "availability": [
      { "dayOfWeek": 1, "openTime": "08:00", "closeTime": "22:00", "isOpen": true }
    ],
    "isFeatured": false,
    "hostResponseTime": "Usually within 4 hours"
  }
}
```

**GET /workspaces/{slug}/availability:**
```
Query: from=2026-07-07&to=2026-07-13
```
```json
{
  "data": {
    "workspaceId": "uuid",
    "slots": [
      {
        "date": "2026-07-07",
        "timeSlots": [
          { "startTime": "08:00", "endTime": "09:00", "status": "Available", "seatsLeft": 8 },
          { "startTime": "09:00", "endTime": "10:00", "status": "Limited", "seatsLeft": 2 },
          { "startTime": "10:00", "endTime": "11:00", "status": "Booked", "seatsLeft": 0 }
        ]
      }
    ]
  }
}
```

---

#### HOST WORKSPACES

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET    | `/api/v1/host/workspaces` | Host | List own workspaces |
| POST   | `/api/v1/host/workspaces` | Host | Create new workspace (draft) |
| GET    | `/api/v1/host/workspaces/{id}` | Host | Get own workspace detail |
| PUT    | `/api/v1/host/workspaces/{id}` | Host | Update workspace (triggers re-review for core fields) |
| POST   | `/api/v1/host/workspaces/{id}/submit` | Host | Submit draft for admin review |
| POST   | `/api/v1/host/workspaces/{id}/deactivate` | Host | Temporarily deactivate listing |
| POST   | `/api/v1/host/workspaces/{id}/reactivate` | Host | Reactivate listing |
| POST   | `/api/v1/host/workspaces/{id}/images` | Host | Upload images (multipart/form-data) |
| DELETE | `/api/v1/host/workspaces/{id}/images/{imageId}` | Host | Delete an image |
| PUT    | `/api/v1/host/workspaces/{id}/images/reorder` | Host | Reorder images / set primary |

---

#### FLOOR PLAN (Host)

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET    | `/api/v1/host/workspaces/{id}/floor-plan` | Host | Get floor plan with zones and desks |
| PUT    | `/api/v1/host/workspaces/{id}/floor-plan` | Host | Create or replace floor plan |
| POST   | `/api/v1/host/workspaces/{id}/floor-plan/zones` | Host | Add a zone |
| PUT    | `/api/v1/host/workspaces/{id}/floor-plan/zones/{zoneId}` | Host | Update a zone |
| DELETE | `/api/v1/host/workspaces/{id}/floor-plan/zones/{zoneId}` | Host | Delete a zone |
| POST   | `/api/v1/host/workspaces/{id}/floor-plan/zones/{zoneId}/desks` | Host | Add a desk |
| PUT    | `/api/v1/host/workspaces/{id}/floor-plan/zones/{zoneId}/desks/{deskId}` | Host | Update a desk |
| DELETE | `/api/v1/host/workspaces/{id}/floor-plan/zones/{zoneId}/desks/{deskId}` | Host | Delete a desk |

---

#### AVAILABILITY (Host)

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET    | `/api/v1/host/workspaces/{id}/availability` | Host | Get weekly schedule |
| PUT    | `/api/v1/host/workspaces/{id}/availability` | Host | Replace full weekly schedule |
| GET    | `/api/v1/host/workspaces/{id}/availability/overrides` | Host | Get all date overrides |
| POST   | `/api/v1/host/workspaces/{id}/availability/overrides` | Host | Add a date override |
| DELETE | `/api/v1/host/workspaces/{id}/availability/overrides/{overrideId}` | Host | Remove a date override |

---

#### BOOKINGS

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| POST   | `/api/v1/bookings` | Auth | Submit booking request |
| GET    | `/api/v1/bookings` | Auth | List own bookings (freelancer) |
| GET    | `/api/v1/bookings/{id}` | Auth | Get booking detail |
| POST   | `/api/v1/bookings/{id}/cancel` | Auth | Cancel own booking |

**POST /api/v1/bookings request:**
```json
{
  "workspaceId": "uuid",
  "date": "2026-07-10",
  "startTime": "10:00",
  "durationMinutes": 120,
  "deskId": "uuid",
  "zoneId": "uuid",
  "userNote": "I'll need a quiet corner for focused writing."
}
```

**POST /api/v1/bookings response (201 Created):**
```json
{
  "data": {
    "id": "uuid",
    "workspaceId": "uuid",
    "workspaceName": "The Quiet Studio",
    "date": "2026-07-10",
    "startTime": "10:00",
    "endTime": "12:00",
    "durationMinutes": 120,
    "priceTotal": 160,
    "currency": "EGP",
    "status": "Pending",
    "expiresAt": "2026-07-09T14:00:00Z",
    "cancellationPolicy": "Flexible",
    "createdAt": "2026-07-09T10:00:00Z"
  }
}
```

---

#### HOST BOOKING REQUESTS

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET    | `/api/v1/host/bookings` | Host | List all requests for own workspaces |
| GET    | `/api/v1/host/bookings/{id}` | Host | Get booking request detail |
| POST   | `/api/v1/host/bookings/{id}/approve` | Host | Approve booking request |
| POST   | `/api/v1/host/bookings/{id}/reject` | Host | Reject booking request |
| POST   | `/api/v1/host/bookings/{id}/no-show` | Host | Mark booking as no-show |

**POST /host/bookings/{id}/reject request:**
```json
{
  "reason": "SlotUnavailable",
  "note": "That slot was just filled by another guest."
}
```

**POST /host/bookings/{id}/approve** — no body required; returns updated booking object.

---

#### FAVORITES

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET    | `/api/v1/favorites` | Auth | List saved workspaces |
| POST   | `/api/v1/favorites/{workspaceId}` | Auth | Save a workspace |
| DELETE | `/api/v1/favorites/{workspaceId}` | Auth | Remove a workspace from favorites |

---

#### ADMIN

| Method | Route | Auth | Description |
|--------|-------|------|-------------|
| GET    | `/api/v1/admin/dashboard` | Admin | Platform overview stats |
| GET    | `/api/v1/admin/users` | Admin | List all users (paginated, filterable) |
| GET    | `/api/v1/admin/users/{id}` | Admin | Get user detail |
| POST   | `/api/v1/admin/users/{id}/suspend` | Admin | Suspend user account |
| POST   | `/api/v1/admin/users/{id}/activate` | Admin | Activate user account |
| GET    | `/api/v1/admin/workspaces` | Admin | List all workspaces (all statuses) |
| GET    | `/api/v1/admin/workspaces/pending` | Admin | List pending review queue |
| GET    | `/api/v1/admin/workspaces/{id}` | Admin | Get workspace detail (includes address) |
| POST   | `/api/v1/admin/workspaces/{id}/approve` | Admin | Approve listing |
| POST   | `/api/v1/admin/workspaces/{id}/request-changes` | Admin | Request changes with feedback |
| POST   | `/api/v1/admin/workspaces/{id}/reject` | Admin | Reject listing |
| POST   | `/api/v1/admin/workspaces/{id}/deactivate` | Admin | Force-deactivate any listing |
| GET    | `/api/v1/admin/bookings` | Admin | List all bookings |
| GET    | `/api/v1/admin/bookings/{id}` | Admin | Get booking detail |
| POST   | `/api/v1/admin/bookings/{id}/cancel` | Admin | Cancel any booking |

**POST /admin/workspaces/{id}/request-changes:**
```json
{
  "feedbackItems": [
    { "section": "Photos", "comment": "Please add an outdoor area photo." },
    { "section": "Description", "comment": "The 'Not ideal for' field is missing." }
  ],
  "generalNote": "Please address the above items and resubmit."
}
```

### 4.4 Authentication Flow (Sequence)

```
Client                          API
  │                              │
  │── POST /auth/login ─────────►│
  │                              │ Validate credentials
  │                              │ Generate AccessToken (JWT, 15min)
  │                              │ Generate RefreshToken (random, hashed in DB)
  │◄── { accessToken,            │
  │      refreshToken } ─────────│
  │                              │
  │── GET /workspaces ──────────►│
  │   Authorization: Bearer JWT  │ Validate JWT signature + expiry
  │◄── 200 workspaces ───────────│
  │                              │
  │  [JWT expires after 15min]   │
  │                              │
  │── POST /auth/refresh ───────►│
  │   { refreshToken }           │ Look up hashed token in DB
  │                              │ Verify not revoked, not expired
  │                              │ Issue new AccessToken + rotate RefreshToken
  │◄── { accessToken,            │
  │      refreshToken } ─────────│
  │                              │
  │── POST /auth/logout ────────►│
  │   Authorization: Bearer JWT  │ Mark RefreshToken as revoked in DB
  │◄── 204 No Content ───────────│
```

### 4.5 Booking Workflow API Sequence

```
Client                          API                         Background Job
  │                              │                               │
  │ GET /workspaces/{slug}/       │                               │
  │     availability?from=&to=   │                               │
  │─────────────────────────────►│ Query bookings for date range │
  │◄── slot matrix ──────────────│                               │
  │                              │                               │
  │ POST /bookings               │                               │
  │ { workspaceId, date,         │                               │
  │   startTime, duration... }   │                               │
  │─────────────────────────────►│                               │
  │                              │ Validate slot not conflicting │
  │                              │ Calculate price (lock it)     │
  │                              │ Set ExpiresAt = now + window  │
  │                              │ Status = Pending              │
  │◄── 201 { booking: Pending } ─│                               │
  │                              │                               │
  │               [Host receives notification]                    │
  │                              │                               │
  │ POST /host/bookings/{id}/     │                               │
  │      approve                 │                               │
  │─────────────────────────────►│                               │
  │                              │ Status = Approved             │
  │                              │ Set ApprovedAt                │
  │                              │ Hard-lock slot                │
  │◄── 200 { booking: Approved }─│                               │
  │                              │                               │
  │               [User receives confirmation notification]       │
  │                              │                               │
  │      [session end time passes]│                               │
  │                              │                               │
  │                              │◄── Run every 5 minutes ───────│
  │                              │    Find Approved bookings     │
  │                              │    where Date+EndTime < now   │
  │                              │    Status → Completed         │
  │                              │                               │
  │                              │    Find Pending bookings      │
  │                              │    where ExpiresAt < now      │
  │                              │    Status → Cancelled         │
  │                              │    Notify user of expiry      │
```

---

## 5. Angular Architecture

### 5.1 Folder Structure

```
workspace-booking-app/
├── src/
│   ├── app/
│   │   ├── core/                        ← Singleton services, guards, interceptors
│   │   │   ├── auth/
│   │   │   │   ├── auth.service.ts
│   │   │   │   ├── token.service.ts
│   │   │   │   └── auth.models.ts
│   │   │   ├── interceptors/
│   │   │   │   ├── auth.interceptor.ts
│   │   │   │   └── error.interceptor.ts
│   │   │   ├── guards/
│   │   │   │   ├── auth.guard.ts
│   │   │   │   ├── host.guard.ts
│   │   │   │   ├── admin.guard.ts
│   │   │   │   └── guest.guard.ts
│   │   │   ├── services/
│   │   │   │   ├── api.service.ts       ← Base HTTP wrapper
│   │   │   │   └── notification.service.ts
│   │   │   └── core.module.ts           ← forRoot(), imported once in AppModule
│   │   │
│   │   ├── shared/                      ← Dumb components, pipes, directives
│   │   │   ├── components/
│   │   │   │   ├── space-card/
│   │   │   │   ├── vibe-tag/
│   │   │   │   ├── status-badge/
│   │   │   │   ├── skeleton-card/
│   │   │   │   ├── empty-state/
│   │   │   │   ├── time-slot-matrix/
│   │   │   │   ├── floor-plan-viewer/
│   │   │   │   ├── vibe-monitor/
│   │   │   │   ├── booking-summary-panel/
│   │   │   │   ├── image-gallery/
│   │   │   │   ├── pagination/
│   │   │   │   ├── confirm-dialog/
│   │   │   │   └── image-uploader/
│   │   │   ├── pipes/
│   │   │   │   ├── egp-currency.pipe.ts
│   │   │   │   ├── booking-status-label.pipe.ts
│   │   │   │   └── time-ago.pipe.ts
│   │   │   ├── directives/
│   │   │   │   └── scroll-to.directive.ts
│   │   │   ├── models/                  ← Shared TypeScript interfaces
│   │   │   │   ├── workspace.model.ts
│   │   │   │   ├── booking.model.ts
│   │   │   │   ├── user.model.ts
│   │   │   │   ├── floor-plan.model.ts
│   │   │   │   └── api-response.model.ts
│   │   │   └── shared.module.ts
│   │   │
│   │   ├── features/                    ← Lazy-loaded feature modules
│   │   │   ├── home/
│   │   │   │   ├── home.component.ts
│   │   │   │   ├── mood-selector/
│   │   │   │   ├── featured-spaces/
│   │   │   │   └── home.module.ts
│   │   │   │
│   │   │   ├── browse/
│   │   │   │   ├── browse.component.ts
│   │   │   │   ├── filter-sidebar/
│   │   │   │   ├── filter-drawer/       ← Mobile version
│   │   │   │   ├── browse.service.ts
│   │   │   │   └── browse.module.ts
│   │   │   │
│   │   │   ├── space-detail/
│   │   │   │   ├── space-detail.component.ts
│   │   │   │   ├── space-about/
│   │   │   │   ├── space-amenities/
│   │   │   │   ├── space-pricing/
│   │   │   │   ├── space-hours/
│   │   │   │   ├── sticky-booking-panel/
│   │   │   │   ├── space-detail.service.ts
│   │   │   │   └── space-detail.module.ts
│   │   │   │
│   │   │   ├── booking/
│   │   │   │   ├── booking-request/
│   │   │   │   ├── booking-confirmation/
│   │   │   │   ├── booking.service.ts
│   │   │   │   └── booking.module.ts
│   │   │   │
│   │   │   ├── my-bookings/
│   │   │   │   ├── my-bookings.component.ts
│   │   │   │   ├── booking-detail/
│   │   │   │   └── my-bookings.module.ts
│   │   │   │
│   │   │   ├── saved-spaces/
│   │   │   │   ├── saved-spaces.component.ts
│   │   │   │   └── saved-spaces.module.ts
│   │   │   │
│   │   │   ├── auth/
│   │   │   │   ├── login/
│   │   │   │   ├── register/
│   │   │   │   ├── register-host/
│   │   │   │   ├── forgot-password/
│   │   │   │   ├── reset-password/
│   │   │   │   └── auth.module.ts
│   │   │   │
│   │   │   ├── settings/
│   │   │   │   ├── profile/
│   │   │   │   ├── password/
│   │   │   │   └── settings.module.ts
│   │   │   │
│   │   │   ├── host/
│   │   │   │   ├── host-landing/
│   │   │   │   ├── host-dashboard/
│   │   │   │   ├── host-workspaces/
│   │   │   │   ├── listing-builder/     ← 9-step wizard
│   │   │   │   │   ├── step-basic-info/
│   │   │   │   │   ├── step-about/
│   │   │   │   │   ├── step-photos/
│   │   │   │   │   ├── step-amenities/
│   │   │   │   │   ├── step-floor-plan/
│   │   │   │   │   ├── step-pricing/
│   │   │   │   │   ├── step-availability/
│   │   │   │   │   ├── step-vibe/
│   │   │   │   │   ├── step-preview/
│   │   │   │   │   └── listing-builder.component.ts
│   │   │   │   ├── availability-manager/
│   │   │   │   ├── booking-requests/
│   │   │   │   └── host.module.ts
│   │   │   │
│   │   │   └── admin/
│   │   │       ├── admin-dashboard/
│   │   │       ├── admin-users/
│   │   │       ├── admin-hosts/
│   │   │       ├── admin-workspaces/
│   │   │       │   ├── approval-queue/
│   │   │       │   └── listing-review/
│   │   │       ├── admin-bookings/
│   │   │       └── admin.module.ts
│   │   │
│   │   ├── layout/
│   │   │   ├── header/
│   │   │   ├── footer/
│   │   │   ├── bottom-tab-bar/
│   │   │   ├── host-header/
│   │   │   ├── admin-sidebar/
│   │   │   └── layout.module.ts
│   │   │
│   │   ├── app-routing.module.ts
│   │   ├── app.component.ts
│   │   └── app.module.ts
│   │
│   ├── assets/
│   │   ├── fonts/
│   │   ├── icons/
│   │   └── images/
│   │
│   ├── environments/
│   │   ├── environment.ts
│   │   └── environment.prod.ts
│   │
│   └── styles/
│       ├── _variables.scss              ← Design token CSS variables
│       ├── _typography.scss
│       ├── _spacing.scss
│       ├── _colors.scss
│       ├── _components.scss             ← Global component overrides
│       ├── _material-theme.scss         ← Angular Material custom theme
│       └── styles.scss                  ← Root import
│
├── angular.json
├── package.json
└── tsconfig.json
```

### 5.2 Core / Shared / Feature Module Responsibilities

**CoreModule** (imported once in `AppModule`, never in feature modules):
- `AuthService` — login, logout, token management, current user state
- `TokenService` — store/retrieve/clear tokens (localStorage)
- `AuthInterceptor` — attaches `Authorization: Bearer` header to all API calls
- `ErrorInterceptor` — handles 401 (trigger refresh), 403, 500 centrally
- Route guards
- `NotificationService` — toast/snackbar notifications (wraps Angular Material `MatSnackBar`)

**SharedModule** (imported in any feature module that needs it):
- All dumb/presentational components (space card, skeleton, status badge, etc.)
- All pipes and directives
- All shared TypeScript models/interfaces
- Re-exports `CommonModule`, `ReactiveFormsModule`, `RouterModule`, key Angular Material modules

**Feature Modules** — each is lazy-loaded, self-contained:
- Has its own routing (`feature-routing.module.ts`)
- Has its own smart (container) components
- Has its own feature service(s) for API calls specific to that feature
- Imports `SharedModule` for common components

### 5.3 State Management Approach

**Decision: Angular Signals + Services (no NgRx for MVP)**

NgRx adds significant boilerplate and learning overhead that is not justified for MVP scope. The state requirements are manageable with:

- **Signal-based services** for reactive state slices that multiple components share:
  - `AuthStateService` — current user, roles, isAuthenticated (signal)
  - `FavoritesStateService` — set of saved workspace IDs (signal, synced to API on change)
  - `BookingContextService` — booking-in-progress state (persists through auth interrupt)
  - `CartStateService` — selected slot, duration, seat preference during booking flow

- **Component-level state** with `signal()` for local UI state (loading, error, filters)

- **RxJS** for API calls (HttpClient returns Observables), converted to signals at component boundary with `toSignal()`

NgRx should be evaluated at Phase 2 when cross-feature state complexity grows. The service abstraction layer means migration will be surgical rather than a full rewrite.

**BookingContextService** (critical — preserves booking state through auth interrupt):
```typescript
@Injectable({ providedIn: 'root' })
export class BookingContextService {
  private context = signal<BookingContext | null>(null);

  readonly activeBooking = this.context.asReadonly();

  setContext(ctx: BookingContext): void {
    this.context.set(ctx);
    sessionStorage.setItem('bookingContext', JSON.stringify(ctx));
  }

  restoreFromSession(): void {
    const saved = sessionStorage.getItem('bookingContext');
    if (saved) this.context.set(JSON.parse(saved));
  }

  clear(): void {
    this.context.set(null);
    sessionStorage.removeItem('bookingContext');
  }
}
```

### 5.4 Route Structure

```typescript
// app-routing.module.ts
const routes: Routes = [
  // Public
  { path: '', loadChildren: () => import('./features/home/home.module') },
  { path: 'spaces', loadChildren: () => import('./features/browse/browse.module') },
  { path: 'spaces/:slug', loadChildren: () => import('./features/space-detail/space-detail.module') },
  { path: 'spaces/:slug/book', loadChildren: () => import('./features/booking/booking.module'),
    canActivate: [AuthGuard] },

  // Auth
  { path: 'login', loadChildren: () => import('./features/auth/auth.module'),
    canActivate: [GuestGuard] },
  { path: 'register', loadChildren: () => import('./features/auth/auth.module'),
    canActivate: [GuestGuard] },
  { path: 'register/host', loadChildren: () => import('./features/auth/auth.module'),
    canActivate: [GuestGuard] },
  { path: 'forgot-password', loadChildren: () => import('./features/auth/auth.module') },
  { path: 'reset-password', loadChildren: () => import('./features/auth/auth.module') },

  // Freelancer (authenticated)
  { path: 'dashboard', loadChildren: () => import('./features/my-bookings/my-bookings.module'),
    canActivate: [AuthGuard] },
  { path: 'my-bookings', loadChildren: () => import('./features/my-bookings/my-bookings.module'),
    canActivate: [AuthGuard] },
  { path: 'saved-spaces', loadChildren: () => import('./features/saved-spaces/saved-spaces.module'),
    canActivate: [AuthGuard] },
  { path: 'settings', loadChildren: () => import('./features/settings/settings.module'),
    canActivate: [AuthGuard] },

  // Host
  { path: 'host', loadChildren: () => import('./features/host/host.module') },
  // Note: /host is public (landing page). HostGuard is applied inside host.module routes.

  // Admin
  { path: 'admin', loadChildren: () => import('./features/admin/admin.module'),
    canActivate: [AdminGuard] },

  // Fallback
  { path: '**', redirectTo: '' }
];
```

### 5.5 Guards and Interceptors

**Guards:**

```typescript
// AuthGuard — requires any authenticated user
canActivate(): boolean {
  if (this.authService.isAuthenticated()) return true;
  // Preserve current URL as returnUrl
  this.router.navigate(['/login'], { queryParams: { returnUrl: this.router.url } });
  return false;
}

// GuestGuard — redirects authenticated users away from login/register
canActivate(): boolean {
  if (!this.authService.isAuthenticated()) return true;
  this.router.navigate(['/dashboard']);
  return false;
}

// HostGuard — requires HOST or ADMIN role
canActivate(): boolean {
  if (this.authService.hasRole('Host') || this.authService.hasRole('Admin')) return true;
  this.router.navigate(['/']);
  return false;
}

// AdminGuard — requires ADMIN role
canActivate(): boolean {
  if (this.authService.hasRole('Admin')) return true;
  this.router.navigate(['/']);
  return false;
}
```

**Interceptors:**

```typescript
// AuthInterceptor
// Attaches Bearer token to every outgoing request
// Skips auth-prefixed endpoints (/auth/login, /auth/register, etc.)

// ErrorInterceptor
// 401 → attempt silent token refresh via /auth/refresh
//       if refresh fails → logout + redirect to /login with returnUrl
// 403 → show "Access denied" notification + redirect to home
// 500 → show generic error notification (never expose server detail)
// Network error → show "Connection problem" notification
```

**Token Refresh Logic (ErrorInterceptor):**
```
Request fails with 401
→ Is a refresh already in progress?
  Yes → Queue this request, wait for refresh to complete, then retry
  No  → Start refresh:
        POST /auth/refresh
        Success → Store new tokens, retry all queued requests
        Failure → Logout, clear tokens, redirect /login
```

This queuing pattern prevents multiple simultaneous refresh calls when several requests expire at the same time.

### 5.6 Reusable Component Inventory

| Component | Location | Inputs | Description |
|---|---|---|---|
| `SpaceCardComponent` | shared | `workspace`, `isSaved` | Browse feed card, emits `saved/unsaved` |
| `SpaceCardCompactComponent` | shared | `workspace` | Horizontal compact card for saved/similar |
| `SkeletonCardComponent` | shared | `count`, `variant` | Shimmer placeholder, matches card dimensions |
| `EmptyStateComponent` | shared | `icon`, `title`, `message`, `ctaLabel`, `ctaRoute` | Reusable empty state block |
| `StatusBadgeComponent` | shared | `status: BookingStatus \| WorkspaceStatus` | Color-coded status pill |
| `VibeTagComponent` | shared | `label` | Pill tag, design system styled |
| `TimeSlotMatrixComponent` | shared | `slots`, `selectedSlot` | Full matrix, emits `slotSelected` |
| `FloorPlanViewerComponent` | shared | `floorPlan`, `selectedDeskId` | Zone + seat viewer, emits `deskSelected` |
| `VibeMonitorComponent` | shared | `morning`, `afternoon`, `evening`, `currentHour` | Ambient vibe indicator |
| `BookingSummaryPanelComponent` | shared | `workspace`, `slot`, `seat` | Slide-in booking summary, emits `confirmed` |
| `ImageGalleryComponent` | shared | `images` | Fullscreen overlay gallery |
| `ImageUploaderComponent` | shared | `category`, `maxFiles` | Drag-drop + preview, emits `uploaded` |
| `PaginationComponent` | shared | `pagination` | Page controls, emits `pageChanged` |
| `ConfirmDialogComponent` | shared | `title`, `message`, `confirmLabel` | Reusable confirm modal |
| `FilterSidebarComponent` | browse | `filters`, `resultCount` | Desktop filter panel, emits `filtersChanged` |
| `FilterDrawerComponent` | browse | `filters`, `resultCount` | Mobile bottom sheet filter |
| `MoodSelectorComponent` | home | — | 4-option mood card grid, emits `moodSelected` |
| `ListingBuilderStepperComponent` | host | `currentStep`, `completedSteps` | Wizard progress indicator |
| `AvailabilityCalendarComponent` | host | `schedule`, `overrides`, `bookings` | Full calendar view |
| `BookingRequestCardComponent` | host | `booking` | Inbox card with accept/decline, emits `action` |
| `AdminQueueItemComponent` | admin | `workspace`, `urgency` | Queue row with SLA indicator |

### 5.7 Angular Material Usage

Angular Material is used selectively for complex interactive components where building from scratch would add risk without UX benefit. All Material components are themed to match the design system tokens via a custom Material theme in `_material-theme.scss`.

**Used:**
- `MatDialog` — for confirm dialogs, reject modal, request-changes modal
- `MatBottomSheet` — for mobile filter drawer, booking summary panel
- `MatSnackBar` — for toast notifications (success, error, info)
- `MatDatepicker` — for date selection in availability manager
- `MatProgressSpinner` — for button loading states
- `MatTooltip` — for icon-only buttons and truncated text
- `MatMenu` — for header profile dropdown
- `MatCheckbox`, `MatRadioButton`, `MatSlider` — for filter controls and form inputs
- `MatTabGroup` — for mobile section tabs on space detail page

**Not used (custom implementations instead):**
- Card, Button, Input — fully custom to match design system exactly
- Navigation (Header, Bottom Tab Bar) — custom
- Table — custom data tables for admin (simpler, more controllable)

---

## 6. Development Roadmap

### 6.1 Sprint Overview

**Sprint duration:** 2 weeks  
**Total MVP sprints:** 8 (16 weeks)  
**Team assumption:** 2 full-stack developers (or 1 backend + 1 frontend)

| Sprint | Theme | Deliverables |
|---|---|---|
| S1 | Foundation | Solution setup, DB schema, Auth API + Angular shell |
| S2 | Workspace Core | Workspace CRUD, image upload, public browse API + Angular browse |
| S3 | Space Detail | Floor plan, availability, vibe — API + Angular space detail page |
| S4 | Booking Flow | Full booking lifecycle API + Angular booking flow |
| S5 | Host Dashboard | Host dashboard, listing builder, availability manager |
| S6 | Admin Panel | Admin dashboard, listing approval queue, user/host management |
| S7 | Polish & Integration | Saved spaces, my bookings, background jobs, error handling |
| S8 | QA & Launch Prep | Testing, accessibility, CI/CD pipeline, seed data, deployment |

---

### 6.2 Sprint Detail

#### Sprint 1 — Foundation (Weeks 1–2)

**Backend:**
- Solution scaffold (4 projects: API, Application, Domain, Infrastructure)
- SQL Server database creation, EF Core setup, `AppDbContext`
- ASP.NET Core Identity configuration (custom `User` entity)
- All migrations for the complete schema (create all tables upfront)
- Role seeder, admin user seeder
- JWT + Refresh Token implementation (`TokenService`, `AuthService`)
- Auth endpoints: `/register`, `/register/host`, `/login`, `/refresh`, `/logout`
- `ExceptionHandlingMiddleware`, `ICurrentUserService`
- CORS configuration, HTTPS enforcement
- Swagger/OpenAPI setup with JWT support

**Frontend:**
- Angular project scaffold (`ng new workspace-booking-app --style=scss --routing`)
- CoreModule, SharedModule, layout components skeleton
- Angular Material installation + custom theme (`_material-theme.scss`)
- Design system tokens (`_variables.scss`, `_colors.scss`, `_typography.scss`)
- Environment files (`environment.ts`, `environment.prod.ts`)
- `AuthService`, `TokenService`, `AuthInterceptor`, `ErrorInterceptor`
- Auth feature module: Login page, Register page, Register Host page
- `AuthGuard`, `GuestGuard`, `HostGuard`, `AdminGuard`
- App routing shell, Header component (public variant)

**Definition of Done S1:**
- User can register as freelancer and host
- User can login and receive JWT + refresh token
- Token refresh works silently in the Angular interceptor
- All tables exist in the database

---

#### Sprint 2 — Workspace Core (Weeks 3–4)

**Backend:**
- `WorkspaceService`, `IWorkspaceRepository`
- Host workspace CRUD endpoints (create, read, update, submit for review)
- Image upload endpoint (validate file type/size, stream to blob storage)
- Public browse endpoint with filters (area, type, vibe tags, price range, pagination)
- Public workspace detail endpoint (address excluded from response)
- Slug auto-generation utility (name → kebab-case, uniqueness check)
- `WorkspaceSummaryDto`, `WorkspaceDetailDto`

**Frontend:**
- `SpaceCardComponent`, `SkeletonCardComponent`, `EmptyStateComponent`
- `VibeTagComponent`, `StatusBadgeComponent`
- Browse feature module: browse page, filter sidebar (desktop), filter drawer (mobile, Material bottom sheet)
- `BrowseService` wired to API
- Homepage feature module: mood selector, featured spaces section
- `ImageUploaderComponent` (drag-drop, preview, progress)
- Authenticated header variant

**Definition of Done S2:**
- Public user can browse and filter active workspaces
- Host can create a workspace and upload images
- Browse page displays real data with skeleton loading states

---

#### Sprint 3 — Space Detail (Weeks 5–6)

**Backend:**
- Floor plan API (create/update zones and desks)
- Availability schedule API (weekly schedule + overrides)
- Time slot availability computation endpoint (query date range, derive slot states from bookings + schedule)
- Vibe pattern storage (already on Workspace entity — ensure it's included in detail response)
- `FloorPlanDto`, `ZoneDto`, `DeskDto`, `SlotMatrixDto`

**Frontend:**
- Space detail feature module (full page)
- `FloorPlanViewerComponent` with zone tap → seat selection, fullscreen mobile overlay
- `TimeSlotMatrixComponent` with slot states, cell tap, booking summary panel trigger
- `VibeMonitorComponent` with ambient animation
- `BookingSummaryPanelComponent` (desktop slide-in, mobile bottom sheet)
- `ImageGalleryComponent` (fullscreen overlay)
- Sticky booking panel (desktop) + sticky bottom bar (mobile)
- Mobile section tabs (sticky, scroll-driven)

**Definition of Done S3:**
- Space detail page renders full content from API
- Floor plan viewer shows zones and seats with correct availability states
- Time slot matrix shows real availability, updates on date navigation
- Booking summary panel opens on slot selection with live price calculation

---

#### Sprint 4 — Booking Flow (Weeks 7–8)

**Backend:**
- `BookingService` with full lifecycle:
  - Slot conflict check (no overlapping approved/pending bookings for desk)
  - Price calculation + lock at creation time
  - `ExpiresAt` computation from workspace `ResponseWindowHours`
  - Status transitions: approve, reject, cancel, complete, no-show
- All booking endpoints (POST /bookings, GET /bookings, GET /bookings/{id}, POST cancel)
- Host booking request endpoints (list, detail, approve, reject, no-show)
- `BookingExpiryJob` (IHostedService, runs every 5 minutes, transitions expired Pending → Cancelled)
- `BookingAutoCompleteJob` (runs every 5 minutes, transitions past Approved → Completed)
- Email notifications (SendGrid or SMTP): booking received, approved, rejected, cancelled, expired

**Frontend:**
- Booking feature module: booking request page, booking confirmation page
- `BookingContextService` — persist booking state through auth interrupt
- Auth interrupt flow: detect unauthenticated state at "Continue to Book", show login modal, restore context after auth
- My bookings feature module: booking list, booking detail, cancel booking (confirm dialog)
- `BookingRequestCardComponent` (host inbox)
- `PaginationComponent`

**Definition of Done S4:**
- Full booking request → approval → cancellation flow works end-to-end
- Booking context is preserved through login interrupt
- Background jobs expire pending bookings and auto-complete past bookings
- Email notifications fire on all status transitions

---

#### Sprint 5 — Host Dashboard (Weeks 9–10)

**Backend:**
- Host dashboard stats endpoint (pending count, this-week confirmed, this-month completed, active listings count)
- Listing builder save-as-draft support (all 9 steps, partial saves)
- Availability manager full implementation (override create/delete, conflict warning)
- Host listing list + edit endpoints

**Frontend:**
- Host feature module: full host dashboard
- Listing builder wizard (9-step stepper component + all step sub-components)
- Step navigator with completion tracking
- Availability manager with `AvailabilityCalendarComponent`
- Host booking requests inbox with accept/decline inline actions
- Booking request detail modal/page
- Expiry countdown on pending request cards
- Host header + profile menu with "Switch to Browsing"
- Host bottom tab bar (mobile)

**Definition of Done S5:**
- Host can complete the full 9-step listing builder and submit for review
- Host can manage availability (weekly schedule + date overrides)
- Host can accept and decline booking requests from the inbox
- Accept/decline are reflected immediately in the UI

---

#### Sprint 6 — Admin Panel (Weeks 11–12)

**Backend:**
- Admin dashboard stats endpoint
- Admin workspace list (all statuses) + pending queue
- Approve / request-changes / reject endpoints
- Admin user list, user detail, suspend/activate
- Admin booking list + detail + cancel
- Re-review flow (resubmission flag on workspace)

**Frontend:**
- Admin feature module: full admin panel
- Admin sidebar navigation
- Admin dashboard with stats and quick actions
- Listing approval queue with SLA urgency indicators
- Listing review screen: full preview + checklist sidebar + decision panel
- Request changes modal (section-by-section inline feedback)
- Reject modal (preset reasons)
- User management table with suspend/activate
- Admin booking overview table

**Definition of Done S6:**
- Admin can review, approve, request changes on, and reject workspace listings
- Approved listings immediately appear in the public browse feed
- Admin can suspend users and cancel bookings

---

#### Sprint 7 — Polish & Integration (Weeks 13–14)

**All teams:**
- Saved spaces feature: full save/unsave/list with database persistence
- `FavoritesStateService` wired to API (optimistic UI updates)
- Complete empty states for every screen (per wireframe specs)
- Complete error states for every screen
- Loading skeleton states for all data-fetching screens
- 404 and generic error pages
- Password reset flow (forgot password + reset via email link)
- Email verification flow
- Account settings (profile update, password change)
- Responsive QA pass: every screen at 375px, 768px, 1280px
- CORS, environment variables, secrets management audit
- API response consistency audit (all endpoints return correct envelopes)

**Definition of Done S7:**
- All MVP screens are feature-complete
- No broken empty or error states
- Responsive behavior verified at all three breakpoints

---

#### Sprint 8 — QA & Launch Prep (Weeks 15–16)

- Unit tests for critical backend services: `BookingService` (conflict check, price lock, lifecycle transitions), `AuthService` (token generation, refresh)
- Integration tests for key API flows: full booking lifecycle, listing approval workflow
- Angular component tests for `TimeSlotMatrixComponent`, `FloorPlanViewerComponent`, `BookingContextService`
- Accessibility audit: keyboard navigation, ARIA labels, contrast ratios
- Performance: image optimization, lazy loading verification, API response time checks
- GitHub Actions CI/CD pipeline:
  - Backend: restore → build → test → publish artifact
  - Frontend: npm ci → ng build --prod → artifact
- Seed data for production-like demo environment (20+ real Cairo workspaces)
- Swagger documentation completeness review
- Security checklist: HTTPS, CORS, rate limiting on auth endpoints, no secrets in source
- Final deployment to chosen cloud host

---

### 6.3 Module Dependencies

```
Foundation (S1)
    │
    ├──► Workspace Core (S2)
    │         │
    │         ├──► Space Detail (S3)
    │         │         │
    │         │         └──► Booking Flow (S4)
    │         │                   │
    │         │                   ├──► Host Dashboard (S5)
    │         │                   │         │
    │         │                   │         └──► Admin Panel (S6)
    │         │                   │                   │
    │         │                   └───────────────────┴──► Polish (S7)
    │         │                                                │
    └─────────┴────────────────────────────────────────────► QA (S8)
```

No sprint can begin until all its upstream dependencies are complete. The critical path is linear: Foundation → Workspace → Detail → Booking → Host → Admin → Polish → QA.

---

### 6.4 Risks and Mitigation Plan

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| **Booking context lost through auth interrupt** | High | High | `BookingContextService` uses `sessionStorage` as fallback. Tested explicitly in Sprint 4. Auth guard passes `returnUrl` query param. |
| **Slot conflict race condition** | Medium | High | SQL Server row-level locking in `BookingService`. Conflict check inside a DB transaction. Returns `409 Conflict` which Angular handles with a clear message. |
| **Floor plan mobile UX complexity** | High | Medium | Fullscreen overlay approach decided in wireframes. `FloorPlanViewerComponent` built mobile-first. Dedicated Sprint 3 scope for this component. |
| **Listing builder drop-off (9 steps)** | Medium | Medium | Draft auto-save on every step completion. Non-blocking optional steps (Floor Plan, Vibe). Progress indicator always visible. |
| **Image upload performance** | Medium | Medium | Client-side resize before upload (canvas API). Server validates dimensions + size. Blob storage CDN for delivery. |
| **Background job reliability** | Low | High | `IHostedService` with try/catch and logging per job run. Failed transitions logged — can be manually re-run or retried on next cycle. |
| **Admin queue SLA breach** | Low | Medium | SLA urgency indicators in the queue UI. Optional: email alert to admin team when queue exceeds 5 pending items (post-MVP). |
| **JWT secret rotation in production** | Low | High | Secret stored in environment variable / secrets manager. Rotation requires all active tokens to be invalidated — document the process before launch. |
| **EF Core migration conflicts** | Medium | Medium | One migration per PR. Migrations reviewed before merge. Never auto-apply migrations in production on startup. |
| **Angular Material theme drift** | Low | Medium | All Material overrides live in one file (`_material-theme.scss`). Component-level style encapsulation prevents leakage. Design system tokens are the single source of truth. |

---

### 6.5 CI/CD Pipeline Definition

```yaml
# .github/workflows/backend.yml (conceptual)
on: [push, pull_request]
jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-dotnet@v4
        with: { dotnet-version: '9.0.x' }
      - run: dotnet restore
      - run: dotnet build --no-restore --configuration Release
      - run: dotnet test --no-build --configuration Release
      - run: dotnet publish --no-build --configuration Release -o ./publish
      - uses: actions/upload-artifact@v4
        with: { name: api-artifact, path: ./publish }

# .github/workflows/frontend.yml (conceptual)
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20.x' }
      - run: npm ci
      - run: npx ng build --configuration production
      - uses: actions/upload-artifact@v4
        with: { name: frontend-artifact, path: ./dist }
```

Deployment steps (deploy jobs) are added in Sprint 8 once the cloud host is confirmed.

---

*Implementation Planning Document v1.0 — Complete.*  
*Ready for Sprint 1 kickoff once approved.*
