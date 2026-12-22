🎓 CampusGPT — AI-Powered Academic Assistant

<p align="center">
  <b>Your College Knowledge, One Conversation Away.</b>
  <br/>
  An AI-powered academic document assistant that helps students find answers from college resources using Retrieval-Augmented Generation (RAG).
  <br/><br/>
  <a href="https://campus-gpt-flax.vercel.app">🚀 Live Demo</a> •
  <a href="https://github.com/pandey053/CampusGPT">💻 GitHub Repository</a>
</p><p align="center">
  <img src="https://img.shields.io/badge/Next.js-16-black?logo=next.js" />
  <img src="https://img.shields.io/badge/TypeScript-5-blue?logo=typescript" />
  <img src="https://img.shields.io/badge/Supabase-Database%20%26%20Auth-3ECF8E?logo=supabase" />
  <img src="https://img.shields.io/badge/Google-Gemini-4285F4?logo=google" />
  <img src="https://img.shields.io/badge/pgvector-Vector%20Search-336791" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-v4-06B6D4?logo=tailwindcss" />
</p>---

📌 Overview

CampusGPT is a full-stack AI-powered academic assistant designed to make college information easily accessible.

Students often have to search through multiple PDFs, notices, academic documents, and other college resources to find specific information. CampusGPT simplifies this process by allowing students to ask questions in natural language and receive context-aware answers grounded in uploaded academic documents.

Instead of relying entirely on an LLM's pretrained knowledge, CampusGPT uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from college documents before generating an answer.

The platform includes separate Student and Admin workspaces, secure authentication, private document storage, semantic search, and source citations.

🌐 Live Application: https://campus-gpt-flax.vercel.app

---

✨ Key Features

🤖 AI-Powered Academic Chat

- Ask questions about college documents using natural language.
- Generate context-aware answers using Google's Gemini API.
- Retrieve relevant information through semantic similarity search.
- Ground responses in retrieved document context.
- Display source citations linked to retrieved academic resources.
- Return a predefined not-found response when relevant information is unavailable instead of generating unsupported answers.

📚 Document Management

- Dedicated Admin workspace for managing academic PDFs.
- Upload and store documents in a private Supabase Storage bucket.
- Explicit PDF processing and indexing.
- Extract text from PDFs using PDF.js.
- Split extracted content into overlapping, page-aware chunks.
- Generate vector embeddings for semantic retrieval.
- Track processing status, errors, and document metadata.
- Retry failed document processing.

👨‍🎓 Student Workspace

- Secure email/password authentication.
- Protected student dashboard.
- Ask questions based on indexed college resources.
- Maintain chat history.
- Access previous conversations.
- View supporting citations for generated answers.

🔐 Admin Workspace & Security

- Separate student and admin authorization.
- Server-side role validation.
- Secure document and chunk management.
- PostgreSQL Row-Level Security (RLS).
- User-specific chat and feedback access.
- Restricted administrative role assignment.

🔎 Semantic Search

- Generate embeddings using Gemini.
- Store embeddings in PostgreSQL using pgvector.
- Retrieve relevant document chunks using cosine similarity.
- Apply a similarity threshold to filter irrelevant context.
- Validate citations against retrieved source chunks.

---

🛠️ Tech Stack

Technology| Purpose
Next.js 16 (App Router)| Full-stack application framework
TypeScript| Type-safe development
Tailwind CSS v4| UI styling
React 19| Frontend UI
Supabase Auth| User authentication
Supabase PostgreSQL| Relational database
Supabase Storage| Private PDF storage
pgvector| Vector similarity search
Google Gemini API| Embeddings and AI response generation
PDF.js| PDF text extraction
Vitest| Unit testing
Vercel| Deployment

---

🏗️ System Architecture

CampusGPT follows a Retrieval-Augmented Generation architecture.

flowchart TD
    A[Admin uploads academic PDF] --> B[Private Supabase Storage]
    B --> C[PDF.js Text Extraction]
    C --> D[Text Chunking]
    D --> E[Gemini Embeddings]
    E --> F[(PostgreSQL + pgvector)]

    G[Student asks a question] --> H[Next.js Server]
    H --> I[Generate Query Embedding]
    I --> J[Semantic Similarity Search]
    F --> J
    J --> K[Retrieve Relevant Chunks]
    K --> L[Gemini Response Generation]
    L --> M[Answer + Source Citations]
    M --> N[(Chat History in PostgreSQL)]
    M --> O[Student Chat Interface]

