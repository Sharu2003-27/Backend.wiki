# PRD for BE4.1_HW_2

* Used Express.js to create a web server.
* Connected to MongoDB using initializeDatabase().
* Used a Hotel model to interact with the database.
* Applied express.json() middleware to handle JSON requests.

**API Endpoints:**
* Get all hotels→ GET /hotels
* Get hotel by name → GET /hotels/:hotelName
* Get hotel by phone number → GET /hotels/directory/:phoneNumber
* Get hotel by cuisine → GET /hotels/rating/:hotelRating
* Get hotel by location → GET /hotels/category/:hotelCategory
* Created function to read hotel data from the database based on different query parameters.
* Returns JSON responses for success or error.
* Handles errors with appropriate HTTP status codes.
* Runs server on port 3000.