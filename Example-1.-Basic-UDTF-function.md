This page outlines the most basic use of the XSL UTDF by means of an example. All of the XSL templates used in this and subsequent examples, and the sample input data, is available in the repository.

### Basic XSL template, demonstrating repeating groups

Assume we have XML in the format below in a table in Hive, and we can retrieve it with a select statement.

![Swap with events](https://user-images.githubusercontent.com/81356114/118636996-3b89d700-b7cd-11eb-96a1-184e7346332c.PNG)

In order to pull back the "Event" records in tabular format, we've created an XSL template that loops through all event nodes and outputs the required data, one row per node. The template below will do this, and it also pulls back some additional data from two levels up in the node hierarchy in order to be able to identify where the events came from:

![Swap events XSL](https://user-images.githubusercontent.com/81356114/118637529-d2569380-b7cd-11eb-9453-b401f92525a8.PNG)

Take note of the following:

* The header row defines the output column names and data type which will be returned to Hive;
* The column and row separator values default to TAB and NEWLINE. These can be overridden if required (more on this later);
* The level at which the template is going to operate is EVENT - this tells the template what node set to find and iterate over. It will find all occurrences of EVENT in the source XML;

Below is an example of the UDTF in action, using the above Trade XML and the above Trade XML -> Event XSL:

`select xsltable(xml_text,'/home/james_k_robinson/xsl/EVENT_to_csv.xsl') from summit.trade_xml t where t.trade_id = '123456LQ' limit 10`

