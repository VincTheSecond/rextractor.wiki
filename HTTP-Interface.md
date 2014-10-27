RExtractor HTTP interface allows users to submit new documents, obtain document states and download exported data. We design HTTP interface especially for other applications which could run on other servers. If the application runs on the same server, consider to use BASH interface. Here is the list and format of available commands:

### Server administration

#### Server state

    ./?command=server-state

* no GET and POST parameters required
* returns a HTML document with component statuses. If everything is OK, server returns “[OK]” on the first line and states of components on other lines. Lines are separated by newline character (‘\n’). In case of an error, server returns “[ERROR]” on the first line and error message follows on the second line.
* sample request:

     ./?command=server-state

* sample output:

     [OK] 
     Conversion server is ON.
     NLP server is ON. 
     Entity server is ON. 
     Relation server is ON. 
     Export server is ON.

### Document handling

#### Document state

    ./?command=document-state

* GET parameters:
  * doc_id -- document identifier
* returns a HTML document with document status and submission time. If everything is OK, server returns “[OK]” on the first line, state of the document on the second line and submission time on the third line. Lines are separated by newline character (‘\n’). In case of an error, server returns “[ERROR]” on the first line and error message follows on the second line.
* sample request:

     ./?command=document-state&doc_id=test01

* sample output:

    [OK] 
    720 Document exported successfully. 
    2014-10-16 15:35:57 

#### Document submission

    ./?command=document-submit

* POST parameters:
  * doc_id -- document identifier
  * doc_content -- document content
* returns a HTML document with result of the submission. If everything is OK, server returns “[OK]” on the first line. Lines are separated by newline character (‘\n’). In case of an error, server returns “[ERROR]” on the first line and error message follows on the second line.
* sample request:

     ./?command=document-submit
     doc_id: test01
     doc_content: <p>Test sentence</p>

* sample output:
     [OK]
     Submitted correctly.

#### Document delete

     ./?command=document-delete

* GET parameters:
  * doc_id -- document identifier
* returns a HTML document with result of the operation. If everything is OK, server returns “[OK]” on the first line. Lines are separated by newline character (‘\n’). In case of an error, server returns “[ERROR]” on the first line and error message follows on the second line.
* sample request:

      http://odcs.xrg.cz/devel-rextractor/?command=document-delete&doc_id=test01

* sample output:

     [OK] 
     Deleted.
