# Application Details

Here you will find a breakdown about the specific works of the applications. A good place to start if you have further questions would be to read up on the references for Grunt, Mailgun, Golang, and Ngnix.

--- 
## Basic App Synopsis

This is a web application that uses a frontend powered with HTML / CSS and hosted by with a Grunt.js server. This frontend website is launched within the `src/app/webapp` directory. There is also a BrowserSync server running that is used for easy testing between devices, but do not worry about that too much. You will be primarily using the Nginx to access the frontend website, while we let the Go server handle all of the authentication and backend lifting.

This Go server powers the API for handling Facebook connections, email dispatch, and database transactions. This backend API is located in the `src/app/missiondm_server` directory. 

__You will need both of these servers up and running for the app to function as intended!__   

Do not worry about attaching the API to another website, you can host it locally on an open port on your server and route all API calls to that address with specified port.   

By default, the app has preconfigured ports that the Grunt, BrowserSync, and Go servers are running on. You will also need to note the Nginx server port for running the frontend website (as always, port 80).  

| Server        | Port          |
| ------------- |:-------------:|
| BrowserSync   | 9999          |
| Go API        | 8000          |
| Nginx         | 80            |   

Connecting to each of these is as simple as going to `http://ip.of.server.here:port` and with this logic you can run all of the API requests for the go server without setting up a dedicate api server in Nginx.

Example: Setting up the `api_domain` variable in the config.json file of the go server is as simple as using the specified above example of ip:port for your server.   

---
## Technology Used

* [Node.js](https://nodejs.org/en/) & [Grunt.js](http://gruntjs.com/) - Used for file minification and watching
* HTML / CSS - Website built in HTML5 standard
* [Go](https://golang.org/) - Runs backend API
* [BrowserSync](https://www.browsersync.io/) - Enables simple cross browser testing
* [Nginx](https://www.nginx.com/) - Proxies requests for DNS domain from your chosen website to the application's ip:port, also runs the frontend website   