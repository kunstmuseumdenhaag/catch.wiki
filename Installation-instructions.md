Catch is a search engine based on Apache Solr specialized in querying a the gemeentemuseum collection.

You can build your own implementation for this kind of search engines using the code base of catch. 

## Overview of the catch implementation

The architecture of catch consists of 3 more ore less indepent parts:

1. Import of collection data in a Drupal content type containing all the fields that need to be available in the detail view of an object.
2. Creation of a Solr search index which can be used by any system.
3. Lightweight service between Solr and the end user to create specialized queries.

The import of collection data has been done using the adlibapi module together with the feeds module. The fields retrieved from adlib are mapped to a Drupal node type, using a specialized mapper.
The creation of the Solr index has been done using the Search Api module, using the Apache Solr backend.
The service is build using the Slim framework. Using Drupal only for rewriting queries to Solr would mean a performance hit. Because none of the Drupal funcionality would be used, a lean PHP micro framework would be enough.

You can easily start using the catch codebase. The things that need to be changed are:

1. The node type for the collection items. The fields should reflect the collection.
2. Configuration of the adlib module.
3. Configuration of the feeds module: the mappings of adlib (or another system) to the nodes must be done.
4. Configuration of the search api module: enable indexing of fields and map fields to a specialized Solr schema.xml.
5. Configuration of the service: the service has its own configuration

## Configuration content type

For the configuration of the content type, use the gemeentemusuem_adlib feature as an example.
The most important step in defining the content type, is to define a set of fields which should be imported from the collection into Drupal. Don't try to import more than 40 different fields, because the searching eventually takes only place in 5 fields:

- who
- where
- what
- how
- when

Using the adlib parser module together with feeds, it is possible to map several collection fields to one Drupal field. Keep in mind that the fields you define in Drupal will eventually be used to deliver a detail view of the object.
There are 2 possibilities to obtain the search fields (where, who etc) in the index: either create the fields in the content type or use the copyfield directive in the schema.xml of Solr. In catch the copyfield directive has been used.






## Configuration of the service

The service, which is written in the PHP micro frameword Slim, does all the fancy rewriting and query boosting. The settings should be added in the environment folder.
The service itself can be found in the folder service/mus starting from the drupal root. There is not much that can be changed in the service without a very good understanding of Solr.

## Api key configuration.

The catch service can be used with an API key in order to be able to make some documents private based on a field value. In order to use this functionality, the private field component should be used. The jar file needed in Solr can be downloaded from the github project, which can be found at the following url: https://github.com/jurcello/SolrPrivateFieldComponent
The usage of this Solr component is as follows:

Copy the jar file in the lib dir of your solr core. 
Then add the following snippet to the solrconfig.xml:

	  <searchComponent name="privateField" class="nl.triquanta.solr.component.PrivateFieldComponent">
        <str name="allowedFields">allowedField1, allowedField2</str>
        <str name="privateField">fieldContainingPrivateInformation</str>
        <str name="publicValue">full</str>
      </searchComponent>

There are 3 parameters in this declaration:

	1. allowedFields: the fields that may be returned if the document is regarded private.
	2. privateField: the field in the index in which the information about the privacy of the document is stored.
	3. publicValue: the value of the privateField for which the document is regarded public.

After declaration of the component, add it to the components list of the request handler. For example:

	  <requestHandler name="myExampleHandler" class="solr.SearchHandler">
	    <!-- default values for query parameters -->
	    <lst name="defaults">
	    	.. all the defaults you like
	    </lst>
	    <arr name="components">
	      <str>query</str>
	      <str>facet</str>
	      <str>mlt</str>
	      <str>privateField</str>
	      <str>highlight</str>
	      <str>stats</str>
	      <str>debug</str>
	    </arr>
	  </requestHandler>


### Example

Assume we have the following documents:

	document1:
		title: my secret document
		id: 200
		secret: secret info which may not be returned
		access: private

	document2: 
		title: my public document
		id: 201
		secret: information which is not really secret
		access: full

And we have the following component definition:

	  <searchComponent name="privateField" class="nl.triquanta.solr.component.PrivateFieldComponent">
        <str name="allowedFields">title</str>
        <str name="privateField">secret</str>
        <str name="publicValue">full</str>
      </searchComponent>

Using this definition, if we do search request and let all fields be returned, we get the following result:

	results:
		document1:
			title: my secret document
		document2: 
			title: my public document
			id: 201
			secret: information which is not really secret
