# Smart Triage

## 📌 Project Overview

Smart Triage is a full-stack healthcare triage application that helps assess patient urgency using structured clinical inputs and uploaded EHR text. The project combines a React client, a Node.js/Express backend, MongoDB for persistence, and OpenAI-powered reasoning to generate triage recommendations, risk levels, department assignments, and dashboard analytics.

## 🚀 Features

- Patient intake form for manual clinical data entry
- Support for uploading `.txt` and `.pdf` EHR documents
- PDF text extraction in the client
- AI-assisted triage analysis using clinical inputs and EHR content
- Risk level, triage priority, severity score, and vital stability assessment
- Primary and secondary department recommendation
- Storage of triage records in MongoDB
- Dashboard with patient statistics, department load, and severity trends
- Recent assessments table for quick review

## 🛠️ Technologies Used

### Frontend

- React
- Vite
- Axios
- React Chart.js 2
- Chart.js
- Tailwind CSS
- PDF.js

### Backend

- Node.js
- Express
- Mongoose
- MongoDB
- OpenAI API
- dotenv
- cors

## 📂 Project Structure

```text
smart-triage/
├── client/
│   ├── public/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── FormPage.jsx
│   │   │   └── ResultPage.jsx
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── server/
│   ├── models/
│   │   └── Patient.js
│   ├── routes/
│   │   └── triage.js
│   ├── package.json
│   └── server.js
└── README.md
```

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/Meghana993-0PP/smart-triage.git
cd smart-triage
```

### 2. Install frontend dependencies

```bash
cd client
npm install
```

### 3. Install backend dependencies

```bash
cd ../server
npm install
```

### 4. Configure environment variables

Create a `.env` file inside the `server/` directory and add:

```env
PORT=5000
MONGO_URL=your_mongodb_connection_string
OPENAI_API_KEY=your_openai_api_key
```

## ▶️ How to Run the Project

### Start the backend

```bash
cd server
npm run dev
```

### Start the frontend

Open a new terminal and run:

```bash
cd client
npm run dev
```

After that, open the local Vite URL shown in the terminal, usually:

```text
http://localhost:5173
```

## 🎯 Project Objective

The objective of Smart Triage is to support faster and more structured patient prioritization by combining clinical input data, extracted EHR content, and AI-assisted reasoning. It is designed as a decision-support system for triage workflows, dashboard monitoring, and patient risk visibility.

## 📌 Note

- This project is intended as an AI-assisted support tool and should not replace licensed medical judgment.
- The frontend currently communicates with the deployed API endpoint configured in the client code.
- Make sure MongoDB and OpenAI credentials are configured correctly before running the backend.
