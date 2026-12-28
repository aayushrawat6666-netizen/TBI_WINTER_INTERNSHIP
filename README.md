# Campus Lost and Found Portal

A web-based platform designed for a college campus to help students report, search for, and recover lost belongings. Students can publish lost or found item reports, browse listings, and submit claim requests. Claimants can track whether a request is pending, approved, or rejected.

> **Project status:** Initial development. The first milestone is the core lost/found reporting and claim-management workflow. AI-powered matching is planned after these core features are implemented and tested.

## Problem Statement

Lost-item information on campus is often shared through informal messages or word of mouth. These updates can be difficult to search, organise, and follow up. This portal provides one central place for students to report lost and found belongings and manage claims.

## Planned Features

### Core features — build these first
- Student registration and login.
- Create lost-item and found-item reports.
- Add an item title, description, category, date, campus location, and photograph.
- Browse, search, and filter item listings.
- Submit a claim request for a found item.
- Track claim status: `pending`, `approved`, or `rejected`.
- Allow the report owner to review and update claim requests.

### AI feature — later milestone
- Compare descriptions of lost items with found-item reports.
- Suggest possible matches to help students find relevant listings.
- Display suggestions for users to review; AI suggestions should not automatically approve ownership claims.

## Technology Stack

The proposed stack is:

- **Frontend:** React.js
- **Backend:** Node.js and Express.js
- **Database:** MongoDB
- **AI matching:** An AI API, to be integrated after the core workflow is complete
- **Version control:** Git and GitHub

The stack and implementation details may be updated as development progresses.

## Getting Started

The following steps are a planned setup for the proposed MERN stack. They will apply once the corresponding application files have been added to this repository.

### Prerequisites
- Node.js and npm
- MongoDB (local installation or a MongoDB Atlas database)
- Git

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-github-username>/<your-repository-name>.git
   cd <your-repository-name>
   ```

2. Install the frontend and backend dependencies after those folders and their `package.json` files have been created:

   ```bash
   cd client
   npm install
   ```

   ```bash
   cd ../server
   npm install
   ```

3. Create a `.env` file in the backend folder. Keep secret values out of GitHub:

   ```env
   PORT=5000
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=replace_with_a_long_random_secret
   ```

4. Start the backend and frontend using the scripts defined in their respective `package.json` files. The exact commands will be documented here when the project setup is finalised.

## Planned Data Models

| Model | Example fields |
|---|---|
| User | name, email, passwordHash, createdAt |
| Item | type, title, description, category, date, location, photoUrl, status, reportedBy, createdAt |
| Claim | item, requestedBy, message, status, createdAt |

Passwords should be stored as secure hashes, never as plain text. Item and claim records should reference the relevant user IDs.

## Planned API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/api/items` | Create a lost or found report |
| `GET` | `/api/items` | List reports and support filters |
| `GET` | `/api/items/:id` | View a report |
| `PATCH` | `/api/items/:id` | Edit a report or update its status |
| `POST` | `/api/items/:id/claims` | Submit a claim request |
| `GET` | `/api/claims/mine` | View the signed-in user's claims |
| `PATCH` | `/api/claims/:id` | Approve or reject a claim |

These endpoints are planned and should not be considered implemented until they are available in the application.

## Development Roadmap

1. Set up the repository and application structure.
2. Build student registration and login.
3. Implement lost and found item reports.
4. Add listing, search, and filtering.
5. Implement claim requests and claim-status tracking.
6. Test the complete core workflow.
7. Integrate AI-powered item matching.
8. Test, document, and deploy the application.

## Repository

After creating the public GitHub repository, add or share its URL here:

`https://github.com/<your-github-username>/<your-repository-name>`

## Contributing

This is an internship project. Development progress, issues, and improvements will be tracked through Git commits and the GitHub repository.
