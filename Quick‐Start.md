# Quick Start Guide

Get up and running with ResultFlow in 5 minutes.

---

## 1️⃣ Installation

```bash
dotnet add package ResultFlow
```

---

## 2️⃣ Your First Result

### Create a Success Result

```csharp
using ResultFlow.Results;

var result = Result<int>.Ok(42);

if (result.IsOk)
{
    Console.WriteLine($"Success! Value: {result.Value}");
}
```

**Output:** `Success! Value: 42`

---

### Create a Failure Result

```csharp
using ResultFlow.Results;
using ResultFlow.Errors;

var result = Result<int>.Failed(
    new Error("ERROR_CODE", "Something went wrong")
);

if (result.HasError)
{
    Console.WriteLine($"Error: {result.Error.Message}");
}
```

**Output:** `Error: Something went wrong`

---

## 3️⃣ Using Built-in Error Types

ResultFlow provides pre-built error types for common scenarios:

```csharp
using ResultFlow.Errors;

// Not Found (404)
var notFound = Result<User>.Failed(
    NotFoundError.ByIdentifier("User", userId: 123)
);

// Bad Request (400)
var badRequest = Result<User>.Failed(
    BadRequestError.ForInvalidParameter("email", "Invalid format")
);

// Validation Error (422)
var validation = Result<User>.Failed(
    ValidationError.ForField("Age", "Must be 18 or older")
);

// Conflict (409)
var conflict = Result<User>.Failed(
    ConflictError.ForDuplicateResource("Email", "user@example.com")
);
```

---

## 4️⃣ Pattern Matching

Use `Match()` to handle both success and failure:

```csharp
var result = GetUser(userId);

// Match with return value
var message = result.Match(
    onSuccess: user => $"Welcome, {user.Name}!",
    onFailure: error => $"Error: {error.Message}"
);

Console.WriteLine(message);
```

---

## 5️⃣ Chaining Operations (Railway-Oriented Programming)

Chain multiple operations together:

```csharp
var result = GetUser(id)
    .Tap(user => Console.WriteLine($"Found user: {user.Name}"))
    .Then(user => ValidateUser(user))
    .Then(user => SaveUser(user));

result.Match(
    onSuccess: user => Console.WriteLine($"✓ User saved: {user.Name}"),
    onFailure: error => Console.WriteLine($"✗ Failed: {error.Message}")
);
```

**Key Points:**
- If any operation fails, the chain stops
- Error propagates to the final result
- Success values flow through the chain

---

## 6️⃣ Transforming Values (Map & Bind)

### Map - Transform the value

```csharp
var numberResult = Result<int>.Ok(5);

var doubledResult = numberResult.Map(x => x * 2);
// Result: Success(10)

var stringResult = numberResult.Map(x => $"Number: {x}");
// Result: Success("Number: 5")
```

### Bind - Chain operations that return Result

```csharp
public Result<User> GetUser(int id)
{
    var user = _database.FindUser(id);
    return user != null
        ? Result<User>.Ok(user)
        : NotFoundError.ByIdentifier("User", id);
}

var result = Result<int>.Ok(userId)
    .Bind(id => GetUser(id))
    .Map(user => user.Email);

// Result: Success("user@example.com") or Failure
```

---

## 7️⃣ Void Operations

For operations that don't return a value:

```csharp
using ResultFlow.Results;

public Result DeleteUser(int id)
{
    var user = _database.FindUser(id);
    if (user == null)
        return Result.Failed(NotFoundError.ByIdentifier("User", id));
    
    _database.Delete(user);
    return Result.Ok();
}

// Usage
var result = DeleteUser(userId);
result.Match(
    onSuccess: () => Console.WriteLine("User deleted"),
    onFailure: error => Console.WriteLine($"Error: {error.Message}")
);
```

---

## 8️⃣ ASP.NET Core Integration

Install the ASP.NET Core package:

```bash
dotnet add package ResultFlow.AspNetCore
```

Use in controllers:

```csharp
using ResultFlow.AspNetCore;
using ResultFlow.Results;

[ApiController]
[Route("api/[controller]")]
public class UsersController : ControllerBase
{
    private readonly IUserService _userService;

    [HttpGet("{id}")]
    public async Task<IActionResult> GetUser(int id)
    {
        var result = await _userService.GetUserAsync(id);
        return result.ToActionResult(); // Automatic HTTP status mapping!
    }
}
```

