# Interactive Learning Platform

**Author:** Alexey Charniauski (@vexwql)  
**License:** MIT

## Project Overview
This is an interactive educational platform designed to teach programming concepts through hands-on practice. Users can browse courses, read theoretical material, and solve coding challenges directly in the browser. The platform features a real-time code execution engine, progress tracking, and a modern, responsive user interface.

## Tech Stack

### Frontend
- **React**: For building a dynamic and interactive UI.
- **TypeScript**: Ensures type safety and better developer experience.
- **Vite**: Next-generation frontend tooling for fast builds and HMR.
- **Tailwind CSS**: Utility-first CSS framework for rapid UI design.
- **Monaco Editor**: The code editor that powers VS Code, used here for the in-browser coding experience.
- **Lucide React**: Beautiful and consistent icons.

### Backend
- **Node.js & Express**: Robust and scalable server-side environment.
- **Prisma ORM**: Modern database toolkit for TypeScript & Node.js.
- **SQLite**: Lightweight database for easy setup and portability.
- **VM Module**: Used for sandboxing and executing user code safely.

## Installation & Setup

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn

### Local Development

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd InteractivePlatform
   ```

2. **Install Dependencies**
   ```bash
   # Install client dependencies
   cd client
   npm install

   # Install server dependencies
   cd ../server
   npm install
   ```

3. **Database Setup**
   ```bash
   cd server
   # Initialize SQLite database and run migrations
   npx prisma migrate dev --name init
   # (Optional) Seed the database with initial data
   npm run seed
   ```

4. **Run the Application**
   You need to run both client and server terminals.

   **Terminal 1 (Server):**
   ```bash
   cd server
   npm run dev
   ```
   Server will start on `http://localhost:3001`

   **Terminal 2 (Client):**
   ```bash
   cd client
   npm run dev
   ```
   Client will start on `http://localhost:3000`

### Docker Setup (Alternative)
Ensure Docker and Docker Compose are installed.

```bash
docker-compose up --build
```

## Usage Instructions

1. Open your browser and navigate to `http://localhost:3000`.
2. **Browse Courses**: View the list of available courses on the home page.
3. **Start a Course**: Click "Start" on a course card. If not logged in, you will be prompted to login or continue as a guest.
4. **Learn & Practice**: 
   - Read the theory in the left panel.
   - Write your solution in the code editor on the right.
   - Click "Run Code" to execute your solution.
   - If the output matches the expected result, the lesson is marked as complete.
5. **Profile**: Check your progress in the profile section.

## API Documentation

### Courses
- `GET /api/courses` - Get all available courses.
- `GET /api/courses/:id` - Get details of a specific course (modules, lessons).

### Execution
- `POST /api/run`
  - Body: `{ code: string, testCode: string }`
  - Returns: `{ success: boolean, output: string[], error?: string }`
  - Executes the provided code in a sandbox and validates it against the test code.

## Contributing Guidelines

1. Fork the repository.
2. Create a new branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

Please ensure your code follows the existing style and includes comments for complex logic.
