The examples below show how it's possible to work with JSON data using the UDTF. The templates used in the examples are available in the repository.

### 1. XML to JSON

An example with FPML:

`select xsltable(xml_text,'/home/james_k_robinson/xsl/xml_to_json.xsl') from fpml.trade_xml t;`

![xml to JSON 1](https://user-images.githubusercontent.com/81356114/118809625-c4267700-b8a2-11eb-9850-f9b6b151219f.PNG)

It's necessary to join all of the output up into a single row (or use a different row separator...):

`select t.trade_id, concat_ws('',collect_list(x.col1)) from fpml.trade_xml t LATERAL VIEW summit.xsltable(xml_text,'/home/james_k_robinson/xsl/xml_to_json.xsl') x where t.trade_id = 'TW9235' group by t.Trade_id;`

![XML to JSON 2](https://user-images.githubusercontent.com/81356114/118809906-1ff10000-b8a3-11eb-8173-fed4d277d4f4.PNG)

The pretty-printed output looks as follows:

![XML to JSON pretty](https://user-images.githubusercontent.com/81356114/118810045-4e6edb00-b8a3-11eb-8d3e-e8c3e40f798b.PNG)

### 2. JSON to XML

It's also possible to convert JSON to XML. It is necessary enclose the JSON is opening and closing XML tags however. For example, if I have the JSON shown above, I need to put it inside an <xml> tag:

![json_as_xml](https://user-images.githubusercontent.com/81356114/118985149-1e443c80-b976-11eb-9d50-e10be66dad55.PNG)

Assuming we have this data in a table, converting from JSON to XML is done as follows:

`select xsltable (xml_text, '/home/james_k_robinson/xsl/json_to_xml.xsl', 'OUTPUT_METHOD=xml') from fpml.json_trade t;`

![json_to_xml](https://user-images.githubusercontent.com/81356114/118982989-dde3bf00-b973-11eb-8b59-e6be4ab43a4b.PNG)

Note this following:
* The actual structure of the XML depends on the contents of the json_to_xml template. In this example, we've just used a _very_ basic approach:
`	<xsl:template match="data">`
	    `<xsl:copy-of select="json-to-xml(.)"/>`
	`</xsl:template>`

* With a bit of work, it's possible to get the JSON back into much the same format as the source XML (FPML) shown earlier. But that's outside of the scope of this PoC;
* We pass a parameter, OUTPUT_METHOD=xml, to the UDTF. This is to tell Saxon that we expect the output to be XML, which is not normally the case (the default output method used by the UDTF is "text");

### 3. JSON to CSV

If we can convert JSON to XML, it stands to reason we can also convert it to csv. Again, here's a very basic example, as expanding this nice-to-have is beyond the scope of this PoC.

Source JSON (which needs to be unclosed in xml tags):

![json_to_csv_data](https://user-images.githubusercontent.com/81356114/118983952-e5579800-b974-11eb-9d8b-da864bce5d2f.PNG)

SQL: 
`select xsltable (xml_text, '/home/james_k_robinson/xsl/json_to_csv.xsl') from fpml.json_legs l;`

Results:

![json_to_csv_results](https://user-images.githubusercontent.com/81356114/118984186-22238f00-b975-11eb-8981-a832f60f4c6a.PNG)

### 4. Conclusion

It's possible to use XSL to transform JSON into XML, XML to JSON and JSON to just about anything else. The ability to do this within Hive, where your JSON or XML data resides, will hopefully save you a lot of time, and reduce the amount of copying / pasting / needlessly converting you do on a daily basis.

Next section: [Example 4](https://github.com/jameskrobinson/hive-xsl-udtf/wiki/Example-4.-Abandon-schemas-with-csv)








