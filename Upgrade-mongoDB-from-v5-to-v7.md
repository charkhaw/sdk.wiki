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