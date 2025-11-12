# Project Report: Tournament Management System
Tean name :Code Decode 
TEAM Lead : Rathva Devrajkumar
Team Member : RAthod Vishvjit,Rathod Dhirendra

## 1. Introduction

This report details the development of a prototype Tournament Management System, a web-based application designed to facilitate the viewing, registration, and administration of gaming tournaments. The project aims to provide a dynamic and engaging platform for gamers while offering administrators tools to efficiently manage tournament events.

## 2. Project Goals and Objectives

The primary goals of this project were to:
*   Develop a user-friendly interface for browsing and filtering tournaments.
*   Implement a secure user authentication system (registration and login).
*   Create a dedicated administrative panel for tournament creation, editing, and deletion.
*   Incorporate a visually appealing "neon gaming vibe" theme.
*   Demonstrate core functionalities of a tournament management system.

## 3. Implemented Features

### 3.1 User-Facing Features
*   **Homepage (`index.php`):** Displays a list of all upcoming tournaments.
*   **Tournament Filtering:** Users can filter tournaments by specific game titles (e.g., Free Fire, BGMI, Mini Militia) using a dynamic filter bar.
*   **Tournament Details (`tournament.php`):** Dedicated pages provide comprehensive information for each tournament, including game, date, prize pool, and description.
*   **User Registration (`register.php`):** Allows new users to create an account with a neon-themed registration form.
*   **User Login (Modal):** An animated, neon-themed pop-up modal provides a seamless login experience directly from any page. Successful login refreshes the page to reflect the user's authenticated status.
*   **Logout (`logout.php`):** Securely terminates the user's session.
*   **Neon Aesthetics:** A consistent "neon gaming vibe" theme is applied across the site, particularly on forms and interactive elements, enhancing the user experience. Tournament images also feature a neon glow effect.

### 3.2 Administrator-Facing Features
*   **Admin Panel (`admin.php`):** A protected dashboard accessible only to users with an 'admin' role. It lists all tournaments in a tabular format.
*   **Create Tournament (`create_tournament.php`):** Admins can add new tournaments using a neon-themed form, specifying details like title, game, date, prize pool, description, and an image filename.
*   **Edit Tournament (`edit_tournament.php`):** Admins can modify details of existing tournaments via a pre-filled, neon-themed form.
*   **Delete Tournament (`delete_tournament.php`):** Admins can remove tournaments from the system.

## 4. Technical Implementation

### 4.1 Core Technologies
*   **PHP:** Used for all server-side logic, including routing, data processing, session management, and authentication.
*   **HTML:** Provides the structural foundation for all web pages.
*   **CSS:** Handles all styling, including the custom neon theme, layout, and animations.
*   **JavaScript:** Powers client-side interactivity, such as the animated login modal, AJAX form submission, and dynamic UI updates.

### 4.2 Data Management
*   **Mock Data (`data.php`):** For demonstration purposes, all tournament and user data is stored in PHP arrays. This allows for rapid prototyping without requiring a database setup.
*   **Session-Based Persistence:** Changes made by administrators (creating, editing, deleting tournaments) are stored in the PHP session (`$_SESSION`). This provides temporary persistence for the duration of the user's session, allowing changes to be reflected across the site.
*   **Non-Persistent Nature:** It is crucial to note that due to the use of session-based storage, all administrative changes are **not permanent** and will be lost upon session expiration or server restart.

### 4.3 Architecture
*   **Modular Design:** The project is structured with separate PHP files for different functionalities (e.g., `header.php`, `footer.php`, `config.php`, `data.php`, individual page files).
*   **AJAX for Login:** The login process utilizes AJAX (`ajax_login.php`) to provide a smooth, non-page-reloading experience within the modal.
*   **Absolute Paths:** A `BASE_URL` constant defined in `config.php` is used to construct absolute paths for all resources (CSS, JS, images, internal links), ensuring robust URL resolution regardless of the current page.
*   **URL Encoding:** Image filenames and URL parameters are `rawurlencode`d to correctly handle special characters and spaces.

## 5. Challenges and Solutions

*   **Image Path Resolution:** Initial challenges arose with images not displaying due to relative path issues and spaces in filenames. This was resolved by:
    *   Implementing a `BASE_URL` constant for absolute path construction.
    *   Consistently applying `rawurlencode()` to image filenames within `src` attributes.
    *   Ensuring `htmlspecialchars()` wrapped the entire attribute value for XSS protection.
    *   A dedicated `test_image.php` file was used to isolate and diagnose server-side pathing issues.
*   **Login Flow Integration:** Transitioning from a dedicated login page to an animated modal required:
    *   Refactoring login logic to handle AJAX requests (`ajax_login.php`).
    *   Developing JavaScript (`main.js`) for modal control and form submission.
    *   Implementing session storage flags to manage redirects and modal auto-opening (e.g., after registration).
*   **UI Consistency:** Maintaining a consistent "neon gaming vibe" across various forms (login, register, create/edit tournament) was achieved by:
    *   Refactoring common neon form styles into a reusable `.neon-box` CSS class.

## 6. Future Enhancements

*   **Database Integration:** Replace PHP array-based data storage with a persistent database (e.g., MySQL, PostgreSQL, SQLite) for permanent storage of users and tournaments.
*   **User Tournament Registration:** Implement functionality for logged-in users to register for specific tournaments.
*   **Image Uploads:** Allow admins to upload tournament images directly through the admin panel, rather than manually placing them in the `img/` folder.
*   **User Profiles:** Develop user profile pages where users can view their registered tournaments and update their information.
*   **Search Functionality:** Add a search bar to find tournaments by title, game, or date.
*   **Live Updates:** Integrate WebSockets for real-time updates (e.g., tournament status, chat).
*   **Enhanced Admin Features:** Add features like user management, reporting, and more complex tournament configurations.

## 7. Conclusion

The Tournament Management System prototype successfully demonstrates key functionalities for both users and administrators within an engaging, neon-themed interface. While currently relying on session-based data, the modular architecture provides a solid foundation for future expansion and integration with persistent data storage solutions.

---
