# 🏗️ Architecture

The FurEverHome project is a **full-stack MERN application**.

## System Overview
- **Frontend**: React + Tailwind CSS
- **Backend**: Node.js + Express
- **Database**: MongoDB with Mongoose ODM

### Architecture Diagram
```mermaid
graph TB
    subgraph "Frontend (React)"
        A[UI] --> B[React Router]
        B --> C[Contexts]
    end
    
    subgraph "Backend (Node.js)"
        D[Express] --> E[JWT Middleware]
        D --> F[File Upload]
    end
    
    subgraph "Database (MongoDB)"
        G[Users] --> H[Pets]
        H --> I[Adoption History]
    end
    
    A -.-> D
    E -.-> G
