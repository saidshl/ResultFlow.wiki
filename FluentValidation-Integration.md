# FluentValidation Integration

Complete guide to using ResultFlow with FluentValidation for seamless validation.

---

## 📦 Installation

```bash
dotnet add package ResultFlow.FluentValidation
```

This package includes:
- `ResultFlow` (core library)
- FluentValidation 11.10.0
- Seamless conversion between ValidationResult and Result<T>

---

## 🚀 Quick Start

### 1. Define Your Validator

```csharp
using FluentValidation;

public class CreateUserRequestValidator : AbstractValidator<CreateUserRequest>
{
    public CreateUserRequestValidator()
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Name is required")
            .MinimumLength(2).WithMessage("Name must be at least 2 characters");

        RuleFor(x => x.Email)
            .NotEmpty().WithMessage("Email is required")
            .EmailAddress().WithMessage("Invalid email format");

        RuleFor(x => x.Age)
            .GreaterThanOrEqualTo(18).WithMessage("Must be at least 18 years old");
    }
}
```

### 2. Use in Your Service

```csharp
using ResultFlow.Results;
using ResultFlow.FluentValidation.Extensions;

public class UserService
{
    private readonly CreateUserRequestValidator _validator;

    public async Task<Result<User>> CreateUserAsync(CreateUserRequest request)
    {
        // Validate and convert to Result in one call
        var validationResult = await _validator.ValidateAsync(request);
        
        if (!validationResult.IsValid)
            return validationResult.ToResult<User>();

        // Continue with business logic...
        var user = new User { Name = request.Name, Email = request.Email };
        return Result<User>.Ok(user);
    }
}
```

### 3. Use in ASP.NET Core Controller

```csharp
[ApiController]
[Route("api/[controller]")]
public class UsersController : ControllerBase
{
    private readonly IUserService _userService;

    [HttpPost]
    public async Task<IActionResult> CreateUser(CreateUserRequest request)
    {
        var result = await _userService.CreateUserAsync(request);
        return result.ToActionResult(); // Automatically returns 422 on validation error!
    }
}
```

---

## ✨ Features

- ✅ **Seamless Integration** - Convert FluentValidation results directly to `Result<T>`
- ✅ **Automatic Conversion** - `ValidationResult` → `Result<T>` in one line
- ✅ **Rich Error Details** - All validation errors with property-level grouping
- ✅ **Async Support** - Full async/await validation support
- ✅ **Type Safety** - Strongly typed validation with generics
- ✅ **HTTP 422 Mapping** - Validation errors automatically return 422 Unprocessable Entity
- ✅ **Metadata Support** - Validation errors stored as structured metadata

---

## 🔧 Extension Methods

### ToResult<T>()

Converts FluentValidation `ValidationResult` to `Result<T>`:

```csharp
public static Result<T> ToResult<T>(
    this ValidationResult validationResult, 
    T? value = default)
```

**Usage:**

```csharp
var validator = new UserValidator();
var fluentResult = await validator.ValidateAsync(user);

// Convert to Result<T>
var result = fluentResult.ToResult(user);

if (result.IsOk)
{
    // Validation passed, use result.Value
}
else
{
    // Validation failed, result.Error contains details
}
```

### ValidateAsync<T>()

Validates an object and returns `Result<T>` in a single call:

```csharp
public static async Task<Result<T>> ValidateAsync<T>(
    this IValidator<T> validator, 
    T instance)
```

**Usage:**

```csharp
var validator = new UserValidator();

// Validate and get Result in one call
var result = await validator.ValidateAsync(user);

result.Match(
    onSuccess: validUser => Console.WriteLine($"Valid: {validUser.Name}"),
    onFailure: error => Console.WriteLine($"Invalid: {error.Message}")
);
```

---

## 📖 Complete Example

### Domain Model

```csharp
public class CreateUserRequest
{
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public int Age { get; set; }
    public string? PhoneNumber { get; set; }
}

public class User
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public int Age { get; set; }
    public string? PhoneNumber { get; set; }
    public DateTime CreatedAt { get; set; }
}
```

