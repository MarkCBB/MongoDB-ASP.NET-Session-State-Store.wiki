This Session State provider allows two types of serialization: RAW or BSON. Each of these have different behaviors detailed in the following table. Also you can see how looks like a session object serialized in every format at the end of this document.

The parameter SerializationType defines in which format will work this controller. [Read the documentation about this parameter.](https://github.com/MarkCBB/MongoDB-ASP.NET-Session-State-Store/wiki/Web.config-parameters#serializationtype-added-in-v320)

##Comparison table

Description | RAW | BSON
--- | --- | ---
Serialize attribute | Needed | Not needed
Indexable in database for querying the data with session values | No | Yes
Works well with nullable values | Yes | No, some troubles has been found with these types
Sharing data across aplications | Possible but the application must know the serialization format to deserialize | Possible using any MongoDB driver even in different frameworks (Java, Ruby...)
Deserialization without knowledge of the type used | You'll get an object of type ```UnSerializedItem``` with a property called ```SerializedString``` that contains the serialized string | Not tested

##How looks like a serialized item
###BSON
Following is possible to see how MongoDB outputs a session document stored in the database using the BSON format to serialize. This document has 3 session values. The value named ```value``` and ```value3``` are objects. The value named ```value2``` is an integer.
``` 
{
	"_id" : "kykvyerrhv12vczy0n3jqikn-/TestApplicationv2_0",
	"SessionID" : "kykvyerrhv12vczy0n3jqikn",
	"ApplicationName" : "/TestApplicationv2_0",
	"Created" : ISODate("2016-01-23T18:25:38.035Z"),
	"Expires" : ISODate("2016-01-23T18:45:38.718Z"),
	"LockDate" : ISODate("2016-01-23T18:25:38.078Z"),
	"LockId" : 1,
	"Timeout" : 20,
	"Locked" : false,
	"SessionItemBSON" : [
		{
			"value" : {
				"_t" : "Person",
				"Name" : "Marc",
				"Surname" : "Cortada",
				"City" : "Barcelona"
			}
		},
		{
			"value3" : {
				"_t" : "PersonPetsList",
				"Name" : "Marc2",
				"Surname" : "Cortada2",
				"City" : null,
				"PetsList" : [
					"cat",
					"dog"
				]
			}
		},
		{
			"value2" : 3
		}
	],
	"Flags" : 0
}
```

###RAW
Following is possible to see how MongoDB outputs a session document stored in the database using the RAW format to serialize. This document has 2 session values (```value``` and ```value3```) and both are objects. In case of primitive types the serialized string doesn't differ to much.

```
{
	"_id" : "5qq4r1ffsjtqrsw5pbww50dz-RAWTestApplication",
	"SessionID" : "5qq4r1ffsjtqrsw5pbww50dz",
	"ApplicationName" : "RAWTestApplication",
	"Created" : ISODate("2016-01-23T18:25:07.183Z"),
	"Expires" : ISODate("2016-01-23T18:45:07.388Z"),
	"LockDate" : ISODate("2016-01-23T18:25:07.258Z"),
	"LockId" : 1,
	"Timeout" : 20,
	"Locked" : false,
	"SessionItemBSON" : [
		{
			"value" : "AAEAAAD/////AQAAAAAAAAAMAgAAAFdUZXN0QXBwbGljYXRpb25fUkFXU2VyaWFsaXphdGlvbiwgVmVyc2lvbj0xLjAuMC4wLCBDdWx0dXJlPW5ldXRyYWwsIFB1YmxpY0tleVRva2VuPW51bGwFAQAAAC5UZXN0QXBwbGljYXRpb25fUkFXU2VyaWFsaXphdGlvbi5Nb2RlbHMuUGVyc29uAwAAABU8TmFtZT5rX19CYWNraW5nRmllbGQYPFN1cm5hbWU+a19fQmFja2luZ0ZpZWxkFTxDaXR5PmtfX0JhY2tpbmdGaWVsZAEBAQIAAAAGAwAAAARNYXJjBgQAAAAHQ29ydGFkYQYFAAAACUJhcmNlbG9uYQs="
		},
		{
			"value3" : "AAEAAAD/////AQAAAAAAAAAMAgAAAFdUZXN0QXBwbGljYXRpb25fUkFXU2VyaWFsaXphdGlvbiwgVmVyc2lvbj0xLjAuMC4wLCBDdWx0dXJlPW5ldXRyYWwsIFB1YmxpY0tleVRva2VuPW51bGwFAQAAADZUZXN0QXBwbGljYXRpb25fUkFXU2VyaWFsaXphdGlvbi5Nb2RlbHMuUGVyc29uUGV0c0xpc3QEAAAAGTxQZXRzTGlzdD5rX19CYWNraW5nRmllbGQcUGVyc29uKzxOYW1lPmtfX0JhY2tpbmdGaWVsZB9QZXJzb24rPFN1cm5hbWU+a19fQmFja2luZ0ZpZWxkHFBlcnNvbis8Q2l0eT5rX19CYWNraW5nRmllbGQDAQEBf1N5c3RlbS5Db2xsZWN0aW9ucy5HZW5lcmljLkxpc3RgMVtbU3lzdGVtLlN0cmluZywgbXNjb3JsaWIsIFZlcnNpb249NC4wLjAuMCwgQ3VsdHVyZT1uZXV0cmFsLCBQdWJsaWNLZXlUb2tlbj1iNzdhNWM1NjE5MzRlMDg5XV0CAAAACQMAAAAGBAAAAAVNYXJjMgYFAAAACENvcnRhZGEyCgQDAAAAf1N5c3RlbS5Db2xsZWN0aW9ucy5HZW5lcmljLkxpc3RgMVtbU3lzdGVtLlN0cmluZywgbXNjb3JsaWIsIFZlcnNpb249NC4wLjAuMCwgQ3VsdHVyZT1uZXV0cmFsLCBQdWJsaWNLZXlUb2tlbj1iNzdhNWM1NjE5MzRlMDg5XV0DAAAABl9pdGVtcwVfc2l6ZQhfdmVyc2lvbgYAAAgICQYAAAACAAAAAgAAABEGAAAABAAAAAYHAAAAA2NhdAYIAAAAA2RvZw0CCw=="
		}
	],
	"Flags" : 0
}
```