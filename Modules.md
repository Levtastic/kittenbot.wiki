# Modules

All bot functionality is handled through Modules as much as possible, from superficial actions like logging events, to core features like how messages are sent to IRC users.

A fully functional example module can be found [here](Example-Module).

## Creating a Module

Modules exist as .py scripts in the /modules/ directory, and all must implement an `init()` function.

This function is called as soon as the module is loaded, and has immediate global access to both an [event_handler](Event-Hooks) and the [bot](Bot) itself.

A module's name and how a module is constructed beyond the init() function doesn't affect how the bot interacts with it, but it is often standard practice to declare a class instance that handles the module behaviour. This instance is kept alive (referenced) by the [event_handler](Event-Hooks) for as long as event hooks still exist referencing it.

#### Final Note

Modules can be reloaded by the bot. If your module needs to run additional cleanup or maintain variables between instances, the [`modulehandler:before_init_modules`](Event-Hooks#modulehandlerbefore_init_modules) and [`modulehandler:after_load_modules`](Event-Hooks#modulehandlerafter_load_modules) events can be used to detect when your module is about to be replaced with a new instance, and `bot.module_parameters` is a dictionary which you can use to pass variables between instances. See [`random_actions.py`](../../blob/master/modules/random_actions.py#L47-L54) for an example of this.