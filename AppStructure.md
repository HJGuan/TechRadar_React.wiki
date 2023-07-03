
1. Client-side:
- D3 and React Integration:
     Both [D3](https://D3js.org/) and React can handle the rendering of the DOM. The radar in the original zalando code is rendered by the D3. I didn't rewrite the whole project into React. Instead, I keep a lot of source code in the Radar.js, let D3 render and export this D3-rendered radar svg to the main component App.js. The new selection functionalities(clicking/draging rectangle) are implemented by D3 in Radar.js.
- Additional components:
   - AdminPanel.js: handles "adding new techs", "clear all" and "initialize".
   - AdminSelectionPanel.js: handles single selection and its operations.
   - AdminSelectionPanel_Multiple.js: handles multiple selection and its operations.
   - AdminSelectionPanelSearch.js: handles the search box, suggestions, and the "list-all" button.
   - Entries.js: handles fetching entries from the backend.
   - InfoHeader.js and InfoTable.js: stores the static data of the origin page, etc the introduction of the tech rader.

2. Server-side:
   [Express](https://expressjs.com/) and [MongoDB](https://www.mongodb.com/) Integration: The server-side is implemented using Express, which provides a RESTful API for CRUD operations. MongoDB is used as the database to store and retrieve data for the frontend.
