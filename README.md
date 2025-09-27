# Cookie Session Authentication

## How to Test with Postman

### 1. Run the Server
- Start the server by running: `node cookie_auth.js`
- Ensure MongoDB is running locally (e.g., mongodb://localhost:27017).

### 2. Register
- **Method:** POST
- **URL:** http://localhost:3000/register
- **Steps:**
  - Open Postman, set method to POST.
  - Enter URL: http://localhost:3000/register
  - Add body: { "username": "admin", "password": "12345"}.
  - Send request.
- **Result:** Check response status (e.g., 200 OK) and message (e.g., "User registered successfully").
- **Screenshot:** ![Register](public/results/register.png)
- **MongoDB Check:** View session in MongoDB Compass (e.g., sessions collection).
- **Screenshot:** ![Cookie user](public/results/user_in_db.png)
- **Screenshot:** ![Cookie session](public/results/session_in_db.png)


### 3. Login
- **Method:** POST
- **URL:** http://localhost:3000/login
- **Steps:**
  - Open Postman, set method to POST.
  - Enter URL: http://localhost:3000/login
  - Add body: { "username": "admin", "password": "12345" }.
  - Send request.
- **Result:** Check response status (e.g., 200 OK) and cookie in Cookies tab.
- **Screenshot:** ![Login](public/results/login.png)
- **MongoDB Check:** View session in MongoDB Compass (e.g., sessions collection).
- **Screenshot:** ![Cookie Login](public/results/login_in_db.png)

### 4. Go to Profile
- **Method:** GET
- **URL:** http://localhost:3000/profile
- **Steps:**
  - Open Postman, set method to GET.
  - Enter URL: http://localhost:3000/profile
  - Add cookie from login request in Cookies tab.
  - Send request.
- **Result:** Check response status (e.g., 200 OK) and user data.
- **Screenshot:** ![Profile](public/results/profile.png)


### 5. Logout
- **Method:** GET
- **URL:** http://localhost:3000/logout
- **Steps:**
  - Open Postman, set method to GET.
  - Enter URL: http://localhost:3000/logout
  - Add cookie from login request in Cookies tab.
  - Send request.
- **Result:** Check response status (e.g., 200 OK) and verify cookie is deleted.
- **Screenshot:** ![Logout](public/results/logout.png)
- **MongoDB Check:** Verify session is deleted in MongoDB Compass.
- **Screenshot:** ![Cookie Logout](public/results/logout_in_db.png)