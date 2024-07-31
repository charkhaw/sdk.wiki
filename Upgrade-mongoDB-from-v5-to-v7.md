### Overview
We aim to upgrade all our MongoDB databases from v5.0.0 to v7.0.0. Since mongoDB v7 is not delisting any new operator or command over v6, we will be upgrading to v7 directly. This document outlines the approach, steps, and necessary modifications to achieve this.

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

### Conclusion Table
| MongoDB Version | Node.js Driver Version | Node.js Version |
|-----------------|------------------------|-----------------|
| 7.0             | 5.7 - 5.9              | 14.x.x - 20.x.x |
| 6.0             | 4.8 - 5.9              | 14.x.x - 20.x.x |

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

### Upgrade Steps
### 1. Upgrade Node.js Driver

**Objective**: Upgrade the Node.js driver to ensure compatibility with MongoDB 7.0.

**Note**: The following steps apply to each repository individually.

#### Steps:

1. **Upgrade the Node.js Driver to Version 5.9 in Each Repository on UAT**:
   - Update `package.json` in each repository to use the latest Node.js driver version:
     ```json
     "dependencies": {
       "mongodb": "^5.9.0"
     }
     ```
   - Run `npm install` in each repository to update the dependencies:
     ```bash
     npm install
     ```
2. **Handle Package Incompatibility During Installation and Upgrade Incompatible Packages**:
   - Monitor the installation process for any dependency issues within each repository.
   - Upgrade incompatible packages to versions compatible with the new Node.js driver.
   - For each upgraded package, check where it is used within codebase and test the affected service.
   - Make required changes for the affected services.

3. **Test Compatibility with Affected Repositories**:
   - Run the existing tests to ensure compatibility with MongoDB 5 and Node.js 14.
   - Verify that all tests pass and that the methods respond as expected.

4. **Verify Server Stability**:
   - Ensure that the server with the upgraded Node.js driver is running smoothly.

5. **Deploy updated services (if needed) on prod**
6. **Upgrade the Node.js Driver to Version 5.9 on prod**
7. **Upgrade incompatible packages to versions compatible with the new Node.js driver**

### 2. Upgrade to MongoDB 7.0

**Objective**: Upgrade the MongoDB server to version 7.0, ensuring compatibility and stability by addressing compatibility issues from MongoDB 6.0, since v7.0 is not delisting any operator or command over v6.0

**Note**: The following steps apply to each repository individually.

#### Steps:

1. **Apply Changes to Handle Compatibility Issues**:
   - Review and update the codebase to handle compatibility issues as described in MongoDB 6.0 compatibility changes.
   - Remove or replace deprecated commands and operators as specified in MongoDB 6.0 documentation.

   **Example Changes**:
   - Replace deprecated operators like `$comment`, `$explain`, `$hint`, `$max`, `$maxTimeMS`, `$min`, `$orderby`, `$query`, `$returnKey`, `$showDiskLoc` with their cursor method equivalents.

   ```javascript
   // Example update for deprecated operators
   findOne: function (selector, options, callback) {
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

2. **Upgrade MongoDB on UAT**:
   - Upgrade the MongoDB server to version 7.0 on the UAT environment.
   - Ensure the server upgrade process is smooth and monitor for any issues.

3. **Run Unit Tests on UAT**:
   - Deploy all repositories with the updated Node.js driver to the UAT environment.
   - Execute the full suite of unit tests to verify that the system functions correctly with MongoDB 7.0.
   - Monitor the response and make sure it is as expected.
   - Address any issues or failures that arise during testing.

4. **Verify System Stability on UAT**:
   - Monitor the UAT environment for stability and performance issues.
   - Ensure all services and repositories interact correctly with MongoDB 7.0.
   - Check logs and error reports for any anomalies or issues.

5. **Upgrade MongoDB on Production**:
   - Once all tests pass and the system is stable on UAT, we will be ready for the prod upgrade.

6. **Run Post-Upgrade Tests on Production**:
   - Perform a quick round of sanity checks to ensure that the production environment is functioning as expected.
   - This should be done for all listed services

This process ensures a smooth transition to MongoDB 7.0, maintaining compatibility and stability across all services and repositories.

### 3 Additional Considerations
#### Edge Cases:
   - Direct calls to MongoDB methods without using the mDAL.
   - Handling any method response changes.
   - Note: We should Upgrade Canadian production server as well (nodejs driver)   
