# CAMPUSWEATHER – API DOCUMENTATION

## 1. Introduction

CampusWeather uses the Open-Meteo API to retrieve geographical and current weather information. The application allows users to enter a city name, identifies the geographical coordinates of the location, and uses those coordinates to retrieve weather information.

The application communicates with the APIs through the Web components available in MIT App Inventor.

Two API services are used:

1. Open-Meteo Geocoding API.
2. Open-Meteo Weather Forecast API.

Both services return data in JSON format, which the application processes using blocks in the MIT App Inventor Blocks Editor.

## 2. API Provider

**Provider:** Open-Meteo

**Website:** https://open-meteo.com/

Open-Meteo provides weather and geographical data through web-based APIs. Its weather API allows applications to retrieve weather information using geographical coordinates.

The services used in CampusWeather do not require an API key for the basic requests implemented in this project. Users should review the provider's current terms and usage policies before deploying the application commercially or at scale.

## 3. Geocoding API

### 3.1 Purpose

The Geocoding API converts a city name entered by the user into geographical coordinates.

These coordinates include latitude and longitude, which are required by the Weather Forecast API.

### 3.2 Endpoint

`https://geocoding-api.open-meteo.com/v1/search`

### 3.3 Request Parameters

| Parameter | Description | Example |
|---|---|---|
| name | City or location name entered by the user | New York |
| count | Maximum number of search results | 1 |
| language | Language for returned location information | en |
| format | Response format | json |

### 3.4 Example Request

`https://geocoding-api.open-meteo.com/v1/search?name=New%20York&count=1&language=en&format=json`

The application constructs this request dynamically using the city entered by the user.

### 3.5 Example Response

The following is an illustrative response structure:

```json
{
  "results": [
    {
      "id": 5128581,
      "name": "New York",
      "latitude": 40.7143,
      "longitude": -74.006,
      "country": "United States",
      "admin1": "New York"
    }
  ]
}
```

The application extracts the following information:

- `name`: The location name.
- `latitude`: The geographical latitude.
- `longitude`: The geographical longitude.

The latitude and longitude are stored in application variables and used to construct the weather request.

### 3.6 Response Processing

When the Geocoding API returns a response, the application:

1. Checks whether the HTTP response code indicates success.
2. Decodes the JSON response.
3. Extracts the `results` collection.
4. Checks whether at least one matching location exists.
5. Selects the first matching result.
6. Extracts the latitude and longitude.
7. Uses the coordinates to request weather information.

If no matching location is returned, the application handles the result without proceeding as though valid coordinates were received.

## 4. Weather Forecast API

### 4.1 Purpose

The Weather Forecast API retrieves current weather information for the geographical coordinates obtained from the Geocoding API.

### 4.2 Endpoint

`https://api.open-meteo.com/v1/forecast`

### 4.3 Request Parameters

| Parameter | Description |
|---|---|
| latitude | Latitude of the selected location |
| longitude | Longitude of the selected location |
| current | Specifies the current weather variables to retrieve |
| timezone | Determines the time zone used for the location |

### 4.4 Weather Variables

CampusWeather requests the following current weather variables:

| Variable | Description | Application Display |
|---|---|---|
| temperature_2m | Air temperature measured at 2 metres | Temperature |
| relative_humidity_2m | Relative humidity at 2 metres | Humidity |
| apparent_temperature | Feels-like temperature | Feels Like |
| precipitation | Current precipitation measurement | Precipitation |
| weather_code | Numerical description of weather conditions | Condition |

### 4.5 Example Request

`https://api.open-meteo.com/v1/forecast?latitude=40.7143&longitude=-74.006&current=temperature_2m,relative_humidity_2m,apparent_temperature,precipitation,weather_code&timezone=auto`

The latitude and longitude values are supplied dynamically based on the selected city.

### 4.6 Example Response

The following is an illustrative response structure:

```json
{
  "latitude": 40.7143,
  "longitude": -74.006,
  "timezone": "America/New_York",
  "current": {
    "temperature_2m": 12.3,
    "relative_humidity_2m": 87,
    "apparent_temperature": 8.8,
    "precipitation": 1.0,
    "weather_code": 61
  }
}
```

The application extracts the `current` object and retrieves the required weather values.

The example values above demonstrate the response structure; they are not guaranteed live readings.

## 5. Weather Condition Interpretation

The Weather Forecast API returns a numerical weather code. CampusWeather interprets this code and displays a readable weather description.

The following table summarizes the weather conditions used by the application:

| Weather Code | Weather Description |
|---|---|
| 0 | Clear sky |
| 1 | Mainly clear |
| 2 | Partly cloudy |
| 3 | Overcast |
| 45, 48 | Fog |
| 51, 53, 55 | Drizzle |
| 61, 63, 65 | Rain |
| 71, 73, 75 | Snow |
| 80, 81, 82 | Rain showers |
| 95, 96, 99 | Thunderstorm |

The application uses conditional blocks to compare the returned weather code with the supported values and assign the corresponding description.

## 6. API Integration Workflow

The application follows a two-stage API request process.

### Stage 1: City Search

1. The user enters a city name.
2. The user selects the Search button.
3. The application validates the input.
4. The application constructs the Geocoding API URL.
5. The Web component sends the request.
6. The response is decoded.
7. The application extracts the geographical coordinates.

### Stage 2: Weather Retrieval

1. The application receives the latitude and longitude.
2. It constructs the Weather Forecast API URL.
3. The Web component sends the weather request.
4. The application receives the JSON response.
5. The response is decoded.
6. The application extracts the current weather information.
7. The weather labels are updated.
8. The weather information card is displayed.
9. The application provides a recommendation based on the retrieved conditions.

## 7. Error Handling

The application includes basic handling for unsuccessful requests and invalid search results.

| Situation | Expected Application Behaviour |
|---|---|
| Empty city name | Display a validation message |
| No matching location | Inform the user that the location could not be found |
| Unsuccessful geocoding request | Handle the failed response |
| Unsuccessful weather request | Handle the failed response |
| Successful weather response | Process and display the weather information |

A successful HTTP response should be checked before the application attempts to use the returned data.

## 8. Data Processing and Weather Recommendations

After extracting the weather values, the application uses conditional programming blocks to determine suitable general recommendations.

Examples include:

- If precipitation is greater than zero, recommend carrying an umbrella or raincoat.
- If the temperature is above 32°C, recommend staying hydrated and limiting prolonged outdoor exposure.
- If the temperature is below 15°C, recommend wearing warm clothing.
- Otherwise, indicate that conditions may be suitable for outdoor activities.

These recommendations are based on simple application rules and are not substitutes for official weather warnings.

## 9. API Components in MIT App Inventor

The application uses two Web components:

| Component Name | Responsibility |
|---|---|
| WEB_Geocoding | Sends location search requests and receives geographical information |
| WEB_Weather | Sends weather requests and receives current weather data |

The application uses the `GotText` event associated with each Web component to process the returned response.

The response is decoded using the JSON decoding blocks available in MIT App Inventor.

## 10. API Documentation References

Open-Meteo. (n.d.). *Geocoding API*. https://open-meteo.com/en/docs/geocoding-api

Open-Meteo. (n.d.). *Weather Forecast API*. https://open-meteo.com/en/docs

MIT App Inventor. (n.d.). *Web component*. https://ai2.appinventor.mit.edu/reference/components/connectivity.html

## 11. Conclusion

The Open-Meteo APIs provide the external data services required by CampusWeather.

The Geocoding API identifies the geographical coordinates of a location, while the Weather Forecast API retrieves the corresponding current weather information.

By combining these services with MIT App Inventor's Web components and block-based programming environment, CampusWeather provides students with a simple way to search for locations and view current weather conditions.