### Validator with Complex Rules

```csharp
using FluentValidation;

public class CreateUserRequestValidator : AbstractValidator<CreateUserRequest>
{
    public CreateUserRequestValidator()
    {
        // Name validation
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Name is required")
            .MinimumLength(2).WithMessage("Name must be at least 2 characters")
            .MaximumLength(100).WithMessage("Name cannot exceed 100 characters")
            .Matches(@"^[a-zA-Z\s]+$").WithMessage("Name can only contain letters and spaces");

        // Email validation
        RuleFor(x => x.Email)
            .NotEmpty().WithMessage("Email is required")
            .EmailAddress().WithMessage("Invalid email format")
            .Must(email => !email.Contains("+")).WithMessage("Email cannot contain '+' character");

        // Age validation
        RuleFor(x => x.Age)
            .GreaterThanOrEqualTo(18).WithMessage("Must be at least 18 years old")
            .LessThanOrEqualTo(120).WithMessage("Age must be realistic");

        // Conditional validation
        RuleFor(x => x.PhoneNumber)
            .NotEmpty()
            .When(x => x.Age >= 65)
            .WithMessage("Phone number is required for users 65 and older");

        // Custom validation
        RuleFor(x => x)
            .Must(BeValidUser)
            .WithMessage("User data is invalid");
    }

    private bool BeValidUser(CreateUserRequest request)
    {
        // Custom business logic
        return true;
    }
}
```

### Service Layer Implementation

```csharp
using ResultFlow.Results;
using ResultFlow.Errors;
using ResultFlow.FluentValidation.Extensions;

public interface IUserService
{
    Task<Result<User>> CreateUserAsync(CreateUserRequest request);
    Task<Result<User>> UpdateUserAsync(int id, CreateUserRequest request);
}

public class UserService : IUserService
{
    private readonly IUserRepository _repository;
    private readonly CreateUserRequestValidator _validator;
    private readonly ILogger<UserService> _logger;

    public UserService(
        IUserRepository repository,
        CreateUserRequestValidator validator,
        ILogger<UserService> logger)
    {
        _repository = repository;
        _validator = validator;
        _logger = logger;
    }

    public async Task<Result<User>> CreateUserAsync(CreateUserRequest request)
    {
        _logger.LogInformation("Creating user: {Email}", request.Email);

        // Validate request
        var validationResult = await _validator.ValidateAsync(request);
        if (!validationResult.IsValid)
        {
            _logger.LogWarning("Validation failed for user creation: {Errors}", 
                string.Join(", ", validationResult.Errors.Select(e => e.ErrorMessage)));
            return validationResult.ToResult<User>();
        }

        // Check for duplicate email
        var existing = await _repository.FindByEmailAsync(request.Email);
        if (existing != null)
        {
            _logger.LogWarning("Email already exists: {Email}", request.Email);
            return ConflictError.ForDuplicateResource("Email", request.Email);
        }

        // Create user
        try
        {
            var user = new User
            {
                Name = request.Name,
                Email = request.Email,
                Age = request.Age,
                PhoneNumber = request.PhoneNumber,
                CreatedAt = DateTime.UtcNow
            };

            await _repository.AddAsync(user);
            _logger.LogInformation("User created successfully: {UserId}", user.Id);
            
            return Result<User>.Ok(user);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error creating user");
            return InternalServerError.FromException(ex, "Failed to create user");
        }
    }

    public async Task<Result<User>> UpdateUserAsync(int id, CreateUserRequest request)
    {
        _logger.LogInformation("Updating user: {UserId}", id);

        // Get existing user
        var existingUser = await _repository.FindByIdAsync(id);
        if (existingUser == null)
        {
            _logger.LogWarning("User not found: {UserId}", id);
            return NotFoundError.ByIdentifier("User", id);
        }

        // Validate request
        var validationResult = await _validator.ValidateAsync(request);
        if (!validationResult.IsValid)
        {
            _logger.LogWarning("Validation failed for user update: {UserId}", id);
            return validationResult.ToResult<User>();
        }

        // Check for email conflict (if email changed)
        if (existingUser.Email != request.Email)
        {
            var emailExists = await _repository.FindByEmailAsync(request.Email);
            if (emailExists != null)
            {
                _logger.LogWarning("Email conflict during update: {Email}", request.Email);
                return ConflictError.ForDuplicateResource("Email", request.Email);
            }
        }

        // Update user
        try
        {
            existingUser.Name = request.Name;
            existingUser.Email = request.Email;
            existingUser.Age = request.Age;
            existingUser.PhoneNumber = request.PhoneNumber;

            await _repository.UpdateAsync(existingUser);
            _logger.LogInformation("User updated successfully: {UserId}", id);
            
            return Result<User>.Ok(existingUser);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Error updating user: {UserId}", id);
            return InternalServerError.FromException(ex, "Failed to update user");
        }
    }
}
```

