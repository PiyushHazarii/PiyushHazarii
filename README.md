<h1 align="center">Piyush Hazari</h1>
<h3 align="center">Backend Engineer · Java · Spring Boot · Distributed Systems · AI</h3>

<p align="center">
  <i>I design and ship production backend systems that stay reliable under load, and fail gracefully when they don't.</i>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=PiyushHazarii&label=Profile%20views&color=0e75b6&style=flat" alt="Profile views" />
  <img src="https://img.shields.io/badge/Location-Bhubaneswar%2C%20India-0e75b6?style=flat" alt="Location" />
  <img src="https://img.shields.io/badge/Open%20to-Collaboration-2ea44f?style=flat" alt="Open to collaboration" />
</p>

---

## 👨‍💻 About

I'm a backend engineer at **ByteIQ Analytics**, where I work on **[P-Icube](https://www.p-icube.com)**, a live enterprise diagnostic and assessment platform used by real customers. I build APIs that are secure, observable, and easy to maintain, and I focus on the details that keep production systems dependable: idempotency, consistent error contracts, versioned schema migrations, and clean module boundaries.

I hold a B.Tech in Computer Science & Engineering from GIET, Bhubaneswar (2022–2026). Alongside my backend work, I build applied AI systems, including RAG pipelines and LLM integrations that return validated, structured output.

**What I focus on**

- 🏗️ **Service design:** Spring Boot services with clean layering, centralized error handling, and secure authentication (JWT, OAuth 2.0)
- 💳 **Payments:** flows where correctness takes priority over speed
- 🤖 **Applied AI:** RAG pipelines and LLM integrations with schema-validated, typed responses
- 🧠 **Problem solving:** 500+ LeetCode problems solved · Gold Badge in Java · Silver Badge in DSA on HackerRank

---

## 🏢 What I'm Building at Work

**P-Icube** is a multi-portal, production-grade platform. My contributions include:

| Area | Contribution |
|---|---|
| **Payments** | Integrated the **Razorpay** payment gateway and implemented an **idempotency filter** that prevents duplicate charges from retries and repeated submissions, ensuring transaction reliability |
| **Error Handling** | Designed a **Global Exception Handler** that standardizes error responses across the application, and implemented exception propagation from servlet filters into the same handler for a consistent error contract |
| **Generative AI** | Developed an **AI news-generation service** using **Google Gemini** that produces industry-specific news from company and industry inputs |
| **Data Management** | Introduced **Liquibase** for versioned schema changes and repeatable, automated data migrations across environments |
| **Notifications** | Built an **SMTP-based email notification service** (Java Mail API) for system events and alerts |
| **Code Quality** | Applied modern Java (Streams, Lambda Expressions, Method References) to keep the codebase clean, readable, and maintainable |

---

## 📌 Selected Projects

### 🔗 [LinkedIn Clone](https://github.com/PiyushHazarii/My-Personal-AI-ChatBot): Full-Stack Microservices Platform

A LinkedIn-style professional networking platform built on a scalable microservices architecture. It uses **JWT and OAuth 2.0** for authentication and authorization, and an **API Gateway, Config Server, and Admin Server** for centralized routing and monitoring. Resilience is handled with **circuit breakers, fallbacks, and rate limiting**, while **Redis caching** improves performance. The frontend uses React (Vite) and Redux.

`Java` · `Spring Boot` · `Microservices` · `React` · `Redux` · `Redis` · `JWT` · `OAuth 2.0`

### 🤖 [Piyush AI](https://github.com/PiyushHazarii/My-Personal-AI-ChatBot): Personal RAG Chatbot

A Retrieval-Augmented Generation chatbot that answers questions exclusively about me, using my resume, marksheets, and GitHub portfolio as its knowledge base. It generates **384-dimensional embeddings** (Sentence Transformers `all-MiniLM-L6-v2`) stored in **Qdrant**, and applies document-specific chunking strategies with `chunk_type` metadata for accurate retrieval. Strict **guardrails** reject unrelated queries and prompt-injection attempts, and a fixed fallback answer prevents hallucination. Responses are generated through the **Groq API**.

`FastAPI` · `Qdrant` · `React` · `Sentence Transformers` · `Groq`

### 🧠 [JobFit-AI](https://github.com/PiyushHazarii/JobFit-AI): Resume Matcher & ATS Optimizer
A full-stack application that matches a resume against a job description and returns an **ATS compatibility score out of 10** and a **match percentage**. It identifies matched skills, critical missing keywords, and experience and education gaps, and provides actionable edit suggestions. **Pydantic schemas** enforce validated, consistent JSON from the LLM. Resume text is extracted from PDF/DOCX files and analysis history is stored in SQLite.

`FastAPI` · `React` · `SQLite` · `Pydantic` · `Groq`

### 💳 [SpringBoot-Razor-Pay-Integration](https://github.com/PiyushHazarii/SpringBoot-Razor-Pay-Integration)
A Spring Boot implementation of the Razorpay payment flow, the same reliability-first approach I apply to payments in production.
`Java` · `Spring Boot` · `Razorpay`

---

## 🛠️ Tech Stack

**Languages**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**Backend & Frameworks**

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data%20JPA-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![OAuth 2.0](https://img.shields.io/badge/OAuth%202.0-3C3C3D?style=for-the-badge&logo=auth0&logoColor=white)

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Redux](https://img.shields.io/badge/Redux-764ABC?style=for-the-badge&logo=redux&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)

**Databases & Migrations**

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white)
![Liquibase](https://img.shields.io/badge/Liquibase-2962FF?style=for-the-badge&logo=liquibase&logoColor=white)

**Cloud & DevOps**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

> **AWS services:** EC2 · S3 · CloudFront (CDN) · Load Balancer · ACM · RDS

**Generative AI**

![Gemini](https://img.shields.io/badge/Google%20Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI%20APIs-412991?style=for-the-badge&logo=openai&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge&logoColor=white)

> **Focus areas:** RAG · Embeddings & Semantic Search · Document Chunking · Prompt Engineering · Structured LLM Output

## 🤝 Let's Connect

<p align="center">
  <a href="https://www.linkedin.com/in/piyush-hazari-b338952a1"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:mepiyushhazari@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://twitter.com/PiyushHazarii"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://www.instagram.com/piyush_hazari_/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
</p>

<p align="center"><i>Consistency matters. 🚀</i></p>
