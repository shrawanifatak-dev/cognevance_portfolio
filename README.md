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
## Project Workflow

1. User opens the responsive portfolio website.
2. User enters details in the contact form.
3. React sends a POST request to the Express API.
4. The backend validates the submitted data.
5. Mongoose stores the contact message in MongoDB Atlas.
6. The backend returns a success response.
7. The frontend displays a confirmation message.

## Project Architecture

React Frontend → Express REST API → MongoDB Atlas

## Project Documentation

The detailed project report includes system architecture,
project workflow, implementation, database integration,
testing results, challenges and learning outcomes.

- [View Project Report (PDF)](./documentation/Project_Report.pdf)
- [View Project Screenshots](./screenshots/)
## Testing

- Desktop and mobile responsive testing
- Contact form validation
- REST API testing
- MongoDB data storage verification
- Browser DevTools testing

## Deployment Status

Core functionality successfully tested locally.
Online deployment is pending.