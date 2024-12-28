# Bot Module

This page documents the **Bot** module, which implements a voice-controlled assistant that listens for voice commands, interprets them, and executes the corresponding actions.

---

## Overview

The **Bot** class is the core of the voice assistant. It continuously listens for voice commands via the microphone, processes the input, and invokes actions using a command handler. The bot leverages the `speech_recognition` library for voice processing.

---

## Classes

### `Bot`

A class that represents the voice-controlled bot.

#### Attributes:
- `command_handler`: The instance of the `CommandHandler` class that processes and executes commands.
- `voice_recognizer`: The `speech_recognition.Recognizer` instance used for interpreting voice commands.

#### Methods:

##### `__init__(self, command_handler, voice_recognizer)`
Initializes the Bot instance with the provided command handler and voice recognizer.

**Args:**
- `command_handler (CommandHandler)`: The handler for executing commands.
- `voice_recognizer (sr.Recognizer)`: The recognizer for interpreting voice commands.

**Usage Example:**
```python
from CommandHandler import CommandHandler
import speech_recognition as sr

if __name__ == "__main__":
    voice_recognizer = sr.Recognizer()
    command_handler = CommandHandler()
    bot = Bot(command_handler, voice_recognizer)
```

##### `listen_and_execute(self)`
Listens for a voice command and executes the corresponding action. This method uses the `speech_recognition` library to capture audio from the microphone, recognize the spoken command, and pass it to the command handler for execution.

If the speech is unintelligible or there is an API error, the bot handles exceptions and provides feedback.

**Raises:**
- `sr.UnknownValueError`: If the speech is unintelligible.
- `sr.RequestError`: If there is an unhandled error with the speech recognition API.

```python
with sr.Microphone() as source:
    print("Słucham...")
    audio = self.voice_recognizer.listen(source)

try:
    text = self.voice_recognizer.recognize_google(audio, language="pl-PL").lower()
    print(f"Rozpoznano: {text}")
    self.command_handler.handle_command(text)
except sr.UnknownValueError:
    print("Nie zrozumiałem, powtórz proszę.")
except sr.RequestError as e:
    print(f"Błąd API rozpoznawania mowy: {e}")
```
