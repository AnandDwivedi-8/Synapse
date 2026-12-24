# Synapse

[![MIT License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Node.js](https://img.shields.io/badge/node.js-18+-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/react-18-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![MongoDB](https://img.shields.io/badge/mongodb-4.4+-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)

Synapse is a full-stack social media application inspired by Instagram. It includes profiles, photo posts, interactions, direct messages, real-time presence, and a responsive light/dark interface.
## Project's Demo Video 
Link - https://drive.google.com/file/d/13Y-sgTmrW6JYLf7F4e7BpZuhYEVrNfGj/view?usp=sharing
## Features

- User registration and login with JWT authentication
- Create, edit, and delete posts
- Image uploads through Cloudinary
- Likes and comments
- Follow and unfollow users
- Suggested users and searchable profiles
- Real-time direct messaging with Socket.IO
- Message editing, deletion, and emoji reactions
- AES-encrypted message storage
- Online user presence
- Responsive UI with light and dark themes

## Tech Stack

| Area | Technologies |
| --- | --- |
| Frontend | React 18, Vite, Redux Toolkit, React Router, Tailwind CSS, Radix UI, Socket.IO Client |
| Backend | Node.js, Express, MongoDB, Mongoose, Socket.IO |
| Authentication | JWT, HTTP cookies |
| Media | Cloudinary, Multer, Sharp |
| Messaging | CryptoJS AES encryption |

## Project Structure

```text
Synapse/
├── backend/
│   ├── controllers/       # User, post, and message request handlers
│   ├── middlewares/       # Authentication and upload middleware
│   ├── models/            # Mongoose models
│   ├── routes/            # Express API routes
│   ├── socket/            # Socket.IO server
│   └── utils/             # Database, Cloudinary, and encryption helpers
├── frontend/
│   └── src/
│       ├── components/    # Pages and reusable UI
│       ├── context/       # Theme provider
│       ├── hooks/         # API and real-time data hooks
│       ├── lib/           # Axios and utility configuration
│       └── redux/         # Application state
├── package.json           # Backend dependencies and scripts
└── README.md
```

## Prerequisites

- Node.js 18 or newer
- npm
- MongoDB running locally or a MongoDB Atlas connection string
- A Cloudinary account for image uploads

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/AnandDwivedi-8/Synapse.git
cd Synapse
```

### 2. Install dependencies

```bash
npm install
npm install --prefix frontend
```

### 3. Configure the environment

Create `.env` in the repository root:

```env
MONGO_URI=mongodb://127.0.0.1:27017/synapse
PORT=8000
SECRET_KEY=replace_with_a_long_random_secret
ENCRYPTION_KEY=replace_with_a_different_long_random_secret
URL=http://localhost:5173

CLOUD_NAME=your_cloudinary_cloud_name
API_KEY=your_cloudinary_api_key
API_SECRET=your_cloudinary_api_secret
```

For MongoDB Atlas, replace `MONGO_URI` with your Atlas connection string.

> Never commit real secrets or `.env` files. Use strong, unique values for `SECRET_KEY` and `ENCRYPTION_KEY`.

### 4. Start MongoDB

Start your local MongoDB service before running the application. If MongoDB is not installed, use MongoDB Atlas or install MongoDB Community Server.

### 5. Start the application

Run the backend:

```bash
npm run dev
```

In a second terminal, run the frontend:

```bash
npm run dev --prefix frontend
```

Open [http://localhost:5173](http://localhost:5173). The API and Socket.IO server run on [http://localhost:8000](http://localhost:8000).

## Optional Test Accounts

The repository includes a script that creates local demo accounts:

```bash
node backend/create-test-users.js
```

Example account:

```text
Email: john@gmail.com
Password: password123
```

The script does not overwrite existing accounts with the same email.

## Available Commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the backend with Nodemon |
| `npm start` | Start the backend |
| `npm run build` | Install dependencies and build the frontend |
| `npm run dev --prefix frontend` | Start the Vite development server |
| `npm run build --prefix frontend` | Create a production frontend build |
| `npm run lint --prefix frontend` | Run frontend ESLint checks |

## API Routes

| Base route | Purpose |
| --- | --- |
| `/api/v1/user` | Signup, login, logout, profiles, follow, and search |
| `/api/v1/post` | Create, read, update, like, and comment on posts |
| `/api/v1/message` | Conversations and real-time message operations |

## Production Build

Build the frontend and start the combined Express application:

```bash
npm run build
npm start
```

The backend serves `frontend/dist` when it is running. Configure hosting-specific environment variables on the server and update the frontend API and Socket.IO URLs for your deployed domain.

## Troubleshooting

- **MongoDB connection fails:** Verify `MONGO_URI`, confirm that MongoDB or Atlas is reachable, and check credentials.
- **Port 8000 or 5173 is already in use:** Stop the conflicting process or change `PORT`; keep the frontend API URLs synchronized.
- **Login or authentication fails:** Recreate the `.env` values, restart the backend, and clear browser cookies and local storage.
- **Image upload fails:** Confirm the Cloudinary `CLOUD_NAME`, `API_KEY`, and `API_SECRET` values.
- **Frontend cannot reach the backend:** Confirm the backend is running on port `8000` and that `frontend/src/lib/axios.js` uses the same URL.
- **Socket connection fails:** Confirm `URL=http://localhost:5173` in the backend `.env` and restart the server.

## Contributing

Contributions are welcome. Fork the repository, create a feature branch, keep changes focused, and open a pull request with a clear description and testing notes.

## License

Licensed under the [MIT License](LICENSE).
