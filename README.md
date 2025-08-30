# 💬 Chat AI App

## Overview
A modern AI-powered chat application that combines **real-time messaging**, **AI writing assistance**, and **web search capabilities**. This project demonstrates a full-stack architecture with **Stream Chat**, **OpenAI**, and **Tavily API**, providing an intelligent collaboration tool for content creation, research, and communication.

---

## 🚀 Features

- **Real-time Chat** – Seamless messaging powered by [GetStream.io](https://getstream.io)
- **AI Assistant** – OpenAI GPT integration for intelligent responses
- **Web Search** – Live search using Tavily API for up-to-date info
- **Modern UI** – React + Tailwind CSS with dark/light theme
- **Writing Prompts** – Pre-built categories for content, business, and creative tasks
- **Agent System** – Dynamic AI agent lifecycle management
- **Authentication** – Secure JWT-based login
- **Responsive Design** – Mobile-first with accessibility in mind

---

## 🏗️ Architecture

### Backend (`nodejs-ai-assistant/`)
- Node.js + Express server
- Stream Chat server integration
- OpenAI API for AI assistant
- Tavily API for web search
- Agent lifecycle management

### Frontend (`react-stream-ai-assistant/`)
- React + TypeScript
- Stream Chat React components
- Tailwind CSS + shadcn/ui for UI
- Vite for fast builds

---

## 📋 Prerequisites
- Node.js 20+
- npm or yarn
- GetStream.io account
- OpenAI API account
- Tavily API account

---

## ⚙️ Setup Instructions

### 1. Clone the Repository
```bash
git clone <your-repository-url>
cd chat-ai-app
```

### 2. Backend Setup
```bash
cd nodejs-ai-assistant
npm install
cp .env.example .env
```

Update `.env` with:
```env
STREAM_API_KEY=your_stream_api_key
STREAM_API_SECRET=your_stream_api_secret
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
```

### 3. Frontend Setup
```bash
cd ../react-stream-ai-assistant
npm install
cp .env.example .env
```

Update `.env` with:
```env
VITE_STREAM_API_KEY=your_stream_api_key
VITE_BACKEND_URL=http://localhost:3000
```

---

## 🚀 Running the Application

Start backend:
```bash
cd nodejs-ai-assistant
npm run dev
```
Runs on `http://localhost:3000`

Start frontend:
```bash
cd react-stream-ai-assistant
npm run dev
```
Runs on `http://localhost:8080`

---

## 📡 API Endpoints

- `GET /` – Server status
- `POST /start-ai-agent` – Start AI agent
- `POST /stop-ai-agent` – Stop AI agent
- `GET /agent-status` – Check AI agent state
- `POST /token` – Generate user token

---

## 🤖 AI Agent System
- **Creation** – Agent initialized per channel
- **Initialization** – AI + web search setup
- **Message Handling** – Processes and responds to users
- **Cleanup** – Auto-disposal after inactivity

Capabilities:
- Content writing
- Research with live web results
- Context-aware conversations
- Customizable prompts

---

## 🎨 UI Components
- **Tailwind CSS** + **shadcn/ui** for styling
- **Radix UI** for accessibility
- **Lucide Icons** for visuals
- Dark/light theme support

---

## 🔒 Security Features
- JWT authentication
- Environment variable configs
- CORS enabled
- Token expiration & refresh
- Input validation

---

## 🚀 Deployment

Backend:
```bash
npm run start
```

Frontend:
```bash
npm run build
```
Deploy `dist/` folder to hosting provider.

---

## 📚 Tech Stack

**Backend:** Node.js, Express, Stream Chat, OpenAI, Tavily, TypeScript  
**Frontend:** React, TypeScript, Vite, Tailwind CSS, Stream Chat React, Radix UI

---

## 🤝 Contributing
1. Fork this repo
2. Create a feature branch
3. Make changes
4. Submit a PR

---

## 📄 License
MIT License

---

## 👤 About This Project
This app demonstrates how to combine **real-time chat**, **AI writing assistance**, and **web search** into a single collaboration platform. It showcases **full-stack development skills**, API integration, and modern UI/UX practices.
