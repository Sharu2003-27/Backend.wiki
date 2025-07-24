# PRD for BE4_Assignment_2

**-Backend for a Recipe App-**

1. Installed required Express and npm packages to create the server and handle HTTP requests.
2. Created a database connection file to connect the application with MongoDB using Mongoose.
3. Created a model schema file to define the structure and fields for the Recipe collection.
4. Created a main file index.js to implement all backend logic and route handling.
5. Initialized the server using the express() method to create an Express app instance.
6. Used Cors to accept requests from different domains.
7. Used middlewares app.use(express.json()) and app.use(cors()) to parse incoming JSON request bodies.
8. Started the server using app.listen() on port 3000 to begin handling API requests.
9. Created multiple API routes to perform CRUD operations on Recipe app.

**API Endpoints:**

* POST /recipes– Add a new recipe.
* GET /recipes– Get all recipes
* GET /recipes/:recipeTitle – Get recipe by title
* GET /recipes/author/:authorName – Get recipe by author
* GET /recipes/directory/:difficultyLevel – Get recipe by difficulty level
* POST /recipes/:id – Update recipe difficulty level by ID
* POST /recipes/title/:titleName – Update prep and cook time by title
* DELETE /recipes/:id – Delete recipe by ID

10. Tested all routes and functionalities using Postman to ensure correct API behavior and working or not.
11. Pushed all created backend code on GitHub.
12. Created backend hosted link on Vercel and deployed it. 