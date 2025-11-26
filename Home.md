# Welcome to ResultFlow Wiki

![ResultFlow](https://img.shields.io/badge/ResultFlow-2.0.2-blue)
![.NET](https://img.shields.io/badge/.NET-8%20|%209%20|%2010-purple)
![License](https://img.shields.io/badge/license-MIT-green)

A comprehensive, lightweight, and powerful implementation of the **Result Pattern** for C# that provides elegant error handling and railway-oriented programming.

---

## 📚 Quick Navigation

### Getting Started
- **[Installation Guide](Installation)** - How to install ResultFlow packages
- **[Quick Start](Quick-Start)** - Get up and running in 5 minutes
- **[Core Concepts](Core-Concepts)** - Understanding the Result pattern

### Core Library (ResultFlow)
- **[Result<T> API](Result-API)** - Complete API reference for Result<T>
- **[Result API](Result-Void-API)** - Void operations (non-generic Result)
- **[Error Types](Error-Types)** - Built-in error types and custom errors
- **[Functional Operations](Functional-Operations)** - Map, Bind, Filter, Tap, Then
- **[Pattern Matching](Pattern-Matching)** - Using Match() for control flow
- **[Async Operations](Async-Operations)** - Working with Task<Result<T>>

### Extensions
- **[ASP.NET Core Integration](ASP.NET Core Integration)** - Web API integration
- **[FluentValidation Integration](FluentValidation-Integration)** - Validation integration

### Guides & Patterns
- **[Best Practices](Best-Practices)** - Recommended usage patterns
- **[Railway-Oriented Programming](Railway-Oriented-Programming)** - Chaining operations
- **[Error Handling Guide](Error-Handling-Guide)** - Comprehensive error handling
- **[Migration Guide](Migration-Guide)** - Migrating from exceptions to Results

### Examples & Samples
- **[Code Examples](Code-Examples)** - Real-world usage examples
- **[Sample Projects](Sample-Projects)** - Complete sample applications
- **[Common Patterns](Common-Patterns)** - Frequently used patterns

### Reference
- **[API Reference](API-Reference)** - Complete API documentation
- **[HTTP Status Mapping](HTTP-Status-Mapping)** - Error to HTTP status codes
- **[Changelog](Changelog)** - Version history and changes
- **[FAQ](FAQ)** - Frequently asked questions

---

## 🎯 What is ResultFlow?

ResultFlow is a modern C# library that implements the Result pattern, providing a clean alternative to exception-based error handling. It enables:

- ✅ **Type-Safe Error Handling** - Compile-time guarantees for success/failure paths
- ✅ **Railway-Oriented Programming** - Chain operations with automatic error propagation
- ✅ **Functional Programming** - Map, Bind, Filter, and more
- ✅ **ASP.NET Core Ready** - Automatic HTTP status code mapping
- ✅ **Zero Dependencies** - Core library has no external dependencies
- ✅ **High Performance** - `readonly struct` implementation

---

## 📦 Packages

| Package | Version | Description | Documentation |
|---------|---------|-------------|---------------|
| **ResultFlow** | 2.0.2 | Core Result pattern library | [Docs](Installation#resultflow) |
| **ResultFlow.AspNetCore** | 2.0.2 | ASP.NET Core integration | [Docs](AspNetCore-Integration) |
| **ResultFlow.FluentValidation** | 2.0.2 | FluentValidation integration | [Docs](FluentValidation-Integration) |

---

## 🚀 Quick Example

```csharp
using ResultFlow.Results;
using ResultFlow.Errors;

// Service method
public async Task<Result<User>> GetUserAsync(int id)
{
    if (id <= 0)
        return BadRequestError.ForInvalidParameter("id", "Must be positive");
    
    var user = await _repository.FindAsync(id);
    if (user == null)
        return NotFoundError.ByIdentifier("User", id);
    
    return Result<User>.Ok(user);
}

// Controller
[HttpGet("{id}")]
public async Task<IActionResult> GetUser(int id)
{
    var result = await _userService.GetUserAsync(id);
    return result.ToActionResult(); // Automatic HTTP status mapping!
}

// Pattern matching
var message = result.Match(
    onSuccess: user => $"Welcome, {user.Name}!",
    onFailure: error => $"Error: {error.Message}"
);
```

---

## 🎓 Learning Path

**New to ResultFlow?** Follow this learning path:

1. **[Installation](Installation)** - Install the packages
2. **[Quick Start](Quick-Start)** - Your first Result
3. **[Core Concepts](Core-Concepts)** - Understand the basics
4. **[Error Types](Error-Types)** - Learn about built-in errors
5. **[Functional Operations](Functional-Operations)** - Master Map, Bind, Filter
6. **[Railway-Oriented Programming](Railway-Oriented-Programming)** - Chain operations
7. **[ASP.NET Core Integration](AspNetCore-Integration)** - Build Web APIs
8. **[Best Practices](Best-Practices)** - Write production-ready code

---

## 💡 Why ResultFlow?

### Traditional Exception-Based Code
```csharp
public async Task<User> GetUserAsync(int id)
{
    try
    {
        if (id <= 0)
            throw new ArgumentException("Invalid ID");
        
        var user = await _repository.FindAsync(id);
        if (user == null)
            throw new NotFoundException("User not found");
        
        return user;
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "Error getting user");
        throw;
    }
}
```

### ResultFlow Approach
```csharp
public async Task<Result<User>> GetUserAsync(int id)
{
    if (id <= 0)
        return BadRequestError.ForInvalidParameter("id", "Must be positive");
    
    var user = await _repository.FindAsync(id);
    if (user == null)
        return NotFoundError.ByIdentifier("User", id);
    
    return Result<User>.Ok(user);
}
```

**Benefits:**
- 🎯 **Explicit** - Errors are part of the method signature
- 🔒 **Type-Safe** - Compiler ensures error handling
- 📊 **Traceable** - Clear error flow through the application
- ⚡ **Fast** - No exception throwing overhead
- 🧪 **Testable** - Easy to unit test all paths

---

## 🤝 Contributing

We welcome contributions! See our [Contributing Guide](Contributing) for details.

---

## 📞 Support

- 🐛 [Report Issues](https://github.com/saidshl/ResultFlow/issues)
- 💬 [Discussions](https://github.com/saidshl/ResultFlow/discussions)
- 📧 [Contact](mailto:said.souhayel@example.com)

---

## 📄 License

ResultFlow is licensed under the [MIT License](https://github.com/saidshl/ResultFlow/blob/master/LICENSE.txt).

---

**Made with ❤️ by [Said Souhayel](https://github.com/saidshl)**

*Last updated: 2025-01-15*

