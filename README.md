# 🧩 MediatorLite – Handler Registration & Validation

MediatorLite is a lightweight mediator implementation for .NET, following the mediator pattern to facilitate request/response and publish/subscribe eventing.

## 📦 Installation

Add the required `.cs` files to your project or reference the `MediatorLite` package if available.

Be sure to register MediatorLite and your handlers in your DI container:

```csharp
services.AddMediator(typeof(Program).Assembly);
```

## 🧭 Handler Registration

To participate in the mediator's pipeline, implement the relevant interfaces:

| Handler Type | Interface Example | Description                        |
|--------------|------------------|------------------------------------|
| Request/Response | `IRequestHandler<MyQuery, MyResult>` | Handles a request and returns a result |
| Command (No Response) | `IRequestHandler<MyCommand>`      | Handles a command (void)              |
| Notification | `INotificationHandler<MyNotification>`   | Handles a published event             |
| Pipeline Behavior | `IPipelineBehavior<TRequest,TResponse>` or `IPipelineBehavior<TRequest>` | Add cross-cutting logic (validation, logging, etc.) |

## 🚦 Handler Validation Extension

**New in vNext!**  
You can now validate that your mediator handlers are registered correctly—before your app starts serving requests.

### Why validate?

- Ensures **exactly one** handler per request/command type is registered.
- Fails fast at startup—not at runtime.
- Prevents subtle bugs due to ambiguous handlers or missing registrations.

### How to validate

Add the following extension to your startup logic:

```csharp
app.Services.ValidateMediatorHandlers();
```

#### Sample usage in typical ASP.NET Core app:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddMediator(typeof(Program).Assembly);
// Register your handlers here

var app = builder.Build();

app.Services.ValidateMediatorHandlers();  // <-- Ensures handler registration is correct!

app.Run();
```

### What does validation do?

- Scans all registered services for implementations of `IRequestHandler<,>` and `IRequestHandler<>`.
- Throws an `InvalidOperationException` if:
  - A request type has **no** handlers registered.
  - A request type has **multiple** handlers registered.

#### Example error:

```
Mediator validation failed with 2 error(s):
  1. Request 'CreateOrder' has 0 handlers registered. Only one is required.
  2. Request 'GetUser' has 2 handlers registered. Only one is required.
```

### API Reference

```csharp
public static IServiceProvider ValidateMediatorHandlers(this IServiceProvider provider)
```

- **Returns:** The original `IServiceProvider` (for fluent API/chaining)
- **Throws:** `InvalidOperationException` with detailed error message on validation failure.
- **When to call:** **After** building your service provider and registering all handlers, **before** serving requests.

### Notes

- Only checks `IRequestHandler<,>` and `IRequestHandler<>`. Does **not** validate notification handlers or pipeline behaviors.
- Useful for tests—call in your test setup to catch registration mistakes early.
- You may call this method multiple times; it will always validate the current registrations.

---

## ❓FAQ

**Q: What about notification handlers?**  
A: Notifications may have zero or more handlers by design (publish/subscribe), so no uniqueness validation applies.

**Q: Do I need to call `ValidateMediatorHandlers` every time I build my provider?**  
A: Only once after registering services (startup or test setup).

---

## 📋 Example: Full Workflow

```csharp
// 1. Program.cs or Startup
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddMediator(typeof(Program).Assembly);
builder.Services.AddScoped<IRequestHandler<GetUser, User>, GetUserHandler>();

var app = builder.Build();

app.Services.ValidateMediatorHandlers();

// 2. Handler
public class GetUserHandler : IRequestHandler<GetUser, User>
{
    // ...handler implementation...
}
```

---

For advanced scenarios or custom integration, see the included XML doc comments and source code.