# React-Todo-App
# My Todos List

A simple Todo List application built with **React**. This was my first React project, created to practise building reusable components, managing state with React Hooks, handling navigation, and storing data in the browser.

## Features

- **Add todos:** Create a todo with a title and description.
- **View todos:** Display the todos you have added.
- **Delete todos:** Remove a todo from the list.
- **Save data locally:** Todos are stored in the browser's `localStorage`, so they remain available after refreshing the page in the same browser.
- **Navigate between pages:** Use the navigation bar to move between the Home and About pages.
- **Responsive layout:** Uses Bootstrap styling classes for the navigation bar, forms, buttons, and layout.

## Technologies Used

- React
- JavaScript (ES6+)
- React Router DOM
- Bootstrap
- HTML and CSS
- Browser `localStorage`

## Getting Started

Follow these steps to run the project on your computer.

### Prerequisites

- Node.js and npm installed
- Git installed (optional, for cloning the repository)

### Installation

1. Clone this repository:

   ```bash
   git clone <your-repository-url>
   ```

2. Move into the project folder:

   ```bash
   cd <your-project-folder>
   ```

3. Install the project dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm start
   ```

5. Open the local URL shown in your terminal (commonly `http://localhost:3000`).

> Make sure Bootstrap CSS is included in your project for the Bootstrap classes used by the components to display correctly.

## Project Structure

The main application is split into reusable components:

```text
src/
├── App.js
├── App.css
└── MyComponents/
    ├── Header.js
    ├── Footer.js
    ├── AddTodo.js
    ├── Todos.js
    ├── TodoItem.js
    └── About.js
```

## How It Works

- `App.js` manages the todo state, saves it to `localStorage`, and defines the application routes.
- `AddTodo.js` contains the form for adding a todo. It checks that both the title and description are filled in.
- `Todos.js` displays the list of todos.
- `TodoItem.js` displays an individual todo and its Delete button.
- `Header.js` provides navigation to the Home and About pages.
- `About.js` displays the About page.
- `Footer.js` displays the footer at the bottom of the application.

## Current Scope

The current version supports adding, viewing, and deleting todos. Editing an existing todo and searching or filtering the list are not implemented yet.

## Learning Goals

This project helped me practise:

- Creating and composing React functional components
- Passing data and event handlers through props
- Managing component state with `useState`
- Saving data with `useEffect` and `localStorage`
- Handling form submissions
- Navigating between pages with React Router DOM

## Future Improvements

- Add the ability to edit todos.
- Add search and filtering.
- Improve form validation and user feedback.
- Add task completion status.
- Improve the UI and mobile experience.


Feel free to explore the project and share suggestions for improvement!
