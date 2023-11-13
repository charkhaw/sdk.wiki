# Details

Scope: https://buildfire.atlassian.net/browse/WEB2-2425

Figma: [https://www.figma.com/file/RbVBjOBChZV3pWjPGRcMIX/Google-Play-Delete-Account-and-Data](https://www.figma.com/file/RbVBjOBChZV3pWjPGRcMIX/Google-Play-Delete-Account-and-Data?type=design&node-id=0%3A1&mode=design&t=Zv2r7pAelIi6EXCX-1)

## 1- ROUTES 
### Request Deletion Route:
- **Path:** `/app/:appId/user/requestDelete`
    
### Method

#### GET
- **Parameters:** `appId`
- **Controller** `/others/user/requestDeleteUser.ejs`
- **logic**:   
    - Render the EJS file.
    - Check if the `appId` is active; if not, respond with a 404.

#### POST
- **Payload:** `appId, email`
- **Controller** `/others/user/requestDeleteUser.ejs`
- **logic**:
    - Check if user is valid (using `email` and `appId`).
    - If valid:
        - Add a record in `tempauthkeys` with a 10-minute expiry.
        - Send an email with the generated `key` and `userToken`.
        - Encode `key` and `userToken` in the URL.
        - Respond with status `200` and a message (check Figma for message details).
##### GENERATED URL
Generated URL should be as following:
- `/app/user/delete?key={}&userToken={}`


### User Deletion Route:
- **Path:** `/app/user/delete`
    
### Method
#### GET
- **payload:** `appId, userToken`
- **Controller** `/others/user/deleteUser.ejs`
- **logic**:   
  - Render the EJS file.
  - Check if the `appId` is active; if not, respond with a 404.
  - Get user using `userToken` and `appId`; if not exists, respond with 400 (error: invalid request).
  - Get record from `tempauthkeys` by `key` and `email`.
    - If not a valid record, respond with 400 (error: invalid request).
  - Delete user using `authUsers.deleteAppUserProfile`.
    - If error, respond with 400 (message: invalid request).
    - Display success deletion message (Check Figma).


## 2. Proxy Configuration:

- Check the [BuildFire appProxy server](https://github.com/BuildFire/appProxy/blob/master/server.js) for routing details.
- If PWA domain is detected, route to `PWADomain/app/user/requestDelete` via the proxy.
- If not a PWA domain, route to `whitelabelCPDomain/app/user/requestDelete` via the proxy.

### 3. Publishing info:
- We should add the generated URL somewhere in the CP, so that publishing info can put it while submiting the app to the Google play store (under App Publishing Info > Google play store?)