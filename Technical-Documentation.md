# Technological Stack
In starker Anlehnung an die Vorgaben unter: https://github.com/scg-unibe-ch/ese2020-project-scaffolding - Connect to preview 

## Frontend
The frontend is the part of the application that runs on the clients computer and is rendered in the browser environment. The frontend will be written in the Angular framework. The default programming language of angular is TypeScript and will be transpiled to the well-known javascript language. The structure of the frontend is influenced by the official Angular StyleGuide. Styling of html elements will be done in the preprocessed style format Scss.

## Backend
To create a backend the Express framework is used. Express is a web framework which runs in NodeJs. NodeJs is the runtime that can interpret the server-side javascript code. For better readability and more type safety the TypeScript language is also used in the backend. 

## Database
For persistence data storage of the application state, the database SQLite is used. To simplify the interaction with SQLite an ORM library written in TypeScript/JavaScript will be used. The two promising candidates are Sequelize (22.9k stars on github) and TypeOrm (21.1k stars on github). While Sequelize is older / more mature and suggested by the organizer of ese2020, TypeORM offers a nice integration with TypeScript. The decision has not been made and further evaluation is necessary.

## Further consideration
The NestJs framework offers a nice abstraction of the previous mentioned backend and database technologies. The description of their homepage promises “A progressive Node.js framework for building efficient, reliable and scalable server-side applications.”

If we look at their documentation (https://docs.nestjs.com) we can see a lot of the above technologies mentioned

* “framework for building efficient, scalable Node.js”
* “fully supports TypeScript”
* “The architecture is heavily inspired by Angular“
* “Nest provides tight integration with TypeORM and Sequelize out-of-the-box”

This sounds all very promising and fits the suggestions of the ese-2020 team. However the project scaffolding would differ a lot from the one provided and therefore there still exists an uncertainty.