# 🧠 cortexAI — Your Intelligent Multi-Agent AI Workspace

<p align="center">
  <strong>An advanced AI-powered workspace built with the MERN stack, microservices architecture, and multi-agent AI workflows.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img src="https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
</p>

---

## 📌 Overview

**cortexAI** is an AI-powered conversational platform designed to bring multiple specialized AI capabilities into one unified workspace.

Instead of relying on a single general-purpose chatbot, cortexAI uses a multi-agent architecture in which specialized agents handle different tasks, including general conversations, coding assistance, image analysis, PDF processing, presentation generation, and web search.

The platform combines a React-based frontend with a Node.js and Express.js microservices backend. LangGraph coordinates AI workflows, while Redis, MongoDB, and Firebase support session management, data persistence, and authentication.

The goal is to build an intelligent workspace where users can interact with AI, upload files, generate useful outputs, and manage conversations through a responsive interface.

---

## 📸 Project Screenshots

Explore the major features and capabilities of cortexAI.

### 1. AI Chat Interface
The main conversational workspace with multiple specialized AI agents.

![Chat Interface](assets/chat-interface.bmp)

### 2. Billing & Subscription
Credit-based billing system with subscription plans and payment integration.

![Billing Service](assets/billing.bmp)

### 3. AI Coding & Live Preview
AI-powered coding assistance with code generation and preview capabilities.

![Coding Preview](assets/coding-preview.bmp)

### 4. AI Image Generation
Generate AI-powered images using the image generation workflow.

![Image Generation](assets/image-generation.bmp)

### 5. AI PowerPoint Generation
Create AI-powered PowerPoint presentations.

![PPT Generation](assets/ppt-generation.bmp)

### 6. AI PDF Generation
Generate PDF documents through the AI-powered document workflow.

![PDF Generation](assets/pdf-generation.bmp)

---

## ✨ Key Features

### 🤖 Multi-Agent AI System

cortexAI provides multiple specialized AI agents:

| Agent | Function |
|---|---|
| Auto Agent | Automatically determines the appropriate agent for a request |
| Chat Agent | Handles general-purpose AI conversations |
| Coding Agent | Assists with programming, debugging, and code-related questions |
| Vision Agent | Analyzes uploaded images and answers visual questions |
| PDF Agent | Processes PDF documents and extracts relevant information |
| PPT Agent | Supports AI-powered presentation generation |
| Search Agent | Handles web-search-oriented queries |

### 💬 AI Chat Workspace
- Interactive AI-powered conversations.
- Create and manage multiple conversations.
- Persistent conversation history.
- Dynamic conversation titles.
- Real-time message updates.
- Organized chat sidebar.
- Support for different AI agents.

### 📎 File Upload and Analysis
- Upload files through the chat interface.
- Image analysis using vision-capable AI models.
- PDF document processing.
- Context-aware document interaction.
- AI-generated artifacts.

### 🧩 AI Workflow Orchestration
- LangGraph-based agent workflows.
- Specialized processing nodes.
- Automatic request routing.
- Modular agent architecture.
- Dedicated processing paths for different tasks.

### 🔐 Authentication and Session Management
- Firebase-based authentication.
- Protected backend routes.
- HTTP-only authentication cookies.
- Redis-backed session management.
- User-specific conversations and data.

### 📱 Responsive User Interface
- React-based interface.
- Redux Toolkit for centralized state management.
- Responsive sidebar.
- Mobile-friendly navigation.
- Artifact viewing interface.
- Tailwind CSS styling.

### 💳 Credit-Based Billing
- Credit-based usage model.
- Multiple subscription plans.
- Razorpay payment integration.
- Backend billing service.

---

## 🏗️ System Architecture

cortexAI follows a **microservices architecture** to separate authentication, conversations, AI processing, billing, and API routing.

