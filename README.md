# Educase Task - UI Validation Enhancement

This project is a React application built with Vite and TailwindCSS. The main objective of this task was to enhance the user interface of the Login and Registration pages by adding validation logic and displaying error messages.

## Task Overview

The goal was to implement client-side validation for the authentication forms without altering the existing design aesthetic.

### Key Features Implemented:

- **Login Page**:

  - Form validation to ensure both email and password fields are filled.
  - Display of a red error message if validation fails.
  - Redirect to the Profile page upon successful validation.

- **Register Page**:
  - Comprehensive form validation for all required fields (Full Name, Phone, Email, Password, Company Name, Agency status).
  - Password length validation (minimum 6 characters).
  - Display of a red error message for empty fields or invalid inputs.
  - Redirect to the Profile page upon successful account creation.

## Getting Started

Follow these instructions to run the project locally.

### Prerequisites

Ensure you have Node.js installed on your machine.

### Installation

1.  Clone the repository or download the source code.
2.  Navigate to the project directory:
    ```bash
    cd educase-task
    ```
3.  Install the dependencies:
    ```bash
    npm install
    ```

### Running the Application

To start the development server, run:

```bash
npm run dev
```

Open your browser and navigate to the local URL provided in the terminal (usually `http://localhost:5173`).

### Project Structure

- `src/pages/`: Contains the page components (Login, Register, Profile, Welcome).
- `src/App.jsx`: Main application component with routing configuration.
- `src/App.css`: Global styles.

## Technologies Used

- React
- Vite
- TailwindCSS
- React Router DOM
