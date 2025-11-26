# ASP.NET Core Integration

Complete guide to using ResultFlow with ASP.NET Core Web APIs.

---

## 📦 Installation

```bash
dotnet add package ResultFlow.AspNetCore
```

This package includes:
- `ResultFlow` (core library)
- ASP.NET Core extension methods
- Automatic HTTP status code mapping

---

## 🚀 Quick Start

### Basic Controller

```csharp
using ResultFlow.Results;
using ResultFlow.AspNetCore;
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]
public class UsersController : ControllerBase
{
    private readonly IUserService _userService;

    [HttpGet("{id}")]
    public async Task<IActionResult> GetUser(int id)
    {
        var result = await _userService.GetUserAsync(id);
        return result.ToActionResult(); // ✨ Magic happens here!
    }
}
```

**That's it!** The `ToActionResult()` extension automatically:
- Returns `200 OK` with the value on success
- Returns appropriate HTTP status code on failure
- Formats error responses as JSON

---

## 🎯 HTTP Status Code Mapping

ResultFlow.AspNetCore automatically maps error types to HTTP status codes:

| Error Type | HTTP Status | Code | Use Case |
|------------|-------------|------|----------|
| `BadRequestError` | 400 | Bad Request | Invalid request parameters or format |
| `UnauthorizedError` | 401 | Unauthorized | Missing or invalid authentication |
| `ForbiddenError` | 403 | Forbidden | User lacks required permissions |
| `NotFoundError` | 404 | Not Found | Resource not found |
| `ConflictError` | 409 | Conflict | Resource conflict or duplicate |
| `ValidationError` | 422 | Unprocessable Entity | Validation rule violations |
| `InternalServerError` | 500 | Internal Server Error | Server-side errors |

### Custom Error Mapping

For custom error types, the default is `500 Internal Server Error`.

---

## 📖 Complete CRUD Example

### Models

```csharp
public class User
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}

public class CreateUserRequest
{
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}

public class UpdateUserRequest
{
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
}
```

### Service Interface

```csharp
public interface IUserService
{
    Task<Result<List<User>>> GetAllUsersAsync();
    Task<Result<User>> GetUserAsync(int id);
    Task<Result<User>> CreateUserAsync(CreateUserRequest request);
    Task<Result<User>> UpdateUserAsync(int id, UpdateUserRequest request);
    Task<Result> DeleteUserAsync(int id);
}
```

### Service Implementation

```csharp
using ResultFlow.Results;
using ResultFlow.Errors;

public class UserService : IUserService
{
    private readonly IUserRepository _repository;
    private readonly ILogger<UserService> _logger;

    public async Task<Result<List<User>>> GetAllUsersAsync()
    {
        try
        {
            var users = await _repository.GetAllAsync();
            return Result<List<User>>.Ok(users);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to get all users");
            return InternalServerError.FromException(ex);
        }
    }

    public async Task<Result<User>> GetUserAsync(int id)
    {
        if (id <= 0)
        {
            _logger.LogWarning("Invalid user ID: {UserId}", id);
            return BadRequestError.ForInvalidParameter("id", "Must be positive", id);
        }

        var user = await _repository.FindByIdAsync(id);
        if (user == null)
        {
            _logger.LogWarning("User not found: {UserId}", id);
            return NotFoundError.ByIdentifier("User", id);
        }

        return Result<User>.Ok(user);
    }

    public async Task<Result<User>> CreateUserAsync(CreateUserRequest request)
    {
        // Validate input
        if (string.IsNullOrWhiteSpace(request.Name))
            return BadRequestError.ForMissingField("Name");

        if (string.IsNullOrWhiteSpace(request.Email))
            return BadRequestError.ForMissingField("Email");

        // Check for duplicates
        var existing = await _repository.FindByEmailAsync(request.Email);
        if (existing != null)
            return ConflictError.ForDuplicateResource("Email", request.Email);

        // Create user
        try
        {
            var user = new User
            {
                Name = request.Name,
                Email = request.Email
            };

            await _repository.AddAsync(user);
            _logger.LogInformation("User created: {UserId}", user.Id);
            return Result<User>.Ok(user);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to create user");
            return InternalServerError.FromException(ex, "Failed to create user");
        }
    }

    public async Task<Result<User>> UpdateUserAsync(int id, UpdateUserRequest request)
    {
        // Get existing user
        var existingResult = await GetUserAsync(id);
        if (existingResult.HasError)
            return existingResult;

        var user = existingResult.Value!;

        // Validate input
        if (string.IsNullOrWhiteSpace(request.Name))
            return BadRequestError.ForMissingField("Name");

        if (string.IsNullOrWhiteSpace(request.Email))
            return BadRequestError.ForMissingField("Email");

        // Check for email conflict
        if (user.Email != request.Email)
        {
            var existing = await _repository.FindByEmailAsync(request.Email);
            if (existing != null)
                return ConflictError.ForDuplicateResource("Email", request.Email);
        }

        // Update user
        try
        {
            user.Name = request.Name;
            user.Email = request.Email;

            await _repository.UpdateAsync(user);
            _logger.LogInformation("User updated: {UserId}", user.Id);
            return Result<User>.Ok(user);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to update user");
            return InternalServerError.FromException(ex, "Failed to update user");
        }
    }

    public async Task<Result> DeleteUserAsync(int id)
    {
        var user = await _repository.FindByIdAsync(id);
        if (user == null)
            return Result.Failed(NotFoundError.ByIdentifier("User", id));

        try
        {
            await _repository.DeleteAsync(user);
            _logger.LogInformation("User deleted: {UserId}", id);
            return Result.Ok();
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to delete user");
            return InternalServerError.ForOperation("DeleteUser", ex);
        }
    }
}
```