```mermaid
flowchart TD
    U[User] --> F[React Frontend]

    F --> G[API Gateway :8000]

    G --> A[Auth Service :8001]
    G --> C[Chat Service :8002]
    G --> AG[Agent Service :8003]
    G --> B[Billing Service]

    A --> R[(Redis)]
    A --> M[(MongoDB)]

    C --> M
    AG --> LG[LangGraph AI Workflows]

    LG --> CHAT[Chat Agent]
    LG --> CODE[Coding Agent]
    LG --> VIS[Vision Agent]
    LG --> PDF[PDF Agent]
    LG --> PPT[PPT Agent]
    LG --> SEARCH[Search Agent]

    AG --> LLM[LLM Providers]
    AG --> Q[Vector Database / RAG]

    B --> RP[Razorpay]
```

### Backend Microservices

| Service | Port | Responsibility |
|---|---:|---|
| Gateway Service | 8000 | Central API entry point and request routing |
| Auth Service | 8001 | Authentication and user sessions |
| Chat Service | 8002 | Conversation and message management |
| Agent Service | 8003 | AI agents and LangGraph workflows |
| Billing Service | Configurable | Credits, plans, and payments |

### Why Microservices?

Separating backend functionality into independent services provides:

- Better separation of concerns.
- Easier debugging and maintenance.
- Independent service development.
- Improved scalability.
- Easier containerization and deployment.
- More flexibility when adding new AI capabilities.

---

## 🛠️ Technology Stack

### Frontend

| Technology | Purpose |
|---|---|
| React.js | Component-based user interface |
| Vite | Frontend development and build tooling |
| Redux Toolkit | Global state management |
| Tailwind CSS | Responsive styling |
| Axios | HTTP communication |
| Firebase | Authentication integration |
| Lucide React | Icons |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | REST API development |
| MongoDB | Persistent application data |
| Redis | Session and caching infrastructure |
| Multer | File upload handling |
| Firebase Admin | Backend authentication verification |
| Express HTTP Proxy | API gateway routing |

### AI and LLM Integration

| Technology | Purpose |
|---|---|
| LangChain | LLM integration and message handling |
| LangGraph | Multi-agent workflow orchestration |
| Groq | LLM inference |
| OpenRouter | Access to supported language models |
| Google GenAI | Generative AI and image-related capabilities |
| Qdrant | Vector database integration for retrieval workflows |

### DevOps and Cloud

| Technology | Purpose |
|---|---|
| Docker | Containerization |
| Amazon ECR | Container image registry |
| Amazon ECS | Container orchestration |
| Application Load Balancer | Backend traffic distribution |
| Amazon ElastiCache | Managed Redis infrastructure |
| AWS CloudFront | Planned content delivery integration |
| Git & GitHub | Version control |

### Payment Integration

- Razorpay for payment processing.
- Credit-based subscription plans.

---

## 📂 Project Structure

The project is organized into separate frontend and backend directories.

```text
cortexAI/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── features/
│   │   ├── redux/
│   │   ├── pages/
│   │   ├── firebase/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── gateway/
│   │   ├── config/
│   │   ├── middleware/
│   │   ├── routes/
│   │   ├── server.js
│   │   └── package.json
│   │
│   ├── services/
│   │   ├── auth/
│   │   ├── chat/
│   │   ├── agent/
│   │   └── billing/
│   │
│   ├── shared/
│   │   └── redis/
│   │
│   ├── docker-compose.yml
│   └── ...
│
└── README.md
```

*Note: This is a high-level representation. Individual service directories contain their own routes, controllers, configurations, and supporting modules.*

---

## ⚙️ Getting Started

Follow these steps to run cortexAI locally.

### 1. Prerequisites

Install the following:

- Node.js
- npm
- Git
- Docker Desktop
- MongoDB
- Redis

You will also need credentials for the external services you intend to use, such as Firebase, your selected LLM providers, and Razorpay if testing payments.

### 2. Clone the Repository

```bash
git clone https://github.com/ravimaurya26/cortexAI.git

cd cortexAI
```

### 3. Install Frontend Dependencies

```bash
cd frontend

npm install
```

### 4. Configure Frontend Environment Variables

Create a `.env` file inside the frontend directory.

