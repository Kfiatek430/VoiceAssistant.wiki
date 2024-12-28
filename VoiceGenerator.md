# VoiceGenerator module

VoiceGenerator module.

This module provides the VoiceGenerator class for generating and playing audio from text using the edge_tts library.

Classes:
: VoiceGenerator: A class to generate and play audio from text.

Usage example:
: VoiceGenerator.speak_text(“Witaj świecie!”)

### *class* VoiceGenerator.VoiceGenerator

Bases: `object`

A class to generate and play audio from text using the edge_tts library.

#### counter

A counter that increments with each speech file generation, ensuring unique file names for conflict-free deletion.

* **Type:**
  int

#### generate_and_play_audio(text)

Generates and plays audio for the given text.

#### speak_text(text)

Converts the given text to speech and plays the audio.

#### convert_number_to_text(number)

Converts a number to its textual representation.

#### *static* convert_number_to_text(number)

Converts a number to its textual representation.

This method takes a number, converts it to a string, and replaces
certain characters to create a more readable textual representation.

* **Parameters:**
  **number** (*int* *or* *float*) – The number to be converted.
* **Returns:**
  The textual representation of the number.
* **Return type:**
  str

#### counter *= 0*

#### *async static* generate_and_play_audio(text)

Generates and plays audio for the given text.

This method creates an audio file from the provided text using the edge_tts library,
plays the audio file, and then removes it.

* **Parameters:**
  **text** (*str*) – The text to be converted to speech.
* **Raises:**
  **Exception** – If there is an error during audio generation, playback, or file removal.

#### *static* speak_text(text)

Converts the given text to speech and plays the audio.

This method prints the text to the console and then uses the generate_and_play_audio
method to convert the text to speech and play the resulting audio file.

* **Parameters:**
  **text** (*str*) – The text to be converted to speech.
