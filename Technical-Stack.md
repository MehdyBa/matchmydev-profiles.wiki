# Technical Stack

A tech stack is the combination of technologies a company uses to build and run an application or project. Sometimes called a “solutions stack,” a tech stack typically consists of programming languages, frameworks, a database, front-end tools, back-end tools, and applications connected via APIs.


For our project we'll be using : 

* HTML
* CSS
* Bootstraps 5.2
* JavaScript

## Why bootstrap ?

Bootstrap is a CSS framework easy to use, fast and fully responsive ! 

## Why JavaScript? 

JavaScript is a scripting language that’s inserted directly in the HTML of a page. It’s the only programming language of this kind that can be understood by web browsers. Browsers can read Javascript, interpret it and then run the program, creating powerful client-side experiences. It brought dynamic features, such as;

* autocomplete,

* loading new content or data onto the page without reloading the page,

* rollover effects and drop-down menus,

* animating page elements such as fading, resizing or relocating,

* playing audio and video,

* validating input from forms etc. to the web.


## What is MPA ?

![mpa-spa](https://user-images.githubusercontent.com/96023986/199961756-562aa19c-3e68-4a79-ba2b-340f2a9201a5.png)

A Multiple-page application (MPA) works in a traditional way where every change displays the data or submits data back to server requests rendering a new page from the server in the browser. 

Such solutions are bigger than single-page applications. These apps have many levels of UI because of the amount of content. Amazon or eBay are great examples, as well as other complex sites with multiple pages.

## Pros of the Multiple-Page Application:

* It’s the perfect approach for users who need a visual map of where to go in the application. Solid, few level menu navigation is an essential part of traditional Multi-Page Application.

*  Very good and easy for proper SEO management. It gives better chances to rank for different keywords since an application can be optimized for one keyword per page.

## Cons of the Multiple-Page Application:

* Tedious development process because of tight coupling between the front end and the back end parts.

*  Performance speed decreases.

*  Loading time increases.

*  Mobile development is not easy because you cannot use the same back end code.

*  Maintaining security may become a challenge, as developers have to secure each separate page.

## What is SPA ?  

A SPA (Single-page application) is a web app implementation that loads only a single web document, and then updates the body content of that single document via JavaScript APIs such as XMLHttpRequest and Fetch when different content is to be shown.

This therefore allows users to use websites without loading whole new pages from the server, which can result in performance gains and a more dynamic experience, with some tradeoff disadvantages such as SEO, more effort required to maintain state, implement navigation, and do meaningful performance monitoring. 

## Pros of the Single-Page Application:

* SPA is fast, as most resources (HTML+CSS+Scripts) are only loaded once throughout the lifespan of application. Only data is transmitted back and forth.

*  The development is simplified and streamlined. There is no need to write code to render pages on the server.

*  SPA can cache any local storage effectively. An application sends only one request, store all data, then it can use this data and works even offline.

*  SPAs are easy to debug with Chrome, as you can monitor network operations, investigate page elements and data associated with it.

*  It’s easier to make a mobile application because the developer can reuse the same backend code for web application and native mobile application.

## Cons of the Single-Page Application:

* It is very tricky and not an easy task to make SEO optimization of a Single-Page Application.

* Frontend and backend development are tightly coupled.

* The development becomes quite complex. The developer needs to use frameworks for either client and server side. This results in the longer time of application development.

## MPA or SPA on matchmydev ? 
 
Since our application is divided into four single pages, we will have four SPA, however matchmydev will be a MPA/CSR. 
