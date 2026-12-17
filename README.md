# Role-Based RAG Backend

## AI Student Learning & Career Success Platform

A secure, role-based Retrieval-Augmented Generation (RAG) backend designed to provide contextual AI assistance for Students, Trainers, and Admins.

## 1. Project Overview

This project implements a Role-Based RAG system using FastAPI, LangChain, Groq, HuggingFace embeddings, and Supabase pgvector.

The system authenticates users, identifies their roles, retrieves relevant information from role-specific knowledge bases, and generates context-aware answers using an LLM.

## 2. Problem Statement

Students, Trainers, and Admins require different types of information from the AI Student Learning & Career Success Platform.

A common chatbot may expose irrelevant information across user roles. This backend addresses that challenge through role-based authentication and document retrieval.

## 3. Key Features

- JWT-based user authentication.
- Role identification using Supabase user profiles.
- Separate Student, Trainer, and Admin knowledge bases.
- Document loading from PDF and DOCX files.
- Text chunking and embedding generation.
- Vector similarity search using Supabase pgvector.
- Context-based answer generation using Groq.
- REST API development using FastAPI.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | REST API development |
| Supabase | Authentication and database |
| PostgreSQL | Relational database |
| pgvector | Vector similarity search |
| LangChain | RAG pipeline orchestration |
| HuggingFace | Text embeddings |
| Groq | LLM inference |
| Git & GitHub | Version control |

## 5. System Architecture

1. User submits a question with a Supabase access token.
2. FastAPI validates the JWT.
3. The authenticated user's role is retrieved from Supabase.
4. HuggingFace generates a query embedding.
5. Supabase pgvector retrieves relevant documents for that role.
6. Retrieved context and the question are passed to the Groq LLM.
7. The generated answer is returned through the API.

## 6. Project Structure

```text
AI_career/
│
├── app/
│   ├── __init__.py
│   ├── auth.py
│   ├── config.py
│   ├── ingest.py
│   ├── main.py
│   ├── rag_pipeline.py
│   ├── security.py
│   └── supabase_client.py
│
├── data/
│   ├── student/
│   ├── trainer/
│   └── admin/
│
├── .env.example
├── .gitignore
└── requirements.txt
```

Note: The `data/` directory contains local knowledge-base documents and is excluded from Git.

## 7. Installation

Clone the repository:

```bash
git clone https://github.com/chebolusatya2005-prog/Phase_II_Role_Based_RAG.git
cd Phase_II_Role_Based_RAG
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```cmd
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## 8. Environment Configuration

Create a `.env` file in the project root using `.env.example` as a reference.

Configure the following variables:

```env
GROQ_API_KEY=your_groq_api_key
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_publishable_key
SUPABASE_SERVICE_ROLE_KEY=your_backend_secret_key
LLM_MODEL=openai/gpt-oss-120b
```

Never commit `.env` or expose API keys and service-role credentials.

## 9. Database Setup

The project uses Supabase PostgreSQL with the pgvector extension.

Required database components:

- `public.users` – authenticated user profiles and roles.
- `public.rag_documents` – role-specific knowledge chunks and embeddings.
- `public.match_rag_documents` – vector similarity search function.

The RAG documents table stores:
- Role
- Document content
- Metadata
- Vector embeddings

Row Level Security (RLS) and role-based policies help restrict document access.

The database schema and policies must be configured in the Supabase project before running ingestion and retrieval.

## 10. Document Ingestion

Place the knowledge documents in the appropriate local folders:

```text
data/student/
data/trainer/
data/admin/
```

Supported formats:
- PDF
- DOCX

Run ingestion:

```bash
python -m app.ingest
```

The ingestion process loads documents, splits text into chunks, generates embeddings, and stores them in Supabase pgvector.

## 11. Running the Application

Start the FastAPI server:

```bash
uvicorn app.main:app --reload
```

Open Swagger documentation:

```text
http://127.0.0.1:8000/docs
```

## 12. API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | API health/message |
| GET | `/auth/me` | Retrieve authenticated user information |
| POST | `/chat` | Ask role-specific RAG questions |

The `/auth/me` and `/chat` endpoints require a valid Supabase Bearer access token.

## 13. Testing Results

The following initial API tests were completed successfully:

| User Role | Test | Result |
|---|---|---|
| Student | Role-specific question | HTTP 200 |
| Trainer | Role-specific question | HTTP 200 |
| Admin | Role-specific question | HTTP 200 |
| Admin | Authentication via `/auth/me` | HTTP 200 |

These results confirm successful initial role-based retrieval and authentication tests. They do not represent exhaustive security testing.

