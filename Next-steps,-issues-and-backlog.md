### Must:
* Refactor the Saxon usage in the UDTF. It should be in its own class;
* Add support for date, datetime / timestamp and decimal / money data types;
* More unit tests, general unit test tidy up;
* Improved error handling and logging;
* For XSD -> XSL process, determine data types from the XSD;

### Should:
* Create a single XSD -> XSLT convertor, which works for any flavour of XSD;
* As part of this, allow the user to stipulate the level of entity decomposition we do. Presently, it's none (in the Summit version) and everything (in the FPML one);
* Test schema evolution and allow for defaulting. e.g. we get a new XSD, what next?
* Spark SQL testing. This might require some serialization changes;

### Could:
* A new UDF to live alongside the UDTF, which uses Saxon to validate XML against an XSD;
* A JOLT version of the UDTF: https://github.com/bazaarvoice/jolt ;
* Create a set of DDL / view creation scripts based on the XSD;
* Figure out how basic Data Lineage could be supported;

### Would:
* Performance testing and volume testing... need data and an environment!
* Test combination of the UDFT, xPath UDF's and XML Serde!
* Test with various Storage Handlers;
* Test with Impala / other Hive-like parts of Hadoop;
* Test with, and make use of, the Enterprise Edition of Saxon;
* See if I can get it to work with FixML;