How RAG Works

1. Document Ingestion

An administrator uploads an academic PDF through the Admin Dashboard.

2. Text Extraction

PDF.js extracts selectable text from the uploaded document.

3. Chunking

The extracted text is divided into overlapping, page-aware chunks to preserve context and maintain source-page information.

4. Embedding Generation

Gemini generates vector embeddings for each text chunk.

5. Vector Storage

Embeddings are stored in PostgreSQL using pgvector.

6. Query Processing

When a student asks a question, CampusGPT generates an embedding for the query and searches for semantically similar document chunks.

7. Context Retrieval

The system retrieves the most relevant chunks that satisfy the configured similarity threshold.

8. Answer Generation

Gemini receives the retrieved context and generates an answer grounded in the available academic information.

9. Citation Validation

Generated citations are validated against the retrieved chunks before being saved and displayed.

---

🔄 Application Workflow

Admin Flow

1. Admin signs in using an authorized account.
2. Opens the Admin Dashboard.
3. Uploads academic PDF documents.
4. Selects the PDF processing action.
5. System extracts text and generates embeddings.
6. Document chunks are stored in PostgreSQL.
7. Processing status is updated.

Student Flow

1. Student creates an account or signs in.
2. Opens the Student Dashboard.
3. Starts a conversation.
4. Enters a question related to college information.
5. System performs semantic retrieval.
6. Gemini generates an answer using retrieved context.
7. Student receives the answer with supporting citations.
8. Conversation is saved for future access.

---

🔐 Authentication & Authorization

CampusGPT uses Supabase Authentication with server-side authorization.

- Email/password-based authentication.
- Separate student and admin workspaces.
- Cookie-based session handling using "@supabase/ssr".
- Session refresh through the Next.js 16 Proxy convention.
- Server-side role verification using the "profiles" table.
- New users receive the default "student" role.
- Admin privileges are assigned through a restricted database function.
- Row-Level Security policies protect user-specific data.

Security is enforced at both application and database levels. Hiding an admin page in the frontend is not considered sufficient authorization.

---

🗂️ Database Design

The application uses Supabase PostgreSQL with pgvector.

Table| Responsibility
"profiles"| User profiles and assigned roles
"documents"| Uploaded document information and processing metadata
"chunks"| Extracted text chunks, page metadata, and vector embeddings
"chats"| User conversation records
"messages"| User questions and AI responses
"feedback"| User feedback and related analytics

Vector Search

- Embeddings are stored using PostgreSQL's "vector(768)" type.
- pgvector supports cosine-distance-based semantic retrieval.
- A dedicated database function performs semantic search.
- Retrieved results retain source document and page information.

---

📁 Project Structure

CampusGPT/
│
├── public/
│
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   ├── (student)/
│   │   ├── (admin)/
│   │   ├── api/
│   │   ├── auth/
│   │   ├── layout.tsx
│   │   └── page.tsx
│   │
│   ├── components/
│   │
│   ├── lib/
│   │   ├── supabase/
│   │   ├── gemini/
│   │   ├── pdf/
│   │   └── rag/
│   │
│   └── proxy.ts
│
├── supabase/
│   └── migrations/
│
├── .env.example
├── .gitignore
├── next.config.ts
├── package.json
├── tsconfig.json
├── vitest.config.mts
└── README.md

Note: This is a high-level logical overview; individual source folders may differ as the project evolves.

---

⚙️ Getting Started

Follow these steps to run CampusGPT locally.

Prerequisites

- Node.js compatible with Next.js 16.
- npm.
- A Supabase account.
- A Google Gemini API key.

1. Clone the Repository

git clone https://github.com/pandey053/CampusGPT.git

cd CampusGPT

2. Install Dependencies

npm install

3. Configure Environment Variables

Create a ".env.local" file in the root directory.

NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url

NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key

GEMINI_API_KEY=your_gemini_api_key

SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key

Get the Supabase credentials from your project's API settings.

Get your Gemini API key from Google AI Studio.

Important Security Notes:

- Never commit ".env.local" to GitHub.
- Never expose "SUPABASE_SERVICE_ROLE_KEY" in browser code.
- Never prefix server-only secrets with "NEXT_PUBLIC_".
- Keep the Gemini API key server-side.
- Use the publishable key for the browser-facing Supabase client.

4. Set Up Supabase

