# VoiceAssistant Documentation

Welcome to the **VoiceAssistant** project! This documentation provides an overview of the project's functionality, structure, and modules. The VoiceAssistant is a Python-based voice-controlled assistant capable of executing commands, fetching weather data, performing web searches, and more.

## Table of Contents
1. [Introduction](#introduction)
2. [Features](#features)
3. [Usage](#usage)
4. [Licence](#licence)

## Introduction

VoiceAssistant is a voice-controlled assistant built using Python. It uses:
- **Speech Recognition**: To interpret voice commands.
- **Text-to-Speech (TTS)**: To provide feedback to the user.
- **Command Execution**: To handle various tasks like weather checking, browser navigation, or silent mode control.

The assistant is designed to:
- Listen for voice commands.
- Parse the commands and execute the appropriate actions.
- Provide auditory and visual feedback.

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

## License

This project is licensed under the MIT License. See the LICENSE file for details.