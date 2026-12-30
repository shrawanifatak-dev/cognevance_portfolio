# Personal Portfolio Website

## Developer
Shrawani Premchand Fatak

## Project Overview
A responsive full stack personal portfolio website developed
to showcase my education, technical skills, projects,
leadership experience and professional profile.

The website includes a functional contact form connected
to a MongoDB database through a REST API.

## Features
- Responsive and modern user interface
- Personal profile and education details
- Technical and soft skills
- Project showcase
- Profile photograph
- Resume download functionality
- LinkedIn integration
- Contact form with input validation
- MongoDB database integration

## Technologies Used

### Frontend
- React.js
- Vite
- HTML5
- CSS3
- JavaScript

### Backend
- Node.js
- Express.js
- Mongoose

### Database
- MongoDB Atlas

### Development Tools
- Visual Studio Code
- Git
- GitHub

## Project Structure

```text
cognevance_portfolio/
├── frontend/
├── backend/
│   ├── models/
│   │   └── Contact.js
│   ├── server.js
│   └── package.json
├── .gitignore
└── README.md
```

## Installation and Setup

### Backend Setup

```bash
cd backend
npm install
```

Create a .env file inside the backend folder.

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

Start the backend server:

```bash
node server.js
```

### Frontend Setup

Open a separate terminal from the project root.

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173 in your browser.

## API Endpoint

POST /api/contact

Receives and validates contact form details and stores
them in the MongoDB database.

## Learning Outcomes
- React component development
- Responsive website design
- REST API development
- Frontend and backend integration
- MongoDB database connectivity
- Form validation and error handling
- Environment variable management

## Project Status
Core functionality completed and tested locally.

## Author
Shrawani Premchand Fatak

MCA Student | Aspiring Full Stack Developer

## LinkedIn
https://www.linkedin.com/in/shrawani-fatak-a2553b2b0

## Acknowledgement
Developed as part of a Full Stack Web Development task.

Copyright 2026 Shrawani Premchand Fatak.