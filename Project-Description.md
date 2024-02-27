The project aims to develop a web application for rock climbing enthusiasts that assesses weather conditions and provides users with a Color-Coded Viability Indicator to determine the feasibility of climbing on specific days and locations.

### Weather Conditions Required

The following  weather conditions are required to consider a climbing session feasible:

1. **Absence of Rain**: Rain must be absent, with a preference for minimal precipitation.
2. **Temperature Range**: The temperature should be between 5 and 12 degrees Celsius. Depending on the temperature range, either sunny or cloudy conditions are preferred.
3. **Humidity Level**: Humidity should be below 60%.
4. **Previous Day Forecast**: Users prefer to have access to the previous day's forecast.

### Specific Requirements for Different Rock Types

- **Granite or Limestone**: Besides the general requirements, minimal rain, early morning winds, absence of fog, and low humidity are preferred.
- **Sandstone**: In addition to the general requirements, complete absence of rain, fog, and low humidity are necessary.

### Color-Coded Viability Indicator

The application will use a color-coded system inspired by traffic lights to determine the viability of climbing sessions based on the provided data.

### Weather Data Source
To obtain weather data, the application will utilize the Meteoblue API.

## Project Structure

The project structure consists of the following components:

1. **lib/location.js**: This file contains the JavaScript class `Location`, which represents a geographical location defined by longitude and latitude coordinates. This class is responsible for creating instances of locations with specific coordinates.

2. **src/constants/optimalConditions.js**: This file exports an object `optimalConditions`, which defines the optimal environmental conditions required for climbing sessions. It includes temperature, humidity, wind speed, and precipitation thresholds.

3. **src/constants/forecast.js**: This file defines a sample data object `forecast` representing environmental conditions such as temperature, humidity, wind speed, and precipitation. This data model is used as input to the application's functionality to determine climbing session viability.

## Choice of JavaScript

JavaScript was chosen as the primary programming language for its versatility, as it allows us to develop both frontend and backend components of the web application using a single language. Additionally, JavaScript has a vast ecosystem of libraries and frameworks that facilitate web development, making it an ideal choice for this project.

## Class Responsibility

The `Location` class is responsible for encapsulating geographical location data, specifically longitude and latitude coordinates. It provides a clean and structured way to represent location information within the application. This design choice enhances code readability and maintainability, as it separates location-related functionality into a dedicated class.

Overall, the project aims to leverage JavaScript's capabilities to develop a user-friendly web application that helps rock climbing enthusiasts make informed decisions based on environmental conditions, with weather data sourced from the Meteoblue API.