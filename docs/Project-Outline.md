
# CAMPUSWEATHER – STUDENT WEATHER ASSISTANT

## Project Outline Report

**Project Name:** CampusWeather – Student Weather Assistant  
**Project Type:** Mobile Application  
**Development Platform:** MIT App Inventor  
**Target Platform:** Android  
**Category:** Weather Information and Student Assistance  

---

# 1. Project Description

CampusWeather is a mobile weather application designed to help students access current weather information for different locations. The application allows users to enter a city name and retrieve relevant weather information, including temperature, apparent temperature, humidity, precipitation, and general weather conditions.

The application also provides simple weather-related recommendations to help students make informed decisions about their daily activities. For example, users may receive advice to carry an umbrella when rainfall is detected or wear warm clothing when temperatures are low.

CampusWeather was developed using MIT App Inventor, a visual programming environment that allows developers to create Android applications using interface components and block-based programming.

The application retrieves weather information from the Open-Meteo API and uses the returned data to display weather conditions to the user.

# 2. Problem Being Addressed

Students participate in different activities throughout the day, including attending lectures, walking between campus buildings, participating in outdoor events, and travelling to and from school.

Unexpected weather conditions, such as rainfall, extreme temperatures, and thunderstorms, can affect these activities. Students who do not have convenient access to weather information may be unprepared for changing weather conditions.

CampusWeather addresses this problem by providing a simple mobile application through which students can check current weather information before planning their daily activities.

The application is intended to:

- Make weather information easily accessible to students.
- Help students understand current weather conditions.
- Provide basic recommendations based on weather information.
- Support better preparation for outdoor activities.
- Offer a simple and user-friendly mobile experience.

# 3. Development Platform

CampusWeather was developed using **MIT App Inventor**.

MIT App Inventor provides a visual development environment consisting of two major sections:

### 3.1 Designer

The Designer was used to create the application's user interface. It provides components such as buttons, labels, text boxes, arrangements, and non-visible components.

The interface was designed to make it easy for students to enter a city name and view the corresponding weather information.

### 3.2 Blocks Editor

The Blocks Editor was used to implement the application's functionality through visual programming blocks.

The blocks control user interactions, process API responses, extract weather information, update interface components, and generate weather-related recommendations.

### 3.3 Target Platform

The application was developed for Android devices and tested using the available Android testing environment.

# 4. Front-End and Back-End Support

## 4.1 Front-End

The front-end represents the part of the application that users interact with.

The CampusWeather interface includes:

- Application name and tagline.
- City search input field.
- Search button.
- Weather information display card.
- Labels for temperature and other weather measurements.
- Weather condition description.
- Weather recommendation section.

The interface was designed to present information clearly and reduce the number of steps required to obtain weather information.

## 4.2 Back-End and Data Processing

CampusWeather does not use a separate custom server or database backend.

Instead, it communicates directly with external weather services through the MIT App Inventor Web component.

The application uses the Open-Meteo Geocoding API to convert a city name into geographical coordinates. These coordinates are then used to request weather information from the Open-Meteo Forecast API.

The application processes the returned JSON data and displays the relevant information.

## 4.3 External APIs

Two external API endpoints are used.

**Geocoding API**

`https://geocoding-api.open-meteo.com/v1/search`

This service searches for a location based on the city name entered by the user and returns geographical information, including latitude and longitude.

**Weather Forecast API**

`https://api.open-meteo.com/v1/forecast`

This service retrieves current weather information using the geographical coordinates obtained from the geocoding request.

The application requests the following weather variables:

- Temperature at 2 metres.
- Relative humidity at 2 metres.
- Apparent temperature.
- Precipitation.
- Weather condition code.

The APIs return information in JSON format, which is decoded and processed by the application.

# 5. Application Functionality

CampusWeather provides the following main functions.

## 5.1 City Search

Users can enter the name of a city into the search field and select the search button to retrieve weather information.

The application checks that the input field is not empty before sending the request.

## 5.2 Location Search and Geocoding

After receiving a valid city name, the application sends a request to the Open-Meteo Geocoding API.

The response is processed to obtain the location's latitude and longitude.

