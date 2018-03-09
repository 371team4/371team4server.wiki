## Introduction
The server is divide into 3 main components:
* ExpressJS server 
* Mongoose ODMs (database)
* Validation and route handling  

Each of these components has it is own logic and validation mechanism. There is a an error mechanism that is provided to each component to handle erroneous requests and unexpected exceptions.
The server during development produces a large amount of logs to help developers debug and understand the code. Also the API response have an associated stack trace while in development. 

## Overview of architecture
![](https://github.com/371team4/371team4server/blob/issue/refactor-code-base/Server%20Diagram.png)  
The server has a single entry point which `index.js`; this entry points starts the express server, populates the database if needed, and initializes the routes for the API.   
The routes for the server are defined in `index.routes.js`.   
Each database model has the following: 
* **Object Document Model(ODM)**
  * This the schema of the object and any constraints it must be on it
  * This also includes and hooks (triggers)
* **Routes**
  * This is a description of the the routes that this model supports 
  * These also define the HTTP methods supported by this model
  * The routes also enforce data validation before passing the exxecution on to the controller
* **Controller**
  * The controller is the only module that can modify the model 
  * The routes rely on the controller to handle, respond to the requests, and manipulate the model

## Misc
* The server is configured using a `.env` (dot)env file which specifies:
  * Type of environment, one of [`development`, `test`, `production`]
  * JWT secret to encode and decode authentication with
  * MongoDB URI - the address to MongoDB's database 
  * Port - the number on which the server will be listening for requests
* Validation is done by Joi
  * JSON object validation schema
* Error is handled by a custom error class `API Error`
  * take stacktrace, http status, boolean to indicate if this error should be shown to users of the API 