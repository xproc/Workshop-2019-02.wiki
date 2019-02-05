Just some random thoughts on which steps might be needed for JSON documents.

### Joining JSON documents together

````
<p:join-JSON>
  <p:input port="source" sequence="true" content-types="application/json" />
  <p:output port="result" content-types="application/json" />
  <p:option name="flatten-arrays" as="xs:boolean" select="false()" />
</p:p:join-JSON>
````
The same as wrap-sequence for XML and text documents. The result port contains a JSON document with an array containing all the documents on the source port as entries.

### Selecting from a JSON document

````
<p:select-from-JSON>
  <p:input port="source" content-types="application/json" />
  <p:option name="selector" as="xs:anyAtomicType" required="true" />
  <p:output port="result" sequence="true" content-types="application/json" />
</p:select-from-JSON>
````
Returns a portion of the JSON document on the source port as a new JSON document on the result port. If source is a map, $selector is taken as the key, if it is an array, $selector must be an integer with the index. In any other case it is an error.

### Replacing entries in JSON documents

 