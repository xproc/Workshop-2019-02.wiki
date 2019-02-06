# Attendees
* Achim Berndzen
* Gerrit Imsieke
* Erik Siegel
* Norm Walsh
* Ari Nordström
* David Maus
* Geert Bormans
* Martin Kraetke
* Jirka Kosek

# Name of the fish
* Xavier
* Xerxes
* Pipey McPipeface 
* Putki (no)
* Kanava
* Rura (Polish for pipeline)
* Potrubí (pipeline in Czech)
* Potryba 

And the winner is: **kanava**


# Agenda
* Open issues in the spec
* Editorial issues in the spec
* Steps

#Issues

* #38 is just editorial. but...
  * There must be an appendix detailing the incompatibilities with 1.0
  * Should we remove the backwards and forwards compatibility mode? 
    * Can we make it implementation specific? On import?
    * Consensus: An XProc 3.0 processor should reject (imports of) XProc versions ne 3.0
    * Backward and forward compatibility will be removed
* #468 is about step type naming. Section 16.5 in the 3.0 spec. First para needs reworking. Issue remains open for now.
* #511 what about the lifetime of the document properties? Assigning a document to a variable preserves the properties (since documents are immutable). 
  * Document properties of an atomic value (and maps and arrays) are (). Or not? Some atomic types can be typed as json... but not all. Do we need our own bogus content-type for this: application/vnd.xproc+dateTime *or* text/string;datatype=xs:dateTime ?
    * Lets go for application/octet-stream now and ask for comments in the last call. This avoids the issues of casting between content types. 
    * If something returns an integer is it JSON content-type (JSON only knows doubles) integer, converted to double or not. Or is it an application/octet-stream? If its castable as xs:double, call it JSON.
    * Or: Atomic type is labelled application/vnd.xproc+atomic. Or application/vnd.xproc+integer. But now its a binary according to the current definitions.
    * Decision: Atomic types have content type application/vnd.xproc+atomic. Must be in the core spec somewhere.
  * Document properties of a document created through XPath (like doc(...)) gets a base-uri and content-type
  * If there is any way to determine the base uri, the processor should return it 
  * All documents, no matter the source, have document properties 
* #529 See above.
  * Do we need something like p:serialize (as an XProc wrapper around fn:serialize())?

# Editorial notes in the spec

* JSON documents being not an XDM document? Ok.
* Notes on p:urify(): Testing for this is platform dependent. This must be possible in the test suite. Note about testing can be removed. 

# Step library

* Step (groups) are optional because they might not be applicable in all environments
* What about p:xquery? No more reasons to have it as optional. Move to required steps.
* We probably need some JSON steps in the mandatory standard step library
* Re-organize the step document by adding grouping?
* Groups:
  * text
  * validation
  * file
  * os (includes p:exec)
  * run (pipeline in pipeline)
  * xsl-formatter + css-formatter (paged media output)
  * zip (or compress/uncompress)
  * rdf (semantic web steps)
  * json-ld (linked data)
  * binary? Image metadata? Conversions? 

## Standard step library

* Content types for ports of for instance p:xslt, p:xquery need to be reconsidered. 
  * Source port content types */*
  * And some more
* Make more steps operate on sequences? No, it makes sense to keep it as it is.
* Steps to be discussed:
  * p:http-request
  * p:identity 
  * p:in-scope-names (still needed?)
  * p:parameters (still needed?)
  * p:template ==> out, no longer needed.
* p:identity
  * Should preserve node identity whenever it can
* p:in-scope-names
  * If we keep it it should output a map
  * Use case? Not much coming up
  * Remove it 
* p:parameters is replaced by p:cast-content-type
* p:cast-content-type should be able to process param-sets (in and out)
* p:http-request
  * Input can be JSON. Need to specify this.
  * Make the http-request parameters options on the step. Or in the input document (must be the same if specified both)
  * A body that is not a c:request element (or its json equivalent) is a single body
  * For the really complicated cases, you have to construct the c:request or its JSON equivalent
  * Output content-type is (JSON, XML) is input content-type
  * Detailed response can ask for XML or JSON output
  * There is work done by Adam Retter for this (EXPath). Have a look at that. http://expath.github.io/expath-cg/specs/http-client-2/#response-entity-body
  * If you need to guess about the content-type, this must be the same as in other steps
  * Entities must be expanded
* p:sort: Sort a sequence of XML documents

## JSON related steps

* See https://github.com/xproc/Workshop-2019-02/wiki/JSON-steps
* There is a JSON pointer spec https://tools.ietf.org/html/rfc6901 Should we use this? Or JSON path? Heated discussions. 
* validate-with-json-schema ==> Move to validation section
* Park the discussion about the pointer syntax
* join-json too standard step library

## Text related steps
* join text for concatenating texts
  * Options for separator, first, last
* CSV related steps? Discuss later.
* Markdown related steps. To (X)HTML
* Sorting
* Counting lines
* Head, tail (remove from the file category)
* Sort
* Encoding issues
* add text to front/end (p:text-insert)
* deleting text
* replacing text
* RTF? Too rare?
 
