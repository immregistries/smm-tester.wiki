The Simple Message Mover / Tester was originally written to support connecting to Immunization Information Systems (IIS) and then later adapted to support interoperability testing processes. There are two main artifacts this project creates:

# SMM/Tester

A Java web application (WAR) that can be deployed in Tomcat. This allows for testing connections to IIS. 

[Latest Release](https://github.com/immregistries/smm-tester/releases)

## Functions

### Modify Message

This web page was created to show the original Message Modify software. It is an integrated ability of the Simple Message Mover and was partially extracted to be used by an NIST project. The proposal linked below is the original proposal last year to extract the functionality for this project.

Link to original document: [Message Modifier Recommendations](https://www.dropbox.com/s/4osx52uphsvh0lu/Modify%20Message%20Recommendation.docx?dl=0)

[Modify Message Example](https://florence.immregistries.org/tester/ModifyMessageServlet)

### Generate Examples

Will generate a large number of test messages based on a script. This is expected to be used with the [Anonymize and Update Record Transform](https://github.com/immregistries/smm-tester/wiki/Transform-Logic#anonymize-and-update-record) which will change the patient fields to a new fake patient record. 
* **Starting Message**: Put a good HL7 message that you want to generate. It can have zero or more immunizations. 
* **Vary Date of Birth**: The birth date will be varied between the dates you indicate. 
* **Script**: Put in the script you want to run for each message. At the very least you will want to add the [Anonymize and Update Record Transform](https://github.com/immregistries/smm-tester/wiki/Transform-Logic#anonymize-and-update-record), but you may also modify other things such as MSH values. 
* **Repeat Count**: The number of messages you want to generate. 

[Generate Examples Demonstration](https://florence.immregistries.org/tester/GenerateExamplesServlet)

### Catch

Will accept an incoming POST or GET request and save the contents to log files. This can be used for troubleshooting HTTPS issues. If the POST request is for a CDC WSDL SubmitSingleMessage it will reply with a dummy message. 

[Catch Servlet Demonstration](https://florence.immregistries.org/tester/CatchServlet)

# SMM/Tester Client

A stand-alone Java application that can be used as a client for the Aggregate Analysis Reporting Tool (AART) to connect to.

[Latest Release](https://github.com/immregistries/smm-tester/releases/tag/v2.10-client)

Here is the command for running the client:

`java -classpath smm-tester-2.25.1-jar-with-dependencies.jar org.immregistries.smm.tester.CertifyClient tester.config.txt` 

See [tester.config.txt](https://github.com/immregistries/smm-tester/blob/master/src/data/tester.config.txt) example. 

