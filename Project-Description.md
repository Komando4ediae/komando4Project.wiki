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

### Project Structure

[lib/:](https://github.com/Komando4ediae/komando4Project/tree/main/lib) This folder contains all classes necessary for the application.

[lib/country-climbing-crag-forecast.js](https://github.com/Komando4ediae/komando4Project/tree/main/lib/country-climbing-crag-forecast.js) This file contains the CountryClimbingCragForecast class, which represents a storage for country climbing crag forecasts.

[lib/forecast.js](https://github.com/Komando4ediae/komando4Project/tree/main/lib/country-climbing-crag-forecast.js) This file contains the Forecast class, representing a weather forecast.

[lib/location.js](https://github.com/Komando4ediae/komando4Project/tree/main/lib/country-climbing-crag-forecast.js) This file contains the Location class, representing a geographical location defined by longitude and latitude.

[lib/optimal-conditions.js](https://github.com/Komando4ediae/komando4Project/tree/main/lib/country-climbing-crag-forecast.js) This file contains the optimalConditions object, representing optimal weather conditions.

### Choice of JavaScript

JavaScript was chosen as the primary programming language for its versatility, as it allows us to develop both frontend and backend components of the web application using a single language. Additionally, JavaScript has a vast ecosystem of libraries and frameworks that facilitate web development, making it an ideal choice for this project.

### Class Responsibility

Class Descriptions
CountryClimbingCragForecast
Description: This class represents a storage for country climbing crag forecasts. It stores information about the locations of climbing crags, corresponding forecasts, and the country where the crags are located.
Fields:
locationsByName (type Location[]): An array of locations for the climbing crags.
forecastsByLocationName (type Forecast[]): An array of forecasts for the locations.
country (type String): The country of the climbing crag locations.
Forecast
Description: This class represents a weather forecast. It contains information about the temperature, humidity, wind speed, and precipitation amount.
Fields:
temperatureCelsius (type number): The temperature in Celsius.
humidityPercentage (type number): The humidity percentage.
windSpeed (type number): The wind speed in km/h.
precipitationAmount (type number): The precipitation amount in mm.
Location
Description: This class represents a geographical location defined by longitude and latitude. It stores the longitude and latitude coordinates of a location.
Fields:
longitude (type number): The longitude of the location.
latitude (type number): The latitude of the location.
optimalConditions
Description: This object represents optimal weather conditions. It provides predefined ranges for temperature, humidity, wind speed, and precipitation amount that are considered optimal for certain activities or purposes.
Properties:
temperatureCelsius (type object): Object containing minimum and maximum temperature in Celsius.
humidityPercentage (type object): Object containing minimum and maximum humidity percentage.
windSpeed (type object): Object containing minimum and maximum wind speed in km/h.
precipitationAmount (type object): Object containing minimum and maximum precipitation amount in mm.

Overall, the project aims to leverage JavaScript's capabilities to develop a user-friendly web application that helps rock climbing enthusiasts make informed decisions based on environmental conditions, with weather data sourced from the Meteoblue API.