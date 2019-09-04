The Simple Message Mover / Tester was originally written to support connecting to Immunization Information Systems (IIS) and then later adapted to support interoperability testing processes. There are two main artifacts this project creates:

# SMM/Tester

A Java web application (WAR) that can be deployed in Tomcat. This allows for testing connections to IIS. 

[Latest Release](https://github.com/immregistries/smm-tester/releases/tag/v2.10)

# SMM/Tester Client

A stand-alone Java application that can be used as a client for the Aggregate Analysis Reporting Tool (AART) to connect to.

Here is the command for running the client:

`java -classpath tester.jar;lib\* org.immregistries.smm.tester.CertifyClient tester.config.txt` 

The tester.config.txt will need to have content like this:

`AART Name: [PUT CLIENT NAME HERE]
AART URL: https://app.immregistries.org/aart/
AART Thread: FITS_DTAP,FITS_FLU,FITS_HIB,FITS_HPV,FITS_HEPA,FITS_HEPB,FITS_MCV,FITS_MMR,FITS_PCV,FITS_POL,FITS_ROTA,FITS_ZOSTER,FITS_VAR,FITS_OTHER,FITS_DISCOVERY_CONFIDENCE,CV,P,EX,GM,BM,N14,N15,DQ,T,NM,CC,AG,Q15,F,FE,QA
AART Thread: FITS_DTAP,FITS_FLU,FITS_HIB,FITS_HPV,FITS_HEPA,FITS_HEPB,FITS_MCV,FITS_MMR,FITS_PCV,FITS_POL,FITS_ROTA,FITS_ZOSTER,FITS_VAR,FITS_OTHER,FITS_DISCOVERY_CONFIDENCE,CV,P,EX,GM,BM,N14,N15,DQ,T,NM,CC,AG,Q15,F,FE,SA
AART Thread: FITS_DTAP,FITS_FLU,FITS_HIB,FITS_HPV,FITS_HEPA,FITS_HEPB,FITS_MCV,FITS_MMR,FITS_PCV,FITS_POL,FITS_ROTA,FITS_ZOSTER,FITS_VAR,FITS_OTHER,FITS_DISCOVERY_CONFIDENCE,CV,P,EX,GM,BM,N14,N15,DQ,T,NM,CC,AG,Q15,F,FE,EE
AART Thread: FITS_DTAP,FITS_FLU,FITS_HIB,FITS_HPV,FITS_HEPA,FITS_HEPB,FITS_MCV,FITS_MMR,FITS_PCV,FITS_POL,FITS_ROTA,FITS_ZOSTER,FITS_VAR,FITS_OTHER,FITS_DISCOVERY_CONFIDENCE,CV,P,EX,GM,BM,N14,N15,DQ,T,NM,CC,AG,Q15,F,FE,DE
AART Thread: FITS_DTAP,FITS_FLU,FITS_HIB,FITS_HPV,FITS_HEPA,FITS_HEPB,FITS_MCV,FITS_MMR,FITS_PCV,FITS_POL,FITS_ROTA,FITS_ZOSTER,FITS_VAR,FITS_OTHER,FITS_DISCOVERY_CONFIDENCE,CV,P,EX,GM,BM,N14,N15,DQ,T,NM,CC,AG,Q15,F,FE
# AART URL: http://imm.pagekite.me/aart/
Scan Folder: [PUT LOCAL SMM FOLDER HERE]
Key Store: 
Key Store Password: 
Sun Security Allow Unsafe Renegotiation: true`