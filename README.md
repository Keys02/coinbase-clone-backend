# Coinbase Clone Backend

This repository holds the server-side implementation for the Coinbase clone project.

## Links

* **Frontend Repository (GitHub)**: [https://github.com/Keys02/coinbase-clone-frontend](https://github.com/Keys02/coinbase-clone-frontend)
* **Live Backend API**: [https://chris10957271-crypto-app-api.onrender.com](https://chris10957271-crypto-app-api.onrender.com)
* **Live Frontend Application**: [https://chris10957271.netlify.app/](https://chris10957271.netlify.app/)

## How It Works

The backend is developed with **Node.js** and **Express.js**, delivering a RESTful API that powers the Coinbase Clone project.

### Core Technologies & Functionality

* **Database**: The application relies on **MongoDB**, integrated through **Mongoose**, to handle and securely store its data.
* **Authentication**: User authentication is managed using **JSON Web Tokens (JWT)**, with **bcryptjs** ensuring passwords are safely hashed.
* **Routing**:

  * `/api/auth`: Responsible for user signup, login, and issuing authentication tokens.
  * `/api/crypto`: Handles all cryptocurrency-related operations and endpoints.
* **Security & Setup**: **CORS** is configured to enable smooth communication with the frontend, while **dotenv** is used to manage environment variables securely.

### Running Locally

To run the project on your machine, create a `.env` file containing your `MONGODB_URI` and JWT secret, install the required dependencies using `npm install`, and start the development server with `npm run dev`.