### Controller Implementation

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
    /// Create a new user
    /// </summary>
    [HttpPost]
    [ProducesResponseType(typeof(User), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status422UnprocessableEntity)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status409Conflict)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status500InternalServerError)]
    public async Task<IActionResult> CreateUser(CreateUserRequest request)
    {
        _logger.LogInformation("API: Creating user");
        var result = await _userService.CreateUserAsync(request);
        return result.ToActionResult();
    }

    /// <summary>
    /// Update an existing user
    /// </summary>
    [HttpPut("{id}")]
    [ProducesResponseType(typeof(User), StatusCodes.Status200OK)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status404NotFound)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status422UnprocessableEntity)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status409Conflict)]
    [ProducesResponseType(typeof(ErrorResponse), StatusCodes.Status500InternalServerError)]
    public async Task<IActionResult> UpdateUser(int id, CreateUserRequest request)
    {
        _logger.LogInformation("API: Updating user {UserId}", id);
        var result = await _userService.UpdateUserAsync(id, request);
        return result.ToActionResult();
    }
}
```

### Dependency Injection Setup

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Register validators
builder.Services.AddScoped<CreateUserRequestValidator>();

// Register services
builder.Services.AddScoped<IUserRepository, UserRepository>();
builder.Services.AddScoped<IUserService, UserService>();

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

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

## 📋 Response Format

### Validation Error Response (422 Unprocessable Entity)

**Request:**
```http
POST /api/users
Content-Type: application/json

{
  "name": "J",
  "email": "invalid-email",
  "age": 15
}
```

**Response:**
```json
{
  "code": "VALIDATION_FAILED",
  "message": "Validation failed",
  "details": "{\"Name\":[\"Name must be at least 2 characters\"],\"Email\":[\"Invalid email format\"],\"Age\":[\"Must be at least 18 years old\"]}",
  "metadata": {
    "errors": {
      "Name": ["Name must be at least 2 characters"],
      "Email": ["Invalid email format"],
      "Age": ["Must be at least 18 years old"]
    }
  }
}
```

### Success Response (200 OK)

**Request:**
```http
POST /api/users
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "age": 30
}
```

**Response:**
```json
{
  "id": 1,
  "name": "John Doe",
  "email": "john@example.com",
  "age": 30,
  "phoneNumber": null,
  "createdAt": "2025-01-15T10:30:00Z"
}
```

---

## 🔄 Railway-Oriented Programming

Chain validation with other operations:

```csharp
public async Task<Result<User>> CreateUserAsync(CreateUserRequest request)
{
    return await _validator.ValidateAsync(request)
        .BindAsync(async validRequest => await CheckEmailAvailabilityAsync(validRequest))
        .BindAsync(async validRequest => await CreateUserInDatabaseAsync(validRequest))
        .TapAsync(async user => await SendWelcomeEmailAsync(user))
        .TapAsync(async user => await LogUserCreationAsync(user));
}

private async Task<Result<CreateUserRequest>> CheckEmailAvailabilityAsync(CreateUserRequest request)
{
    var existing = await _repository.FindByEmailAsync(request.Email);
    if (existing != null)
        return ConflictError.ForDuplicateResource("Email", request.Email);
    
    return Result<CreateUserRequest>.Ok(request);
}

