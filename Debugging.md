Overview
========

EduLog is our custom logging tool. It is designed to help developers to analyze and filter console output. This includes error messages, info messages and much more.

EduLog is based on the Java built-in logging methods.

> **Note**
>
> EduLog is still in development. So feel free to report any issues or feature requests.
>
> We are planning to create a log file analyzer to make reading logfiles easier.

From a programmer's point of view
=================================

General setup
-------------

To enable EduLog, it must be initialized once (preferred in the main method). To do so, just call the `init()` method of EduLog. If you want to use a custom output file, add a parameter with the filename.

You may change the default logging thresholds (WARNING). To do so, call `setBasicLogLimit, setConsoleLogLimit or
                    setFileLogLimit` . Note, that the basic log limit must be below both others to make them apply.

Take a look at `Eduras.java` to view an example.

Logging
-------

When coding, using EduLog is quite simple. Just don't use `System.out` anymore. Instead, use EduLog's builtin static methods that are quite easy to understand.

First, every class that uses logging requires a static call to retrieve its logger:

    private final static Logger L = EduLog.getLoggerFor(ObjectFactory.class.getName());

Replace `ObjectFactory` with the name of your class.

Then, you can use the `L` class to log:

-   *info(String s)* used for info messages (e.g. listening on port x).

-   *warning(String s)* used for warning messages (e.g. player already existing).

-   *severe(String s)* used for error messages (e.g. could not bind socket).

-   *fine(String s)* used for debug messages and other useless notifications.

-   *log(Level l, String s, Throwable t)* used to append an exception to your message. Use this in catch-blocks for example.

To pass exceptions, use the last method. The following example includes exception passing and also localization:

    try {
        server.start();
    } catch (ServerNotReadyForStartException e) {
        L.log(Level.SEVERE, Localization.getStringF("Server.notready", e.getMessage()), e);
        return;
    }
