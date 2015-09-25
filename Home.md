# KittenBot

KittenBot is a Kitten IRC bot, built on the [irc](https://pypi.python.org/pypi/irc/) python framework.

Effort has been made to keep all kitten-like code in the database, and not in the actual bot code. The intention is for the bot to be easily re-used as any kind of response bot.

Highly configurable through database values, and highly modular allowing new functionality to be bolted on using [Module](Modules) files and [Event Hooks](Event-Hooks), which can fire [Bot](Bot) functions.

A notable module which requires its own page is the [DB](DB) module, which handles storing and retrieving data.

Basically a "my first irc bot" project, and "my first git repo" experience for me.

## Wiki Pages

+ [Home](Home)
+ [Modules](Modules)
+ [Event Hooks](Event-Hooks)
+ [Bot](Bot)
+ [DB](DB)
+ [Example Module](Example-Module)
