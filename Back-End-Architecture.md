## Stack 📔

### Front-end/ Client-side 🧑🏻‍💻
React
* React-Bootstrap: for forms, navbars, buttons, alerts, pagination, spinners, layouts, etc. 
  * https://react-bootstrap.netlify.app/docs/getting-started/introduction
* 'qr-scanner' package: 
  * Example 1 (extracts a link): https://medium.com/readytowork-org/implementing-a-qr-code-scanner-in-react-4c8f4e3c6f2e
* 'react-auth-kit': user authentication
  * https://authkit.arkadip.dev/getting_started/
* Tailwind CSS: convenient styling
  * https://tailwindcss.com/docs/installation 

## Interactions Between User and Prize Models
### Redeeming Prizes:

   * The Prize model interacts closely with the User model when users redeem their stamps for prizes. Specifically, when a user attempts to.   redeem a prize, the system checks if they have enough stamps by comparing the number of stamps they have (stored in eventList in the User model) to the number of prizes they've already redeemed.
   * In the /redeem-prize/:accessToken route, the code verifies that the user has earned enough stamps (5 stamps per prize) before allowing them to redeem a prize. If the user has already redeemed a prize, it returns an error.
Once the prize is validated, a new entry is created in the Prize collection associated with the user's ID (userId), which logs the redemption event and details like the user’s name and email.
### Tracking Prize Redemption:
   * The redeemed field in the Prize model indicates whether a prize has been redeemed. Users can retrieve details about their redeemed prizes via the /redeemed-prizes/:accessToken route, where the system queries the Prize model for all redeemed prizes (redeemed: true) tied to the user’s userId.
   * The system checks the number of redeemed prizes to determine whether a user is eligible to redeem more based on their accumulated stamps.

### External Dependencies: totalStampsCalc Pipeline
   * The totalStampsCalc function, used in the /total-stamps/:accessToken route, is an external dependency that calculates the total number of stamps a user has accumulated.
   * This function takes the user's access token as input, queries their activity (likely from the eventList field in the User model), and returns the total number of stamps.
   * The result is important for features like prize redemption, where the system needs to check if a user has enough stamps to redeem a prize.
### Summary of Key Interactions:
   * The User and Prize models work together to track a user’s participation in events and the rewards they can redeem based on their participation.
   * The totalStampsCalc pipeline calculates the user's total stamps and is used to facilitate prize redemption by verifying eligibility.
   * The system ensures integrity by preventing users from redeeming prizes they have not earned or if they have already redeemed the maximum number of allowed prizes.


## Prize.ts Overview
This file manages prize creation, retrieval, updates, and deletion within the application. It defines a set of API routes that allow for the handling of prize-related operations. These operations include creating new prizes, retrieving all prizes (or only non-redeemed ones), fetching individual prizes by their ID, updating prize details, marking a prize as redeemed, and deleting prizes.

### Main Operations:
1. Create a Prize: Allows for the creation of a new prize with details such as the user ID, redeemed status, and redemption time.
2. Retrieve Non-Redeemed Prizes: Fetches all prizes that have not yet been redeemed.
3. Retrieve All Prizes: Fetches all prizes, regardless of their redeemed status.
4. Retrieve Prize by ID: Fetches a single prize based on its unique ID.
5. Update Prize Details: Updates the name, description, and value of a specific prize.
6. Mark Prize as Redeemed: Updates the redemption status and time for a specific prize.
7. Delete Prize: Deletes a prize from the database based on its ID.
This file ensures the necessary CRUD (Create, Read, Update, Delete) operations for managing prizes, making it easier to track and update the status of rewards within the system.

## API Communication 💬

### Api.ts
### File Overview
This file manages API routes for handling various operations related to events in a MongoDB-based application. The core functionality revolves around event creation, fetching event details, checking event status, and user attendance for events. It also integrates with AWS S3 for file uploads, specifically for uploading images related to events.