**Automatic Status Codes:**
- Success → 200 OK
- NotFoundError → 404 Not Found
- BadRequestError → 400 Bad Request
- ValidationError → 422 Unprocessable Entity
- And more...

---

## 9️⃣ Async Operations

ResultFlow supports async seamlessly:

```csharp
public async Task<Result<User>> GetUserAsync(int id)
{
    if (id <= 0)
        return BadRequestError.ForInvalidParameter("id", "Must be positive");
    
    var user = await _repository.FindByIdAsync(id);
    if (user == null)
        return NotFoundError.ByIdentifier("User", id);
    
    return Result<User>.Ok(user);
}

// Chain async operations
var result = await GetUserAsync(id)
    .MapAsync(async user => await TransformUserAsync(user))
    .TapAsync(async user => await LogUserAccessAsync(user));
```

---

## 🔟 Complete Example

Here's a complete example putting it all together:

```csharp
using ResultFlow.Results;
using ResultFlow.Errors;

public class UserService
{
    private readonly IUserRepository _repository;
    
    public async Task<Result<User>> CreateUserAsync(CreateUserRequest request)
    {
        // Validate input
        if (string.IsNullOrWhiteSpace(request.Email))
            return BadRequestError.ForMissingField("Email");
        
        // Check for duplicates
        var existing = await _repository.FindByEmailAsync(request.Email);
        if (existing != null)
            return ConflictError.ForDuplicateResource("Email", request.Email);
        
        // Create and save user
        try
        {
            var user = new User
            {
                Name = request.Name,
                Email = request.Email,
                CreatedAt = DateTime.UtcNow
            };
            
            await _repository.AddAsync(user);
            return Result<User>.Ok(user);
        }
        catch (Exception ex)
        {
            return InternalServerError.FromException(ex, "Failed to create user");
        }
    }
}

// In your controller
[HttpPost]
public async Task<IActionResult> CreateUser(CreateUserRequest request)
{
    var result = await _userService.CreateUserAsync(request);
    return result.ToActionResult();
}
```

**Possible Responses:**
- ✅ 200 OK - User created successfully
- ❌ 400 Bad Request - Missing email
- ❌ 409 Conflict - Email already exists
- ❌ 500 Internal Server Error - Database error

---

## 🎯 Next Steps

Now that you understand the basics, explore:

1. **[Core Concepts](Core-Concepts)** - Deep dive into Result pattern
2. **[Error Types](Error-Types)** - All built-in error types
3. **[Functional Operations](Functional-Operations)** - Master Map, Bind, Filter
4. **[Railway-Oriented Programming](Railway-Oriented-Programming)** - Advanced chaining
5. **[Best Practices](Best-Practices)** - Production-ready patterns
6. **[Sample Projects](Sample-Projects)** - Complete working examples

---

## 📖 Common Patterns

### Service Layer Pattern
```csharp
public async Task<Result<T>> GetByIdAsync<T>(int id)
{
    if (id <= 0)
        return BadRequestError.ForInvalidParameter("id", "Must be positive");
    
    var entity = await _repository.FindAsync(id);
    if (entity == null)
        return NotFoundError.ByIdentifier(typeof(T).Name, id);
    
    return Result<T>.Ok(entity);
}
```

### Validation Pattern
```csharp
public Result<User> ValidateUser(User user)
{
    return Result<User>.Ok(user)
        .Filter(u => !string.IsNullOrEmpty(u.Name),
                BadRequestError.ForMissingField("Name"))
        .Filter(u => u.Age >= 18,
                ValidationError.ForField("Age", "Must be 18+"));
}
```

### Error Aggregation Pattern
```csharp
var errors = new List<Error>();

if (string.IsNullOrEmpty(request.Name))
    errors.Add(BadRequestError.ForMissingField("Name"));

if (string.IsNullOrEmpty(request.Email))
    errors.Add(BadRequestError.ForMissingField("Email"));

if (errors.Any())
    return Result<User>.Failed(
        ValidationError.WithDefaults("Multiple validation errors")
    );
```

---

**Ready for more?** Check out the [Sample Projects](Sample-Projects) for complete working examples!
