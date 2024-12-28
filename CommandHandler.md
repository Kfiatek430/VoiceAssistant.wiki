# CommandHandler Module

This page documents the **CommandHandler** module, which is responsible for handling commands and executing the corresponding actions. The module defines the `CommandHandler` class that processes commands and runs related functions.

---

## Overview

The **CommandHandler** class is used for interpreting commands and executing the corresponding actions. It contains a set of predefined commands and supports adding more commands or modifying existing ones. The commands can be activated by voice and will trigger associated functions.

---

## Classes

### `CommandHandler`

A class that handles and executes commands.

#### Attributes:
- `isSilentMode (bool)`: Indicates whether silent mode is enabled or not.
- `commands (dict)`: A dictionary mapping command strings to `Command` objects.

#### Methods:

##### `__init__(self)`
Initializes an instance of the `CommandHandler` class, setting up the commands dictionary and the `isSilentMode` flag.

##### `handle_command(self, text)`
Handles the given command. It parses the input text, identifies the corresponding command and its parameters, then executes the command.

**Args:**
- `text (str)`: The input text containing the command and its parameters.

##### `parse_text(self, text)`
Parses the given text input to identify a command and its associated parameters.

**Args:**
- `text (str)`: The input text to be parsed.

**Returns:**
- `tuple`: A tuple containing the identified command (str) and a list of parameters (list).

##### `execute_command(self, command, *parameters)`
Executes the given command with the provided parameters.

**Args:**
- `command (str)`: The command to be executed.
- `*parameters`: The parameters to be passed to the command.

**Raises:**
- `TypeError`: If the number of parameters is incorrect.

##### `open_browser(self)`
Opens the default web browser to the Google homepage.

##### `search(self, query)`
Searches for the given query using Google.

**Args:**
- `query (str)`: The search query.

##### `search_wiki(self, query)`
Searches Wikipedia for the given query.

**Args:**
- `query (str)`: The search query.

##### `check_weather(self, city)`
Checks the weather for a given city using the `WeatherFetcher` class.

**Args:**
- `city (str)`: The name of the city to check the weather for.

##### `display_commands(self)`
Displays the available commands.

##### `open_wmplayer(self)`
Opens Windows Media Player.

##### `open_clock(self)`
Opens the Windows Clock application.

##### `enable_silent_mode(self)`
Enables silent mode by muting the system volume.

##### `disable_silent_mode(self)`
Disables silent mode by unmuting the system volume.

##### `set_silent_mode(self, state)`
Sets the silent mode state (mute or unmute) using the `pycaw` library to control the system volume.

**Args:**
- `state (int)`: The state to set the silent mode to. `1` to enable silent mode (mute), `0` to disable silent mode (unmute).

**Raises:**
- `Exception`: If there is an error accessing the audio endpoint volume.

##### `exit_program(self)`
Exits the program.

---

## Usage Example

```python
from CommandHandler import CommandHandler

if __name__ == "__main__":
    command_handler = CommandHandler()
    command_handler.handle_command("wyszukaj Python")
```

## Notes

- The CommandHandler class is designed to handle various types of commands, from opening applications to performing searches.
- The commands are mapped in the commands dictionary, with each command associated with a Command object that specifies the function and expected parameters.
- Voice feedback is provided using the VoiceGenerator class.