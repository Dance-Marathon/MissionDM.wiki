# Application Details

Here you will find a breakdown about the specific works of the applications. A good place to start if you have further questions would be to read up on the references for Grunt, Mailgun, Golang, and Ngnix.

--- 
## Basic App Synopsis

This is a web application that uses a frontend powered with HTML / CSS and hosted by with a Grunt.js server. This frontend website is launched within the `src/app/webapp` directory. There is also a BrowserSync server running that is used for easy testing between devices, but do not worry about that too much.

On the backend, there is a Go server running that powers the API for handling Facebook connections, email dispatch, and database transactions. This backend API is launched from the `src/app/missiondm_server` directory. 

__You will need both of these servers up and running for the app to function as intended!__   

Do not worry about attaching the API to another website, you can host it locally on an open port on your server and route all API calls to that address with specified port.   

By default, the app has preconfigured ports that the Grunt, BrowserSync, and Go servers are running on.   



---
## Technology Used
