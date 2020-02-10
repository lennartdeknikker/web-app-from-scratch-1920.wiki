## Identify the purpose of the app
This application shows users past and future spaceX launches on a dashboard.
## Functionalities
- Users can choose between showing past or future launches.
- Users can search for a specific launch.
- The app connects to the SpaceX API.
- The app requests data and stores the result.
- The app generates HTML to show the Next or the latest launch in a showcase element.
- The app generates HTML to show a listing of all upcoming or past launches.
- The app generates and starts a countdown timer for the next launch.
- The app generates a banner that shows a picture of the last launch.
- The app uses a router to determine if past or future launches need to be shown.
## Handlers
- DOM handler (to have users navigate the page and get values from the search input)
- Template handler (to generate HTML elements from obtained data)
- API handler (to request and store data from the API)
- Router (to have users choose between showing past or future launches or a detailed view on a particular launch)
- App (to initialize all modules and create a countdown timer)

## Diagram
![actor diagram](https://github.com/lennartdeknikker/web-app-from-scratch-1920/blob/master/wiki-assets/diagrams/actor%20diagram.png)

