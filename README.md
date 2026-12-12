# YouTube RAG AI Assistant

An AI-powered chatbot that allows users to ask questions about YouTube videos and receive context-aware answers based on their transcripts.

The application uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant transcript segments and generate answers using Google's Gemini models.

## Features

- **YouTube Video Q&A:** Ask questions about the content of YouTube videos.
- **Transcript Extraction:** Extracts video transcripts for processing.
- **Retrieval-Augmented Generation:** Retrieves relevant transcript chunks before generating answers.
- **Semantic Search:** Uses Gemini embeddings and FAISS for similarity-based retrieval.
- **Video Caching:** Stores vector indexes in memory to avoid repeated processing during the same server session.
- **Markdown Responses:** Displays formatted AI-generated answers.

## Tech Stack

**Frontend**
- React.js
- TypeScript
- Vite
- Axios
- React Markdown

**Backend**
- Node.js
- Express.js
- TypeScript

**AI and Retrieval**
- Google Gemini
- Gemini Embeddings
- LangChain Text Splitters
- FAISS Vector Search
- YouTube Transcript Extraction

## Architecture and Workflow

1. The user submits a YouTube URL and a question through the React interface.
2. The Express backend receives the request.
3. The application extracts the video's transcript.
4. The transcript is divided into smaller, overlapping chunks.
5. Gemini embeddings convert the chunks into numerical vectors.
6. FAISS performs similarity search to retrieve the most relevant chunks.
7. The retrieved context and user question are sent to Gemini.
8. Gemini generates a context-based answer, which is returned to the frontend.

## Project Structure

```text
YT-rag-ai-assistant/
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   │   └── transcript.routes.ts
│   │   ├── services/
│   │   │   ├── transcript.service.ts
│   │   │   ├── chunk.service.ts
│   │   │   ├── embedding.service.ts
│   │   │   └── vectorstore.service.ts
│   │   └── server.ts
│   ├── package.json
│   └── tsconfig.json
│
├── frontend/
│   ├── src/
│   │   ├── services/
│   │   │   └── api.ts
│   │   ├── App.tsx
│   │   └── main.tsx
│   └── package.json
│
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Node.js
- npm
- Google Gemini API key

### 1. Clone the repository

```bash
git clone https://github.com/karan059/YT-rag-ai-assistant.git

cd YT-rag-ai-assistant
```

### 2. Configure the backend

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` directory:

```env
GEMINI_API_KEY=your_gemini_api_key
```

### 3. Configure the frontend

Open a separate terminal from the project root:

```bash
cd frontend
npm install
```

Create a `.env` file inside the `frontend` directory:

```env
VITE_API_BASE_URL=http://localhost:5000
```

### 4. Run the application

**Start the backend:**

From the `backend` directory:

```bash
npm run dev
```

**Start the frontend:**

From the `frontend` directory, in another terminal:

```bash
npm run dev
```

Open the local URL displayed by Vite in your browser.

## Security

- Store API keys in environment variables.
- Never commit `.env` files or expose API keys publicly.
- Use `.env.example` files to document required environment variables without exposing secrets.

## Future Improvements

- Persistent vector storage.
- Chat history and conversation management.
- Improved retrieval and answer quality.
- Transcript references and timestamps.
- Application deployment.

## Author

**Karan Singh Manhas**

GitHub: [@karan059](https://github.com/karan059)

