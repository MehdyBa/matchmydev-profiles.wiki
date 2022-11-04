Our service can be divided into 3 différents interconnected layers : 

**1. View (graphical  interface)**

The role and responsibility of the view is to display the data to the user.

Users can interact with the view to search, initialize, update, and recommend a profile.

**2. Business Logic**

The business logic responds to the user input and use the business rules to performs the workflow and 
manages communication with the database.


**3. Data**

The role of this layer is to store and make the data accessible. 


![BeFunky-photo](https://user-images.githubusercontent.com/24731070/197147238-8c6baac8-09cd-4374-985c-629207c650cc.jpg)

## What is a REST API ?

Application Programming Interface allows a client to connect to a server, or a server to an other server in order to retrieve informations or to execute a function. An API indicates to a system what the client is waiting for so that the system understand the request and be able to respond. 

Representational State Transfer is an architecture style based on HTTP and allows two system to communicate with each others.
It is based on the relationship client/server. 
Client asks for ressources  and the server sends backs responses in a format accepted by the client (json, xml, html...)

### JSON

JavaScript Object Notation (JSON) is a standard text-based format for representing structured data based on JavaScript object syntax. It is commonly used for transmitting data in web applications. It is a lightweight format for storing and transporting data.
In our application, we will use Json as a data-interchange format. Json is an easy format to read and write. It enables faster accessibility and memory optimization than XML (Extensible Markup Language). Finally, Json is a programming agnostic language, so it can be used by every programming languages. 


# Front Architecture 

## Tree Structure 

The tree structure start with an "index.html" file who serve as the root element and used for the default page.


Along with that file there is an "SRC" folder that contains other folders like **/components** **/resources**, and important files like "**init.js**", "**messages**" and "**router.js**".

This tree structure is based on responsibility.

## Components

We use a SPA (single page application) approach, in that context the page is divided into components like **menu.js** **searchProfile.js** etc

nb : each component is paired with his own css file, which help with code maintainability.

## Router

We use a Router **(router.js)** to setup the navigation among views of various components in the Application, it allows changing the browser URL, and keeps the UI in sync with the URL.

## Externalization 

In order to Render Data Dynamically, we keep the data separately in the **/resources** folder, (thus we can update the data easily).
The **messages.js** module has the responsibility to fetch the data used by the components later on.

## Initialization and module 

A **module** is a component or part of a program that contains one or more routines it groups object definitions together that have a common business purpose or use. Generally speaking a module as to be exported in order to be imported by an other module or function.

The **Init.js** file is used to initialize the application by importing and using other module like **router.js** (has the responsibility to import and render the components, based on URLs) and **messages.js** (has the responsibility to handle the data)

## Naming convention

Naming conventions make programs more understandable by making them easier to read and understand.
For example one best practice is to Keep file names short but meaningful. 

An other example (more specific ) would be to always keep the same order for the inputs attributes fields

For our project's inputs we agreed on this order : 

<img width="572" alt="Screenshot 2022-11-04 at 12 52 01" src="https://user-images.githubusercontent.com/24731070/199966451-2918f1a9-91e8-4c8e-9ab5-59694b115fd7.png">

## Error management

Management of the different kinds of errors that can appear from the client or the server side. 

Each error will be displayed as a component according to the http status code sent by the server. 

### Unauthorized
401 response status code indicates that the client request has not been completed because it lacks valid authentication credentials for the requested resource. 

### Forbidden
403 response status code indicates that the server understands the request but refuses to authorize it. This status is similar to[ 401](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/401), but for the 403 Forbidden status code, re-authenticating makes no difference. The access is permanently forbidden and tied to the application logic, such as insufficient rights to a resource.

### Not Found
404 response status code indicates that the server cannot find the requested resource. A 404 status code only indicates that the resource is missing: not whether the absence is temporary or permanent. 

### Internal Server Error
500 server error response code indicates that the server encountered an unexpected condition that prevented it from fulfilling the request.










