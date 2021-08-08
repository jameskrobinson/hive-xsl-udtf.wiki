The examples looked at so far have assumed that:
* the schema of the data you want to retrieve is known (in the case of example 1) and you have an XSL template that retrieves fields according to that schema or;
* the data is to be pulled back as one field per row, and the fields contain a self-describing schema (XML or JSON) or;
* a very basic schema is applied to the data (in the case of name-value pairs).

When undertaking data discovery, analysis, mining, etc, there are cases when you'll know what data you want to retrieve from within an XML blob, but won't necessarily know the schema of that data. Instead, you'll let the schema be created from the data itself. And, you want to be able to easily export and use the data with other tools.

For this reason, the UDTF allows you to retrieve all fields at a particular node level as a CSV. The columns of the CSV output are determined at execution time based on the field population of the node(s). The examples below demonstrate this. Note that the UDTF is not really doing much work here - all of the actual processing is being done by the `generic_xml_to_csv.xsl` template file which Saxon is using to parse the XML.

### 1. Generic XML to CSV examples:

The first example on page 1 was retieving Summit EVENT data from a blob of Summit trade XML. This relied on us supplying paths to all of the fields we wanted to retrieve. Here is the same data being retrieved without any stipulation of columns:

`select xsltable(xml_text,'/home/james_k_robinson/xsl/generic_xml_to_csv.xsl', 'COL_SEP=,','NODE_LEVEL=EVENT','DEEP_COPY=NO') from summit.trade_xml t where t.trade_id = '123456LQ' limit 10;`

![generic_event_to_csv](https://user-images.githubusercontent.com/81356114/119005599-7e8faa00-b987-11eb-9b29-5229a62a3450.PNG)

Take note:
* COL_SEP lets the user supply a field separator. ROW_SEP can also be supplied, but the default of NEWLINE generally works fine;
* NODE_LEVEL tells the XSL file what level to iterate over;
* DEEP_COPY is used when a node contains an element which is a repeating group - we'll see some of these later. If it's set to YES, the repeating group will be retrieved as a blob of XML;
* All of the results are in a single column called col1. This can be further processed in Hive by using the "split" command;
* The first column of the results will be either H (Header) or D (Data). The second column is the requested node level. These fields are handy when retrieving data at multiple node levels, as we'll see later;
* Unlike the EVENT query in Example 1, we can't pull back TradeId or AssetId using this template (as these are at a higher level in the node hierarchy). Some XSL development could be done to allow for key propagation, but that's a nice-to-have at this point;

Executing the query again, and just changing the NODE_LEVEL, retrieves a completely different result set:

`select xsltable(xml_text,'/home/james_k_robinson/xsl/generic_xml_to_csv.xsl', 'COL_SEP=,','NODE_LEVEL=FORMULA','DEEP_COPY=NO') from summit.trade_xml t where t.trade_id = '123456LQ' limit 10;`

![generic_formula_to_csv](https://user-images.githubusercontent.com/81356114/119006993-c531d400-b988-11eb-9a97-5a568d600009.PNG)

### 2. Generic XML to CSV with a deep copy:

The examples above specifiy DEEP_COPY=NO. The default behaviour is to perform a deep copy. The below example shows this with some FPML data. As in the examples above, no additional code or config is required to pull back FPML data as a csv:

`select xsltable(xml_text,'/home/james_k_robinson/xsl/generic_xml_to_csv.xsl', 'COL_SEP=,', 'NODE_LEVEL=paymentCalculationPeriod') from fpml.trade_xml t where t.trade_id = 'TW9235';`

![fpml_to_csv_paymentcalc](https://user-images.githubusercontent.com/81356114/119008058-b992dd00-b989-11eb-9e72-4962333bc52a.PNG)

The retrieved rows above (containing just two actual columns of data each) correspond to the fields in the source XML below:

![fpml payment calc orig](https://user-images.githubusercontent.com/81356114/119008651-463d9b00-b98a-11eb-9a4f-ad708f012d3b.PNG)

### 3. Useful Unions

The more useful application of the generic csv approach is being able to retrieve multiple different nodes in a single query. For example:

`select xsltable(xml_text,'/home/james_k_robinson/xsl/generic_xml_to_csv.xsl', 'COL_SEP=,','NODE_LEVEL=ENV','DEEP_COPY=NO') from summit.trade_xml t where t.trade_id = '123456LQ'`
`union`
`select xsltable(xml_text,'/home/james_k_robinson/xsl/generic_xml_to_csv.xsl', 'COL_SEP=,','NODE_LEVEL=BACK','DEEP_COPY=NO') from summit.trade_xml t where t.trade_id = '123456LQ'`
`union`
`select xsltable(xml_text,'/home/james_k_robinson/xsl/generic_xml_to_csv.xsl', 'COL_SEP=,','NODE_LEVEL=ASSET','DEEP_COPY=NO') from summit.trade_xml t where t.trade_id = '123456LQ'`
`union`
`select xsltable(xml_text,'/home/james_k_robinson/xsl/generic_xml_to_csv.xsl', 'COL_SEP=,','NODE_LEVEL=EVENT','DEEP_COPY=NO') from summit.trade_xml t where t.trade_id = '123456LQ'`
`union`
`select xsltable(xml_text,'/home/james_k_robinson/xsl/generic_xml_to_csv.xsl', 'COL_SEP=,','NODE_LEVEL=FORMULA','DEEP_COPY=NO') from summit.trade_xml t where t.trade_id = '123456LQ'`
`union`
`select xsltable(xml_text,'/home/james_k_robinson/xsl/generic_xml_to_csv.xsl', 'COL_SEP=,','NODE_LEVEL=BREAK','DEEP_COPY=NO') from summit.trade_xml t where t.trade_id = '123456LQ';`

![useful union](https://user-images.githubusercontent.com/81356114/119013554-04632380-b98f-11eb-98b8-54eeb444b6a5.PNG)

### 4. Problems with this approach

Whilst this approach gives a fair amount of flexibility, it has a few drawbacks:

* The column headers are determined by the field population of the first node processed. This means that if subsequent nodes have more or less fields (which is a possibility, but it depends on your XML), columns will be mis-aligned;
* All of the fields in the "col1" column are strings - there is no easy way to have typed output using this approach;
* If you want to work with the results further in Hive, you need to post-process the results using split, explode, lateral view, etc;
* It only works well when your data is not too nested. Summit XML is effectively a relational structure turned to XML, and so this approach works really well. FPML on the other hand, has multiple sub-nodes at every level, and is thus heavily nested and does not really lend itself to this approach.

So, is there a way to retrieve data, in a generic, scheme-on-demand way? Yes - this is the topic of example 5.

Next section: [Example 5](https://github.com/jameskrobinson/hive-xsl-udtf/wiki/Example-5.-Dynamic-schema-on-read)










