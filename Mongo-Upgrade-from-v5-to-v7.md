# Overview
- We are going to upgrade all our MongoDB databases from v5.0.0 to v 7.0.0
- we will first asset what we need to modify in our code base and server configuration in order to migrate to v6.0.0 at first stage
- we will than list all modification required to migrate to v7.0.0 

# Approach
- Check Compatibility Changes in MongoDB 6.0 and 7.0
- Check affected servers
- Update unit tests for our mDAL module to cover MongoDB methods
- Check edge cases to be covered (ex: direct calling for Mongo methods without using mDAL)
- Deployment (upgrading directly to 7.0.0)
- Test servers health (uat & prod)

# Mongo Driver Compatibility:
MongoDB 7.0 requires Driver version 4.0 and above in order to function properly (5.7 and above in order to support the newest mongoDB v7 new methods)
- We will choose v5.9 as described below in order to support all mongoDB v7 new features
Ref: https://www.mongodb.com/docs/drivers/node/current/compatibility/

# Node.js compatibility 
No need to upgrade our Nodejs from 14.x based on the following scenario:
- If we upgrade our mongoDB driver to a version earlier than 5.9.x, we can guarentee that the new driver will be compatible with our nodejs v14.x
- Since mongoDB 7 requires driver version 4 and above, we could select v5.9 which is the latest driver version compatible with nodejs 14

Ref: https://www.mongodb.com/docs/drivers/node/current/compatibility/

## Compatibility Changes in MongoDB 6.0

