# AI Recruitment Screening Platform

An AI-powered recruitment screening platform that helps organizations automate candidate evaluation, streamline hiring workflows, and reduce manual screening effort using Large Language Models (LLMs).

The platform enables recruiters to create custom job application forms, collect resumes before a deadline, filter applicants using AI-powered criteria, and send personalized hiring decisions automatically.

---

## 🚀 Features

### 🏢 Organization & Recruiter Management
- Organization registration with email verification
- Secure JWT-based authentication
- Recruiter login and job management

### 📋 Job Application Management
- Create custom job application forms
- Support for:
  - Text-based application forms
  - Resume upload-only forms
- Automatic public application URL generation
- Application deadline enforcement

### 📄 Resume Processing
- Secure resume uploads using Cloudinary
- Resume text extraction with Apache PDFBox
- Token estimation using jtokkit
- Candidate data stored in PostgreSQL

### 🤖 AI-Powered Candidate Screening
- Recruiter-defined filtering prompts
- AI evaluates resumes and applications using:
  - LangChain4j
  - Ollama (LLaMA 3.2 : 1B)
- Shortlists candidates based on recruiter requirements

### 👨‍💼 Human-in-the-Loop Decision Making
- Separate Accepted and Rejected candidate carts
- Recruiters can review AI recommendations
- Candidates can be moved between carts before finalizing decisions

### 📧 Automated Candidate Communication
- AI-generated personalized acceptance emails
- AI-generated personalized rejection emails
- Asynchronous email delivery using RabbitMQ
- Non-blocking email processing for scalability

---

# 🏗️ System Architecture

```
                    Applicants
                        │
                        ▼
           Public Application Form
                        │
                        ▼
              Resume Upload (Cloudinary)
                        │
                        ▼
          Resume Parsing (Apache PDFBox)
                        │
                        ▼
             PostgreSQL Candidate Data
                        │
                        ▼
         AI Screening (LangChain4j + Ollama)
                        │
                        ▼
      Accepted Candidates / Rejected Candidates
                        │
                        ▼
        AI Email Generation + RabbitMQ Queue
                        │
                        ▼
                 Candidate Notification
```

---

# 🛠️ Tech Stack

| Category | Technology |
|----------|------------|
| Backend | Java, Spring Boot |
| AI / LLM | LangChain4j, Ollama (LLaMA 3.2 : 1B) |
| Database | PostgreSQL |
| Authentication | JWT |
| File Storage | Cloudinary |
| Resume Parsing | Apache PDFBox |
| Token Estimation | jtokkit |
| Messaging Queue | RabbitMQ |
| Build Tool | Maven |
| API | REST APIs |

---

# ⚙️ Workflow

1. Organization registers and verifies email.
2. Recruiter logs into the platform.
3. Recruiter creates a job opening.
4. A public application link is generated.
5. Applicants submit resumes before the deadline.
6. Recruiter enters AI filtering criteria.
7. AI analyzes resumes and application data.
8. Matching candidates are shortlisted.
9. Recruiter reviews and finalizes selections.
10. AI generates personalized emails.
11. RabbitMQ processes and delivers emails asynchronously.

---

# 🔐 Security Features

- JWT Authentication
- Email Verification
- Application Deadline Enforcement
- Secure Resume Storage
- Asynchronous Email Processing
- Open-source LLM (No Vendor Lock-in)

---

# 💡 Use Cases

- High-volume recruitment
- Campus hiring
- Startup recruitment
- Enterprise HR automation
- Resume-heavy hiring workflows
- AI-assisted candidate screening

---

# 📌 Future Enhancements

- Candidate scoring and ranking
- Interview scheduling integration
- Recruiter analytics dashboard
- Multi-language resume support
- Domain-specific fine-tuned AI models
- Role-based access control
- AI interview question generation

---

# 📂 Project Structure

```
AI-Recruitment-Screening-Platform
│
├── backend/
│   ├── src/
│   ├── pom.xml
│   └── ...
│
├── frontend/
│   ├── src/
│   ├── package.json
│   └── ...
│
└── README.md
```

---

# 🎯 Advantages

- Saves recruiter time
- Automates resume screening
- AI-assisted decision making
- Scalable architecture
- Personalized candidate communication
- Human-in-the-loop validation
- Easy integration with existing recruitment workflows

---

# 👩‍💻 Author

**Nidhi**

GitHub: https://github.com/nidhi2356

---
