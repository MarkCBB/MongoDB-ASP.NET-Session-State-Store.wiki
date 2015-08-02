##v2.0.1
### Changes from v2.0.0 to version v2.0.1

**Note: This version is still being release candidate.**

This release changes the destination framework to 4.5 and uses the new MongoDB Driver.
**No API changes in this release.**

Previous releases of this package used the now called "(Legacy) Official C# driver for MongoDB".
To use version 4.0 of .NET framework and the previous MongoDB controller download the version v2.0.0 of this package.

## v2.0.0
### Compatibility with v1.0.0 version in v2.0.0 version

**The compatibility with the first version only is guaranteed if:**
- The parameter BSONDefaultSerialize is setted to false explicitly.
- And the application is not using any kind of BsonValue including their subclasses (i.e. BsonDocument).

If one or both of these premises are not accomplished the old session data stored could not work properly.

The JSON serializer will be removed in next versions.