These coordinates are required to retrieve weather information for the selected location.

## 5.3 Current Weather Retrieval

The application uses the geographical coordinates to request weather information from the Open-Meteo Forecast API.

The returned information includes:

- Current temperature.
- Feels-like temperature.
- Relative humidity.
- Precipitation.
- Weather condition code.

## 5.4 Weather Information Display

After receiving and processing the weather response, the application updates its interface to display the retrieved information.

The weather information is presented in a dedicated weather card to make the results easy to read.

## 5.5 Weather Condition Description

The application interprets the weather condition code returned by the API and displays a readable description.

Examples include:

- Clear sky.
- Mainly clear.
- Partly cloudy.
- Overcast.
- Fog.
- Drizzle.
- Rain.
- Snow.
- Rain showers.
- Thunderstorm.

## 5.6 Weather-Based Recommendations

CampusWeather provides basic recommendations based on retrieved weather information.

Examples include:

- When precipitation is detected, users are advised to carry an umbrella or raincoat.
- When temperatures are high, users are advised to stay hydrated and avoid prolonged exposure to heat.
- When temperatures are low, users are advised to wear warm clothing.
- Under more moderate conditions, users may be informed that outdoor activities are suitable.

These recommendations are intended as general guidance rather than professional weather or safety advice.

## 5.7 Error Handling

The application includes basic validation and response handling.

For example:

- Empty city input is rejected.
- A failed API response is handled rather than being treated as a successful weather result.
- A location search that returns no matching results is handled.
- Weather information is displayed after a successful response.

# 6. User Interface Design

The application interface was designed to be simple and easy to navigate.

The main screen contains the application heading, city search field, and search button.

After a successful search, a weather information card becomes visible and presents the retrieved weather details.

The interface follows a straightforward structure:

1. Application heading.
2. City search section.
3. Weather information card.
4. Weather condition and recommendation section.

## 6.1 Main Interface Components

The following components were used in the application interface.

| Component | Purpose |
|---|---|
| Label | Displays application title and weather information |
| TextBox | Allows users to enter a city name |
| Button | Initiates the weather search |
| Vertical Arrangement | Organizes the weather information card |
| Web Component | Communicates with the external APIs |
| TinyDB | Provides local data storage capability |
| Clock | Provides time-related functionality |
| AccelerometerSensor | Provides access to device movement information |
| Sound | Provides sound functionality |
| Notifier | Displays messages and notifications |

The non-visible components are managed within the MIT App Inventor Designer. Their presence in the project does not necessarily mean that every component is activated by the current application workflow.

## 6.2 Interface Design Considerations

The interface was designed with the following considerations:

- Simplicity and ease of use.
- Clear presentation of weather information.
- Readable labels and values.
- Minimal user input.
- Logical arrangement of interface components.
- Consistent presentation of search results.

## 6.3 Screenshots

Screenshots of the application should be included in the project repository to demonstrate the interface and application functionality.

Recommended screenshots include:

1. The application home screen.
2. The city search interface.
3. The application displaying retrieved weather information.
4. The application displaying weather recommendations.

Screenshots are stored in the `docs/screenshots/` directory.

# 7. Development and Implementation

The application was developed in stages using MIT App Inventor.

## 7.1 Interface Development

The first stage involved creating the application interface using the Designer.

The required labels, text box, button, and arrangement components were added and organized to create the main application screen.

## 7.2 API Integration

The second stage involved connecting the application to the Open-Meteo APIs.

The Web components were configured to send HTTP requests to the geocoding and weather endpoints.

## 7.3 Block Programming

The third stage involved creating the application logic using the Blocks Editor.

The major programming activities included:

- Creating global variables for city and weather information.
- Validating the city search input.
- Constructing the geocoding request URL.
- Processing the geocoding API response.
- Extracting latitude and longitude.
- Constructing the weather request URL.
- Processing the weather API response.
- Extracting the required weather variables.
- Updating the interface labels.
- Displaying weather recommendations.

## 7.4 Application Testing

The application was run in an Android testing environment to check the user interface and weather retrieval process.

A city was entered into the search field, and the application successfully retrieved weather information for the selected location.

