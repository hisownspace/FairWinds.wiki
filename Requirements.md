## User Stories

- When I start/connect to the application, I should be able to input a destination and starting point
- The application will provide:
  - Step by step routing directions
  - A visual representation of the path taken to reach the destination from the given starting point
  - A list of all significant weather events I am am likely to encounter during the route
  - The current weather conditions at the current point and end point:
      - Precipitation
      - Extreme weather events
      - Temperature
      - Wind speed & direction
      - Barometric pressure
      - Cloud cover
      - Fire and smoke
      - Visibility
  - The weather at the current location will be overlain on the map, showing temperature,
  - The projected weather at the destination when I arrive, as well as the five-day forecast for the destination
- I will receive alerts for all watches, warnings, advisories, and other weather emergencies anywhere along my route
- When I arrive at my destination, the app will give me the option to exit navigation
  - When the navigation exits, I will be given a summary of my trip, including:
    - Total trip time
    - Total driving time
    - Trip date and time
    - Weather encountered:
      - Precipitation
      - Extreme weather events
      - High and low temperature
      - High wind speed
- During navigation, I will be given the option to background the navigation
  - Location services will only update my location every 15 minutes or when I am approaching a turn/exit
- (V2: For possible mobile app) If I input this information from the mobile app, location services can be utilized to:
  - Automatically input my current location as the starting point
  - Track my current location as I travel to my destination
  - Provide real time directions
  - Update weather forecasts for various locations along my route as forecasts or travel projections change
- As an unauthenticated user, I will be given the option to sign up or log in
- As an authenticated user, I will have access to 
  - Previous locations I have inputted into the application
  - Saved settings (eg: units, UI modes, etc...)
  - (V2) Summary of previous trips I have been on

## Technical Requirements

- The forecast and radar should be updated whenever new information is available
- (V2: for possible mobile app) Location data should be updated and rendered with a maximum one-second / 25 meter resolution
