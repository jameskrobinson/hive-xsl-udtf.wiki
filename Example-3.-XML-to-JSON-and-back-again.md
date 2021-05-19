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

It's also possible to convert JSON to XML. It is necessary enclose the JSON is opening and closing XML tags however. For example:


