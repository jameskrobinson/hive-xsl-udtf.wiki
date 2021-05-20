This final set of examples outline an approach allowing _**dynamic schema on read**_.

Hive is a "schema on read" data store - when you query data, Hive projects a given schema onto the data. However, this schema is typically known ahead of query execution, as it's part of the DDL of the table that Hive projects onto the data. (I say "typically" as Avro schema's can be separate from a tables DDL, but this is outside of the scope of this discussion). When working with complex XML, it is desirable to be able to project a schema onto the data at query time. We've seen the UDTF doing this with the generic xml to csv template, but as outlined at the end of example 4, this approach is not particularly robust.

The approach I've taken instead is to use an XML schema file (an XSD) to allow for the UDTF's resultset column population to be determined at query time.  

XSD is typically used to _validate_ XML. As such, it defines the structure that an XML string must conform to, and therefore it's possible to use it to determine the hierarchy of a given XML string. _This approach assumes that your XML does actually conform to an XSD_. If it does not (this is indicative of a wider problem!) it's possible for you to generate a token XSD from samples of your XML. 

You will recall we used this mocked up Summit ERD earlier, to illustrate the kinds of data we'll be querying:

![Simplified swap trade schema](https://user-images.githubusercontent.com/81356114/118488779-fd7cac80-b713-11eb-8a8e-43ad65e59703.png)

We have XML that has this hierarchy in place, and we've queried it in a number of ways. But, each time we did this, we either told the UDFT what the schema was (via the HiveHeader string) or we let the XSL figure out the schema from the data itself. The XSD approach differs from this, and works as follows:

* User submits a select query, including a call to the UTDF:

`select xsltable(xml_text,'/home/james_k_robinson/xsd/summit/swap-with-flows.xsd', 'NODE_LEVEL=EVENT', 'DEEP_COPY=YES') from summit.trade_xml;`

* UDTF process - step 1: - parse the supplied XSD file, to find the definition of the node supplied in the NODE_LEVEL parameter. In this case, the XSD data looks like below, for the requested EVENT node:

![event_xsd](https://user-images.githubusercontent.com/81356114/119018326-e0eea780-b993-11eb-9e25-12fd8814a7a6.PNG)

* UDTF process - step 2: - use the definition of EVENT in the XSD to construct a set of columns and data types, and the XSL required to retrieve them from XML. This process uses a template called xsd_to_xsl.xsl which resides in the same directory as the XSD file.
* UDTF process - step 3: - using the dynamically created XSL from step 2, transform the given XML data into tabular data, and then return this data to Hive;
* Note that each XSD will have its own xsd_to_xsl.xsl file - this file is the real workhorse of this process. For Summit data, which is very relational, this XSL file is quite simple. The XSL file for ISO20022 data is more complex (due to increased nesting) and the XSL file for FPML is the most complex. It should be possible (it's in my backlog) to have a single, source-agnostic XSL file, but between the three that exist presently most bases are covered.
* Also on the backlog - pulling column types from the XSD. Presently they're all strings, but it _should_ be straightforward to sort this out...
* Lets look at the output of this process for the EVENT example:

![XSD approach for event](https://user-images.githubusercontent.com/81356114/119020345-0aa8ce00-b996-11eb-9b1d-c6d766219870.PNG)

* Unlike the previous example using the generic csv approach, we now have real columns;
* The columns correspond with the definition of EVENT in the XSD;












