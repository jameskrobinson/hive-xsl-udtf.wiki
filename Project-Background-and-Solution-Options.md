_Be aware that this project is merely a proof-of-concept, so at times will appear a bit rough-around-the-edges!_

# Background and Problem Statement

My experience of Data Lakes, Data Warehouses and Data 'Meshes' in the financial sector has consistently shown that despite JSON being the de-facto standard in front-end systems, XML is alive and well for inter-system messaging, and continues to be used as a basis for all kinds of reporting. As a result, Data Lakes typically store massive amounts of XML-based data, often sourced from multiple operational systems, and almost always with disparate, systems-specific schemas. ETL processes are created in the Lakes in order to validate, shred, conform, quality-check and propagate the data, to all manner of consumers - data analysts, data scientists, BI tools, regulatory reporting end-points. But, whatever the end state of the data, it's safe to assume there will be source-flavoured XML in a filesystem, available to Apache Hive (or similar) and a plethora of further refinements of the same data is it passes through various ETL steps.

Hadoop, Hive, and the associated Big Data eco-system has multiple approaches for working with XML - Hive XML Serde, Hive xpath UDF's, Sparks native XML processing ability, Apache NiFi transformers, etc. However, all of these approaches either:

* assume a relatively simple, flat XML structure, or; 
* require the XML to be processed into a simpler structure, resulting in multiple copies of the same data and thus, multiple versions of the truth!

So, we have:

* Multiple feeds of XML data into the Lake;
* Multiple disparate XML formats;
* Multiple ETL pipelines processing the data, copying and manipulating it along the way;
* Multiple end-points where the ETL results can be consumed from - over time, these end-points become more and more specific, and therefore less capable of supporting a new business requirement;

All of this can lead to a brittle environment, due to multiple copies of the same data, flavoured to suit a particular end-point, existing. Integral data governance tasks such as:
 
* DQ checks;
* data lineage;
* source-to-Lake population reconciling;
* field level reconciliations; etc 

...all become more cumbersome and error-prone. 

At the same time, Data Engineering tasks such building new pipelines, modifying existing ones or just knowing which version for the data to actually work with becomes more difficult. For example, adding new fields into one pipelines might require re-ingesting source data, which can then inadvertently impact other pipelines. 

All of these issues can be avoided with good governance and effective design. But, even with good governance and design, there is still going to be a perception, from end users, that getting the data they want can be a cumbersome process which is especially frustrating as they know the data is there, it's just not been exposed in a way that suits them.

The problem I would like to solve is this:

**How can complex XML be made available to users with a minimum amount of end-user _specifity_, a minimum amount of data duplication and a minimum time-to-market?**

To elaborate on this:

1. Complex XML: XML with multiple layers of nested, repeating groups. Examples of this are OTC Derivative formats such as FPML, SWML, MxML, Summit XML, FixML and ISO20022;
2. Avoiding end user _specificty_ - by this, I mean that I want to avoid any solution which is so specific to a business requirement that it can't be reused. So, favouring generic solutions over specific ones where possible;
3. Avoiding data duplication - where possible, have ETL processes referring to the original XML with a minimum number of interim steps that duplicate the data. This will improve both Data Quality and ease recording of Data Lineage;
4. Minimum time-to-market - the ideal is to be able to meet user requirements with zero code changes and zero rework of existing data;

# Ideal Solution

Ignoring how data ended up in the Lake, and assuming the original XML data is available to query via Hive, the ideal solution would:

1. Allow complex data to be transformed into tabular format at any level in the XML hierarchy. If the complex data contained repeating groups, those groups could (if required) be split into multiple rows;
2. Allow users to query the data at a particular level in the hierarchy on demand - so the complex -> tabular process above would be run when required, at the level required, not as part of data ingestion. This ensure all users are singing from the same hymn sheet, which has multiple data governance benefits;
3. Allow users to project their own schema (much like a view) onto the source data;
4. Allow users (in this case, power users, data analysts, etc) to interactively query the data and to get near-real-time results. So, the requirement is for more than just an ETL pipeline;
5. Do all of the above with the minimal amount of maintenance / development overhead and maximum ease of integrating new data sources, schemas, etc;
6. For the sake of simplicity, we'll leave DQ, lineage, reconciliation, etc out of the requirements for now, apart from stressing that the simpler the solution the easier (and more robust) the governance;
7. A nice-to-have is for the columns within the returned rows to be typed. However, it's assumed that for an initial proof-of-concept, returning most columns as strings is acceptable;

Consider the diagram below - each user is querying the same source dataset, but each one gets back a different view of that data, at a different level of granularity. Users _could_ refer to processes or actual business users.

