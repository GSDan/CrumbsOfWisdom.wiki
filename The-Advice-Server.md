**About**

All of the Raspberry Pi systems communicate with the AdviceServer, a simple REST server created using the [Sails.js](http://sailsjs.org/) framework. The REST API is combined with both a MongoDB database and data storage location, storing the audio recordings from the MoanBox and the photo replies from the BiscuitBox. Because the Sails.js framework is based on the Waterline ORM, many other database types could be substituted into Mongo's place with minimal changes.

The AdviceServer is an extremely simple Sails.js project. It features two database models - Questions and Advice. Questions can be marked as answered, and both store a reference to a relevant data file (image or audio). Using the blueprints functionality, REST endpoints for both models are provided - although the standard POST request endpoints are disabled to force file uploads.

**Getting started**

To launch the server, navigate to the CrumbsOfWisdom/adviceServer directory and follow these steps:

* Install Sails.js onto your system:

    `sudo npm -g install sails`
* Install any needed node libraries:

    `sudo npm install`
* Update config/connections.js with the correct database connection details (e.g. MongoDB login) and choose the desired connection in config/models.js. If you don't have a database installed, you can use "localDiskDb" for testing.
* Start the server:

    `sudo sails lift`