private async Task<Result<User>> CreateUserInDatabaseAsync(CreateUserRequest request)
{
    try
    {
        var user = new User
        {
            Name = request.Name,
            Email = request.Email,
            Age = request.Age,
            CreatedAt = DateTime.UtcNow
        };

        await _repository.AddAsync(user);
        return Result<User>.Ok(user);
    }
    catch (Exception ex)
    {
        return InternalServerError.FromException(ex);
    }
}

private async Task SendWelcomeEmailAsync(User user)
{
    await _emailService.SendWelcomeEmailAsync(user.Email, user.Name);
}

private async Task LogUserCreationAsync(User user)
{
    _logger.LogInformation("User created: {UserId}, {Email}", user.Id, user.Email);
}
```

---

## 🎯 Advanced Validation Patterns

### Multiple Validators

```csharp
public class ProductService
{
    private readonly ProductValidator _productValidator;
    private readonly PricingValidator _pricingValidator;

    public async Task<Result<Product>> CreateProductAsync(CreateProductRequest request)
    {
        // Validate product data
        var productValidation = await _productValidator.ValidateAsync(request);
        if (!productValidation.IsValid)
            return productValidation.ToResult<Product>();

        // Validate pricing
        var pricingValidation = await _pricingValidator.ValidateAsync(request);
        if (!pricingValidation.IsValid)
            return pricingValidation.ToResult<Product>();

        // Create product...
    }
}
```

### Conditional Validation

```csharp
public class OrderValidator : AbstractValidator<Order>
{
    public OrderValidator()
    {
        RuleFor(x => x.ShippingAddress)
            .NotEmpty()
            .When(x => x.DeliveryMethod == DeliveryMethod.Shipping)
            .WithMessage("Shipping address is required for shipped orders");

        RuleFor(x => x.PickupLocation)
            .NotEmpty()
            .When(x => x.DeliveryMethod == DeliveryMethod.Pickup)
            .WithMessage("Pickup location is required for pickup orders");
    }
}
```

### Custom Validation with Async Rules

```csharp
public class UserValidator : AbstractValidator<User>
{
    private readonly IUserRepository _repository;

    public UserValidator(IUserRepository repository)
    {
        _repository = repository;

        RuleFor(x => x.Email)
            .NotEmpty()
            .EmailAddress()
            .MustAsync(BeUniqueEmail)
            .WithMessage("Email already exists");
    }

    private async Task<bool> BeUniqueEmail(string email, CancellationToken cancellation)
    {
        var existing = await _repository.FindByEmailAsync(email);
        return existing == null;
    }
}
```

### Nested Object Validation

```csharp
public class OrderValidator : AbstractValidator<Order>
{
    public OrderValidator()
    {
        RuleFor(x => x.Customer)
            .SetValidator(new CustomerValidator());

        RuleForEach(x => x.Items)
            .SetValidator(new OrderItemValidator());
    }
}

public class CustomerValidator : AbstractValidator<Customer>
{
    public CustomerValidator()
    {
        RuleFor(x => x.Name).NotEmpty();
        RuleFor(x => x.Email).EmailAddress();
    }
}

public class OrderItemValidator : AbstractValidator<OrderItem>
{
    public OrderItemValidator()
    {
        RuleFor(x => x.Quantity).GreaterThan(0);
        RuleFor(x => x.Price).GreaterThan(0);
    }
}
```

---

## 🧪 Testing

### Unit Testing Validators

```csharp
using FluentValidation.TestHelper;
using Xunit;

public class CreateUserRequestValidatorTests
{
    private readonly CreateUserRequestValidator _validator;

    public CreateUserRequestValidatorTests()
    {
        _validator = new CreateUserRequestValidator();
    }

    [Fact]
    public void Should_Have_Error_When_Name_Is_Empty()
    {
        var request = new CreateUserRequest { Name = "" };
        var result = _validator.TestValidate(request);
        result.ShouldHaveValidationErrorFor(x => x.Name);
    }

