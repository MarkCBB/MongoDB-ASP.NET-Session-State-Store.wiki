Welcome to the MongoDB-ASP.NET-Session-State-Store wiki!

**The current version is v2.0.0, [see compatibility details with 1.0.0.](https://github.com/MarkCBB/MongoDB-ASP.NET-Session-State-Store/wiki/Compatibility-with-v1.0.0-version-in-v2.0.0-version)**

# Introduction
This project allows to use MongoDB as a Session State Store engine. Due the possibility to work with some servers (called Replica Set) you'll get **high availability and the possibility to distribute the session data** of your web application across different servers. These servers could be in the same data-center allowing fault tolerance. Also you could deploy a Replica Set in a geographically distributed schema to allow better performance and fault tolerance too.

# Deployment
[See readme](https://github.com/MarkCBB/MongoDB-ASP.NET-Session-State-Store#usage)

# Improvements of the original version
* The original version was not able to tolerate a fail of one node in a replica set, an exception was thrown when this occurred making the web application unavailable. Now, this implementation is able to wait and work with the new primary server available an established time in web.config.
* Possibility to serialize objects using JSON.
* The first version didn't clean the storage data. This version creates a TTL index in MongoDB that cleans the session state collection periodically deleting the expired documents. This option is parameterizable in web.config.

# Next improvements and some missing capabilities
* This version has omitted EventLog writing because has not been full tested yet. I hope to add it soon again.
* Would be fun and powerful to insert BSON objects directly to MongoDB without conversions. By this way we could index some session data in sessions collection and we would be able to monitor and manage all the opened sessions from another application.

# Further information
Custom ASP.NET Session State Provider using MongoDB as the state store. For reference on this implementation see MSDN ref:
* http://msdn.microsoft.com/en-us/library/ms178587.aspx
* http://msdn.microsoft.com/en-us/library/ms178588.aspx - this sample provider was used as the basis for this provider

# About
This project is based in the [original project](https://github.com/AdaTheDev/MongoDB-ASP.NET-Session-State-Store) coded by [Adrian Hills](https://github.com/AdaTheDev). Now is continued, improved and maintained by [Marc Cortada](https://github.com/MarkCBB).