This page outlines the rationale behind this project, its aims and the various options considered in its development.

Be aware that this project is merely a proof-of-concept, so at time will appear a bit rough-around-the-edeges!

# Rationale

My experience of Data Lakes, Data Warehouses and Data 'Meshes' in the financial sector has consistently shown that despite JSON being the de-facto standard in front-end sytems, XML is alive and well for inter-system messaging, and used as a basis for all kinds of reporting. As a result, Data Lakes typically store massive amounts of XML-based data, often sourced from multiple operational systems, and almost always with disparate, systems-specific schemas. ETL processes are created in the Lakes in order to validate, shred, conform, quality-check and propagate the data, to all manner of consumers - data analysts, data scientists, BI tools, regulatory reporting tools. But, whatever the end state of the data, it's safe to assume there will be source-flavoured XML in a filesystem, available to Apache Hive (or similar) and a plethora of further refinements of the same data is it passes through various ETL steps.

So:

* Multiple feeds of XML data into the Lake;
* Multiple disparate XML formats;
* Multiple ETL pipelines processing the data, copying and manipulating it along the way;
* Multiple end-points where the ETL results can be consumed from - over time, these end-points become more and more specific, and therefore less capable of supporting a new business requirement;

All of this can lead to an extremely brittle environment, due to multiple copies of the same data, flavoured to suit a particular end-point, existing. Integral data governance tasks such as 
* DQ checks;
* data lineage;
* source-to-Lake population reconciling;
* field level reconciliations; etc 
all become more cumbersome. 

At the same time, Data Engineering tasks such building new pipelines, modifying existing ones or just knowing which version for the data to actually work with becomes more difficult. For example, adding new fields into one pipelines might require re-ingesting source data, which can then inadvertently impact other pipelines. 














