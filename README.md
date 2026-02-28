# SMARTREACH+

SMARTREACH+ is a full-stack application that combines a Vite + React frontend with a Node.js + Express backend. This project aims to provide a platform for various functionalities, including a login system, dashboard, resume builder, chatbot, and cold email generation.

## Project Structure

```
smartreach-plus
├── frontend
│   ├── src
│   │   ├── pages
│   │   │   ├── Login.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── ResumeBuilder.jsx
│   │   │   ├── Chatbot.jsx
│   │   │   └── ColdEmail.jsx
│   │   ├── components
│   │   │   ├── VideoBackground.jsx
│   │   │   └── MouseGlow.jsx
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── public
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   └── index.html
├── backend
│   ├── server.js
│   ├── pixel.png
│   └── package.json
└── README.md
```

## Frontend Setup

1. Navigate to the `frontend` directory.
2. Install dependencies:
   ```
   npm install
   ```
3. Start the development server:
   ```
   npm run dev
   ```
4. The frontend will be available at `http://localhost:5173`.

### Frontend Features

- **Routing**: The application uses `react-router-dom` for navigation between pages.
- **Pages**: Includes Login, Dashboard, Resume Builder, Chatbot, and Cold Email pages.
- **Styling**: Tailwind CSS is used for styling the application.

## Backend Setup

1. Navigate to the `backend` directory.
2. Install dependencies:
   ```
   npm install
   ```
3. Start the server:
   ```
   node server.js
   ```
4. The backend will be available at `http://localhost:4000`.

### Backend Features

- **API Endpoints**:
  - `GET /`: A test route to verify the server is running.
  - `POST /api/generate-email`: Generates a simple cold email template with a tracking ID.
  - `GET /track/open/:id`: Returns a 1px transparent PNG for tracking email opens.
  - `POST /api/hash`: Returns a SHA256 hash for authenticity verification.

## Contributing

Feel free to fork the repository and submit pull requests for any improvements or features you would like to add.

## License

This project is open-source and available under the MIT License.