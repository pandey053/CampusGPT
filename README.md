<div align="center">

# 🎓 CampusGPT

### Your College Knowledge, One Conversation Away.

An AI-powered academic assistant that turns college documents into an intelligent, searchable knowledge base.

![AI Powered](https://img.shields.io/badge/AI-Powered-8B5CF6?style=for-the-badge)
![RAG Enabled](https://img.shields.io/badge/RAG-Enabled-2563EB?style=for-the-badge)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

**[🚀 Live Demo](https://campus-gpt-flax.vercel.app)** &nbsp;•&nbsp;
**[💻 Source Code](https://github.com/pandey053/CampusGPT)** &nbsp;•&nbsp;
**[✨ Features](#-features)** &nbsp;•&nbsp;
**[🧱 Architecture](#-architecture)** &nbsp;•&nbsp;
**[⚡ Quick Start](#-getting-started)**

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Database Design](#-database-design)
- [Security](#-authentication--authorization)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Testing & Deployment](#-testing--build)
- [Limitations & Roadmap](#-current-limitations)
- [Developer](#-about-the-developer)

---

## 🌟 Overview

Students often spend hours searching through PDFs, notices and academic guidelines to find one specific detail. **CampusGPT** lets them simply ask in natural language and get context-aware answers drawn from those documents.

It uses **Retrieval-Augmented Generation (RAG)**: relevant content is retrieved from uploaded documents first, then Google's **Gemini API** generates the response.

### 🎯 The Goal

| For | What they get |
| :--- | :--- |
| 👨‍🎓 **Students** | Answers without manually searching multiple PDFs |
| 🛡️ **Administrators** | One place to upload and manage academic resources |
| 🤖 **AI responses** | Grounded in actual college documents |
| 🔎 **Every answer** | Traceable back to its supporting source |

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🤖 AI Assistant
- Natural-language Q&A
- RAG with Gemini
- Semantic retrieval using vector embeddings
- Source citations from retrieved documents
- Fallback response when information is unavailable

</td>
<td width="50%" valign="top">

### 📚 Document Management
- Private PDF storage (Supabase Storage)
- Text extraction with PDF.js
- Chunking with page-level metadata
- Automatic embedding generation
- Status tracking, error tracking and retry

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 👨‍🎓 Student Dashboard
- Secure authentication
- Personalized chat workspace
- Persistent conversation history
- Supporting document citations

</td>
<td width="50%" valign="top">

### 🛡️ Admin Dashboard
- Separate, restricted workspace
- Upload and manage resources
- Process documents for retrieval
- Monitor processing status

</td>
</tr>
</table>

---

## 🧰 Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Frontend** | Next.js, React, TypeScript |
| **Styling** | Tailwind CSS v4 |
| **Backend** | Next.js Server-side APIs |
| **Authentication** | Supabase Auth |
| **Database** | PostgreSQL |
| **Vector Search** | pgvector |
| **AI Models** | Google Gemini |
| **Embeddings** | Gemini Embeddings |
| **PDF Processing** | PDF.js |
| **Storage** | Supabase Storage |
| **Testing** | Vitest |
| **Deployment** | Vercel |

---

## 🧱 Architecture

CampusGPT has two primary pipelines:

1. **Document Ingestion:** admin PDFs are processed into searchable vector embeddings.
2. **Question Answering:** relevant chunks are retrieved and Gemini generates a grounded response.

```mermaid
flowchart TD
    subgraph Ingestion["📥 Document Ingestion"]
        A[Admin uploads PDF] --> B[Supabase Storage]
        B --> C[PDF.js Text Extraction]
        C --> D[Text Chunking]
        D --> E[Gemini Embeddings]
    end

    E --> F[(PostgreSQL + pgvector)]

    subgraph QA["💬 Question Answering"]
        G[Student asks a question] --> H[Next.js Backend]
        H --> I[Generate Query Embedding]
        I --> J[Semantic Vector Search]
        J --> K[Retrieve Relevant Chunks]
        K --> L[Gemini AI]
        L --> M[Answer + Citations]
        M --> N[Save Chat History]
        M --> O[Student Dashboard]
    end

    F --> J
```

### 🔄 How RAG Works

| Step | Process | Description |
| :---: | :--- | :--- |
| 01 | Document Upload | Admin uploads an academic PDF |
| 02 | Text Extraction | PDF.js extracts the text |
| 03 | Chunking | Text is split into overlapping chunks |
| 04 | Embedding | Gemini generates vector embeddings |
| 05 | Vector Storage | Embeddings are stored in pgvector |
| 06 | Query Embedding | The question is converted into a vector |
| 07 | Semantic Search | Similar chunks are retrieved |
| 08 | Context Generation | Chunks are passed to Gemini |
| 09 | Answer Generation | Gemini writes a grounded response |
| 10 | Citation & History | Sources are validated and the chat is saved |

<details>
<summary><b>🔍 Why RAG?</b></summary>
<br>

Pretrained LLMs may not include institution-specific information. RAG helps CampusGPT to:

- Ground answers in uploaded academic resources
- Reduce unsupported responses
- Retrieve information based on semantic meaning
- Provide source-level traceability
- Keep academic knowledge separate from the model's pretrained knowledge

</details>

---

## 🧬 Database Design

Supabase PostgreSQL with pgvector handles both relational data and semantic retrieval.

| Table | Purpose |
| :--- | :--- |
| `profiles` | User profiles and roles |
| `documents` | Document metadata and processing status |
| `chunks` | Extracted text, page metadata and embeddings |
| `chats` | Student conversations |
| `messages` | Questions and AI responses |
| `feedback` | User feedback and analytics |

**Vector search**

- Embeddings are stored as `vector(768)`
- A PostgreSQL function runs cosine similarity search
- Chunks keep their document and page references
- A similarity threshold filters out irrelevant results

---

## 🔐 Authentication & Authorization

Security is enforced at both the application and database levels.

| Student Access | Admin Access | Database Security |
| :--- | :--- | :--- |
| Email/password login | Separate dashboard | Row-Level Security (RLS) |
| Protected dashboard | Server-side role validation | Role-based authorization |
| Personal conversations | Restricted document management | Protected document operations |
| User data isolation | Controlled admin operations | Private storage bucket |

> [!NOTE]
> New accounts get the **student** role by default. Admin access is assigned through a restricted database operation.

---

## 📁 Project Structure

A logical overview of the application:

```text
CampusGPT/
├── public/
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   ├── (student)/
│   │   ├── (admin)/
│   │   ├── api/
│   │   ├── auth/
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   ├── lib/
│   │   ├── supabase/
│   │   ├── gemini/
│   │   ├── pdf/
│   │   └── rag/
│   └── proxy.ts
├── supabase/
│   └── migrations/
├── .env.example
├── .gitignore
├── package.json
├── tsconfig.json
└── README.md
```

---

## ⚡ Getting Started

### Prerequisites

- Node.js compatible with Next.js 16
- npm
- A Supabase account
- A Google Gemini API key

### 1. Clone and install

```bash
git clone https://github.com/pandey053/CampusGPT.git
cd CampusGPT
npm install
```

### 2. Configure environment variables

Create `.env.local` in the project root:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
GEMINI_API_KEY=your_gemini_api_key
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key
```

> [!IMPORTANT]
> - Never commit `.env.local`.
> - Never expose service-role credentials to the browser.
> - Keep Gemini API credentials server-side.
> - Use the Supabase publishable key for browser-facing operations.

### 3. Set up Supabase

1. Create a Supabase project.
2. Enable Email Authentication.
3. Create a **private** Storage bucket named `college-documents`.
4. Configure authentication redirect URLs.
5. Apply the migrations in `supabase/migrations/` in chronological order.
6. Verify the database functions, vector extension and RLS policies.

### 4. Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) 🎉

---

## 🧪 Testing & Build

```bash
npm run test     # Run tests
npm run lint     # Run lint checks
npm run build    # Create production build
npm run start    # Start production server
```

## 🚀 Deployment

CampusGPT is deployed on **Vercel**:

1. Push the latest changes to GitHub.
2. Import the repository into Vercel.
3. Configure environment variables.
4. Verify Supabase authentication redirect URLs.
5. Ensure database migrations and Storage policies are configured.
6. Deploy.

---

## 🚧 Current Limitations

- OCR for scanned/image-only PDFs is not configured.
- PDF processing is synchronous.
- Processing limits and rate limiting are not backed by a distributed job system.
- Retrieval quality depends on the relevance and quality of uploaded documents.
- Gemini requests may fail due to API availability or request limits.

## 🔮 Roadmap

- [ ] OCR support for scanned documents
- [ ] Asynchronous processing with background workers
- [ ] Redis-based distributed rate limiting
- [ ] Streaming AI responses
- [ ] Hybrid keyword and semantic retrieval
- [ ] Improved document-level access control
- [ ] Advanced usage analytics
- [ ] Automated RAG evaluation and quality testing

---

## 👨‍💻 About the Developer

<div align="center">

**Adarsh Pandey**

Computer Science & Engineering
<br>
Maulana Azad National Institute of Technology (MANIT), Bhopal

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github)](https://github.com/pandey053)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://linkedin.com/in/adarsh-pandey-1a4864324)

---

⭐ **Found CampusGPT useful? Give the repository a star!**

Feedback and contributions are always appreciated.

<b>Built with ❤️ to make campus knowledge accessible through AI.</b>

</div>
