🌤️ WeatherApp

A clean and modern React-based Weather Application that allows users to search any city and instantly receive real-time weather information.
Built with React + Vite, using the OpenWeather API.

🚀 Features

🔍 Search weather by city name

🌡️ Live temperature, humidity, wind speed

⛅ Dynamic weather icons based on conditions

📍 Loads default city (Istanbul) on startup

⚡ Fast performance with React Hooks (useState, useEffect, useRef)

🎨 Clean and responsive UI

🛠️ Tech Stack

React.js (Vite)

JavaScript (ES6+)

OpenWeather API

CSS3

📦 Installation & Setup

Follow the steps to run the project locally:

# Clone the project
git clone https://github.com/Nihat-Hesenli/React-Weather-App.git

# Go into the directory
cd React-Weather-App

# Install dependencies
npm install

# Start the development server
npm run dev

🔑 Environment Variables (API Key Setup)

Create a .env file in the root of your project:

VITE_APP_ID=your_openweather_api_key


You can get your API key for free here:
https://home.openweathermap.org/api_keys

📁 Project Structure
src/
│── components/
│     └── Weather/
│          ├── Weather.jsx
│          └── Weather.css
│
│── assets/
│── App.jsx
│── main.jsx

📌 How It Works

Weather data is fetched from OpenWeather API using fetch().

useRef() stores the user input.

When user searches a city:

API request is sent

Response is saved in state

Proper icon is matched using weather icon codes

Shows an alert if the city is not found or input is empty.
