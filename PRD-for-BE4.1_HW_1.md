# PRD for BE4.1_HW_1

1. Uses Express.js to create a web server.
2. Connects to MongoDB using initializeDatabase().
3. Uses a Restaurant model to interact with the database.
4. Applies express.json() middleware to handle JSON requests.

**API Endpoints:**
* Get all restaurants → GET /restaurants
* Get restaurant by name → GET /restaurants/:restaurantName
* Get restaurant by phone number → GET /restaurants/directory/:phoneNumber
* Get restaurants by cuisine → GET /restaurants/cuisine/:cuisineName
* Get restaurants by location → GET /restaurants/location/:restaurantLocation
5. Includes internal functions to read by reservation and delivery status (no route yet).
6. Returns JSON responses for success or error.
7. Handles errors with appropriate HTTP status codes.
8. Runs server on port 3000.