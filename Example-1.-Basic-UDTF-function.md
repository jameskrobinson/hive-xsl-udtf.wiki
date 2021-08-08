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

Before using the function in anger, ensure it's been added to Hive, and look at its parameters:

![Function describe](https://user-images.githubusercontent.com/81356114/118690723-3b56ff00-b800-11eb-92de-109c2a7d9103.PNG)

* The first parameter, XML, will either be a column that contains SQL, retrieved from a table, or supplied as a string
* The second parameter is the path to the XSL file you want to use to tabulate the XML.
* The third parameter is optional and allow us to supply arguments to Saxon to use when transforming the XML. More on this later;

Below is an example of the UDTF in action, using the above Trade XML and the above Trade XML -> Event XSL:

`select xsltable(xml_text,'/home/james_k_robinson/xsl/EVENT_to_csv.xsl') from summit.trade_xml t where t.trade_id = '123456LQ' limit 10`

![Basic event query](https://user-images.githubusercontent.com/81356114/118690191-b66be580-b7ff-11eb-80da-974bc214cf09.PNG)

Notice that two extra columns have been added - "udtfRowStatus" and "udtfRowNarrative". These are used to record any issues the UDFT has when populating the columns for a given row. If the value of udtfRowStatus is zero, no problems were encountered.

The first thing you'll want to try is filtering the results. And, you'll be immediately disappointed:

![where clause error](https://user-images.githubusercontent.com/81356114/118691639-2dee4480-b801-11eb-83ab-2de97332d910.PNG)

This is because Hive cannot possibly know about the column called asset_pors, as this column is being dynamically created by the UDTF. Thankfully, the LATERAL VIEW instruction is designed to cater for this, and modifying the query slightly allows us to filter on any field returned by the UDTF:

`select x.* from summit.trade_xml t LATERAL VIEW xsltable(xml_text,'/home/james_k_robinson/xsl/EVENT_to_csv.xsl') x where t.trade_id = '123456LQ' and x.asset_pors = 'S';`

![lateral view](https://user-images.githubusercontent.com/81356114/118692204-b4a32180-b801-11eb-9c36-9333882b485a.PNG)

You can also use aggregate functions (like count), combine the columns with those of the underlying table and select subsets of columns, as shown in the examples below.

Count:
`select t.trade_id, count(*) from summit.trade_xml t LATERAL VIEW xsltable(xml_text,'/home/james_k_robinson/xsl/EVENT_to_csv.xsl') x where t.trade_id = '123456LQ' group by x.Tradeid, t.trade_id;`

Combining with underlying table:
`select t.trade_id, x.* from summit.trade_xml t LATERAL VIEW xsltable(xml_text,'/home/james_k_robinson/xsl/EVENT_to_csv.xsl') x where t.trade_id = '123456LQ' and x.asset_pors = 'S';`

Filtering columns:
`select t.trade_id, x.asset_pors, x.adate, x.type, x.ccy, x.amount from summit.trade_xml t LATERAL VIEW xsltable(xml_text,'/home/james_k_robinson/xsl/EVENT_to_csv.xsl') x where t.trade_id = '123456LQ' and x.asset_pors = 'S';`

For the most part, the LATERAL VIEW allows the UDFT output to be used in exacty the same ways as a table.

![misc basic examples](https://user-images.githubusercontent.com/81356114/118692930-79552280-b802-11eb-988d-fbc010e5649a.PNG)

This concludes the overview of the basic UDFT functionality. The next example shows how the UDTF can be used for more interesting data analysis tasks.

Next section: [Example 2](https://github.com/jameskrobinson/hive-xsl-udtf/wiki/Example-2.-Useful-side-effects:-Name-value-pairs)









