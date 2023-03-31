The Simple Message Mover / Tester was originally written to support connecting to Immunization Information Systems (IIS) and then later adapted to support interoperability testing processes. There are two main artifacts this project creates:

# SMM/Tester

A Java web application (WAR) that can be deployed in Tomcat. This allows for testing connections to IIS. 

[Latest Release](https://github.com/immregistries/smm-tester/releases)

## Functions

### Catch Servlet

Will accept an incoming POST or GET request and save the contents to log files. This can be used for troubleshooting HTTPS issues. If the POST request is for a CDC WSDL SubmitSingleMessage it will reply with a dummy message. 

[Catch Servlet Demonstration](https://florence.immregistries.org/tester/CatchServlet)

# SMM/Tester Client

A stand-alone Java application that can be used as a client for the Aggregate Analysis Reporting Tool (AART) to connect to.

[Latest Release](https://github.com/immregistries/smm-tester/releases/tag/v2.10-client)

Here is the command for running the client:

`java -classpath smm-tester-2.25.1-jar-with-dependencies.jar org.immregistries.smm.tester.CertifyClient tester.config.txt` 

See [tester.config.txt](https://github.com/immregistries/smm-tester/blob/master/src/data/tester.config.txt) example. 

