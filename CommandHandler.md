# CommandHandler module

CommandHandler module.

This module provides the CommandHandler class for handling commands and executing corresponding actions.

Classes:
: CommandHandler: A class to handle and execute commands.

### *class* CommandHandler.CommandHandler

Bases: `object`

Handles and executes commands.

This class is responsible for interpreting commands and executing the corresponding actions.

#### isSilentMode

Indicates whether silent mode is enabled.

* **Type:**
  bool

#### commands

A dictionary mapping command strings to Command objects.

* **Type:**
  dict

#### handle_command(text)

Handles the given command.

#### parse_text(text)

Parses the given text to identify the command and its parameters.

#### execute_command(command, \*parameters)

Executes the given command with the provided parameters.

#### open_browser()

Opens the default web browser to the Google homepage.

#### search(query)

Searches for the given query using Google.

#### search_wiki(query)

Searches Wikipedia for the given query.

#### check_weather(city)

Checks the weather for a given city.

#### display_commands()

Displays the available commands.

#### open_wmplayer()

Opens Windows Media Player.

#### open_clock()

Opens the Windows Clock application.

#### enable_silent_mode()

Enables silent mode.

#### disable_silent_mode()

Disables silent mode.

#### set_silent_mode(state)

Sets the silent mode state.

#### exit_program()

Exits the program.

#### *static* check_weather(city)

Checks the weather for a given city.

This method fetches the weather data for the specified city using the WeatherFetcher class.
If no weather data is found, it informs the user.

* **Parameters:**
  **city** (*str*) – The name of the city to check the weather for.

#### disable_silent_mode()

Disables silent mode.

This method unmutes the system volume if silent mode is currently enabled.
If silent mode is already disabled, it informs the user.

#### display_commands()

Displays the available commands.

#### enable_silent_mode()

Enables silent mode.

This method mutes the system volume if silent mode is not currently enabled.
If silent mode is already enabled, it informs the user.

#### execute_command(command, \*parameters)

Executes the given command with the provided parameters.

This method looks up the command in the commands dictionary and executes it with the given parameters.
If the command is not found or the number of parameters is incorrect, it provides appropriate feedback.

* **Parameters:**
  * **command** (*str*) – The command to be executed.
  * **\*parameters** – The parameters to be passed to the command.
* **Raises:**
  **TypeError** – If the number of parameters is incorrect.

#### *static* exit_program()

Exits the program.

#### handle_command(text)

Handles the given command.

This method parses the input text to identify the command and its parameters,
then executes the corresponding command.

* **Parameters:**
  **text** (*str*) – The input text containing the command and its parameters.

#### *static* open_browser()

Opens the default web browser to the Google homepage.

This method uses the webbrowser module to open the default web browser
and navigate to “[https://www.google.com](https://www.google.com)”.

#### *static* open_clock()

Opens the Windows Clock application.

This method uses the os.system function to open the Windows Clock application

#### *static* open_wmplayer()

Opens Windows Media Player.

This method uses the os.system function to start Windows Media Player.

#### parse_text(text)

Parses a given text input to identify a command and its associated parameters.

This method processes the input text to extract the first valid command and its parameters.
The function stops at the first command that matches the beginning of the input text.

* **Parameters:**
  **text** (*str*) – The input text to be parsed.
* **Returns:**
  A tuple containing the identified command (str) and a list of parameters (list).
* **Return type:**
  tuple

#### *static* search(query)

Searches for the given query using Google.

This method constructs a URL to search for the query on Google and opens it in the default web browser.

* **Parameters:**
  **query** (*str*) – The search query.

#### *static* search_wiki(query)

Searches Wikipedia for the given query.

This method constructs a URL to search for the query on Wikipedia. If the query contains Polish characters,
it performs a Google search for the query followed by “wikipedia”. Otherwise, it directly constructs a Wikipedia
URL for the query.

* **Parameters:**
  **query** (*str*) – The search query.

#### set_silent_mode(state)

Sets the silent mode state.

This method mutes or unmutes the system volume based on the provided state.
It uses the pycaw library to control the system audio endpoint volume.

* **Parameters:**
  * **state** (*int*) – The state to set the silent mode to.
  * **mode** (*1 to enable silent*)
* **Raises:**
  **Exception** – If there is an error accessing the audio endpoint volume.
