# WeatherFetcher Module

This page documents the **WeatherFetcher** module, which provides functionality for fetching weather data from the IMGW public API.

---

## Overview

The **WeatherFetcher** class is designed to retrieve weather data for a given city using the IMGW public API. The data is parsed and returned in a dictionary format.

---

## Classes

### `WeatherFetcher`

A class to fetch weather data from the IMGW public API.

#### Methods:

##### `get_weather(city)`
Fetches the weather data for a given city.

This method retrieves weather data from the IMGW public API and returns a dictionary containing weather information.

**Args:**
- `city (str)`: The name of the city to fetch the weather for.

**Raises:**
- `requests.RequestException`: If an error occurs while fetching the data.

**Returns:**
- `dict`: A dictionary containing weather information such as temperature, wind speed, and precipitation if data is found.
- `None`: If no data is found or an error occurs.

---

## Usage Example

!python
from WeatherFetcher import WeatherFetcher

weather_data = WeatherFetcher.get_weather("Kraków")
if weather_data:
    print("Weather data:", weather_data)
else:
    print("No weather data found.")
!

---

## Implementation Details

The `get_weather` method:
- Retrieves data from the IMGW public API (`https://danepubliczne.imgw.pl/api/data/meteo/`).
- Matches the city name against the `nazwa_stacji` field in the API response.
- Extracts available data fields such as:
  - `temperatura_gruntu` (temperature)
  - `wiatr_srednia_predkosc` (average wind speed)
  - `opad_10min` (precipitation over 10 minutes)
- Converts numerical data to text using the `VoiceGenerator.convert_number_to_text` method (if the field exists).
- Returns a dictionary containing the fetched data or `None` if no data is found.

---

## Code Example: Fetch Weather for a City

!python
import requests
from VoiceGenerator import VoiceGenerator

class WeatherFetcher:
    @staticmethod
    def get_weather(city):
        """
        Fetches the weather data for a given city.

        Args:
            city (str): The name of the city to fetch the weather for.

        Returns:
            dict: A dictionary containing weather information such as temperature, wind speed, and precipitation if data is found.
            None: If no data is found or an error occurs.
        """
        try:
            response = requests.get('https://danepubliczne.imgw.pl/api/data/meteo/')
            if response.status_code == 200:
                return_dictionary = {}
                meteo_data = response.json()
                for station in meteo_data:
                    if city.lower() in station["nazwa_stacji"].lower():
                        if station.get('temperatura_gruntu', None) is not None:
                            return_dictionary["Temperatura"] = VoiceGenerator.convert_number_to_text(
                                station['temperatura_gruntu'] + " stopni Celsjusza"
                            )
                        if station.get('wiatr_srednia_predkosc', None) is not None:
                            return_dictionary["Wiatr"] = VoiceGenerator.convert_number_to_text(
                                station['wiatr_srednia_predkosc'] + " metrów na sekundę"
                            )
                        if station.get('opad_10min', None) is not None:
                            return_dictionary["Opad"] = VoiceGenerator.convert_number_to_text(
                                station['opad_10min'] + " milimetrów"
                            )
                return return_dictionary
            return None
        except requests.RequestException as e:
            print(f"Błąd pobierania danych pogodowych: {e}")
            return None

# Example usage:
weather_data = WeatherFetcher.get_weather("Warszawa")
if weather_data:
    print("Weather Data:", weather_data)
else:
    print("No data found.")
!
