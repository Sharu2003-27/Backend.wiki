# PRD for BE4_Assignment_1

**-Books Management API-**

1. Installed required Express and npm packages to create the server and handle HTTP requests.
2. Created a database connection file to connect the application with MongoDB using Mongoose.
3. Created a model schema file to define the structure and fields for the Book collection.
4. Created a main file index.js to implement all backend logic and route handling.
5. Initialized the server using the express() method to create an Express app instance.
6. Used middleware app.use(express.json()) to parse incoming JSON request bodies.
7. Started the server using app.listen() on port 3000 to begin handling API requests.
8. Created multiple API routes to perform CRUD operations on book data.

**API Endpoints:**

* POST /books – Add a new book
* GET /books – Get all books
* GET /books/:bookTitle – Get book by title
* GET /books/directory/:bookAuthor – Get books by author
* GET /books/genres/:bookGenre – Get books by genre
* GET /books/publishedYears/:bookPublishedYear – Get books by published year
* POST /books/:bookId – Update book rating by ID
* POST /books/title/:booktitle – Update year and rating by title
* DELETE /books/:bookId – Delete book by ID

9. Tested all routes and functionalities using Postman to ensure correct API behavior.
10. Pushed all created backend code on GitHub.
11. Created backend hosted link on Vercel and deployed it. 