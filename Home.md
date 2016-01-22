**Welcome to the MongoDB-ASP.NET-Session-State-Store wiki!**

**The current version is v3.1.0, [see the details](https://github.com/MarkCBB/MongoDB-ASP.NET-Session-State-Store/wiki/Release-notes-history-and-compatibility-between-versions#v310)**

>(Updated 2016-01-22) **A problem has been found using the latest version (2.2.0) of MongoDB driver allowed in this package (type not found exception).** The next package will fix this issue allowing another range of versions. All versions of this range will be tested. Also, to solve this issue urgently you can download the previous released nuget package.

**To install or deploy [see readme](https://github.com/MarkCBB/MongoDB-ASP.NET-Session-State-Store#usage)**

# Introduction
This project allows to use MongoDB as a Session State Store engine. Due the possibility to work with some servers (called Replica Set) you'll get **high availability and the possibility to distribute the session data** of your web application across different servers. These servers could be located in different data-centers allowing fault tolerance. Also you could deploy a Replica Set in a geographically distributed schema to allow better performance and fault tolerance too.

# Improvements of the original version
* **The original version was not able to tolerate a failure of one node in a replica set**. An exception was thrown when this occurred making the web application unavailable. Now, this implementation is able to wait and work normally during the new primary server elections until a new primary is elected.
* **BSON serialization (added in v2.0.0)**. By this way the session data is indexed in BSON format into mongo collections. So from another applications we can reuse the data, monitor and manage all opened sessions. Also, is possible to serialize more easily more data types.
* **The original development didn't clean the old session data**. This version creates a TTL index in MongoDB that cleans the session state collection periodically deleting the expired documents. This feature is parameterizable in web.config.

# Further information
Custom ASP.NET Session State Provider using MongoDB as the state store. For reference on this implementation see MSDN ref:
* http://msdn.microsoft.com/en-us/library/ms178587.aspx
* http://msdn.microsoft.com/en-us/library/ms178588.aspx - this sample provider was used as the basis for this provider

# About
This project is based in the [original project](https://github.com/AdaTheDev/MongoDB-ASP.NET-Session-State-Store) coded by [Adrian Hills](https://github.com/AdaTheDev). Now is continued, improved and maintained by [Marc Cortada](https://github.com/MarkCBB).