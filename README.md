# GyaanKosh - Library Management System

A library management system built with Node.js, Express, MongoDB, Docker, and Kubernetes.

## Tech Stack

- Frontend: HTML, CSS, JavaScript
- Backend: Node.js, Express
- Database: MongoDB
- Deployment: Docker, Kubernetes

## Features

- Admin book management
- Student book requests and returns
- Role-based authentication
- Public book catalog

## Project Structure

```
app/
├── backend/              # Node.js Express server
│   ├── src/
│   │   ├── config/      # Database configuration
│   │   ├── controllers/ # Route controllers
│   │   ├── middleware/  # Authentication middleware
│   │   ├── models/      # MongoDB schemas
│   │   └── routes/      # API routes
│   ├── Dockerfile
│   └── package.json
├── frontend/            # Web interface
│   ├── index.html
│   ├── login.html
│   ├── student-dashboard.html
│   ├── librarian-dashboard.html
│   ├── public-catalog.html
│   ├── style.css
│   └── Dockerfile
└── k8s/                 # Kubernetes configuration files
    ├── backend.yaml
    ├── frontend.yaml
    ├── mongo.yaml
    └── seed-job.yaml
```

## Getting Started

1. Install dependencies in backend: `npm install`
2. Start the server: `npm start`
3. Open frontend files in a browser

## Deployment

Deploy to Kubernetes:
```bash
kubectl apply -f k8s/
```


