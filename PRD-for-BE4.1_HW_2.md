# PRD for BE4.1_HW_2

1. Used Express.js to create a web server.
2. Connected to MongoDB using initializeDatabase().
3. Used a Hotel model to interact with the database.
4. Applied express.json() middleware to handle JSON requests.

**API Endpoints:**
* Get all hotels→ GET /hotels
* Get hotel by name → GET /hotels/:hotelName
* Get hotel by phone number → GET /hotels/directory/:phoneNumber
* Get hotel by cuisine → GET /hotels/rating/:hotelRating
* Get hotel by location → GET /hotels/category/:hotelCategory
5. Created function to read hotel data from the database based on different query parameters.
6. Returns JSON responses for success or error.
7. Handles errors with appropriate HTTP status codes.
8. Runs server on port 3000.