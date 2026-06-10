# E-CommerceLawProject
An intelligent legal information retrieval system for the Law on Electronic Transactions, built with Spring Boot and Next.js. It leverages VNCoreNLP, Drools Rule Engine, and Ontology-based Knowledge Graphs to process Vietnamese natural language queries and deliver accurate, referenced legal insights.

---

## 📂 Repository Structure

This repository is organized into two main standalone modules:

*   **[Frontend (Next.js)](./fe-folder-name)** *(Replace with your actual frontend folder name)*: A modern, responsive user interface built with Next.js 15, TypeScript, Tailwind CSS, and Shadcn/ui. It handles user interactions, manages real-time chat interfaces, and integrates secure user authentication via Clerk (OAuth2).
*   **[Backend (Spring Boot)](./be-folder-name)** *(Replace with your actual backend folder name)*: The core engine powered by Spring Boot (Java 17) and MySQL. It manages the legal database hierarchy, orchestrates VNCoreNLP for Vietnamese processing, utilizes the Drools Rule Engine for automated legal reasoning, and executes semantic retrieval models.

---

## 🛠 System Architecture Overview

The system is designed following a decoupled Three-Tier Architecture, allowing independent development and deployment of both tiers:

```text
    [ End User ]
         │
         ▼
 ┌───────────────┐
 │   Frontend    │  Next.js 15, TypeScript, Tailwind CSS
 │   (Next.js)   │  Auth & Session Management via Clerk (OAuth2)
 └───────┬───────┘
         │
         ▼ REST APIs (Secured via JWT tokens)
 ┌───────────────┐
 │   Backend     │  Spring Boot (Java 17) & MySQL Production Server
 │ (Spring Boot) │  NLP Pipeline (VNCoreNLP) & Rule Engine (Drools)
 └───────────────┘
```