### Controller

```csharp
using ResultFlow.AspNetCore;
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]
[Produces("application/json")]
public class UsersController : ControllerBase
{
    private readonly IUserService _userService;
    private readonly ILogger<UsersController> _logger;

    public UsersController(IUserService userService, ILogger<UsersController> logger)
    {
        _userService = userService;
        _logger = logger;
    }

    /// <summary>
    /// Get all users
    /// </summary>
    [HttpGet]
    [ProducesResponseType(typeof(List<User>), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status500InternalServerError)]
    public async Task<IActionResult> GetAll()
    {
        _logger.LogInformation("Getting all users");
        var result = await _userService.GetAllUsersAsync();
        return result.ToActionResult();
    }

    /// <summary>
    /// Get user by ID
    /// </summary>
    [HttpGet("{id}")]
    [ProducesResponseType(typeof(User), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status400BadRequest)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status404NotFound)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status500InternalServerError)]
    public async Task<IActionResult> GetById(int id)
    {
        _logger.LogInformation("Getting user by ID: {UserId}", id);
        var result = await _userService.GetUserAsync(id);
        return result.ToActionResult();
    }

    /// <summary>
    /// Create a new user
    /// </summary>
    [HttpPost]
    [ProducesResponseType(typeof(User), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status400BadRequest)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status409Conflict)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status500InternalServerError)]
    public async Task<IActionResult> Create(CreateUserRequest request)
    {
        _logger.LogInformation("Creating user: {Email}", request.Email);
        var result = await _userService.CreateUserAsync(request);
        return result.ToActionResult();
    }

    /// <summary>
    /// Update an existing user
    /// </summary>
    [HttpPut("{id}")]
    [ProducesResponseType(typeof(User), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status400BadRequest)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status404NotFound)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status409Conflict)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status500InternalServerError)]
    public async Task<IActionResult> Update(int id, UpdateUserRequest request)
    {
        _logger.LogInformation("Updating user: {UserId}", id);
        var result = await _userService.UpdateUserAsync(id, request);
        return result.ToActionResult();
    }

    /// <summary>
    /// Delete a user
    /// </summary>
    [HttpDelete("{id}")]
    [ProducesResponseType(StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status404NotFound)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status500InternalServerError)]
    public async Task<IActionResult> Delete(int id)
    {
        _logger.LogInformation("Deleting user: {UserId}", id);
        var result = await _userService.DeleteUserAsync(id);
        return result.ToActionResult();
    }
}
```

---

## 📋 Response Format

### Success Response (200 OK)

**Request:**
```http
GET /api/users/1
```

**Response:**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com"
}
```

### Error Response (404 Not Found)

**Request:**
```http
GET /api/users/999
```

**Response:**
```json
{
  "code": "NOT_FOUND",
  "message": "The User with identifier '999' was not found.",
  "metadata": {
    "resourceName": "User",
    "identifier": 999
  }
}
```

### Error Response (400 Bad Request)

**Request:**
```http
POST /api/users
Content-Type: application/json

