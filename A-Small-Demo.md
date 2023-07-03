![Screenshot 2023-07-03 at 03 05 50](https://github.com/HJGuan/TechRadar_React/assets/49683560/9ef1a2a3-977a-4b23-99ec-d6ab591c1efd)
The project introduces several new functionalities to enhance the Tech Radar experience. Now I will walk you through a small demo.


Firstly, when we create a new spot, we will be prompted to provide the name, Quadrants, and Rings of the tech they want to add：
![Screenshot 2023-07-03 at 03 19 34](https://github.com/HJGuan/TechRadar_React/assets/49683560/ca368cee-9000-46be-bf76-49f993f6a894)

![Screenshot 2023-07-03 at 03 06 46](https://github.com/HJGuan/TechRadar_React/assets/49683560/f05093fb-1e6c-4ac9-926b-631f41f6da08)
New Tech Spot C++ added.

However, I found that I put it into the wrong quadrant. It should be in "Languages", not "Infrastructure". Now we can select this spot by clicking either the spot on the radar or its legend.
![Screenshot 2023-07-03 at 03 07 20](https://github.com/HJGuan/TechRadar_React/assets/49683560/540919e6-ffd6-47e7-84f9-ac66d94a066e)
On the right side, the search box turns into a selection panel showing the data of the current selection. Now we can select "Languages" and also maybe change its rings and click "Update".
![Screenshot 2023-07-03 at 03 07 30](https://github.com/HJGuan/TechRadar_React/assets/49683560/14483fae-f7ca-46e9-b419-0db0efe34ee0)
Now C++ is moved to the right place.

We can also do multiple selections by dragging a rectangle on the radar.
![Screenshot 2023-07-03 at 03 07 51](https://github.com/HJGuan/TechRadar_React/assets/49683560/63883bde-df92-487e-a007-bd7c390ee658)
![Screenshot 2023-07-03 at 03 08 03](https://github.com/HJGuan/TechRadar_React/assets/49683560/c4dec843-8f9c-44b6-867a-0fcbc075933f)
All spots inside my rectangle are selected. 
In this Selection panel, you can do sorting, filtering, batch selection, and batch deletion:
![Screenshot 2023-07-03 at 03 08 24](https://github.com/HJGuan/TechRadar_React/assets/49683560/4f23cea5-8eb4-46aa-b32a-05d1e1a853e9)
![Screenshot 2023-07-03 at 03 08 35](https://github.com/HJGuan/TechRadar_React/assets/49683560/bcd65426-b4e9-4e92-9659-6dbed2fbcb71)
![Screenshot 2023-07-03 at 03 09 03](https://github.com/HJGuan/TechRadar_React/assets/49683560/2ee160ac-11d4-4bb9-bc26-9871f5c5b712)



There is a "Clear all" button, by clicking which all spots will be removed.  
![Screenshot 2023-07-03 at 03 10 29](https://github.com/HJGuan/TechRadar_React/assets/49683560/99da924a-14f1-4a3e-84b3-13e5adec6f41)

There is an "Initialize" button, by clicking which the original 73 tech spots provided by the raw database will be readded.
![Screenshot 2023-07-03 at 03 10 52](https://github.com/HJGuan/TechRadar_React/assets/49683560/d1ec8f51-ee0c-4482-bf3b-f775dd9fb32c)

 Users have the ability to clear all existing techs on the radar and initialize it to a clean state.

3. Selecting Techs:
   - Single Selection: Users can click on individual tech spots to select them. Once a tech spot is selected, it will be displayed in the Selection Panel. From there, users can delete the selected tech or update its information such as tech name, quadrants, and rings.
   - Multiple Selection: Users can select multiple tech spots by dragging a rectangle area on the radar with the mouse. Once multiple techs are selected, they will be listed in the Multiple Selected Panel. This panel provides functionalities for data analysis, such as sorting, filtering, and batch deletion. Additionally, there is a "List all" button that allows users to select all existing techs at once.
   - Cancel Selection: Users can cancel their selection by clicking on any blank area on the page.
4. Searching: The search panel enables users to find specific technologies on the radar. As users input a string into the search bar, suggestions will be provided. Users can select multiple technologies from the suggestions list. Once selected, they can perform the same actions mentioned in the "Selecting Techs" section.










![Screenshot 2023-07-03 at 03 11 18](https://github.com/HJGuan/TechRadar_React/assets/49683560/8c3d2e35-79da-47ad-bf99-b2a7c74dc030)
![Screenshot 2023-07-03 at 03 11 31](https://github.com/HJGuan/TechRadar_React/assets/49683560/27097a66-2c38-4ba6-bf50-3770616e69ae)
![Screenshot 2023-07-03 at 03 12 11](https://github.com/HJGuan/TechRadar_React/assets/49683560/0a351046-345a-4a6b-8710-66920c5ed711)

