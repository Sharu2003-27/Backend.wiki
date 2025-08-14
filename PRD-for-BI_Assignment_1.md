# PRD for  BI_Assignment_1(Meetup App)

**Backend:**
1. Installed required Express, Cors, Mongoose, npm packages to create the server and handle HTTP requests.
2. Created a database connection file to connect the application with MongoDB using Mongoose.
3. Created a model schema file to define the structure and fields for the meetup app collection.
4. Created a main file index.js to implement all backend logic and route handling. Initialized the server using the express().
6. Used Cors to accept requests from different domains. Used middlewares, Started the server on port 3000.
7. Stored all backend data on MongoDB.
8. Created CRUD API operations and tested all endpoints in Postman.
9. Pushed backend code to GitHub and deployed it on Vercel, generating a hosted backend API link.

**Frontend:** 
1. Installed required React, Vite, react-router-dom, bootstrap packages and Created React app using npm create vite@latest.
2. Created Components to break the UI into small, reusable parts: 
* components/Header.jsx → Displays search bar and navigation.
* components/Footer.jsx → Shows footer section across all pages.
* pages/EventsList.jsx → Renders filtered list of all events.
* pages/EventDetails.jsx → Shows detailed view of a single event.
* App.jsx → Main logic: state, API fetch, search, filter, component rendering.
* main.jsx → Entry point for React rendering.
* useFetch.jsx → Custom hook for reusable API calls.
3. Fetched data from backend hosted on Vercel.
4. Pushed frontend code to GitHub and deployed it on Vercel, generating a live hosted link.