```env
VITE_SERVER_URL=http://localhost:8000
```

Configure the Firebase client settings required by your application.

### 5. Install Backend Dependencies

Open a separate terminal:

```bash
cd backend
```

Install dependencies inside the gateway and each microservice directory using npm.

For example:

```bash
cd gateway
npm install
```

Repeat for the auth, chat, agent, and billing services.

### 6. Configure Backend Environment Variables

Create the required `.env` files for the individual services.

Configure the following settings according to the service:

| Configuration | Purpose |
|---|---|
| MongoDB URI | Database connection |
| Redis URL / Host | Redis connection |
| Firebase credentials | Authentication |
| Groq API key | LLM integration |
| OpenRouter API key | Model access |
| Google AI API key | Google GenAI integration |
| Qdrant URL and API key | Vector database |
| Razorpay credentials | Payment integration |
| Gateway service URLs | Internal microservice communication |
| Cookie and session settings | Authentication sessions |

**Important:** Use your actual environment variable names from the service configuration files. Never commit `.env` files, API keys, Firebase private keys, or payment credentials to GitHub.

### 7. Start Redis

If using Docker for Redis:

```bash
docker run -d --name cortexai-redis -p 6379:6379 redis:latest
```

Alternatively, use your existing Redis installation or Docker Compose configuration.

### 8. Start Backend Microservices

Start each service in a separate terminal.

Example:

```bash
# Terminal 1 - Gateway
cd backend/gateway
npm run dev
```

```bash
# Terminal 2 - Auth
cd backend/services/auth
npm run dev
```

```bash
# Terminal 3 - Chat
cd backend/services/chat
npm run dev
```

```bash
# Terminal 4 - Agent
cd backend/services/agent
npm run dev
```

```bash
# Terminal 5 - Billing
cd backend/services/billing
npm run dev
```

Ensure that the scripts and environment configurations match each service's `package.json`.

### 9. Start Frontend

Open another terminal:

```bash
cd frontend

npm run dev
```

Open the development URL:

```text
http://localhost:5173
```

The frontend communicates with the backend through the API Gateway on port `8000`.

---

## 🔌 API Architecture

The API Gateway acts as the central entry point for frontend requests.

Instead of communicating directly with every backend service, the frontend sends requests through the gateway.

### Main API Routes

| Endpoint | Method | Responsibility |
|---|---|---|
| `/api/chat/create-conversation` | POST | Create a conversation |
| `/api/chat/getConversation` | GET | Retrieve conversations |
| `/api/chat/updateConversation` | POST | Update conversation details |
| `/api/chat/saveMessage` | POST | Save a message |
| `/api/chat/getMessage/:conversationId` | GET | Retrieve conversation messages |
| `/api/agent/chat` | POST | Send prompts to the AI agent system |
| `/api/billing/create` | POST | Create a payment or billing order |

Authentication routes are also handled through the gateway.

*The exact request bodies, response formats, and authentication requirements are defined in the individual service implementations.*

---

## 🧠 How the AI Agent System Works

One of the central components of cortexAI is its multi-agent AI architecture.

When a user sends a prompt, the request reaches the Agent Service.

The LangGraph workflow processes the request and determines which specialized node should handle it.

### Workflow

```mermaid
flowchart TD
    A[User Prompt] --> B[Agent Service]
    B --> C[LangGraph Workflow]
    C --> D{Agent Router}

    D -->|General Query| E[Chat Agent]
    D -->|Programming| F[Coding Agent]
    D -->|Image Upload| G[Vision Agent]
    D -->|PDF Upload| H[PDF Agent]
    D -->|Presentation| I[PPT Agent]
    D -->|Web Search| J[Search Agent]

    E --> K[LLM Processing]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K

    K --> L[AI Response / Artifact]
    L --> M[Frontend]
```

The Auto Agent helps route requests to the appropriate specialized workflow.

This modular approach makes it easier to extend cortexAI with additional agents and tools.

---

## ☁️ AWS Deployment Architecture

cortexAI is being prepared for deployment using AWS infrastructure.