[Compatibility Changes in MongoDB 6.0](https://www.mongodb.com/docs/v6.0/release-notes/6.0-compatibility/)

We will focus on these sections, as they could affect our system:

### 1- Removed Commands

Starting in MongoDB 6.0, certain database commands and mongo shell helper methods are removed. These removals need to be handled appropriately in our system.

| Removed Command  | Alternative |
|---|---|
| db.collection.reIndex() | N/A |

**Buildfire action**: Ensure that any of the above methods used in our system are replaced with their alternatives or removed if no alternative exists.

### 2- Removed Operators

| Removed Command  | Alternative |
|---|---|
|$comment | cursor.comment()|
|$explain | cursor.explain() |
|$hint | cursor.hint() |
|$max | cursor.max() |
|$maxTimeMS | cursor.maxTimeMS()|
|$min | cursor.min() |
|$orderby | cursor.sort()|
|$query | See Cursor Methods |
|$returnKey | cursor.returnKey()|
|$showDiskLoc | cursor.showRecordId()|
|db.getLastError() | See Legacy Opcodes Removed |
|db.getLastErrorObj() | See Legacy Opcodes Removed |
|getLastError | See Legacy Opcodes Removed |

## Compatibility Changes in Mdal/mConnections
The following methods should be modified in order to ensure backward compatibility after the upgrade and the discard of the above operators
- We will change the affected functions in a way to keep the same methods calling in order to prevent massive code change on all repos.

## Methods to be Modified (removed operators)
Here is a table summarizing which methods in `mCollection` need modifications to handle deprecated or removed MongoDB operators, based on the provided `mCollection.js` file:

| **Method**                  | **Driver Function(s)**                                                                 | **Changes Needed**                                                                                                                                                                   |
|-----------------------------|-----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `find`                       | `this.collection.find(selector, options)`                                               | Handle deprecated operators like `$comment`, `$hint`, `$max`, `$maxTimeMS`, `$min`, `$orderby`, `$query`, `$returnKey`, `$showDiskLoc` in `options`. Convert them to cursor equivalents. |
| `findOne`                    | `this.collection.findOne(selector, options)`                                             | Handle deprecated operators like `$comment`, `$hint`, `$max`, `$maxTimeMS`, `$min`, `$orderby`, `$query`, `$returnKey`, `$showDiskLoc` in `options`. Convert them to cursor equivalents. |
| `update`                     | `this.collection.update(query, updateQuery, options)`                                    | Handle deprecated operators like `$comment`, `$hint`, `$max`, `$maxTimeMS`, `$min`, `$orderby`, `$query`, `$returnKey`, `$showDiskLoc` in `options`. Convert them to cursor equivalents. |
| `findOneAndUpdate`           | `col.findOneAndUpdate(query, updateQuery, options)`                                     | Handle deprecated operators like `$comment`, `$hint`, `$max`, `$maxTimeMS`, `$min`, `$orderby`, `$query`, `$returnKey`, `$showDiskLoc` in `options`. Convert them to cursor equivalents. |
| `updateAll`                 | `this.collection.update(query, updateQuery, options)`                                    | Handle deprecated operators like `$comment`, `$hint`, `$max`, `$maxTimeMS`, `$min`, `$orderby`, `$query`, `$returnKey`, `$showDiskLoc` in `options`. Convert them to cursor equivalents. |
| `upsert`                     | `this.collection.update(selector, doc, { upsert: true }, callback)`                      | Handle deprecated operators like `$comment`, `$hint`, `$max`, `$maxTimeMS`, `$min`, `$orderby`, `$query`, `$returnKey`, `$showDiskLoc` in `options`. Convert them to cursor equivalents. |
| `save`                       | Calls `this.update({ _id }, { "$set": value }, callback)` or `this.insert(doc, callback)` | Since `save` uses `update` and `insert`, handle deprecated operators within `update` and ensure no deprecated operators are used in `insert`.                                     |
| `findAndModifyFirst`         | `this.collection.findAndModify(selector, sort, update, options, callback)`                | Handle deprecated operators in `options` similarly to `find`, `findOne`, etc.                                                                                                        |
| `findByPage`                 | `this.collection.find(selector).sort(sort).skip(...).limit(...).toArray(callback)`         | Handle deprecated operators like `$comment`, `$hint`, `$max`, `$maxTimeMS`, `$min`, `$orderby`, `$query`, `$returnKey`, `$showDiskLoc` in `options`. Convert them to cursor equivalents. |
| `findByPageWithSort`         | `this.collection.find(selector).sort(sort).skip(...).limit(...).toArray(callback)`         | Handle deprecated operators like `$comment`, `$hint`, `$max`, `$maxTimeMS`, `$min`, `$orderby`, `$query`, `$returnKey`, `$showDiskLoc` in `options`. Convert them to cursor equivalents. |
| `mapReduce`                  | `this.collection.mapReduce(map, reduce, option, callback)`                                | Handle deprecated operators in `option` if used.                                                                                                                                     |
| `dropCollection`             | `this.collection.drop(callback)`                                                            | No changes needed.                                                                                                                                                                     |
| `aggregate`                  | `this.collection.aggregate(aggregation, options, callback)`                               | Handle deprecated operators in `options` similarly to `find`, `findOne`, etc.                                                                                                        |
| `distinct`                   | `this.collection.distinct(distinct, selector, callback)`                                  | No deprecated operators apply.                                                                                                                                                        |

### Summary:
- **`find`, `findOne`, `update`, `findOneAndUpdate`, `updateAll`, `upsert`, `findAndModifyFirst`, `findByPage`, `findByPageWithSort`, `findCount`, `aggregate`, `mapReduce`**: Need to handle deprecated operators in `options` and convert them to cursor equivalents.
- **`insert`, `insertMany`, `save`, `dropCollection`, `distinct`**: No specific deprecated operators to handle directly, though `save` should be checked for its interaction with `update` and `insert`.

Feel free to ask if you need further details or have additional questions!


## Affected Servers
This is a list of affected servers to check the health of each and to check for any edge cases.

- nodeModules 
- whitelableSite
- buildServer
- datastoreAPI
- serviceJobs
- pushNotifications
- userTaggingAPI
- fileServerAPI
- SSLProxyServer
- analytics
- CRMAPI
- AWSGatewayPublicAPI
- web
- kLoyalty
- kSocial 
- kPush
- kAuth

## Deployment (upgrading to 7.0.0)

## Test Servers Health (uat & prod)
1. Run the tests on the `dev` database on the old MongoDB version, before switching to the new version.
2. Upgrade.
3. Run unit tests again.

Note: Do not run the tests on prod.