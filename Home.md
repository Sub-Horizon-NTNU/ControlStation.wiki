# Control Systems Application

The Application that is to be developed is a modular visualization and communication application that is to interact with a ROV or boat, by visualizing their systems and being able to interact with their systems. It is to be modular in the sense that depending on the occasion, we only want to see camera visual module, instrument module and filter module, where we can turn choose to see all three or just one. The application needs to be able to handle the scalability and positioning of multiple modules dynamically depending on how many modules are turned on or are to be visible. To handle this we also have to be able to create multimodules, which are modules comprised of multiple modules.

## Structure of the application

The application is structured into three layers. Visualization, translation and ROV/Boat/Machine layer. This form two systems that work independently. 
System 1 is comprised of the visualization and Translation layer. The role of the Visualization layer is to show the relevant data and interactivity. The role of the Translation layer is to handle the messages from ROV/Boat and translate them into something that the visualization can use, and its role is also to handle the interactivity of the user and send that data in a form that the ROV/Boat can handle.
System 2 is comprised of the ROV/boat or machine layer. This layer directly interacts with a machine and also has to Send and recieve messages over ethernet to and from system 1.

<div align="center" width="682px" height="882px">
<img src="https://github.com/user-attachments/assets/46b2854e-771b-40da-ba18-117c930aeceb" width="682" height="882"/>
</div>

## Table of contents