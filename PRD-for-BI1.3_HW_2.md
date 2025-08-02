# PRD for BI1.3_HW_2

* Installed required npm packages for Frontend and Backend.
* Created reusable components to render dynamic content based on backend data.
* Created a custom hook useFetch.jsx to handle API calls using the fetch method and manage data, loading, and error states.
* Connected the React frontend to the backend API using the full URL (http://localhost:3000/).
* Tested the API connection by logging responses using console.log() inside the component and custom hook.
* Created a component AddhotelForm.jsx for adding new hotel entries through a form.
* Used the useState hook to manage form input fields and handle user input changes dynamically.
* Used POST method to add new hotel.
* Created function to sends a DELETE request to the server with the hotel's ID using onClick event.
* Used DELETE method. after deleting a hotel from list Shows success message then Reloads the page to update the list.
* Ensured both frontend and backend are running on different ports (Frontend: 5173, Backend: 3000).
* Opened the browser developer tools to verify that data is properly fetched and displayed.
* Tested different states like loading, error, and empty data in the UI for complete integration coverage.
* Used CRUD [Create, Read, Update, Delete] operations.