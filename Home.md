# Overview

 The project involves creating a mobile app where users interact with the system.

## Harvest App

The movement towards sustainability and food sovereignty has gained momentum in recent years. Numerous people have started producing food in their backyards and public spaces as a result of this movement. The harvest app is a mobile application designed to make the process of growing and harvesting food more efficient.

A user must be able to create an account then log in to create a log that they can add items they have in their garden to it. Adding to that, a user must be able to view analytics of the harvested items, that includes being able to view the last week progress, 6 months or even a year. And they should be able to view that based on the type of food, supertype, subtype or total. 

A user must have be able to view an atlas page that has information on when to plant/harvest items. They must also be able to share their log with other users so they can add to it. They must also be able to view a pie chart that shows total of each category to see how much they harvested.

## High-level Outline
### Sprint 1
1.Needs to allow creation of account and log in
 * Will use google email account
 * Use database for authentication

2.Needs to create a log
 * Get added to the database

3.Needs to be able to edit log
 * Add to the log
 * Allow join for log

4.Needs to view log
 * Populate data from the database

### Sprint 2
1. Needs to be able to view product analytics
* Get product items from database
* Add them up and use a graph to display the results

2. Be able to filter a time period
* Use a dropdown with different time periods

3. Needs to be able to filter a specific category
* Use a dropdown with different categories

4. Be able to see total 
* Get total item in kg and generate a graph

5. Need to have options of types of presentation
* Use either graph or pie chart

Logical View: Class Diagram

