The `Log` class allows code to write log messages from anywhere in the application, and comes with the following useful logging features:

* Logging can be configured differently in different environments. For example, only warning and error messages can be logged in live environments, info logs can be made in staging servers, and all debugging and trace logs can be logged in development environments.
* Logging can be configured on a class-by-class basis. For example, you may want to disable logs being written from a particular class when in the development environment (because there are missing API keys, no internet connection, etc), but still want to log everything else - or you may only wish to log from a particular class/classes in particular environments.
* Logs show the file and line number where they were triggered.
* Format of text logged out can be changed by modifying a pattern.

## Basic usage 
To begin logging out from your application, there is no need for any configuration files. The `Log` class can be called from any point within your application to obtain a `Logger` instance.

```
$logger = Log::get();
$logger->info("Your log message");
// Creates Default.log, writes line in the following format:
// "1970-01-01 12:00:00 INFO [/home/user/Webroot/AppName/File.php :13] Your log message"
```

## Obtaining a `Logger` instance
It is possible to create multiple Loggers within the same application by naming the logs in the `get` function. This allows all Loggers to be controlled globally by the Log config file, but output to individual named log files.

## Levels of logs
The following list shows each type of log level, in order of importance:

* FATAL - Severe events, typically causing the application to abort.
* ERROR - Non-fatal, but high-importance errors.
* WARN - Potentially harmful situations.
* INFO - Abstract informational messages; progress or application status.
* DEBUG - Low-level abstraction of debugging information.
* TRACE - Low-level, high-grain logging.

Different environments can be set up to log up to a certain log level in the log config file.

## Log config file
The log config file is optional, but can be used to set the following variables:

* Log level - The maximum level to log. Int between 0 and 5, or the name of the level. Default: 5.
* Path - Absolute path of directory to create log file. Default: APPROOT.  NOTE:  The log file name defaults to Default.log unless passed into the Log::get() method.
* Date pattern - [Date pattern](http://php.net/manual/en/function.date.php) to log each line with. Default: "Y-m-d H:i:s".
* Message format - Message pattern to log each line with. Default: "%DATETIME% %LEVEL% [%FILE% :%LINE%]\t%MESSAGE%\n".
* Class black/white list - Which classes to, or not to, allow logs to be written from. A black and white list can't be used in conjunction with one another. Default: empty array.

The config file should be placed at "APPROOT/Config/Log_Config.cfg.php", and should contain the declaration of the `Log_Config` class, extending `Config`. Each variable that requires overriding should be declared as a static variable in the class, the rest will be done for you.

An example config class:

```php
<?php class Log_Config extends Config {
public static $logLevel = "INFO";
public static $path = "/var/log/phpgt";
public static $datePattern = "d/m/Y H:i:s";
public static $messageFormat = "%DATETIME% %LEVEL% Your log: %MESSAGE%\n";
public static $classBlackList = array();
public static $classWhiteList = array();
}#
```