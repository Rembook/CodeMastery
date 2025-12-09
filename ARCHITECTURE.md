# Architectural Overview

## 1. System Architecture
The Interactive Learning Platform follows a classic **Client-Server** architecture, designed for scalability and separation of concerns.

### Components
- **Client (Frontend)**: A Single Page Application (SPA) built with React. It handles the user interface, course navigation, and code editing experience.
- **Server (Backend)**: A RESTful API built with Node.js and Express. It manages user authentication, course content delivery, and secure code execution.
- **Database**: SQLite (via Prisma ORM) for storing user data, course structures, and progress.
- **Code Runner**: A sandboxed environment within the server to execute user-submitted code safely.

## 2. Key Decisions & Trade-offs

### Frontend: React + Vite + Tailwind CSS
- **React**: Chosen for its component-based architecture, making it easy to reuse UI elements like the Code Editor and Lesson Viewer.
- **Vite**: Selected over Create React App for superior build performance and Hot Module Replacement (HMR).
- **Tailwind CSS**: Used for rapid UI development and consistent styling without the overhead of writing custom CSS files.
- **State Management**: React Context API is used for global state (Authentication), which is sufficient for the current complexity. For more complex state, Redux or Zustand could be considered in the future.

### Backend: Node.js + Express + Prisma
- **Node.js**: Allows sharing language (JavaScript/TypeScript) between frontend and backend.
- **Prisma**: Provides a type-safe database client, reducing runtime errors and simplifying database migrations.
- **SQLite**: Chosen for development simplicity. It requires zero configuration. For production, this can be easily switched to PostgreSQL using Prisma's provider switching capability.

### Code Execution Engine (`server/src/runner.ts`)
- **Mechanism**: Uses Node.js `vm` module.
- **Security**: 
  - Code runs in a new context with limited access to global objects (`process`, `require` are hidden).
  - A timeout (1000ms) is enforced to prevent infinite loops.
- **Trade-off**: The `vm` module is not a complete security sandbox. For a production-grade system open to the public, a more isolated solution like Docker containers per execution or gVisor would be required to prevent potential escapes.

## 3. Data Flow

1. **Course Loading**: Client requests `/api/courses` -> Server queries Prisma -> Returns JSON.
2. **Code Submission**: 
   - User types code in Monaco Editor.
   - Client POSTs code to `/api/run`.
   - Server wraps code in a try-catch block and executes it in `vm`.
   - Output/Errors are captured and returned to Client.
   - Client displays result in the terminal window.

## 4. Security Considerations
- **Authentication**: Custom implementation using Cookies/LocalStorage (currently transitioning to Cookies for better security).
- **Input Validation**: Should be implemented on API endpoints (currently basic).
- **CORS**: Configured to allow requests from the client origin.

## 5. Future Scalability
- **Database**: Migrate SQLite to PostgreSQL.
- **Code Runner**: Move to an isolated microservice using Docker or AWS Lambda to handle untrusted code safely and scale independently.
- **Caching**: Implement Redis for caching course content.
