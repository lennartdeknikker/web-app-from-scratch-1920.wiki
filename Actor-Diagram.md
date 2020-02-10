- Identify the purpose of the app
    - This application shows users past and future spaceX launches on a dashboard.
- Identify the functionalities needed to realize the purpose
    - Users can choose between showing past or future launches.
    - The app connects to the SpaceX API.
    - The app requests data and stores the result.
    - The app generates HTML to show the Next or the latest launch in a showcase element.
    - The app generates HTML to show a listing of all upcoming or past launches.
    - The app generates and starts a countdown timer for the next launch.
    - The app generates a banner that shows a picture of the last launch.
    - The app uses a router to determine if past or future launches need to be shown.
- Determine which actors will handle these functionalities
    - DOM handler (to have users navigate the page)
    - 
    - Users can enter a keyword -> DOM handler (optional)
    - The app connects to the wikipedia API -> API handler
Draw a container for each actor (as an optional step you can write the functionalities each actor will handle in the box but they will be removed in the next step)
Think of which functions each object will have and write the function names in each actor’s box. You can also add variables(properties) that will store relevant information to each object, like an API key.
Draw lines with arrows between actors to show how they are related.
Reflect on the Actor diagram, does anything seem out of place? Are there actors with very limited roles that could be taken over by other actors? Find a balance between modularity (separating functionality into separate actors) and simplicity (limiting the total amount of actors).
Redesign the diagram if needed, discuss with a peer.
Code!
