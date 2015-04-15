**The compatibility with the first version only is guaranteed if:**
- The parameter BSONDefaultSerialize is setted to false explicitly.
- And the application is not using any kind of BsonValue including their subclasses (i.e. BsonDocument).

If one or both of these premises are not accomplished the old session data stored could not work properly.

The JSON serializer will be removed in next versions.