# Introduction

This page steps through a number of example uses of the XSL UTDF. All of the XSL templates used, and the sample input data, is available in the repository.

### 1. Basic XSL template, demonstrating repeating groups

Assume we're query Summit XML, with the structure below. As this is a swap, there are 2 Asset entities, and each of these has N event child entities:

> ``<SWAP>``
> 	``<Env TYPE="EntList" SINGLE="Y">``
> 	``<Back TYPE="EntList" SINGLE="Y">``
> 	``<TrSsiPairs TYPE="EntList" SINGLE="N"/>``
> 	``<Assets TYPE="EntList" SINGLE="N">``
> 		``<ASSET>``
> 			``<dmAssetId>00045678</dmAssetId>``
> 			``<dmOwnerTable>SWAP</dmOwnerTable>``
> 			``<TradeId>123456LQ</TradeId>``
>                         ``...``
> 			``<Events TYPE="EntList" SINGLE="N">``
> 				``<EVENT>``
> 					``<Date>20010301</Date>``
> 					``<ADate>20010301</ADate>``
> 					``<LinkEv TYPE="Numeric"/>``
> 					``<Type>NTL</Type>``
> 					``<Ccy>GBP</Ccy>``
> 					``<Amount TYPE="Numeric">-3457500.0</Amount>``
> 					``<RiskId/>``
> 					``<EvStyle TYPE="Numeric"/>``
> 					``<BDate>     SUN</BDate>``
> 					``<CDate>     SUN</CDate>``
> 					``<EventCal/>``
> 					``<EventBDRule/>``
> 				``</EVENT>``
> 				``<EVENT>``
> 					``<Date>20010301</Date>``
> 					``<ADate/>``
> 					``<LinkEv TYPE="Numeric"/>``
> 					``<Type>OFF</Type>``
> 					``<Ccy>GBP</Ccy>``
> 					``<Amount TYPE="Numeric">0.0</Amount>``
> 					``<RiskId/>``
> 					``<EvStyle TYPE="Numeric"/>``
> 					``<BDate>     SUN</BDate>``
> 					``<CDate>     SUN</CDate>``
> 					``<EventCal/>``
> 					``<EventBDRule/>``
> 				``</EVENT>``
> 				``...``
> 			``</Events>``
> 		``</ASSET>``
> 		``<ASSET>``
> 			``<dmAssetId>00045679</dmAssetId>``
> 			``<dmOwnerTable>SWAP</dmOwnerTable>``
> 			``<TradeId>123456LQ</TradeId>``
>                         ``...``
> 			``<Events TYPE="EntList" SINGLE="N">``
> 				``<EVENT>``
> 					``<Date>19991221</Date>``
> 					``<ADate>19991221</ADate>``
> 					``<LinkEv TYPE="Numeric"/>``
> 					``<Type>FEE</Type>``
> 					``<Ccy>GBP</Ccy>``
> 					``<Amount TYPE="Numeric">-358000.0</Amount>``
> 					``<RiskId/>``
> 					``<EvStyle TYPE="Numeric"/>``
> 					``<BDate>20010301</BDate>``
> 					``<CDate>20080301</CDate>``
> 					``<EventCal/>``
> 					``<EventBDRule/>``
> 				``</EVENT>``
> 			``</Events>``
> 		``</ASSET>``
> 	``</Assets>``
> 	``<SDTradeLink TYPE="EntList" SINGLE="Y"/>``
> 	``<Break TYPE="EntList" SINGLE="Y">``
> 	``<TradeCorpActList TYPE="EntList" SINGLE="N"/>``
> ``</SWAP>``






