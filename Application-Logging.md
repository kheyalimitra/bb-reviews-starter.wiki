# Application Logging 

## What is Application Logging
Create, store, access, and analyze application logs.
In the Cloud Foundry environment, the application logging streams logs of bound applications to a central application logging stack. SAP Cloud Platform uses Elastic Stack to store, and visualize the application log data. To fully leverage this service, please also consider using one of SAP’s open source libraries (for example, cf-java-logging-support or cf-nodejs-logging-support). In the Neo environment, the application logging allows you to configure loggers for Java applications through the cockpit or the console client. Furthermore, you can retrieve default trace logs, HTTP access logs, and garbage collection logs for the last 7 days.

Application logging is used for streaming the log messages and container metrics .You can create, access and analyze application-related logs, container metrics (CPU, memory usage, memory limit,network IO metrics) and custom metrics in your Cloud Foundry environment.  SAP Cloud Platform uses Elastic Stack (open source logging platform Elasticsearch, Logstash, Kibana) to store, parse, and visualize the application log data coming from Cloud Foundry applications. You can have both application logs that originate from the Cloud Foundry router and logs explicitly issued by the application itself. You can generate logs by creating requests to your application. To drain application logs to the logging service, a service instance needs to be created and bound to the application. 

# Features
•	Web-based UI with predefined dashboards
o	View, search, filter, and analyze logs in the Cloud Foundry environment. You can enrich the logs with metadata.
•	Loggers for Java applications
o	Configure loggers through the cloud cockpit or the console client to produce logs for Java applications in the Neo environment.
•	Log libraries for Java and Node.js apps
o	Use dedicated open source logging libraries to produce logs for Java and Node.js applications in the Cloud Foundry environment.
•	Log level and types of logs
o	Configure a log level to specify what types of logs to be displayed in the Neo environment. View the default trace, HTTP access, and garbage collection logs in the Neo environment.
•	Retention period
o	Do a post mortem analysis during this period, if needed. In the Neo and Cloud Foundry environments, the logs are kept for 7 days.

## Installation
npm install cf-nodejs-logging-support

## Usage

Minimal Example
var express = require('express');
var log = require('cf-nodejs-logging-support');
var app = express();

// Set the minimum logging level (Levels: error, warn, info, verbose, debug)
log.setLoggingLevel("info");

// Bind to express app
app.use(log.logNetwork);

app.get('/', function (req, res) {
    // Context bound custom message
    req.logger.info("Hello World will be sent");
    
    res.send('Hello World');
});
app.listen(3000);

// Formatted log message free of request context
log.info("Server is listening on port %d", 3000);

## Results
You can generate logs, container metrics and custom metrics by creating requests to your application. The related logs are produced automatically and forwarded to the Elastic stack for further processing.

