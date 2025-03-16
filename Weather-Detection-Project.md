**# Weather Detection Project :**

_Overview_

The Weather Detection Project is a Python-based application that retrieves real-time weather data for a specified location. It provides details like temperature, humidity, wind speed, and weather conditions using an API.

**Features:**

->Retrieves real-time weather data

->Displays temperature, humidity, and wind speed

->User-friendly interface

->Supports multiple locations

->Error handling for invalid inputs



**Tech Stack : **

Language: Python

API: OpenWeatherMap API (or any preferred weather API)




**Libraries Used:**
requests – To fetch data from the API

json – To parse and process API responses

tkinter (if GUI is used) – For a graphical user interface

flask (if web-based) – To create a simple web frontend



**Project Structure:**


![Screenshot 2025-03-16 100623](https://github.com/user-attachments/assets/4396ea08-5a15-453c-afd5-f9269aff7e9a)


> weather_detection/
> │── main.py              # Main script to fetch and display weather data
> │── config.py            # Stores API key and configuration settings
> │── requirements.txt     # List of dependencies
> │── README.md            # Project documentation
> │── static/              # CSS, JS files (if web-based)
> │── templates/           # HTML templates (if using Flask)




**Installation and Setup :**

_1. Clone the repository:_

git clone https://github.com/kalingapatnamsantoshi/weather_detection.git

cd weather_detection

_2. Install Dependencies:_

pip install -r requirements.txt


_3. Set Up API Key:_

Get an API key from OpenWeatherMap.

Add the key in config.py:

API_KEY = "your_api_key_here"


_4. Run the Application_

For CLI version:

python main.py

For Flask web app:

flask run



**Usage:**
->Enter a city name to get the latest weather details.

->Check temperature, humidity, wind speed, and general conditions.

->Handles errors for incorrect city names or API failures.


