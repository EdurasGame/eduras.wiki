What is this?
=============

The server console is a simple tool that lets hosts modify server and game configuration at runtime. This includes kicking players, changing game mode, etc.

This document describes how you can implement new commands.

Architecture
============

The server console is a singleton that holds a list of commands and has access to a ConsoleEventTriggerer. User input will be parsed and command's onCommand method will be called.

How to implement new commands
=============================

Implemenenting a new console command is one of the easiest things you can do. Just follow these steps to complete the creation of a new command.

Step 1
------

Have a look at the `ConsoleEventTriggerer` in logic package. You have to implement a method for your command here to access the server logic.

Step 2
------

After you finished that, move over to `serverconsole.commands` package and create a new class for your command that inherits from `ConsoleCommand`.

You will see that you need at least two methods:

-   A constructor that calls the superconstructor in the following way: `super(String commmand, String description)`

-   The overridden method:

        @Override
        public void onCommand(String[] args, ServerConsole console, ConsoleEventTriggerer triggerer)
        { ... }

In the constructor, you can access several methods to specify your command. The console automatically checks for a valid number of arguements. To influence this for your command, use one or multiple of the following methods:

-   `setMaximumNumArgs(int)`

-   `setMinimumNumArgs(int)`

-   `setExactNumArgs(int)`

Consider the JavaDoc for detailed information on them.

*Important note:* If you use `setMaximumNumArgs` and `setMinimumNumArgs`, call `setMaximumNumArgs` first!

To print your output to console, you can use `console.println(String)` and `console.printlnf(String, Object...)`. See JavaDoc for details.

Step 3
------

Finally, you have to register the event to the console. This is generally done in `CommandInitializer` in the same package. Just add a line for your command and it will be available on console start.

Alternatively you can register your command at any time you want at runtime. To do so, just call from anywhere the method `ServerConsole.registerCommand(ServerCommand)` and the command will be initialized on the fly.