![Ideal solution](https://user-images.githubusercontent.com/81356114/118517857-7f2e0380-b72f-11eb-855e-11a6fc969e7b.png)

# Solution Options

There are a number of ways to address the problem statement outlined above - the list below elaborates on these ways, and assess their suitability / feasibility compared to the "ideal solution". In order to illustrate some of these approaches, I will use the below mocked-up data structure, loosely based on a Summit swap trade:

![Simplified swap trade schema](https://user-images.githubusercontent.com/81356114/118488779-fd7cac80-b713-11eb-8a8e-43ad65e59703.png)

### 1. Shred on ingestion

Possibly the simplest approach - use XSLT or xPath to split incoming data into a relational structure as part of the the ingestion process. 
1. A process splits the data for each entity (swap, back office, legs, etc) into a rowset. So, each swap will have 1 "back" row, 2 "leg" rows and n event rows, etc;
2. Each rowset is written to a table in Hive;
3. Configs required - table DDL, data load configs, XML to field mappings (XSLT or xPath). These all need to be kept in lock-step.

Whilst very feasible in terms of development, this approach can lead to a number of the issues alluded to previously - rigidity, the need to re-process source data regularly, multiple versions of the truth, long time-to-market for changes. It also assumes that the XML can easily be mapped to an entity-like structure. Note, if this approach is followed, it's extremely important to 
* make the source XML available in Hive, 
* ensure that source and shredded data can be linked (via a key relationship) and 
* ensure that the shredding process can be initiated from a Hive resultset;
This will allow for ease of re-processing... and, with this approach, regular reprocessing _will_ be required as the schema evolves or the business requirements grow.

### 2. Hive XML Serde

Storing your source XML and exposing it via Hive, using the XML Serde storage handler, is a natural fit for _simple_ XML. However, as the XML increases in complexity, this approach less appealing. This is because a Serde, by design, can only return one row of data per input row. Where we have repeating groups (legs, events, etc) these would be represented as arrays, which have to be further processed using a Hive lateral view explode. As the level of nesting and repeating scales up, getting at the lowest level records will require multiple array processing calls. It's also worth pointing out that any changes in your XML schema, or a need to expose additional fields will require DDL changes and thus increased time-to-market.

A benefit of this approach however, is the ability to have multiple tables exposing different views of the same data, reducing redundancy and enforcing a single-version-of-the-truth approach.

### 3. Hive xPath functions and views

Hives built-in xPath UDF's (eg xpath_string) can pull back just about any field from a blob of XML. It's possible to write a "select" statement, containing the all of the xPaths for the data you want to expose, and then wrap this statement up inside a view. Users querying this view would effectively be querying the source XML. There are a few drawbacks to this approach though:
* xPath is not ideal for optional or repeating data sets - flattening such elements would require a loop and multiple passes over the same data;
* Performance - combining many xPath calls with large XML strings is (in my experience) an order-of-magnitude slower than an XSLT-based approach;
* Most of the drawbacks of the Serde approach above also apply to the xPath-based approach, as does the single-version-of-the-truth benefit of the Serde approach. The xPath approach is more end-user friendly however, assuming that it's possible for users to stand-up their own queries and views more easily than creating new tables.

### 4. Spark and NiFi

Spark and Nifi present a number of different ways of shredding, flattening and persisting complex XML. Nifi has XSLT transformers which can be plugged into a source and a Hive sink. It includes excellent Data Lineage features, and allows for multiple pipelines to be chained together. Whilst extremely powerful, it is very much geared towards ETL rather than online data analysis. 

Spark, as a distributed data processing engine, and one that's very much symbiotic with Hive is very much a contender. The excellent Spark XML utilities library (https://github.com/elsevierlabs-os/spark-xml-utils) lets a user harness the massive computing power of Spark to perform XML transformations at scale. It can be used to split complex XML any way you want, and the Spark shell means it can be used interactively, with data sourced from Hive. My only reservation is that working with Spark (even via Spark SQL) is a bit of a paradign shift for anyone unfamiliar with it. Data analysts are more likely to be comfortable with SQL than Scala. However, there's enough symbiosis for me to want to explore a Spark solution further... more on this later.


### 5. Python and Hive transformations

Hive's "transform" function allows for external data processing to take place, by allowing Unix commands / scripts to be executed and the results piped back to Hive. It would be possible to create XML -> tabular logic in Python, or any other language for that matter, and then call this from Hive. This would be a good way to leverage existing transformations and get something running very quickly. However, the loose coupling (Hive -> shell -> ??? -> Hive) is a bit clunky and thus likely to be error prone, and, compared to the favoured solution below, difficult to unit test or system test end-to-end.

### 6. Hive UDTF and XSLT

This is my favoured approach. Hive allows for the creation of User Defined Table Functions, which are passed query inputs (i.e. parameters and rows of data) and can return a matrix of typed results, almost indistinguishable from a table. XSLT allows for arbitrary transformation of XML data into just about anything. The combination of these somewhat under-utilised technologies _opens up a world of possibility for interesting data manipulation_, which the remaining sections of this document will explore.

A brief intro to UDTF's is available here:
https://cwiki.apache.org/confluence/display/Hive/DeveloperGuide+UDTF

However, far more useful than this (and, serving as the basis of my UDTF) is the excellent CyberAgent JQ UDTF:
https://github.com/CyberAgent/hive-jq-udtf

XSLT is far more esoteric these days than it was 10 to 15 years ago. It's an extremely mature, powerful and flexible way of transforming XML, unmatched in the JSON world. Saxon is the de-facto XSLT library:
https://www.saxonica.com/welcome/welcome.xml

Next section: [Example 1](https://github.com/jameskrobinson/hive-xsl-udtf/wiki/Example-1.-Basic-UDTF-function)