    [Fact]
    public void Should_Not_Have_Error_When_Name_Is_Valid()
    {
        var request = new CreateUserRequest { Name = "John Doe" };
        var result = _validator.TestValidate(request);
        result.ShouldNotHaveValidationErrorFor(x => x.Name);
    }

    [Fact]
    public void Should_Have_Error_When_Email_Is_Invalid()
    {
        var request = new CreateUserRequest { Email = "invalid" };
        var result = _validator.TestValidate(request);
        result.ShouldHaveValidationErrorFor(x => x.Email);
    }

    [Fact]
    public void Should_Have_Error_When_Age_Is_Below_18()
    {
        var request = new CreateUserRequest { Age = 17 };
        var result = _validator.TestValidate(request);
        result.ShouldHaveValidationErrorFor(x => x.Age);
    }
}
```

### Integration Testing

```csharp
public class UserServiceIntegrationTests
{
    private readonly UserService _service;
    private readonly Mock<IUserRepository> _mockRepository;

    public UserServiceIntegrationTests()
    {
        _mockRepository = new Mock<IUserRepository>();
        var validator = new CreateUserRequestValidator();
        var logger = Mock.Of<ILogger<UserService>>();
        
        _service = new UserService(_mockRepository.Object, validator, logger);
    }

    [Fact]
    public async Task CreateUser_WithInvalidData_ReturnsValidationError()
    {
        // Arrange
        var request = new CreateUserRequest
        {
            Name = "J", // Too short
            Email = "invalid", // Invalid format
            Age = 15 // Too young
        };

        // Act
        var result = await _service.CreateUserAsync(request);

        // Assert
        Assert.False(result.IsOk);
        Assert.Equal("VALIDATION_FAILED", result.Error?.Code);
        Assert.Contains("Name must be at least 2 characters", result.Error?.Details ?? "");
    }

    [Fact]
    public async Task CreateUser_WithValidData_ReturnsSuccess()
    {
        // Arrange
        var request = new CreateUserRequest
        {
            Name = "John Doe",
            Email = "john@example.com",
            Age = 30
        };

        _mockRepository.Setup(r => r.FindByEmailAsync(It.IsAny<string>()))
            .ReturnsAsync((User?)null);

        _mockRepository.Setup(r => r.AddAsync(It.IsAny<User>()))
            .ReturnsAsync((User u) => { u.Id = 1; return u; });

        // Act
        var result = await _service.CreateUserAsync(request);

        // Assert
        Assert.True(result.IsOk);
        Assert.NotNull(result.Value);
        Assert.Equal("John Doe", result.Value.Name);
    }
}
```

---

## 📚 Best Practices

1. **Register Validators as Scoped:** Register in DI container with appropriate lifetime
2. **Separate Concerns:** Keep validation logic in validators, business logic in services
3. **Use Factory Methods:** Leverage built-in error factory methods
4. **Consistent Error Messages:** Use clear, user-friendly validation messages
5. **Test Validators:** Use FluentValidation.TestHelper for unit testing
6. **Async Validation:** Use async rules for database lookups
7. **Reusable Validators:** Create base validators for common scenarios

---

## 🔗 Related Topics

- **[Error Types](Error-Types)** - All built-in error types
- **[ASP.NET Core Integration](AspNetCore-Integration)** - Web API integration
- **[Railway-Oriented Programming](Railway-Oriented-Programming)** - Advanced chaining
- **[Best Practices](Best-Practices)** - Production-ready patterns

---

## 📦 Package Information

- **Package:** ResultFlow.FluentValidation
- **Version:** 2.0.2
- **Targets:** .NET 8.0, 9.0, 10.0
- **Dependencies:** ResultFlow, FluentValidation 11.10.0
- **NuGet:** [https://www.nuget.org/packages/ResultFlow.FluentValidation](https://www.nuget.org/packages/ResultFlow.FluentValidation)

---

**Next:** [Best Practices](Best-Practices) | [Code Examples](Code-Examples)
