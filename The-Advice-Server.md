***About***

All of the Raspberry Pi systems communicate with the AdviceServer, a simple REST server created using the [Sails.js](http://sailsjs.org/) framework. The REST API is combined with both a MongoDB database and data storage location, storing the audio recordings from the MoanBox and the photo replies from the BiscuitBox. Because the Sails.js framework is based on the Waterline ORM, many other database types could be substituted into Mongo's place with minimal changes.

The AdviceServer is an extremely simple Sails.js project. It features two database models - Questions and Advice. Questions can be marked as answered, and both store a reference to a relevant data file (image or audio). Using the blueprints functionality, REST endpoints for both models are provided - although the standard POST request endpoints are disabled to force file uploads.

***Getting started***

To launch the server, navigate to the CrumbsOfWisdom/adviceServer directory and follow these steps:

* Install Sails.js onto your system:

    `sudo npm -g install sails`
* Install any needed node libraries:

    `sudo npm install`
* Update config/connections.js with the correct database connection details (e.g. MongoDB login) and choose the desired connection in config/models.js. If you don't have a database installed, you can use "localDiskDb" for testing.
* Start the server:

    `sudo sails lift`

***Using the REST API***

During debug, the Sails.js service runs on port 1337 and port 80 when in production. If you followed the steps above, you'll be able to access it in your browser at [http://localhost:1337](http://localhost:1337). The following routes are to be appended to this address.

* **/question/upload**

    Adds a new question. Requires that you include an audio file in a field called "recording". Used by the MoanBox to upload recorded questions.

* **/question GET [POST and PUT disabled]**

    Returns an array of all  questions submitted to the server in JSON, with the following format:

    [
      {
        "filename": "questions/eb4e125d-04c6-481c-8a9c-dbfac543f9a3.mp3",
        "answered": true,
        "createdAt": "2016-06-03T16:03:27.046Z",
        "updatedAt": "2016-06-06T15:52:31.059Z",
        "id": "5751aa4febd319882686e98c"
      }
    ]

* **/question/getNew GET**

    The same as the above, but only returns questions which have not been replied to or skipped. Used by the BiscuitBox to check for unanswered questions.

* **/question/dismiss POST**

    Marks the question with the given ID as answered, without having to upload a file. Useful for junk questions. Requires an ID in a form-data field called "questionId".

* **/question/upload POST**

    Adds a new question. Requires that you include an audio file in a field called "recording". Used by the MoanBox to upload recorded questions.

* **/advice GET [POST and PUT disabled]**

    Returns an array of all advice submitted to the server in JSON, with the following format:

    [
      {
        "filename": "advice/eb4e125d-04c6-481c-8a9c-dbfac543f9a3.jpg",
        "createdAt": "2016-06-03T16:03:27.046Z",
        "updatedAt": "2016-06-06T15:52:31.059Z",
        "id": "5751aa4febd319882686e98c",
        "originalQ": {
            "filename": "advice/eb4e125d-04c6-481c-8a9c-dbfac543f9a3.jpg",
            "answered": true,
            "createdAt": "2016-06-03T16:03:27.046Z",
            "updatedAt": "2016-06-06T15:52:31.059Z",
            "id": "5751aa4febd319882686e98c"
         }
      }
    ]

* **/advice/upload POST**

    Adds a new piece of advice. Requires that you include an image file in a field called "image". Used by the BiscuitBox to upload photos of replied.

* **/file/download/?fd=PATH**

    Downloads a file. Give the URL parameter the path of the required file - use the "filename" field given in the Question and Advice models.
 