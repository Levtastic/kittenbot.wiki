# Bot

All Modules have global access to the Bot object, giving them the ability to use the Bot framework to interact with IRC servers.

The bot inherits the [`SingleServerIRCBot`](https://pythonhosted.org/irc/irc.html#irc.bot.SingleServerIRCBot) from the [`irc`](https://pypi.python.org/pypi/irc/) package.

I'm only documenting here the functions and attributes not found in the above documentation.

## Attributes

### server_name

This is a friendly name for the current server connection. This can be used alongside variable names in the database to hold different values per-server.

### module_parameters

This is a `dict` used for holding variables used by modules which they can't hold internally.

## Functions

### send(connection, target, message, event = None, process_message = True)

Provide the `event` object if possible, as it allows more options for message processing, but it isn't completely required.

### quit(connection, event, message = '')

This function will begin the process of shutting down the bot, but will not immediately terminate, allowing you time to run lines of code immediately after calling this function.

### execute_delayed(connection, delay, function, arguments)

This function is the same as connection.execute_delayed, except it wraps the callback in a try/except block so that errors get printed instead of shutting the bot down.
