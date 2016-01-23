##v3.2.0
Changes from v3.1.0 to version v3.2.0
=====================================

This version adds the possibility to serialize the data in RAW format in addition to Bson serialization format (Git issue #5).
The compatibility with previous versions is guaranteed and for current deployments no changes are needed.
By default this provider will use the same serialization as usual.
Also, the problem with some versions of the dependency with MongoDB driver has solved. All versions allowed have passed the test cases.

##v3.1.0
###Changes from v3.0.0 to version v3.1.0

>(Updated 2016-01-22) **A problem has been found using the latest version (2.2.0) of MongoDB driver allowed in this package (type not found exception).** The next package will fix this issue allowing another range of versions. All versions of this range will be tested. Also, to solve this issue urgently you can download the previous released nuget package.

This version enables to set a value of [applicationName](https://github.com/MarkCBB/MongoDB-ASP.NET-Session-State-Store/wiki/Web.config-parameters#applicationname-added-in-v310) different than the name of ApplicationVirtualPath (Git issue #3).

Now you can share the session data across different applications. Please note that, even that it's quite difficult and improbable, a sessionId collision could occur between different applications. Also, in each application you'll must set the same application name in the web.config.

##v3.0.0
### Changes from v2.1.0 to version v3.0.0

This version removes the dependency with Newtonsoft.Json package and also removes the compatibility with Json serialization. From this version all data are serialized as BSON value.

The parameter BSONDefaultSerialize is no longer available.

##v2.1.0
### Changes from v2.0.2 to version v2.1.0

Updated MongoDB.Driver package dependency. This release has passed all test cases using MongoDB.Driver with versions between 2.0.1 and 2.2.0 (both included).

##v2.0.2
### Changes from v2.0.1 to version v2.0.2

This release allows to set a value for write concern different than 1 when journaled is enabled or true.

##v2.0.1
### Changes from v2.0.0 to version v2.0.1

This release changes the destination framework to 4.5 and uses the new MongoDB Driver.
**No API changes in this release.**

Previous releases of this package used the now called "(Legacy) Official C# driver for MongoDB".
To use the version 4.0 of .NET framework and the previous MongoDB controller download the version v2.0.0 of this package.

## v2.0.0
### Compatibility with v1.0.0 version in v2.0.0 version

**The compatibility with the first version only is guaranteed if:**
- The parameter BSONDefaultSerialize is set to false explicitly.
- And the application is not using any kind of BsonValue including their subclasses (i.e. BsonDocument).

If one or both of these premises are not accomplished the old session data stored could not work properly.

The JSON serializer will be removed in next versions.