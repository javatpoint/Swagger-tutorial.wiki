## Introduction to Swagger tutorial
Swagger is the preferred method to document the Standard APIs. [Swagger](https://www.javatpoint.com/swagger) is useful when you deploy APIs to azure. Swagger is used primarily to document API but it is a question of why should APIs be documented?. Building APIs are internal to the company or for public , the design is the same one that developers normally use in their applications they create. In order for other developers to access our API and API, the API should be documented properly and documented. Otherwise, how will they know which are the endpoints that are exposed by the API and what operations are available on those endpoints? The parameters they should send and what information will they receive in return? What authentication methods should they use?. In order to answer this question, it's essential to write down the APIs, If you want APIs to be able to be consumed and utilized correctly.

Swagger and the Open API specification are the ways of documenting an API in detail. What exactly APIs can be used for?.

### What is API?
API is an acronym as an Application Programming Interface.

It specifies how two pieces of software communicate to one another. There are various types of APIs, however the swagger is a specific one that focuses on web API. Web API.
What is the way Web APIs function?

13.7M275History of Java
Let's look at the operation of web API. Let's look at the working Web API through an example. Imagine that we open Facebook app application on our mobile and then made a request Facebook's Facebook server. The request made by Facebook Facebook server referred to in the form of an API request. Facebook server will respond. Facebook server would return the result, which is known as an API response. The server will only provide the data and not the complete web page. It is the responsibility of the application to display the page.

Here, API definition works:

What are the available requests
What is the response for every request.
Swagger and the Open API specification are mainly developed specifically for specifically for Rest API, where Rest is a form of Web API. In the word Rest R stands for Representational, S is for State and T is for Transfer.

### What is API Definition?

API Definition API Definition can be described as a document that outlines all the functions that can be done using an API. It lists all the possible requests through an API. It also details what is a request and what the response will look for each request.

### What is the reason to create the API description?

There are many benefits to creating an API definition. API definition:

It lets you design the API prior to implementing it. Developers can look over the API prior to writing API's code.
It can also aid in the automation of testing.
It is able to automatically generate a code that is available in several languages.
It is also possible to create the documents automatically.
API Definition File

The API Definition File (APIDF) is text file that includes all the information you can do using the file. The file includes the following information:

Server location
How security is managed, i.e., authorization.
All available resources within the API.
The various data that you can include to a person in an inquiry.
What data are returned?
Which HTTP status codes are able to be returned?
Anatomy of a Request

There are five different components to look for inside the Http request:

Method: This specifies the procedure to be followed. Methods could include POST or PUT, DELETE, get.
URL It is the name of the website where the procedure is to be carried out.
Parameters of a query
Headers They are used to store details about the request.
Body It is the body that includes additional data.
URL can be broken into several parts:

For example: the request URL is: https://api.example.com/v2/user

Scheme http
Host: api.example.com
Base path Base path: The base path is
The user's path