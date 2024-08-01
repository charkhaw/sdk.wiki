### MongoDB Upgrade Tech Spec

### Overview
We aim to upgrade all our MongoDB databases from v5.0.0 to v7.0.0. Since MongoDB v7 does not deprecate any new operators or commands over v6, we will upgrade directly to v7. This document outlines the approach, steps, and necessary modifications to achieve this.

### Approach
1. **Assess Required Modifications**:
   - Evaluate changes needed in the codebase and server configuration for MongoDB v6.0.0.
   - Identify and implement additional changes required for MongoDB v7.0.0.

2. **Compatibility Checks**:
   - Review compatibility changes in MongoDB 6.0 and 7.0.
   - Identify affected servers.
   - Update and test the MongoDB Data Access Layer (mDAL) module.

3. **Upgrade Steps**:
   - Update Node.js driver.
   - Upgrade MongoDB.
   - Test server health and make necessary adjustments.

### MongoDB Version Compatibility
| MongoDB Version | Supported Node.js Driver Version |
|-----------------|----------------------------------|
| 7.0             | 5.7 - 6.8                        |
| 6.0             | 4.8 - 6.8                        |
| 5.0             | 3.7 - 6.8                        |

### Node.js Compatibility
| Node.js Driver Version | Supported Node.js Version |
|------------------------|---------------------------|
| 6.x                    | 16.x.x - 20.x.x           |
| 5.6.x to 5.9.x         | 14.x.x - 20.x.x           |
| 5.0.0 to 5.5.x         | 14.x.x - 18.x.x           |
| 3.x                    | 4.x.x - 14.x.x            |
| 2.x                    | 0.8.x - 8.x.x             |

### Conclusion
Upgrading to MongoDB 7.0 requires upgrading our Node.js driver from v2.x to a compatible version. Since we already have Node.js v14, we can choose Node.js driver version 5.9, the latest driver compatible with Node.js 14. This way, we only need to upgrade the driver without changing the Node.js version.

### Compatibility Changes in MongoDB 6.0
Focus on the following sections, as they could affect our system:

#### Removed Commands
| Removed Command  | Alternative |
|------------------|-------------|
| db.collection.reIndex() | N/A |

#### Removed Operators
| Removed Operator  | Alternative |
|-------------------|-------------|
| $comment          | cursor.comment()  |
| $explain          | cursor.explain()  |
| $hint             | cursor.hint()     |
| $max              | cursor.max()      |
| $maxTimeMS        | cursor.maxTimeMS()|
| $min              | cursor.min()      |
| $orderby          | cursor.sort()     |
| $query            | Cursor Methods    |
| $returnKey        | cursor.returnKey()|
| $showDiskLoc      | cursor.showRecordId() |
| db.getLastError() | Legacy Opcodes Removed |
| db.getLastErrorObj() | Legacy Opcodes Removed |
| getLastError      | Legacy Opcodes Removed |

### Relevant Removed Operators and Commands
After discovery on all servers, we found that only the following removed operators and commands are used:
- $max
- $min
- $maxTimeMS
- getLastError()

We will focus on handling only these operators and commands in our upgrade process.

### Methods to be Modified in `mCollection.js`
Handle deprecated or removed MongoDB operators:

```javascript
findOne: function (selector, options, callback) {
  // Handle removed operators
  if (selector && selector.$max) {
    options.max = selector.$max;
    delete selector.$max;
  }
  // Repeat for other removed operators...

  let cursor = this.collection.find(selector, options).limit(1);

  // Apply cursor methods for alternatives
  if (options.max) cursor.max(options.max);
  if (options.maxTimeMS) cursor.maxTimeMS(options.maxTimeMS);
  // Repeat for other cursor methods...
}
```

### Affected Servers
List of servers to check for health and edge cases:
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

### Deployment Steps

#### MongoDB Driver Upgrade
**Objective**: Upgrade the Node.js driver to ensure compatibility with MongoDB 7.0.

**Note**: The following steps apply to each repository individually.

##### Steps:

1. **Discovery**:
   - Assess the necessary modifications for upgrading the MongoDB driver.

2. **Upgrade MongoDB Driver (Local)**:
   - Update `package.json` to use Node.js driver version 5.9:
     ```json
     "dependencies": {
       "mongodb": "^5.9.0"
     }
     ```
   - Run `npm install`:
     ```bash
     npm install
     ```

3. **Update Node Modules for v5.9 Compatibility**:
   - Update the Node.js modules to ensure compatibility with MongoDB driver v5.9.

4. **Run Tests and Verify Outputs (Local)**:
   - Run tests to ensure all outputs are as expected after the MongoDB driver update.

5. **Upgrade MongoDB Driver (UAT)**:
   - Update the MongoDB driver on the UAT environment.

6. **Deploy Node Modules Changes**:
   - Deploy updated Node.js modules to UAT.

7. **Run Tests and Verify Outputs (UAT)**:
   - Run tests on UAT to ensure all outputs are as expected.

8. **Deploy to Production**:
   - Deploy the changes to production.

#### Module mDAL Changes
**Objective**: Update methods in mDAL to handle removed and deprecated MongoDB operators.

##### Steps:

1. **Update Methods**:
   - Update the following methods to handle removed operators:
     - `find`
     - `findOne`
     - `update`
     - `findOneAndUpdate`
     - `updateAll`
     - `upsert`
   - Update additional methods:
     - `findAndModifyFirst`
     - `findByPage`
     - `findByPageWithSort`
     - `findCount`
     - `aggregate`
     - `mapReduce`

2. **Run Tests Locally and Verify Method Responses**:
   - Run tests locally and verify each method response carefully.

3. **Dev Testing**:
   - Conduct development testing to ensure all changes work as expected.

#### Each Server Upgrade
**Objective**: Upgrade each server to be compatible with the new MongoDB driver and MongoDB 7.0.

##### Steps:

1. **Install Node Driver (Local)**:
   - Install the Node.js driver locally.

2. **Search and Replace Removed Operators**:
   - Search for and replace removed MongoDB operators in the codebase.

3. **Install Node Driver (UAT) & Deploy**:
   - Install the Node.js driver on UAT and deploy changes.

4. **Dev Testing**:
   - Conduct development testing to ensure the server works as expected with the new driver.

### Summary of Changes:
1. Streamlined the introduction for clarity.
2. Added a conclusion explaining the requirement to upgrade the Node.js driver to version 5.9 due to existing Node.js v14.
3. Organized the structure to ensure a clear flow of information and steps.
4. Detailed the breakdown of work for each task.