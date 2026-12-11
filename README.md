# Jordan Legal AI Assistant

An AI-powered web application designed to simplify access to Jordanian legal information through an Arabic conversational interface.

## Project Overview

Jordan Legal AI Assistant is a web-based application that helps users search for and understand Jordanian laws and legal information more easily.

The system integrates **Google Gemini API** with **Google Search Grounding** to search online sources, prioritize official Jordanian legal sources when available, and provide simplified Arabic explanations supported by references and source links.

Users can ask legal questions, continue conversations through follow-up questions, and generate structured legal reports in PDF format.

The project aims to improve public access to legal information and support **United Nations Sustainable Development Goal 16: Peace, Justice and Strong Institutions**.

## Project Objectives

- Simplify access to Jordanian legal information.
- Provide clear Arabic explanations of legal topics.
- Reduce the time and effort required for preliminary legal research.
- Provide references and links to relevant legal sources when available.
- Generate and download structured legal reports in PDF format.
- Promote legal awareness and support digital transformation.

## Key Features

### 1. AI-Powered Legal Chat

- Ask questions about Jordanian laws and legal topics.
- Receive simplified Arabic responses.
- Ask follow-up questions within the conversation.

### 2. Online Legal Research

- Integration with Google Gemini API.
- Google Search Grounding for online information retrieval.
- Prioritization of official Jordanian sources when available.
- Display relevant references and source links when available.

### 3. Legal Report Generation

- Generate structured reports based on legal questions.
- Preview generated reports.
- Download reports in PDF format.

### 4. Security

- Server-side API key management.
- User input validation.
- Rate limiting.
- HTTPS communication.
- Secure error handling.
- Protection against prompt injection attempts.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js |
| Backend Framework | Express.js |
| Architecture | MVC |
| AI Integration | Google Gemini API |
| Online Search | Google Search Grounding |
| Version Control | Git & GitHub |

## System Architecture

The application follows the Model-View-Controller (MVC) architectural pattern.

**Main Components:**

- **View:** React.js frontend responsible for user interaction and displaying legal responses.
- **Controller:** Express.js backend responsible for handling requests and coordinating application operations.
- **Model:** Application data and business logic.
- **AI Service:** Google Gemini API integrated with Google Search Grounding to retrieve and generate legal information.

### Request Flow

1. The user submits a legal question through the web interface.
2. The frontend sends the request to the backend.
3. The backend validates the input.
4. The backend communicates with Gemini API.
5. Gemini uses Google Search Grounding to search for relevant online information.
6. The generated response and available references are returned to the frontend.
7. The user can view the answer or request a structured PDF report.

## Security and Legal Disclaimer

Security is an important consideration throughout the project.

The application is designed to keep API credentials on the server side, validate user input, apply rate limiting, and handle errors securely.

**Disclaimer:** Jordan Legal AI Assistant is an informational tool intended to support general legal awareness and preliminary research. It does not provide binding legal advice, replace qualified lawyers, or guarantee the completeness or current validity of legal information. Users should verify important legal matters through official sources or qualified legal professionals.

## Data and Information Sources

The application does not build or maintain a local database of Jordanian legislation.

Instead, it relies on Gemini API and Google Search Grounding to search online information and retrieve relevant legal sources. Official Jordanian sources are prioritized whenever available.

## Project Team

**Institution:** Amman Arab University  
**Course Supervisor:** Dr. Issa Qabajeh  
**Project Manager:** Mohammad Osama Alhayek

| Team Member | Responsibility |
|---|---|
| Mohammad Osama Alhayek | Project Manager & Backend Developer |
| Lara Ahmad Shehadwh | AI Integration |
| Ahmad Osama Alsharawneh | Backend Developer & Testing |
| Asmaa Sa’di Abu Nemeh | Frontend Developer |
| Sohaib Ala Elhaj | Documentation |

## Project Timeline

| Milestone | Date |
|---|---|
| Project Start | December 8, 2026 |
| Part A – Project Initiation | December 11, 2026 |
| Part B – Planning Process | December 25, 2026 |
| Part C – Schedule Management | January 15, 2027 |
| Planned Project Finish | February 8, 2027 |

## Estimated Budget

| Item | Estimated Cost |
|---|---:|
| Initial Development & Setup | 50 JOD |
| Hosting | 72 JOD/year |
| Domain | 12 JOD/year |
| Gemini API & Google Search Grounding | 96 JOD/year |
| **Estimated First-Year Total** | **230 JOD** |

*All costs are preliminary team estimates and may change depending on actual usage and service provider pricing.*

## Project Status

Academic software engineering project currently undergoing planning and development.

Features and implementation details will be updated as development progresses.

## Project Documentation

Project management documents and development materials are maintained in this repository.

## Sustainable Development Goal

This project supports:

**SDG 16 – Peace, Justice and Strong Institutions**

By improving access to understandable legal information and promoting public legal awareness.

---

**Jordan Legal AI Assistant**

*Making Jordanian Legal Information Easier to Understand.*
