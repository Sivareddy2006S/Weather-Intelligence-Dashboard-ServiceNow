# 🌦️ Weather Intelligence Dashboard - ServiceNow

A custom ServiceNow application that integrates with the WeatherAPI.com REST API to retrieve real-time weather information for any city. The application automatically populates weather details, stores records, and provides built-in reports for analysis.

---

## 📌 Project Overview

The Weather Intelligence Dashboard is an enterprise-style ServiceNow application built using the ServiceNow App Engine.

It demonstrates:

- REST API Integration
- GlideAjax Client-Server Communication
- Script Includes
- Client Scripts
- Scheduled Jobs
- System Properties
- Reports
- Custom Tables
- Application Navigation

The application allows users to search for any city and automatically fetches current weather information from WeatherAPI.com.

---

# 🚀 Features

- 🌍 Search weather by city name
- 🌡️ Fetch live weather using WeatherAPI.com
- 📍 Display latitude and longitude
- 🌎 Display country information
- 🌡️ Temperature and Feels Like Temperature
- 💧 Humidity
- 🌬️ Wind Speed
- ⛅ Weather Condition
- 🕒 Local Time
- 🖼️ Weather Icon
- 💾 Store weather records in a custom table
- 📊 Built-in reports
- 🔄 Automatic weather refresh using Scheduled Script Execution
- 🔐 Secure API Key using System Properties

---

# 🏗️ Application Architecture

User

↓

Client Script (onChange)

↓

GlideAjax

↓

Script Include (WeatherAjax)

↓

Script Include (WeatherAPIService)

↓

REST API Message

↓

WeatherAPI.com

↓

JSON Response

↓

Weather Data Table

↓

Reports

---

# 🛠️ Technologies Used

- ServiceNow App Engine
- JavaScript
- GlideAjax
- Script Includes
- Client Scripts
- REST Message
- Scheduled Script Execution
- WeatherAPI.com
- System Properties

---

# 📂 Project Structure

```
Weather-Intelligence-Dashboard-ServiceNow/

├── update-set/
│   └── weather-intelligence-update-set.xml.xml
│
├── Screenshots/
│   ├── 01-application-navigation.png
│   ├── 02-search-weather-form.png
│   ├── 03-weather-search-result.png
│   ├── 04-weather-records-list.png
│   ├── 05-temperature-report.png
│   ├── 06-recently-updated-cities-report.png
│   └── 07-humidity-report.png
│
├── docs/
│
├── assets/
│
├── README.md
├── LICENSE
└── .gitignore
```

---

# 📸 Screenshots

## Application Navigation

![Application Navigation](Screenshots/01-application-navigation.png)

---

## Search Weather

![Search Weather](Screenshots/02-search-weather-form.png)

---

## Weather Search Result

![Weather Result](Screenshots/03-weather-search-result.png)

---

## Weather Records

![Weather Records](Screenshots/04-weather-records-list.png)

---

## Temperature Report

![Temperature Report](Screenshots/05-temperature-report.png)

---

## Recently Updated Cities

![Recently Updated Cities](Screenshots/06-recently-updated-cities-report.png)

---

## Humidity Report

![Humidity Report](Screenshots/07-humidity-report.png)

---

# ⚙️ Installation

1. Clone this repository.
2. Import the Update Set into your ServiceNow Personal Developer Instance.
3. Commit the Update Set.
4. Create a free account at https://www.weatherapi.com.
5. Generate an API Key.
6. Navigate to:

```
System Properties
```

7. Update:

```
weather.api_key
```

with your API Key.

8. Open:

```
Weather Intelligence → Search Weather
```

9. Enter a city name.

10. Weather details will be fetched automatically.

---

# 📊 Reports Included

- Temperature by City
- Humidity by City
- Recently Updated Cities

---

# 🔒 Security

The WeatherAPI key is **not included** in this repository.

To protect sensitive information, the API Key is stored securely using ServiceNow System Properties.

---

# 🎯 Learning Outcomes

This project demonstrates:

- Custom Application Development
- REST API Integration
- GlideAjax Communication
- Client-Server Architecture
- JSON Parsing
- Scheduled Jobs
- Reporting
- System Properties
- Secure API Configuration

---

# 👨‍💻 Author

**Siva Reddy**

GitHub:
https://github.com/Sivareddy2006S

---

# 📄 License

This project is licensed under the MIT License.