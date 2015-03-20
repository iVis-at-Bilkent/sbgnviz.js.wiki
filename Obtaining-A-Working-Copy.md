Instructions to obtain a working copy of SBGNViz.js

## Introduction ##

SBGNViz.js is a client-side web application built on Java Script technology. Since it does not have any server-side components, it is relatively easy to setup a local working copy.

## Getting The Source Code ##

You can get the source by typing the following command under console:

`git clone https://github.com/PathwayCommons/sbgnviz-js.git`

You will need [Git](http://git-scm.com/) to be installed in order to checkout the code.

## Deploying The Application ##

SBGNViz.js is written in Java Script, so it does not require compiling. Once you checkout the source code, you can deploy the application by directly copying the source files into your server's application directory.

If you do not have a server installed, you can try installing [Apache](http://httpd.apache.org/) or [Tomcat](http://tomcat.apache.org/).

## Running The Application ##

Once deployed, you can access the application through your server. Assuming that the application is deployed under a directory named *sbgnviz*, a local deployment on a tomcat server can be accessed via a link similar to this:

http://localhost:8080/sbgnviz/