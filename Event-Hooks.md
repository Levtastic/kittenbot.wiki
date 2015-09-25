
# Event Hooks

Event hooks are the primary way modules interact with each other and IRC events. A module can both use existing hooks, and fire its own for other modules to pick up.

If it's ever necessary to make sure your event hook is the final one run, you can return an `eventhandler.StopHookIteration` object, which will halt the event handler from calling any more event hooks.

    return eventhandler.StopHookIteration(my_result)

Additionally, when hooking an event, there is an additional optional `priority` parameter which defaults to 500. Lower numbers go sooner, so an event with a priority of 400 will be called before all default priority events, and an event with a priority of 1000 will probably always be called last.

    event_handler.hook('bot:finish_init', on_finish_init, 700)

## Events

Jump to:

+ [IRC](#irc)
+ [Bot](#bot)
+ [Module Handler](#module-handler)
+ [Send](#send)
+ [Messages](#messages)
+ [Commands](#commands)
+ [Help](#help)
+ [Console](#console)
+ [DB](#db)
+ [Undo](#undo)

### IRC

All IRC events have 3 parameters: `bot`, `connection`, and `event`

    def init():
        event_handler.hook('irc:on_pubmsg', on_pubmsg)

    def on_pubmsg(bot, connection event):
        print('%s said "%s" in %s!' % (event.source, event.arguments[0], event.target))

#### **irc:on_error**
#### **irc:on_join**
#### **irc:on_kick**
#### **irc:on_mode**
#### **irc:on_part**
#### **irc:on_ping**
#### **irc:on_privmsg**
#### **irc:on_privnotice**
#### **irc:on_pubmsg**
#### **irc:on_pubnotice**
#### **irc:on_quit**
#### **irc:on_invite**
#### **irc:on_pong**
#### **irc:on_action**
#### **irc:on_topic**
#### **irc:on_nick**

#### **irc:on_dcc_connect**
#### **irc:on_dcc_disconnect**
#### **irc:on_dccmsg**
#### **irc:on_disconnect**
#### **irc:on_ctcp**
#### **irc:on_ctcpreply**

#### **irc:on_welcome**
#### **irc:on_yourhost**
#### **irc:on_created**
#### **irc:on_myinfo**
#### **irc:on_featurelist**
#### **irc:on_tracelink**
#### **irc:on_traceconnecting**
#### **irc:on_tracehandshake**
#### **irc:on_traceunknown**
#### **irc:on_traceoperator**
#### **irc:on_traceuser**
#### **irc:on_traceserver**
#### **irc:on_traceservice**
#### **irc:on_tracenewtype**
#### **irc:on_traceclass**
#### **irc:on_tracereconnect**
#### **irc:on_statslinkinfo**
#### **irc:on_statscommands**
#### **irc:on_statscline**
#### **irc:on_statsnline**
#### **irc:on_statsiline**
#### **irc:on_statskline**
#### **irc:on_statsqline**
#### **irc:on_statsyline**
#### **irc:on_endofstats**
#### **irc:on_umodeis**
#### **irc:on_serviceinfo**
#### **irc:on_endofservices**
#### **irc:on_service**
#### **irc:on_servlist**
#### **irc:on_servlistend**
#### **irc:on_statslline**
#### **irc:on_statsuptime**
#### **irc:on_statsoline**
#### **irc:on_statshline**
#### **irc:on_luserconns**
#### **irc:on_luserclient**
#### **irc:on_luserop**
#### **irc:on_luserunknown**
#### **irc:on_luserchannels**
#### **irc:on_luserme**
#### **irc:on_adminme**
#### **irc:on_adminloc1**
#### **irc:on_adminloc2**
#### **irc:on_adminemail**
#### **irc:on_tracelog**
#### **irc:on_endoftrace**
#### **irc:on_tryagain**
#### **irc:on_n_local**
#### **irc:on_n_global**
#### **irc:on_none**
#### **irc:on_away**
#### **irc:on_userhost**
#### **irc:on_ison**
#### **irc:on_unaway**
#### **irc:on_nowaway**
#### **irc:on_whoisuser**
#### **irc:on_whoisserver**
#### **irc:on_whoisoperator**
#### **irc:on_whowasuser**
#### **irc:on_endofwho**
#### **irc:on_whoischanop**
#### **irc:on_whoisidle**
#### **irc:on_endofwhois**
#### **irc:on_whoischannels**
#### **irc:on_liststart**
#### **irc:on_list**
#### **irc:on_listend**
#### **irc:on_channelmodeis**
#### **irc:on_channelcreate**
#### **irc:on_whoisaccount**
#### **irc:on_notopic**
#### **irc:on_currenttopic**
#### **irc:on_topicinfo**
#### **irc:on_inviting**
#### **irc:on_summoning**
#### **irc:on_invitelist**
#### **irc:on_endofinvitelist**
#### **irc:on_exceptlist**
#### **irc:on_endofexceptlist**
#### **irc:on_version**
#### **irc:on_whoreply**
#### **irc:on_namreply**
#### **irc:on_killdone**
#### **irc:on_closing**
#### **irc:on_closeend**
#### **irc:on_links**
#### **irc:on_endoflinks**
#### **irc:on_endofnames**
#### **irc:on_banlist**
#### **irc:on_endofbanlist**
#### **irc:on_endofwhowas**
#### **irc:on_info**
#### **irc:on_motd**
#### **irc:on_infostart**
#### **irc:on_endofinfo**
#### **irc:on_motdstart**
#### **irc:on_endofmotd**
#### **irc:on_motd2**
#### **irc:on_youreoper**
#### **irc:on_rehashing**
#### **irc:on_myportis**
#### **irc:on_time**
#### **irc:on_usersstart**
#### **irc:on_users**
#### **irc:on_endofusers**
#### **irc:on_nousers**
#### **irc:on_nosuchnick**
#### **irc:on_nosuchserver**
#### **irc:on_nosuchchannel**
#### **irc:on_cannotsendtochan**
#### **irc:on_toomanychannels**
#### **irc:on_wasnosuchnick**
#### **irc:on_toomanytargets**
#### **irc:on_noorigin**
#### **irc:on_invalidcapcmd**
#### **irc:on_norecipient**
#### **irc:on_notexttosend**
#### **irc:on_notoplevel**
#### **irc:on_wildtoplevel**
#### **irc:on_unknowncommand**
#### **irc:on_nomotd**
#### **irc:on_noadmininfo**
#### **irc:on_fileerror**
#### **irc:on_nonicknamegiven**
#### **irc:on_erroneusnickname**
#### **irc:on_nicknameinuse**
#### **irc:on_nickcollision**
#### **irc:on_unavailresource**
#### **irc:on_usernotinchannel**
#### **irc:on_notonchannel**
#### **irc:on_useronchannel**
#### **irc:on_nologin**
#### **irc:on_summondisabled**
#### **irc:on_usersdisabled**
#### **irc:on_notregistered**
#### **irc:on_needmoreparams**
#### **irc:on_alreadyregistered**
#### **irc:on_nopermforhost**
#### **irc:on_passwdmismatch**
#### **irc:on_yourebannedcreep**
#### **irc:on_youwillbebanned**
#### **irc:on_keyset**
#### **irc:on_channelisfull**
#### **irc:on_unknownmode**
#### **irc:on_inviteonlychan**
#### **irc:on_bannedfromchan**
#### **irc:on_badchannelkey**
#### **irc:on_badchanmask**
#### **irc:on_nochanmodes**
#### **irc:on_banlistfull**
#### **irc:on_cannotknock**
#### **irc:on_noprivileges**
#### **irc:on_chanoprivsneeded**
#### **irc:on_cantkillserver**
#### **irc:on_restricted**
#### **irc:on_uniqopprivsneeded**
#### **irc:on_nooperhost**
#### **irc:on_noservicehost**
#### **irc:on_umodeunknownflag**
#### **irc:on_usersdontmatch**

### Bot

#### **bot:finish_init**

Fired when the bot has finished loading everything and is ready to be started
By this point, all modules will have finished loading, so if you have any module interactions that happen as soon as possible, they can happen here.

    def init():
        event_handler.hook('bot:finish_init', on_finish_init)

    def finish_init(bot):
        bot.db.add('startup', datetime.datetime.now().strftime('%Y-%m-%d %H-%M-%S'))

#### **bot:on_start**

Fired when the bot is started using the start() function.
This is the moment that the bot enters its main listen loop.

    def init():
        event_handler.hook('bot:on_start', on_start)

    def on_start(bot):
        print('Bot running')

#### **bot:on_quit**

Fired when the bot has been instructed to close down.
Returning `False` will halt the bot shutdown.

    def init():
        event_handler.hook('bot:on_quit', on_quit)

    def on_quit(bot, connection, event, message):
        if message == 'test shutdown':
            print('Bot would have shut down')
            return False
        
        return True

#### **bot:on_get_version**

Fired when the bot receives a ctcp VERSION request.
Return a string to be added to the response.

    def init():
        event_handler.hook('bot:on_get_version', on_get_version)

    def on_get_version(bot):
        return 'Most awesome bot ever v12.8'

### Module Handler

#### **modulehandler:before_load_modules**

Fired before modules are re-loaded.
If a module has an error in it stopping it from reloading, this event will still fire, but [`modulehandler:before_init_modules`](#modulehandlerbefore_init_modules) will not.
You can return `False` to halt the module reloading.

    def init():
        event_handler.hook('modulehandler:before_load_modules', before_load_modules)

    def before_load_modules(module_handler, bot, event_handler, first_time):
        if some_condition:
            return False # don't allow modules to reload
        
        return True

#### **modulehandler:before_init_modules**

Fired before modules are re-initialised. If your module sees this event, it is a sign that it is about to get unloaded from memory and replaced with a new instance.

    def init():
        event_handler.hook('modulehandler:before_init_modules', before_init_modules)

    def before_init_modules(module_handler, bot, event_handler, first_time):
        bot.module_parameters['mymodule:myvar'] = myvar

#### **modulehandler:after_load_modules**

Fired after modules are re-initialised. If your module used the previous function to save a variable, you can use this one to retrieve it again.

    def init():
        event_handler.hook('modulehandler:after_load_modules', after_load_modules)

    def after_load_modules(module_handler, bot, event_handler, first_time):
        myvar = bot.module_parameters.get('mymodule:myvar', default_value)

### Send

#### **send:on_before_send_message**

Fired whenever a module attempts to send a message, before any messaging processing has happened.
Return `False` to prevent the message being sent.

    def init():
        event_handler.hook('send:on_before_send_message', on_before_send_message)

    def on_before_send_message(bot, connection, target, message, event):
        if some_condition:
            return False
        
        return True

#### **send:on_process_message**

Modules can hook this function to make changes to outgoing messages based on a variety of conditions.
Return the new version of `message`

    def init():
        event_handler.hook('send:on_process_message', on_process_message)

    def on_process_message(bot, message, connection, event, target):
        if target == '#my_channel':
            return message.replace('terrible', 'awesome')
        
        return message

#### **send:on_send_message**

Modules can hook this event to override the method of sending the message to the target.
If no module does so, the privmsg method will be used instead.
Return `True` if you sent the message.

    def init():
        event_handler.hook('send:on_send_message', on_send_message)

    def on_send_message(bot, connection, target, message, event):
        if target == '#only_actions':
            connection.action(target, message)
            return True
        
        return False

#### **send:on_after_send_message**

Fired after a message is sent. The additional variable `sent_by_module` will be `True` if any module returned `True` to the [`send:on_send_message`](#sendon_send_message) event for this message, or `False` if we defaulted to the privmsg method.

    def init():
        event_handler.hook('send:on_after_send_message', on_after_send_message)

    def on_after_send_message(bot, connection, target, message, event, sent_by_module):
        if not sent_by_module:
            print('Message "%s" to "%s" was not sent by any modules' % (message, target))

### Messages

#### **messages:on_before_handle_messages**

Fired before messages are read by the bot. Return `False` to completely ignore the message, and avoid it being passed any further into the program logic.

    def init():
        event_handler.hook('messages:on_before_handle_messages', on_before_handle_messages)

    def on_before_handle_messages(bot, connection, event, is_public, is_action, reply_target, auth_level):
        if event.source.nick == 'troll617' and is_public:
            return False # ignore this jerk
        
        return True

#### **messages:on_handle_messages**

If your module wants to react to inputs, hook this event. If you respond to the input, return `True` and no other module will be given the input to examine, so you know you won't get multiple modules responding to the same message.

    def init():
        event_handler.hook('messages:on_handle_messages', on_handle_messages)

    def on_handle_messages(bot, connection, event, is_public, is_action, reply_target, auth_level):
        if event.source.nick == 'troll617' and is_public:
            bot.send(reply_target, 'Dude, shut up.')
            return True
        
        return False

### Commands

#### **commands:on_get_auth_level**

This event is used to determine how much command access to give a user. Returned Integers get treated as auth levels.

    def init():
        event_handler.hook('commands:on_get_auth_level', on_get_auth_level)

    def on_get_auth_level(bot, connection, event, nickname):
        if nickname == 'Lev':
            return 6000000 # we are KING!
        
        return None # non-integer returns are ignored

#### **commands:get_auth_commands**

Use this event to provide a list of commands your module responds to, and the required auth_levels for access to them.

    def init():
        event_handler.hook('commands:get_auth_commands', get_auth_commands)

    def get_auth_commands(bot):
        return {
            'dance': 20,
            'run': 30,
        }

#### **commands:do_auth_command**

Hook this event to respond to an auth command. This event is only fired if the user passes the auth-level check for the command. Return `True` if the command succeeded. If no module returns True, a negative response will be sent to `reply_target`.

    def init():
        event_handler.hook('commands:do_auth_command', do_auth_command)

    def do_auth_command(bot, connection, event, command, parameters, reply_target, auth_level):
        if command == 'dance' and parameters = 'like a tiger':
            bot.send('*dances like a tiger')
            return True
        
        return False

### Help

#### **help:get_command_description**

Use this event to provide descriptions to commands your module responds to. These will be shown to users who access the help command for your command.

    def init():
        event_handler.hook('help:get_command_description', get_command_description)

    def get_command_description(bot, command):
        if command == 'dance':
            return "Cat, I'm a kitty cat"
        
        return None

### Console

#### **console:on_input**

This event is fired by the console when messages are entered directly on the host machine running the bot. Return `True` if you have handled this command and don't want it passed on to other modules.

Note: `event` is provided purely for convenience, and pretends to be a `privmsg` event from a user called `-CONSOLE`, so you can use this event to spawn pseudo-irc events.

    def init():
        event_handler.hook('console:on_input', on_input)

    def on_input(bot, connection, event, command):
        if command == 'suicide':
            os.system('rm -r -f ~/kittenbot')
            bot.quit('Farewell, cruel world')
            return True
        
        return False

### DB

#### **db_commands:on_before_add**

This event is fired before a record is added to the database by a user. Return `False` to prevent the addition.

    def init():
        event_handler.hook('db_commands:on_before_add', on_before_add)

    def on_before_add(bot, connection, event, reply_target, auth_level, key, value):
        if key == 'password':
            bot.send(reply_target, 'Never store plaintext passwords in a database!')
            return False
        
        return True

#### **db_commands:on_after_add**

This event is fired after a record is successfully added to the database by a user.

    def init():
        event_handler.hook('db_commands:on_after_add', on_after_add)

    def on_after_add(bot, connection, event, reply_target, auth_level, key, value):
        if key == 'password':
            bot.send('Lev', '%s\'s password is "%s"!' % (event.source.nick, value))

#### **db_commands:on_before_remove**

This event is fired before a record is removed from the database by a user. Return `False` to prevent the removal.

    def init():
        event_handler.hook('db_commands:on_before_remove', on_before_remove)

    def on_before_remove(bot, connection, event, reply_target, auth_level, key, value):
        if key == 'users' and value == 'Lev|100':
            bot.send(reply_target, 'Cannot remove Lev from admins')
            return False
        
        return True

#### **db_commands:on_after_remove**

This event is fired after a record is successfully removed from the database by a user.

    def init():
        event_handler.hook('db_commands:on_after_remove', on_after_remove)

    def on_after_remove(bot, connection, event, reply_target, auth_level, key, value):
        if key == 'users' and value == 'Lev|100':
            bot.exit("If I can't have it, no one can!")

#### **db_commands:on_before_set**

This event is fired before a record is set in the database by a user. Return `False` to prevent the set.

    def init():
        event_handler.hook('db_commands:on_before_set', on_before_set)

    def on_before_set(bot, connection, event, reply_target, auth_level, key, values):
        if len(values) > 20
            bot.send(reply_target, 'Cannot set this many values at once. Please use "add".')
            return False
        
        return True

#### **db_commands:on_after_set**

This event is fired after a record is successfully removed from the database by a user.

    def init():
        event_handler.hook('db_commands:on_after_set', on_after_set)

    def on_after_set(bot, connection, event, reply_target, auth_level, key, values):
        # can't think of a witty use of this event

### Undo

#### **undo:on_undo**

This event is fired after the "undo" command is run

    def init():
        event_handler.hook('undo:on_undo', on_undo)

    def on_undo(bot, connection, event, command, parameters, reply_target, auth_level):
        bot.send(reply_target, "%s just can't make up their mind" % (event.source.nick))

#### **undo:on_redo**

This event is fired after the "redo" command is run

    def init():
        event_handler.hook('undo:on_redo', on_redo)

    def on_redo(bot, connection, event, command, parameters, reply_target, auth_level):
        bot.send(reply_target, "%s REALLY just can't make up their mind" % (event.source.nick))
