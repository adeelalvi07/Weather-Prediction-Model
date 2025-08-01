
WEATHER PREDICTION APP - Python | OpenWeatherMap API

------------------------------------------------------------
📌 PROJECT SUMMARY
------------------------------------------------------------

This is a Weather Prediction Web App built using Python and the OpenWeatherMap API. The app allows users to enter a city name into a search bar and retrieves a 5-day weather forecast. If an invalid or misspelled city is entered, the app returns an appropriate error message.

------------------------------------------------------------
🌦️ FEATURES
------------------------------------------------------------

- 🔍 Search weather by entering any valid city name
- 📅 5-day weather forecast including temperature, humidity, and conditions
- 🚫 Error handling for invalid or non-existent cities
- 🌐 Real-time data fetched from OpenWeatherMap API
- 🧭 Simple and interactive UI

------------------------------------------------------------
⚙️ HOW TO RUN
------------------------------------------------------------

REQUIREMENTS:
- Python
- Requests Library (install via `pip install requests`)
- OpenWeatherMap API key (free at https://openweathermap.org/api)

INSTRUCTIONS:
1. Clone or download the project folder
2. Make sure to include your API key in the script where specified
3. Run the script using:

    python weather_app.py

4. Enter a city in the search prompt and get weather data

------------------------------------------------------------
🧠 CONCEPTS USED
------------------------------------------------------------

- API Integration: Using HTTP GET requests to retrieve JSON data
- Error Handling: Checks for HTTP status codes and invalid inputs
- JSON Parsing: Extracting specific weather info from API response
- Modular Design: Separated logic for data fetching and UI

------------------------------------------------------------
🗂️ FILE STRUCTURE (RECOMMENDED)
------------------------------------------------------------

WeatherApp/
│
├── weather_app.py
├── requirements.txt
└── README.txt

------------------------------------------------------------
🖼️ SAMPLE OUTPUT
------------------------------------------------------------

- Enter city: **New York**
- Forecast: Clear sky, 27°C, Humidity 60%
- Forecast: Light rain, 25°C, Humidity 70%
... (next 5 days)

- Enter city: **abcd123**
- Error: "City not found. Please enter a valid city name."

------------------------------------------------------------
👨‍💻 DEVELOPER INFO
------------------------------------------------------------

Name: Muhammad Adeel, Saad Tariq
Project: Weather Forecasting using OpenWeatherMap API
Language: Python
Level: Beginner to Intermediate

------------------------------------------------------------
📚 ACKNOWLEDGEMENTS
------------------------------------------------------------

- Weather data powered by OpenWeatherMap (https://openweathermap.org/)
- Inspired by real-world applications of weather APIs

------------------------------------------------------------
