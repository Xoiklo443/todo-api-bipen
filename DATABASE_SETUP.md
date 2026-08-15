# Database Setup

## Database Technology

This project uses MongoDB Atlas with Mongoose.

## 1. Create MongoDB Atlas Account

Visit:

https://www.mongodb.com/atlas

Create an account and create a new project.

## 2. Create Free Cluster

Create an M0 Free cluster.

## 3. Create Database User

Create a database user with a username and password.

## 4. Configure Network Access

Add the IP address used by the computer running the API.

## 5. Get Connection String

Go to:

Database → Connect → Drivers

Copy the MongoDB connection string.

## 6. Configure Environment Variables

Create a `.env` file in the project root:

PORT=5000

MONGODB_URI=mongodb+srv://USERNAME:PASSWORD@CLUSTER_URL/todo_database?retryWrites=true&w=majority

Replace the username, password and cluster URL with the actual values.

## 7. Install Dependencies

Run:

npm install

## 8. Start the Application

Development mode:

npm run dev

Production mode:

npm start

## 9. Verify Connection

The terminal should display:

MongoDB connected successfully
Server running on http://localhost:5000

## Security

The `.env` file must not be committed to GitHub because it contains database credentials.