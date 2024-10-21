#### Overview

The **`ConsoleLoggerProvider`** and **`ConsoleLogger`** classes in **CodeMonkeys CMS** provide a simple logging mechanism that writes log messages to the console. These classes are used to log various levels of information, such as errors, warnings, and debug messages, directly to the console during the application's runtime or development.

This custom logger is useful in scenarios where logging is needed without the overhead of external logging providers like file logging, database logging, or cloud-based logging solutions.

---

### Key Responsibilities

1. **Console Logging**:
   - The **`ConsoleLogger`** class outputs log messages to the console, displaying the log level, category name, and formatted log message.

2. **Custom Log Level Control**:
   - The **`ConsoleLoggerProvider`** allows developers to specify the minimum log level for messages to be logged. Messages with a log level lower than the specified threshold will be ignored.

3. **Scoping**:
   - Although scoping is not implemented in this example, the `BeginScope` method can be used to track contextual information across different logging calls if needed.

---

### Class Details

#### `ConsoleLoggerProvider` Class

The **`ConsoleLoggerProvider`** is responsible for creating instances of the **`ConsoleLogger`**. It takes a `LogLevel` as a parameter to control the minimum log level for the messages that are logged.

##### Class Declaration:

```csharp
public class ConsoleLoggerProvider : ILoggerProvider
{
    private readonly LogLevel _logLevel;

    public ConsoleLoggerProvider(LogLevel logLevel)
    {
        _logLevel = logLevel;
    }

    public ILogger CreateLogger(string categoryName)
    {
        return new ConsoleLogger(categoryName, _logLevel);
    }

    public void Dispose() { }
}
```

- **Constructor**: Takes a `LogLevel` as a parameter and assigns it to the private `_logLevel` field.
- **`CreateLogger` Method**: Creates and returns an instance of **`ConsoleLogger`** with the specified `categoryName` and the log level from the provider.
- **`Dispose` Method**: In this implementation, the `Dispose` method does not perform any actions, but it could be expanded for resource management if needed.

#### `ConsoleLogger` Class

The **`ConsoleLogger`** is responsible for formatting and writing the log messages to the console. It checks if the log level is enabled and, if so, formats and outputs the log message.

##### Class Declaration:

```csharp
public class ConsoleLogger : ILogger
{
    private readonly string _categoryName;
    private readonly LogLevel _logLevel;

    public ConsoleLogger(string categoryName, LogLevel logLevel)
    {
        _categoryName = categoryName;
        _logLevel = logLevel;
    }

    public IDisposable? BeginScope<TState>(TState state) where TState : notnull
    {
        // Implement scoping logic if needed
        return null;
    }

    public bool IsEnabled(LogLevel logLevel) => logLevel >= _logLevel;

    public void Log<TState>(LogLevel logLevel, EventId eventId, TState state, Exception? exception, Func<TState, Exception?, string> formatter)
    {
        if (IsEnabled(logLevel))
        {
            var message = formatter(state, exception);
            Console.WriteLine($"{DateTime.Now} [{logLevel}] {_categoryName}: {message}");
        }
    }
}
```

- **Constructor**: Initializes the `ConsoleLogger` with the `categoryName` and the `logLevel`.
- **`BeginScope` Method**: This method is not fully implemented in this class, but it can be used to add scoping logic if needed.
- **`IsEnabled` Method**: Determines whether the logger is enabled for a specific `LogLevel`. It only allows log messages with a log level greater than or equal to the `_logLevel`.
- **`Log` Method**: Formats the log message using the provided `formatter` function and writes it to the console. The log message is prefixed with the current date and time, the log level, and the category name.

---

### Key Features

1. **Log Level Control**:
   - The **`ConsoleLoggerProvider`** accepts a `LogLevel` during initialization, allowing you to control which messages are logged. Messages below the specified log level will not be displayed.

2. **Simple Console Output**:
   - The **`ConsoleLogger`** writes log messages to the console with a timestamp and the log level, making it a straightforward tool for development and debugging.

3. **Scope Support**:
   - While scoping is not fully implemented in this example, the **`BeginScope`** method provides an entry point to add scoping logic in the future. Scoping is useful for tracking related log messages across multiple operations.

---

### Usage

Here is an example of how to use the **`ConsoleLoggerProvider`** and **`ConsoleLogger`** in a .NET Core or ASP.NET Core application:

#### Example Usage:

```csharp
var loggerFactory = LoggerFactory.Create(builder =>
{
    builder.AddProvider(new ConsoleLoggerProvider(LogLevel.Information));
});

var logger = loggerFactory.CreateLogger("Application");
logger.LogInformation("This is an information message.");
logger.LogError("This is an error message.");
```

In this example:

- A `LoggerFactory` is created, and the **`ConsoleLoggerProvider`** is added with a log level of `Information`. This means that only log messages of level `Information` and higher will be logged.
- The logger logs an informational message and an error message. These will be displayed in the console output with their respective log levels.

---

### Customization

1. **Log Level Customization**:
   - You can change the log level by providing a different `LogLevel` to the **`ConsoleLoggerProvider`**. For example, setting `LogLevel.Debug` will allow all messages with a level of `Debug` and higher to be logged.

2. **Formatting**:
   - You can customize the format of the log output by modifying the `Log` method in the **`ConsoleLogger`**. For instance, you can add additional information like thread IDs, exception details, or other contextual data.

3. **Scoping**:
   - While not implemented in this example, the **`BeginScope`** method can be used to track log messages across different contexts (e.g., requests, background tasks). This would help in providing more detailed and structured log output.

---

### Conclusion

The **`ConsoleLoggerProvider`** and **`ConsoleLogger`** provide a simple yet flexible way to log messages to the console in **CodeMonkeys CMS**. By controlling the log level, it helps developers filter the amount of logging information and only capture the essential messages. This logger can be expanded with scoping or custom formatting features as needed for more complex logging requirements.