The displayed results were checked to confirm that the application could process the API response and present the relevant weather information.

## 7.5 Application Export

After development and testing, the application was exported from MIT App Inventor in two formats:

- **AIA:** The editable MIT App Inventor project source file.
- **APK:** The Android application package used to install the application on compatible Android devices.

Both files are included in the project repository.

# 8. Testing and Results

Testing was conducted to evaluate the main application functions.

The following tests provide a record of the expected application behaviour.

| Test | Action | Expected Result |
|---|---|---|
| Empty search | Select Search without entering a city | Application displays a validation message |
| Valid city search | Enter a valid city name | Application retrieves the location coordinates |
| Weather retrieval | Complete a successful location search | Application requests weather information |
| Weather display | Receive a successful weather response | Weather values appear on the interface |
| Condition interpretation | Retrieve a weather condition code | Application displays a readable condition |
| Weather recommendation | Retrieve weather measurements | Application displays relevant general advice |
| Invalid location | Enter a city that cannot be found | Application handles the absence of search results |

The application was successfully demonstrated retrieving and displaying current weather information in the Android testing environment.

The test results and screenshots should be reviewed and updated to reflect the actual tests performed before final submission.

# 9. Project Limitations

Although CampusWeather provides useful weather information, some limitations should be acknowledged.

- The application depends on an internet connection to retrieve weather information.
- Weather information depends on the availability and accuracy of the external API.
- The application currently focuses on current weather information rather than a detailed multi-day forecast.
- Weather recommendations are general suggestions and do not replace official weather alerts.
- The application does not use a custom backend server.

These limitations provide opportunities for future development.

# 10. Future Improvements

The following improvements could be considered in future versions:

- Add a more detailed weather forecast.
- Provide severe weather notifications.
- Allow users to save frequently searched locations.
- Improve the visual presentation with weather icons.
- Add additional accessibility features.
- Improve error messages and network failure handling.
- Provide more detailed weather recommendations.

These improvements are proposed future enhancements and should not be interpreted as features already implemented in the current version.

# 11. Project Conclusion

CampusWeather demonstrates how a mobile application can use external web services to provide useful information to students.

The project combines a user-friendly interface, visual programming, API integration, JSON data processing, and conditional programming logic.

By allowing students to search for locations and retrieve current weather information, the application provides a convenient way to understand weather conditions before planning daily activities.

The project also demonstrates the practical use of MIT App Inventor in developing an Android application that communicates with external APIs.

Overall, CampusWeather meets its primary objective of providing students with accessible current weather information and basic weather-related recommendations.

# 12. References

MIT App Inventor. (n.d.). *MIT App Inventor*. https://appinventor.mit.edu/

Open-Meteo. (n.d.). *Open-Meteo Weather API*. https://open-meteo.com/

Open-Meteo. (n.d.). *Geocoding API*. https://open-meteo.com/en/docs/geocoding-api

Open-Meteo. (n.d.). *Weather Forecast API*. https://open-meteo.com/en/docs

# 13. Appendices

## Appendix A: Application Screenshots


<img width="331" height="611" alt="screens (1)" src="https://github.com/user-attachments/assets/75b93fc3-7021-454a-9661-d3e8dbc23dbf" />
<img width="332" height="612" alt="screens (2)" src="https://github.com/user-attachments/assets/90446338-6553-46cf-a2c2-a08495d72157" />
<img width="458" height="821" alt="screens (3)" src="https://github.com/user-attachments/assets/c0a00c26-b978-4873-9151-5878f474d853" />
<img width="462" height="816" alt="screens (4)" src="https://github.com/user-attachments/assets/32096d94-2c38-4c09-8ea4-807ddd9a78e5" />

## Appendix B: MIT App Inventor Project

The editable AIA project file is included in the `app/` directory.

## Appendix C: Android Application Package

The exported APK file is included in the `app/` directory.

## Appendix D: Source Code and Documentation

The project repository contains the application files and supporting documentation.

## Appendix E: APK QR Code

<img width="732" height="732" alt="CampusWeather_APK_QR_Code" src="https://github.com/user-attachments/assets/7b93f685-3568-49b6-bd20-a9a307ddeba3" />
