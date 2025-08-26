# URL Shortener (MERN Stack)

A simple URL shortener application built with the MERN stack (MongoDB, Express.js, React.js, Node.js).

## Features

- Shorten long URLs into concise, shareable links
- Copy shortened URLs with a single click
- Track the number of visits for each shortened URL
- Responsive design that works on all devices
- Admin dashboard to view all shortened URLs and their stats

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MongoDB (local or Atlas)

## Getting Started

### Backend Setup

1. Navigate to the server directory:
   ```bash
   cd server
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the server directory with the following content:
   ```
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/url-shortener
   ```

4. Start the backend server:
   ```bash
   npm start
   ```

### Frontend Setup

1. Open a new terminal and navigate to the client directory:
   ```bash
   cd client
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm start
   ```

4. The application should now be running at `http://localhost:3000`

## Project Structure

```
url-shortener/
├── client/                 # Frontend React application
│   ├── public/             # Static files
│   └── src/                # React components and styles
│       ├── App.js          # Main App component
│       ├── App.css         # Styles for the application
│       └── index.js        # Entry point
└── server/                 # Backend server
    ├── index.js            # Main server file
    └── .env                # Environment variables
```

## API Endpoints

- `POST /api/shorten` - Create a new short URL
  ```json
  {
    "originalUrl": "https://example.com/very/long/url"
  }
  ```

- `GET /:shortCode` - Redirect to the original URL

- `GET /api/urls` - Get all shortened URLs (for admin)

## Technologies Used

- **Frontend:**
  - React.js
  - CSS3 (Flexbox, Grid)
  - Axios (for API requests)

- **Backend:**
  - Node.js
  - Express.js
  - MongoDB with Mongoose
  - ShortId (for generating short codes)

## License

This project is open source and available under the [MIT License](LICENSE).
