# Tech Radar with React
![Screenshot 2023-07-03 at 03 05 50](https://github.com/HJGuan/TechRadar_React/assets/49683560/e735690d-9211-4045-96ca-3d02e0765322)
## Introduction
This is a recreation of the [Tech Radar of Zalando](https://opensource.zalando.com/tech-radar/#). In this project, I have implemented a data management system using React for the frontend, Node.js for the backend, and MongoDB for database storage.


## New Functionalities
The project introduces several new functionalities to enhance the Tech Radar experience:
1. Adding New Technologies (referred to as "tech"): An Admin Panel allows users to add new tech spots to the radar. Users will be prompted to provide the name, Quadrants, and Rings of the tech they want to add.
2. Clearing/Resetting the Radar: Users have the ability to clear all existing techs on the radar and initialize it to a clean state.

3. Selecting Techs:
   - Single Selection: Users can click on individual tech spots to select them. Once a tech spot is selected, it will be displayed in the Selection Panel. From there, users can delete the selected tech or update its information such as tech name, quadrants, and rings.
   - Multiple Selection: Users can select multiple tech spots by dragging a rectangle area on the radar with the mouse. Once multiple techs are selected, they will be listed in the Multiple Selected Panel. This panel provides functionalities for data analysis, such as sorting, filtering, and batch deletion. Additionally, there is a "List all" button that allows users to select all existing techs at once.
   - Cancel Selection: Users can cancel their selection by clicking on any blank area on the page.
4. Searching: The search panel enables users to find specific technologies on the radar. As users input a string into the search bar, suggestions will be provided. Users can select multiple technologies from the suggestions list. Once selected, they can perform the same actions mentioned in the "Selecting Techs" section.


## Demo
Here is a small [demo](#aSmallDemo) of the app.


## How
To check out the client-server structure and the roles of each component, please see this [link](#AppStructure).

## Run it locally
If you are interested in running it on your local machine, follow [this small guide](RunItLocally).

Thank you for reading!
