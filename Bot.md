# Bot module

Bot Module.

This module contains the Bot class, which represents a voice-controlled bot. The bot listens for voice commands,
interprets them, and executes the corresponding actions using a command handler and a voice recognizer.

Classes:
: Bot: A class to represent a voice-controlled bot.

Usage Example:
: from CommandHandler import CommandHandler
  import speech_recognition as sr
  <br/>
  if \_\_name_\_ == “_\_main_\_”:
  : voice_recognizer = sr.Recognizer()
    command_handler = CommandHandler()
    bot = Bot(command_handler, voice_recognizer)

### *class* Bot.Bot(command_handler, voice_recognizer)

Bases: `object`

A class to represent a voice-controlled bot.

This bot listens for voice commands, interprets them, and executes the corresponding actions using a command handler and a voice recognizer.

#### command_handler

The handler for executing commands.

* **Type:**
  [CommandHandler](CommandHandler.md#CommandHandler.CommandHandler)

#### voice_recognizer

The recognizer for interpreting voice commands.

* **Type:**
  sr.Recognizer

#### listen_and_execute()

Listens for a voice command and executes the corresponding action.

#### listen_and_execute()

Listens for a voice command and executes the corresponding action.

This method uses the speech_recognition library to capture audio from the
microphone, recognize the spoken command, and pass it to the command handler
for execution. If the speech is not recognized or there is an API error, it
handles the exceptions and provides appropriate feedback.

* **Raises:**
  * **sr.UnknownValueError** – If the speech is unintelligible.
  * **sr.RequestError** – If there is an unhandled error with the speech recognition API.
