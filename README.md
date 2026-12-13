# Builder AI – AI-Powered Website Builder

Builder AI is an AI-powered website builder that transforms natural-language prompts into React applications. It uses OpenRouter AI to generate project structures, create source-code files, and modify existing projects based on user instructions.

## Features

- **AI Website Generation:** Generate React websites using simple text prompts.
- **AI Code Generation:** Automatically create project structures and individual source-code files.
- **Project Revision:** Update, add, and delete project files using natural-language instructions.
- **User Authentication:** Secure login and registration using JWT and HTTP-only cookies.
- **Project Management:** Create, view, update, and manage generated projects.
- **Code Validation:** Includes validation and retry mechanisms to improve code-generation reliability.

## Tech Stack

**Frontend:**
- React.js
- Tailwind CSS
- JavaScript

**Backend:**
- Node.js
- Express.js
- MongoDB
- Mongoose

**AI Integration:**
- OpenRouter AI
- AI SDK
- Zod

## Project Structure

```text
Builder-AI/
├── client/
│   ├── src/
│   └── package.json
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   └── server.js
│
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/zaheer3011/Builder-AI
cd Builder-AI
```

### 2. Install Dependencies

Install frontend dependencies:

```bash
cd client
npm install
```

Install backend dependencies:

```bash
cd ../server
npm install
```

### 3. Configure Environment Variables

Create a `.env` file inside your backend directory:

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
ORIGIN=http://localhost:5173

OPENROUTER_API_KEY=your_openrouter_api_key
OPENROUTER_MODEL=your_openrouter_model
```

Never commit your actual API keys, database credentials, or secrets to GitHub.

### 4. Run the Application

Start the backend:

```bash
cd server
npm run server
```

Start the frontend in another terminal:

```bash
cd client
npm run dev
```

Open the local URL provided by Vite in your browser.

## Future Improvements

- Add more AI model options.
- Improve generated code quality and error handling.
- Add project templates and customization options.
- Support website deployment and publishing.

## Author

**Zaheer Ahmed**

