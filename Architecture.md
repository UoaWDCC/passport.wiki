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
### Middleware:
**Multer with S3:**
   * Handles file uploads to an AWS S3 bucket, where files are uploaded with the public-read ACL, allowing public access to the files once uploaded.
   * This API setup ensures seamless integration between MongoDB for event storage, AWS S3 for file uploads, and external services like qrserver.com for QR code generation.

### Javascript
* 'express.js': handle HTTP requests and routing 
* 'axios' package: allows users to make HTTP requests from both the browser and Node.js environments
  * GET requests to fetch data from your backend API
  * POST requests to send data to your backend API
* API route collection: created by devs to interact with MongoDB collection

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