The Hive XSL UDTF is a proof-of-concept project, to explore the capabilities of Hive UDTF's and to see whether a UDTF, in combination with an XSL parser, can solve a number of common issues found when processing complex XML in Hive.

In its current form, it allows a Hive user to do the following:

* Transform complex XML into tabular data using a user-supplied transformation schema;
* Transform complex XML into name-value-pairs;
* Transform XML to JSON, JSON to XML and JSON to CSV, assuming the source XML /JSON is stored in Hive;
* Transform XML into csv without having to supply a csv schema;
* Transform any XML into tabular data, deriving a schema at query-time using an XSD. I refer to this as _dynamic-schema-on-read._

It has been tested with Finastra Summit XML, SWIFT ISO 20022 XML and ISDA's FPML. It will probably work with FPML derivatives (MxML, SWML, etc) with minimal modification. 

Though it works as expected, please keep in mind:

* It's a proof-of-concept and thus a bit rough around the edges!
* It's a work in progress - see the [backlog](https://github.com/jameskrobinson/hive-xsl-udtf/wiki/Next-steps,-issues-and-backlog) page for things I plan to do, and their priority;

To gain an understanding of the UDTF, and the motivations behind it, please read through the following pages:

[Project background](https://github.com/jameskrobinson/hive-xsl-udtf/wiki/Project-Background-and-Solution-Options)

[Example 1 - basic usage](https://github.com/jameskrobinson/hive-xsl-udtf/wiki/Example-1.-Basic-UDTF-function)

[Example 2 - name value pairs](https://github.com/jameskrobinson/hive-xsl-udtf/wiki/Example-2.-Useful-side-effects:-Name-value-pairs)

[Example 3 - working with JSON](https://github.com/jameskrobinson/hive-xsl-udtf/wiki/Example-3.-XML-to-JSON-and-back-again)

[Example 4 - going schema-less with CSV](https://github.com/jameskrobinson/hive-xsl-udtf/wiki/Example-4.-Abandon-schemas-with-csv)

[Example 5 - the holy grail... dynamic schema on read](https://github.com/jameskrobinson/hive-xsl-udtf/wiki/Example-5.-Dynamic-schema-on-read)

[Readme.md](https://github.com/jameskrobinson/hive-xsl-udtf#readme)

