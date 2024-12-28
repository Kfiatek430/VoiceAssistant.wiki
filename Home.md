# VoiceAssistant Documentation

Welcome to the **VoiceAssistant** project! This documentation provides an overview of the project's functionality, structure, and modules. The VoiceAssistant is a Python-based voice-controlled assistant capable of executing commands, fetching weather data, performing web searches, and more.

---

## Table of Contents
1. [Introduction](#introduction)
2. [Features](#features)
3. [Modules](#modules)
    - [CommandHandler](#commandhandler)
    - [Bot](#bot)
    - [Command](#command)
    - [VoiceGenerator](#voicegenerator)
    - [WeatherFetcher](#weatherfetcher)
4. [Usage](#usage)
5. [How to Contribute](#how-to-contribute)

---

## Introduction

VoiceAssistant is a voice-controlled assistant built using Python. It uses:
- **Speech Recognition**: To interpret voice commands.
- **Text-to-Speech (TTS)**: To provide feedback to the user.
- **Command Execution**: To handle various tasks like weather checking, browser navigation, or silent mode control.

The assistant is designed to:
- Listen for voice commands.
- Parse the commands and execute the appropriate actions.
- Provide auditory and visual feedback.

---

## Features

- **Voice Command Recognition**: Listens and interprets commands in Polish (`pl-PL`).
- **Command Execution**: Executes a wide range of tasks such as:
  - Opening the browser.
  - Searching on Google and Wikipedia.
  - Fetching current weather data.
  - Controlling system volume (silent mode).
  - Interacting with Windows applications (e.g., Clock, Media Player).
- **Customizable Commands**: Easily extendable with new commands.
- **Weather Data**: Retrieves live weather information via the IMGW API.
- **Polish Language Support**: Fully supports Polish text and voice.

---

## Modules

### CommandHandler
Handles the interpretation and execution of commands. Maps voice commands to specific functions.

#### Key Methods:
- **`handle_command(text)`**: Parses and executes a given command.
- **`parse_text(text)`**: Identifies the command and its parameters from the text.
- **`execute_command(command, *parameters)`**: Executes the matched command.
- **`open_browser()`**: Opens the default web browser.
- **`search(query)`**: Searches Google for the given query.
- **`check_weather(city)`**: Fetches weather data for the given city.
- **`enable_silent_mode()` / `disable_silent_mode()`**: Mutes/unmutes system volume.

#### Example:
```python
handler = CommandHandler()
handler.handle_command("sprawdź pogodę Kraków")
```

---

### Bot
Represents the main application that continuously listens for commands and processes them.

#### Key Features:
- Listens to voice input using the `speech_recognition` library.
- Uses the `CommandHandler` to execute actions.

#### Example:
```python
from CommandHandler import CommandHandler
import speech_recognition as sr

voice_recognizer = sr.Recognizer()
command_handler = CommandHandler()
bot = Bot(command_handler, voice_recognizer)
```

---

### Command
Defines a command and its associated function with the required parameter count.

#### Attributes:
- `command`: The function to execute.
- `param_count`: Number of parameters expected by the command.

#### Example:
```python
my_command = Command(lambda: print("Hello!"), param_count=0)
```

---

### VoiceGenerator
Handles text-to-speech functionality using the `edge_tts` library.

#### Key Methods:
- **`speak_text(text)`**: Converts text to speech and plays the audio.
- **`generate_and_play_audio(text)`**: Generates an audio file from text and plays it.
- **`convert_number_to_text(number)`**: Converts numbers to text for better voice output.

#### Example:
```python
VoiceGenerator.speak_text("Dzień dobry!")
```

---

### WeatherFetcher
Fetches live weather data from the IMGW public API.

#### Key Method:
- **`get_weather(city)`**: Retrieves weather information for a specified city.

#### Example:
```python
weather = WeatherFetcher.get_weather("Warszawa")
print(weather)
```

---

## Usage

To run the VoiceAssistant:

1. **Install Dependencies**:
   Make sure to install all required Python libraries:
   ```bash
   pip install -r requirements.txt
   ```

2. **Run the Application**:
   Execute the main script:
   ```bash
   python main.py
   ```

3. **Interact with the Assistant**:
   - Use commands like:
     - `"sprawdź pogodę Kraków"`
     - `"wyszukaj Python tutorial"`
     - `"włącz tryb cichy"`

4. **Customize Commands**:
   Add or modify commands in the `CommandHandler` class.

---

## How to Contribute

We welcome contributions to improve the VoiceAssistant! Here's how you can help:

1. **Report Issues**:
   Submit any bugs or feature requests via GitHub Issues.

2. **Fork the Repository**:
   Clone the repo and make your changes.

3. **Submit a Pull Request**:
   Ensure your changes are well-documented and thoroughly tested.

---

## License

This project is licensed under the MIT License. See the LICENSE file for details.

---

Thank you for using VoiceAssistant!
