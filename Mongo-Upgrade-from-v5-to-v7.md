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

### MongoDB Version Compatibility
| MongoDB Version | Supported Node.js Driver Version |
|-----------------|----------------------------------|
| 7.0             | 5.7 - 6.8                        |
| 6.0             | 4.8 - 6.8                        |
| 5.0             | 3.7 - 6.8                        |
| 4.4             | 3.6 - 6.8                        |
| 4.2             | 3.3 - 6.8                        |

```
Our mondo driver version is currently 2.x which based on the reference below supports mongoDB v3.4 and lower only, 
however it is working fine with mongoDB 5 since The term supported means tested and dev supported but it is critical to upgrade it 
to a supported version to ensure system stability
```
 
Ref: https://www.mongodb.com/docs/drivers/node/current/compatibility/

Based on the table shown above, and since we are aiming to upgrade to mongoDB v7, we will be upgrading our mongo node driver to `5.9` since it is the latest mongo nodejs driver that support nodejs v14, check the section below for more details 

# Node.js compatibility 

### Node.js Driver Compatibility

| Node.js Driver Version | Supported Node.js Version |
|------------------------|---------------------------|
| 6.x                    | 16.x.x   -   20.x.x       |
| 5.6.x to 5.9.x         | 14.x.x   -   20.x.x       |
| 5.0.0 to 5.5.x         | 14.x.x   -   18.x.x       |
| 3.x                    | 4.x.x    -   14.x.x       |
| 2.x                    | 0.8.x    -   8.x.x        |

As mentioned before, there is no need to upgrade our nodejs from v14 if we choose a mondodb node driver version 5.9
Ref: https://www.mongodb.com/docs/drivers/node/current/compatibility/


### Conclusion
### Conclusion Table

| MongoDB Version | Node.js Driver Version | Node.js Version       |
|-----------------|------------------------|-----------------------|
| 7.0             | 5.7 - 5.9              | 14.x.x - 20.x.x       |
| 7.0             | 6.0 - 6.8              | 16.x.x - 20.x.x       |
| 6.0             | 4.8 - 5.9              | 14.x.x - 20.x.x       |
| 6.0             | 6.0 - 6.8              | 16.x.x - 20.x.x       |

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

| **Method**                  | **Driver Function(s)** | **Changes Needed**        |
|-----------------------------|------------------------|---------------------------|
| `find`                       | `this.collection.find(selector, options)`| Handle deprecated operators like `$comment`, `$hint`, `$max`, `$maxTimeMS`, `$min`, `$orderby`, `$query`, `$returnKey`, `$showDiskLoc` in `options`. Convert them to cursor equivalents. |
| `findOne`                    | `this.collection.findOne(selector, options)`| Handle deprecated operators like `$comment`, `$hint`, `$max`, `$maxTimeMS`, `$min`, `$orderby`, `$query`, `$returnKey`, `$showDiskLoc` in `options`. Convert them to cursor equivalents. |
| `update`                     | `this.collection.update(query, updateQuery, options)`| Handle deprecated operators like `$comment`, `$hint`, `$max`, `$maxTimeMS`, `$min`, `$orderby`, `$query`, `$returnKey`, `$showDiskLoc` in `options`. Convert them to cursor equivalents. |
| `findCount`                  | `this.collection.count(selector)`| Replace with `countDocuments()` and handle deprecated operators if passed as options.                                                                                               |
| `findOneAndUpdate`           | `col.findOneAndUpdate(query, updateQuery, options)`| Handle deprecated operators like `$comment`, `$hint`, `$max`, `$maxTimeMS`, `$min`, `$orderby`, `$query`, `$returnKey`, `$showDiskLoc` in `options`. Convert them to cursor equivalents. |
| `updateAll`                 | `this.collection.update(query, updateQuery, options)`| Handle deprecated operators like `$comment`, `$hint`, `$max`, `$maxTimeMS`, `$min`, `$orderby`, `$query`, `$returnKey`, `$showDiskLoc` in `options`. Convert them to cursor equivalents. |
| `upsert`                     | `this.collection.update(selector, doc, { upsert: true }, callback)`| Handle deprecated operators like `$comment`, `$hint`, `$max`, `$maxTimeMS`, `$min`, `$orderby`, `$query`, `$returnKey`, `$showDiskLoc` in `options`. Convert them to cursor equivalents. |
| `save`                       | Calls `this.update({ _id }, { "$set": value }, callback)` or `this.insert(doc, callback)` | Since `save` uses `update` and `insert`, handle deprecated operators within `update` and ensure no deprecated operators are used in `insert`.                                     |
| `findAndModifyFirst`         | `this.collection.findAndModify(selector, sort, update, options, callback)`| Handle deprecated operators in `options` similarly to `find`, `findOne`, etc.                                                                                                        |
| `findByPage`                 | `this.collection.find(selector).sort(sort). skip(...).limit(...).toArray(callback)`         | Handle deprecated operators like `$comment`, `$hint`, `$max`, `$maxTimeMS`, `$min`, `$orderby`, `$query`, `$returnKey`, `$showDiskLoc` in `options`. Convert them to cursor equivalents. |
| `findByPageWithSort`         | `this.collection.find(selector).sort(sort). skip(...).limit(...).toArray(callback)`| Handle deprecated operators like `$comment`, `$hint`, `$max`, `$maxTimeMS`, `$min`, `$orderby`, `$query`, `$returnKey`, `$showDiskLoc` in `options`. Convert them to cursor equivalents. |
| `mapReduce`                  | `this.collection.mapReduce(map, reduce, option, callback)`| Handle deprecated operators in `option` if used.|
| `aggregate`                  | `this.collection.aggregate(aggregation, options, callback)`| Handle deprecated operators in `options` similarly to `find`, `findOne`, etc.|

### Summary:
- **`find`, `findOne`, `update`, `findOneAndUpdate`, `updateAll`, `upsert`, `findAndModifyFirst`, `findByPage`, `findByPageWithSort`, `findCount`, `aggregate`, `mapReduce`**: Need to handle deprecated operators in `options` and convert them to cursor equivalents.

changes will be following the below example:

```javascript
findOne: function (selector, options, callback) {
  // Handle removed operators
  if (selector && selector.$max) {
    options.max = selector.$max;
    delete selector.$max;
  }
  // Repeat for other removed operators...
  //....

  let cursor = this.collection.find(selector, options).limit(1);

  // Apply cursor methods for alternatives
  if (options.max) cursor.max(options.max);
  if (options.maxTimeMS) cursor.maxTimeMS(options.maxTimeMS);
  // Repeat for other cursor methods...
  // ....

}
```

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