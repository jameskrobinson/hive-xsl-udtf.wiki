### 1. Name-value pairs

Converting XML to name-value pairs (NVP's) is something I regularly do, in order to simplify tasks such as data reconciliation (difficult with complex XML, easy with NVP's) and determining frequency of field usage.

In the past, this has been a cumbersome, ad-hoc process along the lines of:

* Query Hive to get the source XML I am interested in (for example, trade data for today and yesterday);
* Dump the data out to a file share;
* Parse each XML record using an XSL template (using the Saxon command line, or a batch tool) to get a NVP representation;
* Load that data BACK into Hive;
* Perform further analysis (such as determining what fields have changes in the two populations, or counts of "name" fields or "value" fields;

Being able to slot a generic XML to NVP template into Hive collapses this whole process down to a single step, as I will illustrate below...

![XML to NVP template](https://user-images.githubusercontent.com/81356114/118800149-7e17e600-b897-11eb-9c90-01a036bf12a4.PNG)

The snippet of the template above show that it will output two columns - nameField and valueField. Here it is in action, using the same Summit XML from the first example:

`select xsltable(xml_text,'/home/james_k_robinson/xsl/xml_to_nvp.xsl') from summit.trade_xml t where t.trade_id = '123456LQ';`

![NVP query](https://user-images.githubusercontent.com/81356114/118800582-fa122e00-b897-11eb-8777-ecb66d9b6a36.PNG)