From the logical view of the diagram, we get to understand the functionality provided to the farmer. It decomposes the system into key abstraction namely classes and objects. And in this sprint we have the farmer class working with the other classes to achieve this sprint’s goal. The farmer class is able to call the time period class, when a farmer selects it.
![Class drawio](https://user-images.githubusercontent.com/100839097/169795713-bd4cf194-85e2-4cb1-9caa-e1cb480078a8.png)


Development View: Component Diagram

The development view is concerned with software administration from the point of view of the programmer. It focuses on the components, in this case that would be the app, database and server and how they connect to work together. When a farmer select a functionality, the app requests from the database using a server.
![Component drawio](https://user-images.githubusercontent.com/100839097/169795766-15de1677-6574-49de-8130-ab95e8ca0f70.png)


Physical View: Deployment Diagram

Deployment diagram models the physical artifacts on nodes. It explains the physical view, like where the app can be run and that could be a smartphone android device or IOS.
![Deployment  drawio(1)](https://user-images.githubusercontent.com/100839097/169795797-cd4bb3b4-61eb-4a2a-81ee-359cee4e5558.png)


Process View: Sequence Diagram

The sequence diagram shows how components/objects in a system interact. It describes the process in terms of functionality when in use. Like when a farmer wants to view analytics.
![image0](https://user-images.githubusercontent.com/100839097/169798249-cbcce828-0790-4790-8e82-75d56587e814.jpeg)



Scenario: Use case Diagram

Use case diagrams describe the system’s architecture through use case. 
![image0 (1)](https://user-images.githubusercontent.com/100839097/169795987-a0faad2b-5f9a-4b02-bf56-930ec620d5ca.jpeg)



### Sprint 3
1. Needs to be able to see daily harvest
* Get product items from database
* Display them on the page and group by day harvested

2. Be able to see atlas page
* Get data from the database
* Display atlas information

3. Navigate between atlas and graph
* Have a button to go to atlas/graphs

4. View items in ascending order
* Arrange items based on the date.

Logical View: Class Diagram

From the logical view of the diagram, we get to understand the functionality provided to the farmer. It decomposes the system into key abstraction namely classes and objects. In this sprint we see that classes like farmer and representation work together because if the farmer chooses a representation, that class gets called.
![classDiagram](https://user-images.githubusercontent.com/100839097/169812959-0c20d107-e64f-4af2-ac95-6d2db325cb64.png)


Development View: Component Diagram

The development view is concerned with software administration from the point of view of the programmer. It focuses on the components, in this case that would be the app, database and server and how they connect to work together. When a farmer select a functionality, the app requests from the database using a server, it divides the functionality into components.
![componentDiagram](https://user-images.githubusercontent.com/100839097/169812668-b5bbe814-71b1-4b12-8372-1107d65d5576.png)


Physical View: Deployment Diagram

Deployment diagram models the physical artifacts on nodes. It explains the physical view, like where the app can be run and that could be a smartphone android device or IOS. And that is what our app will support, it works for both android and flutter.
![deploymentDiagram](https://user-images.githubusercontent.com/100839097/169812586-f8160c79-ed55-4f6a-8279-091f97b98546.png)


Process View: Sequence Diagram

The sequence diagram shows how components/objects in a system interact. It describes the process in terms of functionality when in use. Like when a farmer clicks to view the daily harvest on the front end, the database on the back end gets the data and displays it for the user to see.

![sequenceDiagram drawio](https://user-images.githubusercontent.com/100839097/169798441-881da9ce-becf-4c35-8d7e-df0abec26d8a.png)
 

Scenario: Use case Diagram

Use case diagrams describe the system’s architecture through use case. In this sprint it shows us what the user is able to do and what the system is responsible for.
![useCaseDiagram drawio](https://user-images.githubusercontent.com/100839097/169798608-6addcd1f-cd75-48e9-a874-833b9eafba0d.png)


### Sprint 4
1. Needs to be able to share log with other users
* Generate a unique code for each log and share with other users.

2. Needs to be able to filter a level
* Use a dropdown with different categories as options

3. Needs to be able to filter a specific choosen category
* Use a dropdown with different items of that category.

4. Needs to be able to see total of all categories
* Get total item in kg of all categories
* Display them using a pie chart

5. Needs to show all months even empty ones
* Get data for specific time period on the database
* Display a bar-graph based on selected data with no bars in empty months

Logical View: Class Diagram

From the logical view of the diagram, we get to understand the functionality provided to the farmer. It decomposes the system into key
abstractions namely classes and objects. In this sprint we see that classes like farmer and representation work together because if the farmer chooses a representation for category, that class gets called and displays a pie chart.

![classDiagram](https://user-images.githubusercontent.com/100839097/172167791-bc12c042-2e6d-4d16-9e7e-001eaf973989.png)


Development View: Component Diagram

The development view is concerned with software administration from the point of view of the programmer. It focuses on the components, in this case that would be the app, database and server and how they connect to work together. When a farmer select a functionality, the app requests from the database using a server, it divides the functionality into components.

![componentDiagram](https://user-images.githubusercontent.com/100839097/172167890-8c06d79e-4ec9-4915-8690-fa45b65af61f.png)



Physical View: Deployment Diagram

Deployment diagram models the physical artifacts on nodes. It explains the physical view, like where the app can be run and that could be a smartphone android device or IOS. And that is what our app will support, it works for both android and flutter.


![deploymentDiagram](https://user-images.githubusercontent.com/100839097/172167975-20c81ea2-df3c-47ea-90cc-26b637cf8760.png)


Process View: Sequence Diagram

The sequence diagram shows how components/objects in a system interact. It describes the process in terms of functionality when in use. Like when a farmer clicks to view the monthly harvest on the front end, the database on the back end gets the data and displays it for the user to see including the months that have nothing on them if they're part of the selected period.
![sequenceDiagram drawio](https://user-images.githubusercontent.com/100839097/172168040-7e6708c3-dcf2-4d9e-9f9d-2b792b2162c7.png)



Scenario: Use case Diagram

Use case diagrams describe the system’s architecture through use case. In this sprint it shows us what the user is able to do and what the system is responsible for.
![useCaseDiagram drawio](https://user-images.githubusercontent.com/100839097/172168083-b99c6c9d-22b9-420d-b4b6-add0dfd3af05.png)



## Note*

* Please not that we used Jira to document our Scrum development.

* We have all the detailed scrum meetings on Jira together with the overview wiki.

The link for the project : https://softwaredesign22.atlassian.net/jira/software/projects/HAR/boards/1

The link for wiki page and scrum meetings: https://softwaredesign22.atlassian.net/wiki/spaces/HAR/pages/327756/High-level+Overview






