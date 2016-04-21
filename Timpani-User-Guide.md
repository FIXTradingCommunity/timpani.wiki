# Preparing the Project

## Prerequisites

### Jetty

Jetty is a lightweight, open-source web server and servlet container. Among its many features is implementation of WebSocket protocol, as well as standard HTTP. In the Timpani project, HTTP is used to serve a static web page, while business messages are transmitted by WebSocket.

The Jetty libraries needed to build the application are retrieved by Maven automatically. However, Jetty also supporting resources and documentation,and it needs to be configured. Download Jetty, which is part of the Eclipse project, from [Jetty Downloads](http://www.eclipse.org/jetty/downloads.php)

### MongoDB

Unlike relational databases, MongoDB is a document database. Each document contains all of the properties of a business entity. The normal encoding is BSON, which is equivalent to JSON, but is optimized for performance. Queries consist of BSON documents also. They are used as the criteria for matching documents in the database. Those that match are returned as a result set.

MongoDB API is designed for asynchronous operation. This supports pipelining of events.

The project build retrieves the MongoDB client driver library automatically. The server cluster needs to be installed. For development, MongoDB may be run in stand-alone configuration. Executables are available from [Downloads MongoDB](https://www.mongodb.org/downloads#production)


## Building the Project

To build the executable, invoke Maven with the command `mvn install`. The product of the build is a WAR file for deployment.