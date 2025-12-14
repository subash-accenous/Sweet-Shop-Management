# Sweet-Shop-Management
The Sweet Shop Management System is a full-stack web app for managing sweets inventory and sales. Users can register, browse, search, and purchase sweets, while admins can add, update, delete, and restock items. Built with TDD, JWT authentication, and a responsive SPA frontend, it emphasizes clean code and responsible AI usage.

The Sweet Shop Management System is a full-stack web application designed to manage a sweet shop’s inventory, sales, and user interactions efficiently. The system allows users to register, log in, browse sweets, and make purchases, while administrators can manage the inventory, add new sweets, and perform updates or deletions. The project emphasizes Test-Driven Development (TDD), clean coding practices, and modern web development workflows, including the responsible use of AI tools.

Key Features:

1. User Authentication & Authorization:

Users can register and log in.

Token-based authentication (JWT) secures protected endpoints.

Role-based access: Admin vs Regular User.



2. Sweet Inventory Management:

Admins can add, update, and delete sweets.

Each sweet has a unique ID, name, category, price, and quantity.

Search and filter sweets by name, category, or price range.

Purchase sweets reduces stock quantity; restock increases it (admin only).



3. Frontend User Interface:

Modern Single Page Application (SPA) built with React (or your chosen framework).

Displays all sweets in a dashboard with search, filter, and purchase functionality.

Responsive design for desktop and mobile.

Admin panel for managing sweets inventory.



4. Test-Driven Development (TDD):

Backend: Jest + Supertest for API endpoints.

Frontend: Jest + React Testing Library for user flows and UI components.

Each feature follows the Red → Green → Refactor workflow.



5. AI Usage (Transparent & Responsible):

AI tools such as ChatGPT or GitHub Copilot were used for scaffolding, boilerplate generation, and brainstorming.

All AI-assisted code was manually reviewed, customized, and verified.

Detailed AI usage documented in README.




Technology Stack:

Backend: Node.js + TypeScript + Express (or Django/FastAPI, Spring Boot, Rails)

Database: PostgreSQL (or MongoDB)

Frontend: React + TailwindCSS (or Vue, Angular, Svelte)

Testing: Jest, Supertest, React Testing Library

Authentication: JWT

Version Control: Git with AI co-authoring in commits


Objective:
The goal of this system is to demonstrate full-stack development skills, effective TDD implementation, clean coding practices, and responsible AI-assisted development while building a functional, user-friendly application.