{
  "name": "John"
}
```

**Response:**
```json
{
  "code": "BAD_REQUEST_MISSING_FIELD",
  "message": "The field 'Email' is required but was not provided.",
  "metadata": {
    "fieldName": "Email"
  }
}
```

### Error Response (409 Conflict)

**Request:**
```http
POST /api/users
Content-Type: application/json

{
  "name": "John Doe",
  "email": "existing@example.com"
}
```

**Response:**
```json
{
  "code": "CONFLICT_DUPLICATE_RESOURCE",
  "message": "A Email with the value 'existing@example.com' already exists.",
  "metadata": {
    "resourceName": "Email",
    "conflictingValue": "existing@example.com"
  }
}
```

---

## 🔧 Startup Configuration

### Program.cs (.NET 6+)

```csharp
var builder = WebApplication.CreateBuilder(args);

// Add services
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// Register your services
builder.Services.AddScoped<IUserRepository, UserRepository>();
builder.Services.AddScoped<IUserService, UserService>();

var app = builder.Build();

// Configure middleware
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

---

## 🎨 Swagger/OpenAPI Integration

ResultFlow works seamlessly with Swagger:

```csharp
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo
    {
        Title = "My API",
        Version = "v1",
        Description = "API using ResultFlow for error handling"
    });

    // Include XML comments
    var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
    options.IncludeXmlComments(xmlPath);
});
```

Enable XML documentation in your `.csproj`:

```xml
<PropertyGroup>
  <GenerateDocumentationFile>true</GenerateDocumentationFile>
  <NoWarn>$(NoWarn);1591</NoWarn>
</PropertyGroup>
```

---

## 🧪 Testing Controllers

```csharp
using Xunit;
using Moq;
using Microsoft.AspNetCore.Mvc;

public class UsersControllerTests
{
    private readonly Mock<IUserService> _mockService;
    private readonly UsersController _controller;

    public UsersControllerTests()
    {
        _mockService = new Mock<IUserService>();
        _controller = new UsersController(_mockService.Object, Mock.Of<ILogger<UsersController>>());
    }

    [Fact]
    public async Task GetById_WithValidId_ReturnsOk()
    {
        // Arrange
        var user = new User { Id = 1, Name = "John", Email = "john@example.com" };
        _mockService.Setup(s => s.GetUserAsync(1))
            .ReturnsAsync(Result<User>.Ok(user));

        // Act
        var result = await _controller.GetById(1);

        // Assert
        var okResult = Assert.IsType<OkObjectResult>(result);
        var returnedUser = Assert.IsType<User>(okResult.Value);
        Assert.Equal(1, returnedUser.Id);
    }

    [Fact]
    public async Task GetById_WithInvalidId_ReturnsNotFound()
    {
        // Arrange
        _mockService.Setup(s => s.GetUserAsync(999))
            .ReturnsAsync(Result<User>.Failed(NotFoundError.ByIdentifier("User", 999)));

        // Act
        var result = await _controller.GetById(999);

        // Assert
        Assert.IsType<NotFoundObjectResult>(result);
    }
}
```

---

## 🚀 Advanced Patterns

### Global Exception Handler

```csharp
public class GlobalExceptionHandler : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        var error = InternalServerError.FromException(exception);
        var result = Result.Failed(error);
        
        httpContext.Response.StatusCode = 500;
        await httpContext.Response.WriteAsJsonAsync(error, cancellationToken);
        
        return true;
    }
}

// Register in Program.cs
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
```

### Custom Response Format

```csharp
public static class ResultExtensions
{
    public static IActionResult ToCustomActionResult<T>(this Result<T> result)
    {
        if (result.IsOk)
        {
            return new OkObjectResult(new
            {
                success = true,
                data = result.Value,
                timestamp = DateTime.UtcNow
            });
        }

        return new ObjectResult(new
        {
            success = false,
            error = result.Error,
            timestamp = DateTime.UtcNow
        })
        {
            StatusCode = GetStatusCode(result.Error)
        };
    }
}
```

---

## 📚 Related Topics

- **[Error Types](Error-Types)** - All built-in error types
- **[Best Practices](Best-Practices)** - Production-ready patterns
- **[Sample Projects](Sample-Projects)** - Complete working examples
- **[Railway-Oriented Programming](Railway-Oriented-Programming)** - Advanced chaining

---

**Next:** [FluentValidation Integration](FluentValidation-Integration)
