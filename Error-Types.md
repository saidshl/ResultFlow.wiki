# Error Types Reference

Complete guide to all built-in error types in ResultFlow.

---

## 📋 Overview

ResultFlow provides pre-built error types that map to common HTTP status codes and scenarios. Each error type includes:

- ✅ Predefined error codes
- ✅ Factory methods for common scenarios
- ✅ Automatic HTTP status mapping (with ResultFlow.AspNetCore)
- ✅ Rich metadata support

---

## 🎯 Error Type Summary

| Error Type | HTTP Code | Error Code | Use Case |
|------------|-----------|------------|----------|
| [BadRequestError](#badrequesterror) | 400 | `BAD_REQUEST_*` | Invalid request parameters |
| [UnauthorizedError](#unauthorizederror) | 401 | `UNAUTHORIZED` | Missing authentication |
| [ForbiddenError](#forbiddenerror) | 403 | `FORBIDDEN_*` | Insufficient permissions |
| [NotFoundError](#notfounderror) | 404 | `NOT_FOUND_*` | Resource not found |
| [ConflictError](#conflicterror) | 409 | `CONFLICT_*` | Resource conflicts |
| [ValidationError](#validationerror) | 422 | `VALIDATION_*` | Validation failures |
| [InternalServerError](#internalservererror) | 500 | `INTERNAL_SERVER_ERROR_*` | Server errors |

---

## BadRequestError

**HTTP Status:** 400 Bad Request  
**Use When:** Request is malformed, has invalid parameters, or missing required fields

### Factory Methods

#### WithDefaults()
Basic bad request error:

```csharp
var error = BadRequestError.WithDefaults("The request is invalid");
```

#### ForInvalidParameter()
Invalid parameter value:

```csharp
var error = BadRequestError.ForInvalidParameter(
    parameterName: "email",
    reason: "Invalid email format",
    providedValue: "not-an-email"
);

// Error Code: BAD_REQUEST_INVALID_PARAMETER
// Message: "The parameter 'email' is invalid: Invalid email format"
// Metadata: { parameterName: "email", providedValue: "not-an-email" }
```

#### ForMissingField()
Required field is missing:

```csharp
var error = BadRequestError.ForMissingField("Email");

// Error Code: BAD_REQUEST_MISSING_FIELD
// Message: "The field 'Email' is required but was not provided."
// Metadata: { fieldName: "Email" }
```

#### ForInvalidFormat()
Data format is invalid:

```csharp
var error = BadRequestError.ForInvalidFormat(
    fieldName: "phoneNumber",
    expectedFormat: "+1-XXX-XXX-XXXX",
    providedValue: "123"
);

// Error Code: BAD_REQUEST_INVALID_FORMAT
// Message: "The field 'phoneNumber' has an invalid format. Expected: +1-XXX-XXX-XXXX"
// Metadata: { fieldName: "phoneNumber", expectedFormat: "+1-XXX-XXX-XXXX", providedValue: "123" }
```

### Example Usage

```csharp
public Result<User> CreateUser(CreateUserRequest request)
{
    if (string.IsNullOrWhiteSpace(request.Name))
        return BadRequestError.ForMissingField("Name");
    
    if (string.IsNullOrWhiteSpace(request.Email))
        return BadRequestError.ForMissingField("Email");
    
    if (!IsValidEmail(request.Email))
        return BadRequestError.ForInvalidParameter("email", "Invalid format", request.Email);
    
    // Create user...
}
```

---

## UnauthorizedError

**HTTP Status:** 401 Unauthorized  
**Use When:** User is not authenticated or authentication is invalid

### Factory Methods

#### WithDefaults()
Basic unauthorized error:

```csharp
var error = UnauthorizedError.WithDefaults();

// Error Code: UNAUTHORIZED
// Message: "Authentication is required to access this resource."
```

#### ForReason()
Unauthorized with specific reason:

```csharp
var error = UnauthorizedError.ForReason("Invalid API key");

// Error Code: UNAUTHORIZED
// Message: "Authentication failed: Invalid API key"
// Metadata: { reason: "Invalid API key" }
```

### Example Usage

```csharp
public Result<User> GetCurrentUser(string authToken)
{
    if (string.IsNullOrEmpty(authToken))
        return UnauthorizedError.WithDefaults();
    
    var user = _authService.ValidateToken(authToken);
    if (user == null)
        return UnauthorizedError.ForReason("Invalid or expired token");
    
    return Result<User>.Ok(user);
}
```

---

## ForbiddenError

**HTTP Status:** 403 Forbidden  
**Use When:** User is authenticated but lacks required permissions

### Factory Methods

#### WithDefaults()
Basic forbidden error:

```csharp
var error = ForbiddenError.WithDefaults();

// Error Code: FORBIDDEN
// Message: "You do not have permission to access this resource."
```

#### ForMissingRole()
User lacks required role:

```csharp
var error = ForbiddenError.ForMissingRole(
    requiredRole: "Admin",
    userRole: "User"
);

// Error Code: FORBIDDEN_MISSING_ROLE
// Message: "This operation requires the 'Admin' role."
// Metadata: { requiredRole: "Admin", userRole: "User" }
```

#### ForMissingPermission()
User lacks specific permission:

```csharp
var error = ForbiddenError.ForMissingPermission("delete:users");

// Error Code: FORBIDDEN_MISSING_PERMISSION
// Message: "You do not have the 'delete:users' permission."
// Metadata: { requiredPermission: "delete:users" }
```

### Example Usage

```csharp
public Result DeleteUser(int userId, User currentUser)
{
    if (!currentUser.HasRole("Admin"))
        return ForbiddenError.ForMissingRole("Admin", currentUser.Role);
    
    if (!currentUser.HasPermission("delete:users"))
        return ForbiddenError.ForMissingPermission("delete:users");
    
    // Delete user...
}
```

---

## NotFoundError

**HTTP Status:** 404 Not Found  
**Use When:** Requested resource doesn't exist

### Factory Methods

#### WithDefaults()
Basic not found error:

```csharp
var error = NotFoundError.WithDefaults("Resource not found");
```

#### ForResource()
Resource not found with type and ID:

```csharp
var error = NotFoundError.ForResource(
    resourceName: "Product",
    resourceId: "PROD-123"
);

// Error Code: NOT_FOUND
// Message: "The requested Product was not found."
// Metadata: { resourceName: "Product", resourceId: "PROD-123" }
```

#### ByIdentifier()
Resource not found by identifier:

```csharp
var error = NotFoundError.ByIdentifier("User", userId: 999);

// Error Code: NOT_FOUND
// Message: "The User with identifier '999' was not found."
// Metadata: { resourceName: "User", identifier: 999 }
```

### Example Usage

```csharp
public async Task<Result<User>> GetUserAsync(int id)
{
    var user = await _repository.FindByIdAsync(id);
    if (user == null)
        return NotFoundError.ByIdentifier("User", id);
    
    return Result<User>.Ok(user);
}
```

---

## ConflictError

**HTTP Status:** 409 Conflict  
**Use When:** Resource conflicts or duplicates exist

### Factory Methods

#### WithDefaults()
Basic conflict error:

```csharp
var error = ConflictError.WithDefaults("A conflict occurred");
```

#### ForDuplicateResource()
Duplicate resource exists:

```csharp
var error = ConflictError.ForDuplicateResource(
    resourceName: "Email",
    conflictingValue: "user@example.com"
);

// Error Code: CONFLICT_DUPLICATE_RESOURCE
// Message: "A Email with the value 'user@example.com' already exists."
// Metadata: { resourceName: "Email", conflictingValue: "user@example.com" }
```

#### ForVersionMismatch()
Optimistic concurrency conflict:

```csharp
var error = ConflictError.ForVersionMismatch(
    resourceName: "Document",
    expectedVersion: "v1",
    currentVersion: "v2"
);

// Error Code: CONFLICT_VERSION_MISMATCH
// Message: "The Document has been modified. Expected version: v1, Current version: v2."
// Metadata: { resourceName: "Document", expectedVersion: "v1", currentVersion: "v2" }
```

#### ForStateConflict()
Resource in wrong state:

```csharp
var error = ConflictError.ForStateConflict(
    resourceName: "Order",
    currentState: "Shipped",
    requiredState: "Pending"
);

// Error Code: CONFLICT_STATE
// Message: "Cannot perform operation. Order is in 'Shipped' state but must be in 'Pending' state."
// Metadata: { resourceName: "Order", currentState: "Shipped", requiredState: "Pending" }
```

### Example Usage

```csharp
public async Task<Result<User>> CreateUserAsync(CreateUserRequest request)
{
    var existing = await _repository.FindByEmailAsync(request.Email);
    if (existing != null)
        return ConflictError.ForDuplicateResource("Email", request.Email);
    
    // Create user...
}

public Result ProcessOrder(Order order)
{
    if (order.Status != OrderStatus.Pending)
        return ConflictError.ForStateConflict(
            "Order",
            order.Status.ToString(),
            OrderStatus.Pending.ToString()
        );
    
    // Process order...
}
```

---

## ValidationError

**HTTP Status:** 422 Unprocessable Entity  
**Use When:** Request validation fails

### Factory Methods

#### WithDefaults()
Basic validation error:

```csharp
var error = ValidationError.WithDefaults("Validation failed");
```

#### ForField()
Field-specific validation error:

```csharp
var error = ValidationError.ForField(
    fieldName: "Age",
    validationMessage: "Must be 18 or older"
);

// Error Code: VALIDATION_ERROR
// Message: "Validation failed for field 'Age': Must be 18 or older"
// Metadata: { fieldName: "Age", validationMessage: "Must be 18 or older" }
```

### Example Usage

```csharp
public Result<User> ValidateUser(User user)
{
    if (user.Age < 18)
        return ValidationError.ForField("Age", "Must be 18 or older");
    
    if (user.Name.Length < 2)
        return ValidationError.ForField("Name", "Must be at least 2 characters");
    
    return Result<User>.Ok(user);
}
```

---

## InternalServerError

**HTTP Status:** 500 Internal Server Error  
**Use When:** Unexpected server-side errors occur

### Factory Methods

#### WithDefaults()
Basic server error:

```csharp
var error = InternalServerError.WithDefaults();

// Error Code: INTERNAL_SERVER_ERROR
// Message: "An internal server error occurred."
```

#### FromException()
Create from exception:

```csharp
try
{
    // Database operation
}
catch (Exception ex)
{
    var error = InternalServerError.FromException(
        ex,
        message: "Database operation failed"
    );
    
    // Error Code: INTERNAL_SERVER_ERROR
    // Message: "Database operation failed"
    // Details: Exception message
    // Metadata: { exceptionType, exceptionMessage, stackTrace }
}
```

#### ForOperation()
Operation-specific error:

```csharp
var error = InternalServerError.ForOperation(
    operationName: "ProcessPayment",
    exception: ex
);

// Error Code: INTERNAL_SERVER_ERROR
// Message: "An error occurred during ProcessPayment operation."
// Metadata: { operation: "ProcessPayment", ... }
```

#### WithCode()
Custom error code:

```csharp
var error = InternalServerError.WithCode(
    code: "DATABASE_ERROR",
    message: "Failed to connect to database"
);
```

### Example Usage

```csharp
public async Task<Result<User>> CreateUserAsync(User user)
{
    try
    {
        await _repository.AddAsync(user);
        return Result<User>.Ok(user);
    }
    catch (DbException ex)
    {
        _logger.LogError(ex, "Database error creating user");
        return InternalServerError.ForOperation("CreateUser", ex);
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Unexpected error creating user");
        return InternalServerError.FromException(ex, "Failed to create user");
    }
}
```

---

## 🛠️ Creating Custom Errors

### Using Error Constructor

```csharp
var error = new Error(
    code: "CUSTOM_ERROR",
    message: "A custom error occurred",
    details: "Additional details about the error",
    metadata: new Dictionary<string, object>
    {
        { "customField", "customValue" },
        { "timestamp", DateTime.UtcNow }
    }
);
```

### Using ErrorBuilder

```csharp
var error = ErrorBuilder
    .Create("PAYMENT_FAILED", "Payment processing failed")
    .WithDetails("Credit card was declined")
    .AddMetadata("orderId", orderId)
    .AddMetadata("amount", amount)
    .AddMetadata("gateway", "Stripe")
    .WithException(ex)
    .Build();
```

### Creating Custom Error Types

```csharp
public class PaymentError : Error
{
    public PaymentError(string message, string gateway, decimal amount)
        : base("PAYMENT_ERROR", message)
    {
        AddMetadata("gateway", gateway);
        AddMetadata("amount", amount);
    }

    public static PaymentError InsufficientFunds(decimal required, decimal available)
        => new PaymentError(
            $"Insufficient funds. Required: {required}, Available: {available}",
            "Internal",
            required
        );
}

// Usage
return PaymentError.InsufficientFunds(100.00m, 50.00m);
```

---

## 📊 Error Code Constants

ResultFlow provides constants for all error codes:

```csharp
using ResultFlow.Errors;

// Access via ErrorCodes class
var code = ErrorCodes.NotFound.Resource;            // "NOT_FOUND"
var code = ErrorCodes.BadRequest.InvalidParameter;  // "BAD_REQUEST_INVALID_PARAMETER"
var code = ErrorCodes.Conflict.DuplicateResource;   // "CONFLICT_DUPLICATE_RESOURCE"
```

---

## 🎯 Best Practices

1. **Use Specific Error Types:** Choose the most specific error type for your scenario
2. **Include Context:** Add relevant metadata to help debugging
3. **Consistent Messages:** Use factory methods for consistent error messages
4. **Log Errors:** Always log errors before returning them
5. **Don't Expose Internals:** Use generic messages for InternalServerError in production

---

**Next:** [Functional Operations](Functional-Operations) | [Pattern Matching](Pattern-Matching)
