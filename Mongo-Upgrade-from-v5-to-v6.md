# Overview
- We are going to upgrade all our MongoDB databases to v 6.0.0

# Approach

- Check Compatibility Changes in MongoDB 6.0
- Check affected servers
- Update unit tests for our mDAL module to cover MongoDB methods
- Check edge cases to be covered (ex: direct calling for Mongo methods without using mDAL)
- Deployment (upgrading to 6.0.0)
- Test servers health (uat & prod)

# Mongo Driver Compatibility:
MongoDB 7.0 requires Driver version 4.0 and above in order to function properly (5.7 and above in order to support the newest mongoDB v7 new methods)
- We will choose v5.9 as described below in order to support all mongoDB v7 new features
Ref: https://www.mongodb.com/docs/drivers/node/current/compatibility/

# Node.js compatibility 
No need to upgrade our Nodejs from 14.x based on the following scenario:
- If we upgrade our mongoDB driver to a version between 3.x and 5.9.x, they will support nodejs v14.x
- Since mongoDB 7 requires driver version 4 and above, we could select v5.9 for driver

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

## Deployment (upgrading to 6.0.0)

## Test Servers Health (uat & prod)

## Write a Readme File that has the Required Steps Guide for Next MongoDB Upgrading Versions

1. Run the tests on the `dev` database on the old MongoDB version, before switching to the new version.
2. Upgrade.
3. Run unit tests again.

Note: Do not run the tests on prod.