
# CampusWeather – Student Weather Assistant

## Project Overview

CampusWeather is an Android weather application developed using MIT App Inventor. It helps students retrieve current weather information for different locations and provides practical recommendations based on weather conditions.

The application integrates the Open-Meteo API to retrieve weather information and processes JSON responses to display current weather conditions.

## Problem Addressed

Students need reliable weather information when planning their daily activities, commuting to school, attending lectures, and participating in outdoor activities.

CampusWeather provides accessible weather information and practical recommendations to help students make informed decisions.

## Application Features

- Search for weather information by city.
- Retrieve current temperature.
- Display feels-like temperature.
- Display humidity and precipitation.
- Identify current weather conditions.
- Generate student-focused weather recommendations.

## Technologies Used

- MIT App Inventor
- MIT App Inventor Blocks
- Open-Meteo Geocoding API
- Open-Meteo Weather API
- JSON data processing
- TinyDB and other App Inventor components
- Git and GitHub

## API Integration

CampusWeather uses two Open-Meteo services:

1. **Geocoding API:** Retrieves geographical coordinates for a searched city.
2. **Weather API:** Retrieves current weather measurements using the geographical coordinates.

Official documentation: https://open-meteo.com/en/docs

## Application Screenshots

Application screenshots are available in the `docs/screenshots/` directory.

## Project Structure

```text
CampusWeather/
├── app/
│   ├── CampusWeather.aia
│   └── CampusWeather.apk
├── docs/
│   ├── Project-Outline.md
│   ├── API-Documentation.md
│   ├── Testing-Report.md
│   └── screenshots/
├── assets/
├── README.md
├── CHANGELOG.md
└── .gitignore
```

## Installation

1. Download `CampusWeather.apk`.
2. Transfer the APK to an Android device.
3. Install the application.
4. Open CampusWeather.
5. Enter a city name.
6. Select **GET WEATHER** to retrieve weather information.

## Source Project

The editable MIT App Inventor source project is available as `CampusWeather.aia` in the `app/` directory.

## Project Purpose

This application was developed as an academic Information Technology project to demonstrate user interface design, event-driven programming, API integration, JSON processing, application functionality, testing, and GitHub version control.
