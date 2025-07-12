# PRD for BE2_Assignment

** MongoDB CRUD(Create, Read, Update, Delete) Operations with Mongoose**

* Installed required npm, dotenv packages, mongoose library, etc.
* Created folders and inside db and models files.
* Connected between database and MongoDB using "Connecting String".
* Defined Mongoose Schema for Data Model.
* Imported all required modules and initialized function.
* Created function to Added new data to existing data.
* Declared a function to find/query data from the database using Model.find(), findOne() methods.
* Created function for Updating Data value by ID and any key.
* Created function for deleting data from MongoDB using findByIdAndDelete() and findOneAndDelete() methods.
* All functions are called in index.js with arguments.

project-folder/
│
├── db/
│   └── db.connect.js        # Database connection file
│
├── models/
│   └── car.models.js        # Mongoose schema/model
│
├── node_modules/            # Installed npm packages (auto-created)
│
├── index.js                 # Main execution file
│
├── .env                     # Environment variables (MongoDB URI)
│
├── package.json             # Lists dependencies and scripts
└── package-lock.json        # Exact versions of installed packages


