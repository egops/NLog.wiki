This describes NLog for .NET Framework (.NET ver. 3.5 - 4.8) and .NET Core (NetStandard 1.3+)

使用以下几个步骤开始 NLog:

1. [nuget 安装 NLog](NLog-Install)
2. [配置 NLog Targets](#配置-NLog-Targets)
3. [写日志](#写日志)

配置好NLOG后, 浏览以下:

- [Layouts and LayoutRenderers](#Layouts-and-LayoutRenderers)
- [Target Wrappers](#Target-Wrappers)
- [NLog 最佳实践](#Best-practices-for-using-NLog)

如果NLOG没有如预期运行, 查看 [常见问题](NLog-Install#Troubleshooting) 章节.

如果你想使用 Microsoft Extension Logging (MEL) 查看 [.NET Core](Getting-started-with-NET-Core-2---Console-application) 跟 [ASP.NET.Core](Getting-started-with-ASP_NET-Core-3).

## 配置 NLog Targets
至少需要配置一个 NLog targets NLOG才能正常开始工作.

可以通过在项目中添加 XML 配置文件: `NLog.config` (文件属性设置成如果更新则复制) 来配置 NLog, NLog会自动搜索多个文件可能存放的位置查找它: [searching multiple file locations](Configuration-file#configuration-file-locations). 以下是一个简单的 `NLog.config`:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

    <targets>
        <target name="logfile" xsi:type="File" fileName="file.txt" />
        <target name="logconsole" xsi:type="Console" />
    </targets>

    <rules>
        <logger name="*" minlevel="Info" writeTo="logconsole" />
        <logger name="*" minlevel="Debug" writeTo="logfile" />
    </rules>
</nlog>
```

也可以从代码配置:

```csharp
var config = new NLog.Config.LoggingConfiguration();

// 日志的输出目标: 文件或者控制台
var logfile = new NLog.Targets.FileTarget("logfile") { FileName = "file.txt" };
var logconsole = new NLog.Targets.ConsoleTarget("logconsole");
            
// 日志到目标的映射规则
config.AddRule(LogLevel.Info, LogLevel.Fatal, logconsole);
config.AddRule(LogLevel.Debug, LogLevel.Fatal, logfile);
            
// 应用配置
NLog.LogManager.Configuration = config;
```

[规则](Configuration-file#rules) 指定了日志将会被输出到哪个Target. 规则还指定了 [filtering options](Filtering-log-messages#routing) 来限制只输出相关的日志. 一般使用 logger-name, loglevel 进行限制 (比如: `name="*" minlevel="Trace"` 代表所有日志).

See also [Configuration File](Configuration-file) 或 [Configure from code](Configure-from-code)

See also [Available NLog Targets](Targets#available-targets) for output.

## 写日志
```csharp
public static class Program
{
    private static readonly NLog.Logger Logger = NLog.LogManager.GetCurrentClassLogger();

    public static void Main()
    {
        try
        {
           Logger.Info("Hello world");
           System.Console.ReadKey();
        }
        catch (Exception ex)
        {
           Logger.Error(ex, "Goodbye cruel world");
        }
    }
}  
```

Logger 有多个可选的 LogLevels, logging-rules 使用它来指定输出到哪个Target (也就是上述配置例子中的 `minLevel`). LogLevel 用以表示日志的 粒度/重要性. NLog 主要通过 logger name 与 log level 来路由日志消息.

NLog 支持以下 [日志级别](Configuration-file#log-levels):
* `Trace` - 非常细粒度的日志, 其中可能包括大量信息，如协议有效载荷。此日志级别通常仅在开发期间启用
* `Debug` - 调试信息，没有Trace详细，通常不在生产环境中启用
* `Info` - 信息消息，通常在生产环境中启用
* `Warn` - 警告消息，通常用于非关键问题，可以恢复或是临时故障
* `Error` - 错误消息-大多数情况下都是 `异常`
* `Fatal` - 非常严重的错误!

logger 并非直接绑定在某个Target上. 每条写入到 logger 的日志通过配置 [[logging-rules configuration|Configuration-file#rules]] 都可以被配置成输出到多个Target. 这种分离可以让你不用修改每个文件就可以重新指定日志的输出位置, 你只需要在一个地方更新配置即可. 查看 [Filtering log messages](Filtering-log-messages).

NLog 还支持很多 logging abstractions, 比如 [Microsoft Extension Logging](https://github.com/NLog/NLog.Extensions.Logging/wiki) 和 [LibLog](https://github.com/damianh/LibLog).

### Layouts and LayoutRenderers
NLog 允许你定义消息被输出到Target时应该如何显示. 以下展示了在大部分 NLog Target 中使用的基本的 `SimpleLayout` :

```xml
<target name="logfile" xsi:type="File" fileName="file.txt" layout="${longdate}|${level:uppercase=true}|${logger}|${message}" />
```

你也可以把它配置成具有更多的上下文信息 (比如 `${threadid}`):

```xml
<target name="logfile" xsi:type="File" fileName="file.txt" layout="${longdate}|${level:uppercase=true}|${logger}|${threadid}|${message}|${exception:format=tostring}" />
```

从这里可以查看到完整的列表: [Layout Renderers](Layout-Renderers)

也可以使用更复杂的 Layout 来替代 `SimpleLayout`:
* [[CsvLayout]]
* [[JsonLayout]]
* [[XmlLayout]]

从这里可以查看到完整的列表: [[Layouts]]

### Target Wrappers
NLog supports special kinds of targets which do not do any logging by themselves, but which modify the behavior of other loggers. Those targets are called wrappers. The most commonly used ones are:
* [AsyncWrapper](AsyncWrapper-target) - Improves [[Performance]] by providing asynchronous, buffered execution of target writes.
* [BufferingWrapper](BufferingWrapper-target) - Simple batching of log messages. Maybe only send batch when certain log event occurs (Ex. Exception).
* [FallbackGroup](FallbackGroup-target) - Provides fallback-on-error.
* [RetryingWrapper](RetryingWrapper-target) - Provides retry-on-error.

从这里可以查看到完整的列表: [Target Wrappers](Targets#wrappers)

有一个快捷的方式来打开所有Target的 AsyncWrapper, 使用 `async="true"`:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">

    <targets async="true">
        <target name="logfile" xsi:type="File" fileName="file.txt" />
    </targets>

    <rules>
        <logger name="*" minlevel="Info" writeTo="logfile" />
    </rules>
</nlog>
```

这会使得所有写入该文件的操作变成异步的, 可以改善进程的响应性.

### Best practices for using NLog

#### 1. Logger should be a static variable in each class
When using `LogManager.GetCurrentClassLogger`:

Creating a new Logger has a small overhead, as it has to acquire locks and allocate objects.

Therefore it is recommended to create the logger like this:

```csharp
namespace MyNamespace
{
  public class MyClass
  {
    private static NLog.Logger logger = NLog.LogManager.GetCurrentClassLogger();
  }
}
```

#### 2. Logger should handle string formatting
Avoid performing string allocation or string concatenation upfront, but instead let the Logger do the formatting. This will allow NLog to defer the formatting and reduce overhead.

[Structured logging](How-to-use-structured-logging) is recommended, e.g.

```csharp
logger.Info("Hello {Name}", "Earth");
```

Or using string-format syntax:

```csharp
logger.Info("Hello {0}", "Earth");
```


#### 3. Logger should be given the Exception
Avoid giving the Exception as formatting parameter, but instead provide it explicitly as first parameter. This will help the NLog targets to provide better logging.

```csharp
try
{
}
catch (Exception ex)
{
    logger.Error(ex, "Something bad happened");
}
```

#### 4. Validate XML configuration from `NLog.config`
NLog swallows by default all exceptions, so problems with logging will not cause the application to break. But for many application the logging is very critical, so if the initial NLog configuration fails, then it is fatal.

Adding `throwConfigExceptions="true"` will make NLog complain when something is wrong with the configuration:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<nlog xmlns="http://www.nlog-project.org/schemas/NLog.xsd"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      throwConfigExceptions="true">
</nlog>
```

There is also a setting called `throwExceptions="true"`, which should never be used in production as it can cause havoc for your application. It is intended for unit testing and local troubleshooting. See also [Troubleshooting Configuration](Configuration-file#troubleshooting-logging)

#### 5. Remember to Flush
NLog will by default attempt to flush automatically at application shutdown. Microsoft Windows give .NET applications a limited amount of time to perform shutdown (usually 2 sec) before being terminated. If having a NLog configuration with NLog Targets that requires network-traffic (Http, Mail, Tcp), then it is a really good idea to perform a manual Flush/Shutdown independent on running on Linux/Windows.

```C#
NLog.LogManager.Shutdown(); // Flush and close down internal threads and timers
```

NET Application running on Mono/Linux are required to stop threads/timers before entering application shutdown phase. Failing to do this will cause unhandled exceptions and segmentation faults, and other unpredictable behavior.