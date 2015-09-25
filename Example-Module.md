This is a complete working module example for the bot, which plays the anagram game in #ForeverAlone on GameSurge.

	# Module to make the bot able to play an anagram-solving game
	# Listens to correct answers from other players to build a word dictionary
	# Answers if it can solve an anagram
	#
	# Made by Michael Fruen (Lev) specifically to annoy everyone playing the game
	# 2015-03-27
	
	import collections, re
	
	def init():
		# This game only exists on GameSurge, in the #ForeverAlone channel
		# so we don't even bother initialising this module on other servers
		if bot.server_name == 'GameSurge':
			ScramPlayer()
	
	class ScramPlayer():
		# what commands we care about (and their required auth levels - in this case, no auth is required)
		auth_commands = {
			'answer_scram': 0,
			'count_scram': 0,
		}
		
		# The descriptions for the commands which will be returned if a user requests the help text for one of them
		command_descriptions = {
			'answer_scram': """
				Answers the current scram game, if possible
				This command only works in the #ForeverAlone channel
				Syntax: answer_scram
			""",
			'count_scram': """
				Used to find out how many scram words kitten knows
				Syntax: count_scram
			""",
		}
		
		def __init__(self):
			# command hooks
			event_handler.hook('help:get_command_description', self.get_command_description)
			event_handler.hook('commands:get_auth_commands', self.get_auth_commands)
			event_handler.hook('commands:do_auth_command', self.do_auth_command)
			
			# actual module functionality hook
			# (bot listens to all messages to know when a game is happening)
			event_handler.hook('messages:on_handle_messages', self.on_handle_messages)
			
			# This pattern matches when the ckbot starts a new game
			self.ckbot_start_pattern = re.compile(
				'%s(.*)%s' % (
					re.escape('Scrambled word is "'),
					re.escape('". To guess at what the word is type !guess (Your guess here)')
				),
				re.IGNORECASE
			)
			
			# This pattern matches when a bot reminds players of the current game
			# (useful if this bot joins the channel mid-game)
			self.ckbot_resume_pattern = re.compile(
				'%s(.*)%s' % (
					re.escape('Theres already a scramble game going! The current scrambled word is "'),
					re.escape('"')
				),
				re.IGNORECASE
			)
			
			# This pattern matches if people give up on a game - the ckbot still
			# reveals the word, so this bot can still learn a new word from this
			self.ckbot_fail_pattern = re.compile(
				'%s(.*)%s' % (
					re.escape('Ended the current game. Word was "'),
					re.escape('". Better luck next time m8.')
				),
				re.IGNORECASE
			)
			
			# This pattern matches when anyone (even this bot) wins a game
			# This can be useful for learning words if someone else solved it
			self.ckbot_win_pattern = re.compile(
				'%s(.*)%s.*%s' % (
					re.escape("That's correct! Great job "),
					re.escape('! You now have '),
					re.escape(' Points.')
				),
				re.IGNORECASE
			)
			
			# This pattern matches when other players make guesses
			self.player_guess_pattern = re.compile(
				'%s(.*)' % (
					re.escape('!guess ')
				),
				re.IGNORECASE
			)
			
			# This pattern matches when an admin adds a new word to the anagram game
			# we can cheat and immediately remember it without needing it to come up in a game
			self.player_add_pattern = re.compile(
				'%s(.*)' % (
					re.escape('!addword ')
				),
				re.IGNORECASE
			)
			
			# last_guesses holds the most recent guess per-player, so we can see what won if one of them wins
			self.last_guesses = {}
			
			# the bot holds its "winning" answer in this variable, in case it
			# isn't allowed to automatically answer
			self.current_answer = ''
		
		def get_command_description(self, bot, command):
			# if we know the command being asked about
			if command in self.command_descriptions:
				# return the description for it
				return self.command_descriptions[command]
		
		def get_auth_commands(self, bot):
			# return the full list of commands we listen to, and their auth levels
			return self.auth_commands
		
		def do_auth_command(self, bot, connection, event, command, parameters, reply_target, auth_level):
			if command not in self.auth_commands:
				return False # not for us
			
			# only work for this command if we're in the correct channel
			# (so people can't ask this elsewhere and use it to cheat)
			if command == 'answer_scram' and reply_target.lower() == '#foreveralone':
				# if we know the correct answer current_answer will be filled
				if self.current_answer:
					bot.send(connection, reply_target, '!guess %s' % self.current_answer)
					return True
			
			elif command == 'count_scram':
				# check if the bot has a custom template for this message
				message_template = bot.db.get('count_scram_reply_template', default_value = '%(count)d')
				
				# insert the count into the template
				message = message_template % {'count': bot.db.check_exists('scram_word')}
				
				# return the message
				bot.send(connection, reply_target, message)
				return True
			
			# if we get this far, our commands weren't successful, so bot should return a "no" response
			return False
		
		def on_handle_messages(self, bot, connection, event, message, is_public, is_action, reply_target, auth_level):
			# we only care about this 1 channel
			# we quickly check our channel so we can avoid any further logic if it's not needed
			if reply_target.lower() != '#foreveralone':
				return False
			
			# drop extra spaces - they are never useful in this module
			message = message.strip()
			
			if event.source.nick != 'CKBot':
				# someone OTHER THAN CKBot is talking
				
				match = self.player_guess_pattern.match(message)
				if match:
					# someone made a guess (wrong or right) so we remember it
					self.last_guesses[event.source.nick] = match.group(1)
					return False
				
				match = self.player_add_pattern.match(message)
				if match:
					# admin is adding a new word, so we immediately add it to the database
					bot.db.add('scram_word', match.group(1))
					return False
				
				return False
			
			match = self.ckbot_fail_pattern.match(message)
			if match:
				# People cancelled the game - the correct word is captured in regex matching group 1
				bot.db.add('scram_word', match.group(1))
				return False
			
			match = self.ckbot_win_pattern.match(message)
			if match:
				# someone won! we only know the nickname of the winner
				winner = match.group(1)
				if winner in self.last_guesses:
					# we saw this winner make their guess, so we add their most recent guess (probably their correct one)
					bot.db.add('scram_word', self.last_guesses[winner])
				
				# reset the guesses and the current answer, because the current game is over
				self.last_guesses = {}
				self.current_answer = ''
				
				# if we just won, we return True to stop the bot responding unnecessarily
				if winner == connection.get_nickname():
					return True
				
				# otherwise, mark this message as "unhandled" since we haven't interacted with the server
				return False
			
			match = self.ckbot_start_pattern.match(message) or self.ckbot_resume_pattern.match(message)
			if match:
				# the game was just started or resumed
				# convert the clue to lower case and keep only counts of letters
				anagram = collections.Counter(match.group(1).lower())
				for word in bot.db.get_all('scram_word'):
					# for every correct word we know, convert it to a counter, then check if it matches the clue
					if collections.Counter(word.lower()) == anagram:
						# if it matches, this is almost certainly the correct answer
						self.current_answer = word
						
						# if we have permission to automatically play, immediately make our guess
						if bot.db.get('play_scram').lower() in ('true', 'yes', '1'):
							bot.send(connection, reply_target, '!guess %s' % word)
							return True
						
						else:
							# break out of the loop, because we've found what we want
							return False
			
			# if we reach this point, this message isn't of interest to us, so we just return and tell the bot we didn't handle this message, which allows other modules to get a chance to react to it
			return False
