# Name of the fish
?
# Agenda
* Open issues in the spec
* Editorial issues in the spec
* Steps

Issues
* #38 is just editorial. but...
  * There must be an appendix detailing the incompatibilities with 1.0
  * Should we remove the backwards and forwards compatibility mode? 
    * Can we make it implementation specific? On import?
    * Consensus: An XProc 3.0 processor should reject (imports of) XProc versions ne 3.0
    * Backward and forward compatibility will be removed
* #468 is about step type naming. Section 16.5 in the 3.0 spec. First para needs reworking. Issue remains open for now.
* #511 what about the lifetime of the document properties? Assigning a document to a variable preserves the properties (since documents are immutable). 
  * Document properties of an atomic value (and maps and arrays) are ()
  * Document properties of a document created through XPath (like doc(...)) gets a base-uri and content-type
  * If there is any way to determine the base uri, the processor should return it 