### Current Deployment Architecture

| AWS Service | Usage |
|---|---|
| Amazon ECS | Backend microservices |
| Amazon ECR | Docker image storage |
| Application Load Balancer | Backend entry point |
| Amazon ElastiCache | Managed Redis |
| Amazon CloudFront | Planned CDN integration |
| Amazon S3 | Planned static frontend hosting |

### Deployment Flow

```mermaid
flowchart TD
    U[Users] --> CF[CloudFront - Planned]
    CF --> S3[S3 - React Frontend]

    U --> ALB[Application Load Balancer]
    ALB --> ECS[Amazon ECS]

    ECS --> G[Gateway Service]
    G --> AUTH[Auth Service]
    G --> CHAT[Chat Service]
    G --> AGENT[Agent Service]
    G --> BILL[Billing Service]

    AUTH --> REDIS[ElastiCache Redis]
    CHAT --> DB[(MongoDB)]
    AGENT --> AI[AI Providers]
```

### Docker and ECR

Each backend microservice can be packaged into a Docker image and pushed to Amazon ECR.

Example:

```bash
docker build -t auth-service:latest .
```

Tag the image:

```bash
docker tag auth-service:latest \
442189079033.dkr.ecr.ap-southeast-2.amazonaws.com/auth-service:latest
```

Authenticate with ECR:

```bash
aws ecr get-login-password --region ap-southeast-2 | docker login --username AWS --password-stdin 442189079033.dkr.ecr.ap-southeast-2.amazonaws.com
```

Push the image:

```bash
docker push 442189079033.dkr.ecr.ap-southeast-2.amazonaws.com/auth-service:latest
```

Repeat the process for the other backend services.

**Deployment region:** Asia Pacific (Sydney) — `ap-southeast-2`.

---

## 🔒 Security Considerations

Security is an important part of the cortexAI architecture.

- Use environment variables for sensitive configuration.
- Never expose API keys in frontend code.
- Use HTTP-only cookies for authentication sessions.
- Protect private API endpoints with authentication middleware.
- Validate uploaded files and restrict upload sizes.
- Configure appropriate CORS policies.
- Use secure HTTPS connections in production.
- Restrict IAM permissions according to least-privilege principles.
- Never commit credentials or private keys to GitHub.

---

## 🚀 Future Improvements

Planned areas of development include:

- [ ] Complete AWS production deployment.
- [ ] Configure CloudFront and custom domain integration.
- [ ] Improve AI agent routing and workflow reliability.
- [ ] Expand PDF-based RAG capabilities.
- [ ] Add more specialized AI agents.
- [ ] Improve streaming AI responses.
- [ ] Enhance monitoring and centralized logging.
- [ ] Add automated testing.
- [ ] Optimize API performance and caching.
- [ ] Improve production security and scalability.

---

## 🎯 Project Goals

cortexAI is built to explore and implement practical concepts in modern software engineering and AI development.

Key learning and engineering areas include:

- Full-stack application development.
- Microservices architecture.
- REST API design.
- Authentication and session management.
- Redux-based state management.
- AI agent orchestration using LangGraph.
- LLM and multimodal AI integration.
- Retrieval-Augmented Generation (RAG).
- Docker containerization.
- AWS cloud deployment.

---

## 👨‍💻 Developer

**Ravi Maurya**

B.Tech Computer Science & Engineering

Interested in Software Development, Full-Stack Engineering, AI Agents, LLM Applications, and Problem Solving.

### Connect With Me

- GitHub: [ravimaurya26](https://github.com/ravimaurya26)
- LinkedIn: [Ravi Maurya](https://linkedin.com/in/ravi-maurya-b80a93303/)
- LeetCode: [ravimaurya186](https://leetcode.com/u/ravimaurya186/)

---

## ⭐ Support

If you find cortexAI interesting, consider giving the repository a star ⭐.

Your feedback and suggestions are always welcome.

---

<p align="center">
  <strong>cortexAI — One Workspace. Multiple AI Agents. Smarter Workflows.</strong>
</p>