## 14. Security Considerations

- Validate user authentication before processing requests.
- Retrieve the role from the authenticated Supabase profile.
- Apply role-specific document retrieval.
- Use Row Level Security for database access.
- Keep service-role credentials restricted to trusted backend operations.
- Never expose API keys, passwords, or JWT tokens.

## 15. Future Improvements

- Expanded role-based authorization testing.
- Improved error handling and logging.
- Automated testing.
- Production deployment.
- Performance optimization.
- Monitoring and evaluation of RAG responses.

---

**Project:** AI Student Learning & Career Success Platform  
**Module:** Phase II – Role-Based RAG Backend  
**Repository:** https://github.com/chebolusatya2005-prog/Phase_II_Role_Based_RAG
# V0.4 – Role-Based RAG System
## AI Student Learning & Career Success Platform

### 1. Project Overview

This project implements a Role-Based Retrieval-Augmented Generation (RAG) system for the AI Student Learning & Career Success Platform.

The system supports three roles:
- Student
- Trainer
- Admin

It processes role-specific knowledge documents, generates vector embeddings, stores document chunks in Supabase, retrieves relevant information, and generates answers through a FastAPI application.

### 2. Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| API Framework | FastAPI |
| Database and Vector Storage | Supabase |
| Embedding Integration | FastEmbed |
| Text Splitting | RecursiveCharacterTextSplitter |
| Document Loaders | PyPDFLoader, Docx2txtLoader |
| API Testing | Swagger UI |
| Deployment | Render |
| Source Control | GitHub |

**Embedding clarification:** This implementation uses FastEmbed for generating 384-dimensional embeddings. HuggingFace is not claimed as a separate embedding integration in this implementation.

### 3. Earlier Project Work Included (Week 3+)

The RAG milestone builds on the earlier development of the AI Student Learning & Career Success Platform.

Earlier project work includes:

- Student dataset preparation and management involving 500 student records.
- SQL-based student data analysis.
- Python and Pandas exploratory data analysis.
- Statistical analysis of student performance and readiness indicators.
- Power BI dashboards for student and role-based monitoring.
- Supabase integration and student data import.
- Student chatbot development and testing.
- Role-based Student, Trainer, and Admin workflows.
- Admin Student–Trainer Assignment Management.

The V0.4 RAG work extends this platform with role-specific knowledge ingestion, embeddings, retrieval, and answer generation.

### 4. Knowledge Base Documents

Three role-specific knowledge documents are used:

| Role | Document | Description |
|---|---|---|
| Admin | Admin_Knowledge_base.txt.docx | Platform administration, user management, assignments, access permissions, and knowledge-base management. |
| Student | Student_knowledge_base.docx | Student platform usage, learning progress, skill development, practice, and placement readiness. |
| Trainer | Trainer_Knowledge_base.txt.docx | Trainer responsibilities, assigned-student monitoring, mentoring, learning guidance, and student privacy. |

These documents provide the knowledge content used by the RAG pipeline.

### 5. Document Ingestion and Embeddings

The ingestion workflow:

1. Loads PDF and DOCX documents from role-specific folders.
2. Extracts document content using Python document loaders.
3. Splits the content using RecursiveCharacterTextSplitter.
4. Generates embeddings using FastEmbed.
5. Stores chunks, metadata, role information, and embeddings in Supabase.

Configuration:

- Chunk size: 800 characters.
- Chunk overlap: 150 characters.
- Embedding dimensions: 384.

Verified Supabase results:

| Role | Total Chunks | Embedded Chunks |
|---|---:|---:|
| Admin | 17 | 17 |
| Student | 22 | 22 |
| Trainer | 19 | 19 |
| **Total** | **58** | **58** |

### 6. Retrieval and Answer Generation

The RAG workflow consists of:

1. Receiving a user question through FastAPI.
2. Using the supplied user and role context.
3. Retrieving relevant knowledge from the Supabase-backed RAG pipeline.
4. Passing available retrieved context into answer generation.
5. Returning the generated response as JSON.

The application exposes API endpoints through FastAPI and Swagger UI.

### 7. Ten Real API Test Questions

All ten questions were executed through the deployed API.

