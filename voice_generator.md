# `voice_generator` Module

This page documents the **voice_generator** module, which provides functionality for generating and playing audio from text using the `edge_tts` library.

## Overview

The **VoiceGenerator** class is designed to convert text to speech and play the resulting audio. It utilizes the `edge_tts` library for text-to-speech conversion and the `playsound3` library for playing the generated audio files.

## `VoiceGenerator` Class

A class to generate and play audio from text.

### Attributes:
- `counter (int)`: A counter that increments with each speech file generation, ensuring unique file names to avoid conflicts during file removal.

### Methods:

#### `generate_and_play_audio(text)`
Generates and plays audio for the given text.

This method creates an audio file from the provided text using the `edge_tts` library, plays the audio file, and then removes it.

**Args:**
- `text (str)`: The text to be converted to speech.

**Raises:**
- `Exception`: If there is an error during audio generation, playback, or file removal.

#### `speak_text(text)`
Converts the given text to speech and plays the audio.

This method prints the text to the console and then uses the `generate_and_play_audio` method to convert the text to speech and play the resulting audio file.

**Args:**
- `text (str)`: The text to be converted to speech.


#### `convert_number_to_text(number)`
Converts a number to its textual representation.

This method takes a number, converts it to a string, and replaces certain characters to create a more readable textual representation.

**Args:**
- `number (int or float)`: The number to be converted.

**Returns:**
- `str`: The textual representation of the number.

## Implementation Details

### Text-to-Speech Conversion

The method `generate_and_play_audio`:
- Utilizes the `edge_tts.Communicate` class to generate audio files.
- Plays the generated audio using `playsound3.playsound`.
- Deletes the audio file after playback to avoid clutter.

### Number Conversion

The `convert_number_to_text` method:
- Converts numbers to strings and processes them to provide readable text, replacing `"-"` with `"minus "` and `"."` with `" i "`.

## Usage Example

```python
from VoiceGenerator import VoiceGenerator

VoiceGenerator.speak_text("Witaj świecie!")
```

## Notes

- The counter attribute ensures unique file names for generated audio, preventing naming conflicts.
- The audio files are temporary and are deleted immediately after playback.