### Key Functionalities:
1. Event Creation:

    * Handles event creation with file upload (using multer and S3). The event details include name, date, and the uploaded file (image), which is stored in an AWS S3 bucket.
   * After inserting the event into MongoDB, a QR code URL is generated using an external API (qrserver.com).
2. Fetching Events:
   * Provides routes to fetch all events, a single event, and check event validity (based on the event's date range).
3. Event Attendance:
   * Allows users to attend events and increments the attendance count if they haven't attended the event previously.
### External Libraries and Middleware:
1. express:

   * Used to set up the API routes and manage request/response handling.
   * Middleware for parsing req and res is natively handled by express and the type definitions help ensure type safety in the route handlers.
2. MongoDB (MongoDB):
   * Used to connect to the database and perform CRUD operations related to the events.
3. dotenv:
   * Loads environment variables from a .env file, allowing the use of sensitive data like DATABASE_URL, AWS_REGION, and AWS_ACCESS_KEY_ID.
4. Zod:
   * A schema validation library used for defining and validating data types (although not used directly in this file).
5. AWS SDK (@aws-sdk/client-s3):
   * Utilized to create an S3 client for uploading files (images) to an S3 bucket.
6. Multer:
   * Multer is used in this project to handle the multipart form-data for event image uploads. The multer.memoryStorage() option is configured to temporarily store images (e.g., QR codes and event stamps) in memory. 
   * These files are then processed and uploaded to AWS S3 for permanent storage. In some parts of the project, multer-s3 is also used to directly upload images to the S3 bucket, streamlining the upload process and reducing memory overhead on the server.
7. Axios:
   * A promise-based HTTP client used to make external HTTP requests (though not used explicitly in this file).
8. Mongoose:
   * Mongoose is imported for working with MongoDB, particularly for validating Object IDs and updating user attendance.

### Javascript
* 'express.js': handle HTTP requests and routing 
* 'axios' package: allows users to make HTTP requests from both the browser and Node.js environments
  * GET requests to fetch data from your backend API
  * POST requests to send data to your backend API
* API route collection: created by devs to interact with MongoDB collection

***

## Multer for File Uploads
In this project, Multer is used to handle multipart form-data, which is typically required for file uploads. Specifically, we use the multer.memoryStorage() option, which temporarily stores uploaded files (such as event-related QR codes and stamps) in the server's memory. After the files are received, they are processed and uploaded to an AWS S3 bucket for long-term storage. This approach provides flexibility for working with the files before they are uploaded to S3, allowing for validation or transformation if needed.

***

## AWS S3 Client Setup and Usage
The S3 Client is configured using AWS credentials (AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY) and the region (AWS_REGION) sourced from environment variables. This client enables the project to interact with AWS S3 to upload, retrieve, or manage images associated with events. When a file is uploaded, a unique key is generated (typically based on the event ID and the current timestamp), ensuring that each file is uniquely identified in the S3 bucket.

The client makes use of AWS SDK commands like PutObjectCommand to upload images to the bucket. Once the files are successfully uploaded, the S3 keys or URLs are returned, allowing them to be accessed or used within the application.

***

## Back-end/ Server-side 🗃️
MongoDB
* 'mongoose' package: allows app to interact with MongoDB from Node.js
Javascript
* 'node.js': JavaScript runtime environment that allows users to run JavaScript code on the server-side

Connecting the React app to the MongoDB database/ collections:
* Official guide: https://www.mongodb.com/languages/mern-stack-tutorial 
* Search queries: https://www.mongodb.com/docs/atlas/atlas-search/searching/ 
* CRUD operations: https://www.mongodb.com/docs/manual/crud/

***

## Cloud storage ☁️
AWS S3 Buckets: stores stamp images for every event
https://www.mongodb.com/community/forums/t/connect-aws-s3-bucket-to-atlas-app-services-tutorial/221657/1

***

## Repo
https://github.com/UoaWDCC/passport 