| ID | Role | Question | Expected answer | Actual answer | Result |
|---|---|---|---|---|---|
| 01 | Student | What can students use the platform for? | Explain learning progress, readiness, recommendations, practice, and placement preparation. | Explained platform learning features, readiness, recommendations, practice, and placement preparation. | Pass |
| 02 | Student | How can students identify their learning gaps and improve their placement readiness? | Explain skill gaps, weak areas, recommended topics, and improvement guidance based on student data. | Returned student-specific skill gaps, performance indicators, recommendations, and additional AI-generated practice targets. | Pass – grounding observation |
| 03 | Student | What learning topics and skills are recommended for me based on my student profile? | Retrieve the student's profile and provide personalized recommended topics and skills. | Returned generic learning topics and stated that individual profile context was unavailable. | Partial Fail – missing personalized context |
| 04 | Trainer | What are the main responsibilities of a trainer on this platform? | Explain mentoring, assigned-student monitoring, progress review, and placement guidance. | Explained trainer responsibilities and assigned-student support activities. | Pass |
| 05 | Trainer | How can a trainer monitor the progress and placement readiness of assigned students? | Provide assigned-student progress, readiness, risk, skill gaps, and learning recommendations. | Returned assigned-student information, readiness indicators, risk levels, and coaching suggestions. | Pass – data grounding requires verification |
| 06 | Trainer | How can a trainer identify students who need additional mentoring or intervention? | Explain how to identify at-risk students using readiness, risk level, progress, and skill gaps. | Explained prioritization of assigned students and suggested mentoring actions. | Pass |
| 07 | Trainer | What student information should a trainer review before providing personalized learning guidance? | Explain which authorized student performance and learning indicators should be reviewed. | Discussed readiness, risk, placement status, recommended topics, and learning records. | Pass – example data requires verification |
| 08 | Trainer | How should a trainer protect student information and ensure they access only their assigned students' data? | Explain authentication, role-based access, assignment restrictions, and student privacy. | Provided security guidance, assigned-student context, data minimization, and access-control recommendations. | Pass – implementation requires verification |
| 09 | Admin | What are the main responsibilities of an admin on this platform? | Explain platform monitoring, user management, trainer assignments, and knowledge-base administration. | Explained admin responsibilities across platform operations, students, trainers, assignments, and knowledge-base management. | Pass |
| 10 | Admin | How should an admin ensure that students and trainers can access only their authorized knowledge-base documents? | Explain role-based retrieval restrictions, identity verification, assignment validation, and database access control. | Provided guidance on role separation, RLS, authorization checks, and access auditing. | Pass – security implementation requires verification |

### 8. Test Results and Failure Analysis

- Total API questions executed: 10.
- HTTP 200 responses: 10.
- Full or qualitative passes: 9.
- Partial failure: 1.

**Test 03 – Partial Failure**

Expected: The system should retrieve the individual student's profile and provide personalized learning recommendations.

Actual: The response stated that individual student profile information was unavailable and returned generic learning topics.

Likely issue: Missing personalized student context in that request.

The available evidence does not establish whether the root cause was retrieval failure, context mapping, or missing student data. Further investigation is required.

**Other observations:**

- Test 02 included additional AI-generated practice targets that should be distinguished from stored student facts.
- Tests 05 and 07 included student examples and metrics that require independent source-data verification.
- Tests 08 and 10 provided security recommendations, but those answers do not prove that all described security controls are implemented.

### 9. Retrieval Quality Evaluation

HTTP 200 confirms successful API execution, but it does not prove retrieval accuracy.

The initial testing established that:
- Role-specific questions received relevant-looking responses.
- Student learning questions could return personalized indicators when student context was available.
- One student recommendation question lacked personalized context.
- Some responses contained general recommendations or security guidance beyond independently verified project facts.

**Retrieval-quality limitation:** The original ten-question evidence set did not independently record the retrieved chunk IDs, source document names, relevance scores, or a question-by-question source-grounding assessment.

Therefore, retrieval quality is considered preliminarily evaluated, not fully validated.

Recommended next validation:
1. Record retrieved chunk IDs for every test.
2. Verify the source document and role of each retrieved chunk.
3. Compare retrieved content with the expected answer.
4. Test unauthorized role and trainer-assignment access.
5. Record incorrect retrievals, missing context, and unsupported answer content.

### 10. Repository and Deployment

GitHub Repository:

https://github.com/chebolusatya2005-prog/Phase_II_Role_Based_RAG

Deployed API:

https://phase-ii-role-based-rag.onrender.com/

Swagger Documentation:

https://phase-ii-role-based-rag.onrender.com/docs

### 11. Conclusion

The V0.4 milestone demonstrates the implementation of role-specific document ingestion, text chunking, FastEmbed embeddings, Supabase vector storage, RAG retrieval, answer generation, and FastAPI integration.

The project includes evidence of 58 embedded chunks and ten real API executions across Student, Trainer, and Admin roles.

Further source-level retrieval evaluation and authorization testing are required to establish complete retrieval quality and security correctness.
