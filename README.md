# 🏠 Enhomes — Backend API

A **Node.js + Express** REST API that powers the [Enhomes](https://github.com/Pari4113/Enhomes) property management platform. Features a controller-model architecture with Swagger-documented endpoints.

> 🔗 **Frontend Repo:** [Enhomes](https://github.com/Pari4113/Enhomes) (Android / Java)

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Runtime | Node.js |
| Framework | Express.js |
| Language | JavaScript |
| API Docs | Swagger |
| Deployment | Heroku (Procfile) |
| Frontend | [Enhomes](https://github.com/Pari4113/Enhomes) (Android / Java) |

## Features

- RESTful API endpoints for property data management
- MVC-style architecture with separate controller and model layers
- Auto-generated API documentation via Swagger
- Production-ready with Heroku Procfile for deployment

## Getting Started

### Prerequisites
- Node.js 16+
- npm

### Installation & Run
```bash
git clone https://github.com/Pari4113/Enhomes-Backend.git
cd Enhomes-Backend
npm install
node index.js
```

### API Documentation
Once running, Swagger docs are available at:
```
http://localhost:<PORT>/api-docs
```

## Project Structure
```
Enhomes-Backend/
├── controller/            # Route handlers and business logic
├── model/                 # Data models
├── index.js               # App entry point
├── swagger.js             # Swagger config
├── swagger_output.json    # Generated API docs
├── package.json           # Dependencies
└── Procfile               # Heroku deployment config
```

## Related Repositories

| Repo | Description |
|------|------------|
| [Enhomes](https://github.com/Pari4113/Enhomes) | Android (Java) frontend client for the Enhomes platform |

## License

This project is for educational and portfolio purposes.
