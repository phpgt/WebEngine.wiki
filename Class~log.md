The `Log` class allows code to write log messages from anywhere in the application, and comes with the following useful logging features:

* Logging can be configured differently in different environments. For example, only warning and error messages can be logged in live environments, info logs can be made in staging servers, and all debugging and trace logs can be logged in development environments.
* Logging can be configured on a class-by-class basis. For example, you may want to disable logs being written from a particular class when in the development environment (because there are missing API keys, no internet connection, etc), but still want to log everything else - or you may only wish to log from a particular class/classes in particular environments.
* Logs show the file and line number where they were triggered.
* Format of text logged out can be changed by modifying a pattern.

## Basic usage 

// TODO.