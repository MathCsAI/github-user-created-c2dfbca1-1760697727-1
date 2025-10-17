# GitHub User Profile Viewer

This is a simple, single-page web application built with vanilla HTML, CSS, and JavaScript, leveraging Bootstrap for a responsive and professional design. It allows users to fetch a GitHub user's account creation date by entering their username.

## Features

*   **GitHub User Lookup:** Enter a GitHub username to retrieve their account creation date.
*   **UTC Date Formatting:** Displays the creation date in YYYY-MM-DD UTC format.
*   **API Rate Limit Handling (with optional token):** Supports passing a GitHub Personal Access Token (PAT) as a URL query parameter (`?token=YOUR_TOKEN`) to increase API rate limits for more frequent lookups.
*   **Loading States:** Provides a visual loading indicator during API calls.
*   **Error Handling:** Displays user-friendly error messages for network issues, user not found, or API rate limit exceeded errors.
*   **Responsive Design:** Built with Bootstrap 5 to ensure a good experience on various screen sizes.
*   **No Build Tools:** Pure client-side application, ready to run directly in a browser.

## Technologies Used

*   **HTML5:** Structure of the web page.
*   **CSS3:** Styling, embedded directly in `index.html`.
*   **JavaScript (ES6+):** Client-side logic for fetching data and updating the DOM.
*   **Bootstrap 5:** CSS framework for responsive design and UI components (loaded via CDN).

## Setup and Usage

This application requires no server-side setup or build process.

1.  **Save the files:**
    *   Save the `index.html` content into a file named `index.html`.
    *   Save the `README.md` content into a file named `README.md`.
    *   Save the `LICENSE` content into a file named `LICENSE`.
2.  **Open `index.html`:** Simply open the `index.html` file in your web browser.

### How to Use

1.  **Enter Username:** In the input field labeled "GitHub Username", type the GitHub username you wish to look up (e.g., `octocat`, `github`).
2.  **Click Button:** Click the "Get Creation Date" button.
3.  **View Results:** The account creation date (in YYYY-MM-DD UTC format) will appear below the form. If there's an issue, an error message will be displayed.

### Using a GitHub Personal Access Token (Optional)

GitHub's API has rate limits for unauthenticated requests. If you encounter "API rate limit exceeded" errors, you can provide a Personal Access Token (PAT) to increase your rate limit.

**Steps:**

1.  **Generate a PAT:**
    *   Go to your GitHub Settings -> Developer settings -> Personal access tokens -> Tokens (classic).
    *   Click "Generate new token (classic)".
    *   Give it a descriptive name (e.g., "GitHub User Viewer Token").
    *   No specific scopes are required for fetching public user data, but you might need `public_repo` or similar if you intend to expand functionality. For just user data, no scopes might be sufficient, or `read:user` if you want to be explicit.
    *   Click "Generate token" and **copy the token immediately** as you won't be able to see it again.
2.  **Append to URL:** Add `?token=YOUR_GENERATED_TOKEN` to the URL of your `index.html` file in the browser.
    *   Example: `file:///path/to/your/index.html?token=ghp_YOUR_ACTUAL_TOKEN`
    *   Example for a hosted site: `https://your-domain.com/index.html?token=ghp_YOUR_ACTUAL_TOKEN`
    *   **Caution:** Be careful when sharing URLs with tokens, as anyone with the token can use it on your behalf within its granted scopes. For this public information viewer, it's generally safe, but good practice to be mindful.

## Code Structure

*   **`index.html`**: Contains the entire application.
    *   `<head>`: Includes meta tags, title, and Bootstrap CSS CDN link.
    *   `<style>`: Custom CSS for layout and aesthetics.
    *   `<body>`:
        *   Main content area with a Bootstrap container.
        *   A form (`id="github-user-test123"`) for username input and submission.
        *   A loading indicator (`id="loading-indicator"`).
        *   A display area (`id="github-created-at-display"`) for the creation date (`id="github-created-at"`).
        *   An error message display (`id="error-message"`).
        *   Bootstrap JavaScript CDN link at the end of the `<body>`.
        *   Inline `<script>` tag containing all the application's JavaScript logic.

## JavaScript Logic Explained

The JavaScript code is encapsulated within an immediately invoked function expression (IIFE) to prevent global scope pollution.

1.  **DOM Element References:** It first queries and stores references to necessary HTML elements.
2.  **`getQueryParam(param)`:** A utility function to extract query parameters from the browser's URL (used for the optional `token`).
3.  **`formatUtcDate(isoDateString)`:** A utility function to parse the ISO 8601 date string from the GitHub API and format it into `YYYY-MM-DD` UTC.
4.  **Form Submission Listener:** An `async` event listener is attached to the form's `submit` event.
    *   It prevents the default form submission.
    *   Resets previous results and displays the loading indicator.
    *   Retrieves the username from the input.
    *   Constructs the GitHub API URL (`https://api.github.com/users/{username}`).
    *   Checks for a `token` query parameter and, if found, adds an `Authorization` header to the `fetch` request.
    *   **`fetch()` API Call:** Makes an asynchronous request to the GitHub API.
    *   **Error Handling:**
        *   Checks `response.ok` to catch HTTP errors (e.g., 404, 403).
        *   Specifically handles 404 (user not found) and 403 (rate limit or forbidden) errors with informative messages.
        *   Catches network errors or other exceptions during the `fetch` operation.
        *   Displays relevant error messages in the `errorMessageDiv`.
    *   **Success Handling:**
        *   Parses the JSON response.
        *   Extracts the `created_at` field.
        *   Formats the date using `formatUtcDate`.
        *   Updates the `textContent` of the `#github-created-at` span and makes the result display visible.
    *   **`finally` Block:** Ensures the loading indicator is hidden regardless of success or failure.

## MIT License

This project is open-source and available under the MIT License. See the `LICENSE` file for details.