1. Create a new Supabase project.
2. Enable the Email authentication provider.
3. Configure the authentication Site URL and redirect URLs.
4. Create the private Storage bucket named "college-documents".
5. Review the SQL migration files in "supabase/migrations/".
6. Apply the migrations in timestamp order using the Supabase SQL Editor or your reviewed Supabase CLI workflow.

The repository does not automatically apply remote database migrations.

For an existing database, review the migration-specific instructions in the repository before applying repair or Phase 3 migrations.

5. Configure Admin Access

Newly registered users receive the default "student" role.

To promote a user to admin:

1. Register the account.
2. Confirm the user's account.
3. Open Supabase Dashboard.
4. Navigate to Authentication → Users.
5. Copy the user's UUID.
6. Execute the following SQL from the trusted project owner's SQL Editor:

SELECT public.set_profile_role(
    'AUTH_USER_UUID'::uuid,
    'admin'
);

Replace "AUTH_USER_UUID" with the actual user UUID.

Admin role assignment is restricted to the trusted database role.

6. Run the Development Server

npm run dev

Open:

http://localhost:3000

CampusGPT should now be running locally.

---

🧠 RAG Configuration & Processing Limits

The current implementation uses the following configuration:

Parameter| Configuration
Embedding model| "gemini-embedding-2"
Embedding dimensions| 768
Answer generation model| "gemini-3.6-flash"
Vector database| PostgreSQL + pgvector
Similarity metric| Cosine similarity
Similarity threshold| 0.45
Maximum retrieved chunks| 5
Maximum PDF size| 20 MiB
Maximum PDF pages| 50
Maximum chunks per document| 60
Gemini request timeout| 20 seconds

These are application-level limits, not universal Gemini or Supabase limits.

Important Implementation Details

- PDF processing is triggered explicitly from the Admin Dashboard.
- Processing is synchronous; no background-job service is configured.
- Image-only/scanned PDFs are not supported because OCR is not configured.
- Previous document chunks are replaced only after new embeddings have been generated successfully.
- Failed processing can be retried.
- Gemini receives retrieved document context rather than unrestricted access to the database.
- Citations are validated against retrieved results.
- If no chunks satisfy the retrieval threshold, the system returns a predefined not-found response.

---

🧪 Testing

CampusGPT uses Vitest for unit testing.

Run the test suite:

npm run test

Run ESLint:

npm run lint

Create a production build:

npm run build

Start the production server:

npm run start

---

🚀 Deployment

CampusGPT is deployed using Vercel.

Deployment Steps

1. Push the project to GitHub.
2. Import the repository into Vercel.
3. Configure the required environment variables.
4. Ensure Supabase authentication Site URL and redirect allowlist include the production URLs.
5. Verify the database migrations and Storage configuration.
6. Deploy the application.

Live Application:

https://campus-gpt-flax.vercel.app

---

🔒 Security Considerations

Security is an important part of CampusGPT's architecture.

- Supabase Row-Level Security protects user-specific records.
- Student and admin roles are validated on the server.
- Private academic documents are stored in a private Storage bucket.
- Administrative document writes require an admin profile.
- Chat persistence verifies ownership before saving exchanges.
- Service-role credentials are restricted to server-side operations.
- Citations are validated against retrieved document chunks.

Deployment note: Question and processing rate limits currently use in-memory per-server-process protection. A shared, durable rate-limit store is needed before scaling across multiple server instances.

---

⚠️ Current Limitations

- OCR for scanned/image-only PDFs is not configured.
- PDF processing runs synchronously.
- Processing and question limits are in-memory.
- Gemini requests are not automatically retried after timeouts.
- Retrieval quality depends on the relevance and quality of uploaded academic documents.

---

🔮 Future Improvements

Potential areas for further development:

- OCR support for scanned academic documents.
- Asynchronous PDF processing with background workers.
- Distributed rate limiting using Redis.
- Streaming AI responses.
- Improved retrieval through hybrid search.
- Document-level access controls.
- Enhanced analytics for document usage and unanswered questions.
- Automated evaluation of retrieval quality and answer relevance.

---

👨‍💻 Author

Adarsh Pandey

Computer Science & Engineering
Maulana Azad National Institute of Technology (MANIT), Bhopal

- GitHub: https://github.com/pandey053
- LinkedIn: https://linkedin.com/in/adarsh-pandey-1a4864324

---

⭐ Support

If you find CampusGPT interesting, consider giving the repository a star ⭐

Your support and feedback are appreciated!

---

<p align="center">
  <b>Built with ❤️ to make campus knowledge accessible through AI.</b>
</p>
