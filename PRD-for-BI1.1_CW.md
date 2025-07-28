# PRD for BI1.1_CW

* Created the React frontend project using create-react-app to handle UI and component rendering.
* Installed required npm packages for Frontend and Backend.
* Created reusable components (e.g., Movies.jsx) to render dynamic content based on backend data.
* Created a custom hook useFetch.jsx to handle API calls using the fetch method and manage data, loading, and error states.
* Connected the React frontend to the backend API using the full URL (http://localhost:3000).
* Tested the API connection by logging responses using console.log() inside the component and custom hook.
* Handled CORS issues by enabling CORS in the backend using cors middleware.
* Ensured both frontend and backend are running on different ports (React: 3001, Backend: 3000).
* Used key props in list items to avoid React key warnings.
* Opened the browser developer tools to verify that data is properly fetched and displayed.
* Tested different states like loading, error, and empty data in the UI for complete integration coverage.