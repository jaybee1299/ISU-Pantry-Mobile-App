
# ISU School Street Pantry – AI Assistant and Registration System

## Project Overview

This project is an individual IT 244 application developed for Illinois State University. It is a web-based prototype designed to help School Street Food Pantry users and prospective volunteers access pantry information and submit registration information.

The application combines a Flask web interface, a retrieval-based AI assistant, and a SQLite registration database.

The AI assistant uses verified pantry FAQ reference data to answer questions about eligibility, location, pantry services, and volunteer opportunities. Qwen 2.5 3B runs locally through Ollama and generates responses using information retrieved from ChromaDB.

The project is intended for academic demonstration and local testing. It is not an official Illinois State University application or a production pantry service.

## Project Objectives

The primary objectives are to:

1. Develop an accessible web-based interface for pantry users and volunteers.
2. Provide answers to common pantry questions using reference information.
3. Integrate a local language model with semantic search.
4. Implement pantry user and volunteer registration.
5. Validate submitted information and store signup records.
6. Evaluate the prototype through functional testing.
7. Document the system architecture, limitations, and future improvements.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask 3.0.3 | Web application and API endpoints |
| HTML, CSS, JavaScript | Frontend interface |
| Sentence Transformers 3.0.1 | Text embeddings |
| all-MiniLM-L6-v2 | Embedding model |
| ChromaDB 0.5.5 | Vector database and semantic retrieval |
| Qwen 2.5 3B | Natural-language answer generation |
| Ollama | Local language model runtime |
| SQLite | Signup information storage |
| pandas 2.2.2 | FAQ dataset processing |

## Main Application Features

### 1. AI Pantry Assistant

Users can submit natural-language questions about the School Street Food Pantry.

The assistant:

- Receives questions through the Flask backend.
- Converts questions into embeddings.
- Retrieves relevant FAQ information from ChromaDB.
- Uses Qwen 2.5 3B to generate responses based on retrieved information.
- Displays the answer and reference source.
- Uses a retrieved FAQ answer as a fallback when Qwen is unavailable.
- Provides guidance for certain questions outside the pantry's scope.

The out-of-scope handling is a basic prototype feature and does not guarantee detection of every unrelated question.

### 2. Pantry User Registration

The application includes a signup form for individuals interested in pantry services.

The form collects registration information, performs basic validation, and saves successful submissions in SQLite.

### 3. Volunteer Registration

Prospective volunteers can submit their contact information and availability.

The application validates the submitted fields, stores the registration record, and displays a confirmation message.

Volunteer scheduling and account authentication are not implemented in the current prototype.

### 4. Responsive Web Interface

The application includes:

- A pantry information and AI assistant section.
- Quick-action questions.
- A registration form.
- Submission feedback.
- Source information for AI responses.
- A layout designed for desktop and mobile browsers.

## Data Sources and Preparation

The application uses an initial FAQ reference dataset containing 10 records and 6 columns.

The dataset was manually compiled from publicly available information about the School Street Food Pantry.

Reference sources include:

- Illinois State University Center for Civic Engagement.
- Illinois State University News.
- Illinois State University Redbird Life.

The reference data is intended for prototype development and should be reviewed against current official pantry information before production use.

### Dataset Structure

| Column | Description |
|---|---|
| id | Unique FAQ identifier |
| category | Information category |
| audience | Intended audience |
| question | Common pantry question |
| answer | Reference answer |
| source | Source of information |

### Data Files

- `data/pantry_faq_raw.csv` – Original FAQ dataset.
- `data/pantry_faq_clean.csv` – Cleaned FAQ dataset.
- `scripts/clean_data.py` – Dataset preprocessing script.
- `scripts/build_vector_db.py` – Embedding generation and ChromaDB creation.

### Data Cleaning

The preprocessing stage:

1. Removes unnecessary whitespace.
2. Standardizes category and audience values.
3. Checks for missing required information.
4. Removes duplicate questions.
5. Produces a cleaned CSV file.

The original 10 records were retained after cleaning.

## System Architecture

The application has two main workflows.

### AI Assistant Workflow

1. The user enters a pantry-related question.
2. Flask receives the request through `/api/ask`.
3. Sentence Transformers generates a question embedding.
4. ChromaDB retrieves relevant FAQ documents.
5. The retrieved reference information is passed to Qwen through Ollama.
6. Qwen generates a natural-language answer.
7. Flask returns the response to the web interface.
8. The interface displays the answer and source information.

When the local model is unavailable, the application can return a retrieved FAQ answer instead.

### Registration Workflow

1. The user opens the registration form.
2. The user selects Pantry User or Volunteer.
3. The user enters the requested information.
4. The form sends the information to `/api/signup`.
5. Flask performs input validation.
6. The signup record is stored in SQLite.
7. The application displays a confirmation message.

### Database Architecture

The application separates reference data from operational data.

**ChromaDB**

Stores vector embeddings and reference documents used for pantry question answering.

**SQLite**

Stores pantry user and volunteer signup submissions.

The SQLite database is local and is excluded from Git tracking to avoid publishing submitted personal information.

## Project Structure

```text
ISU-Pantry-Mobile-App/
|
|-- app/
|   |-- app.py
|   |-- templates/
|   |   |-- index.html
|   |-- static/
|       |-- style.css
|
|-- data/
|   |-- pantry_faq_raw.csv
|   |-- pantry_faq_clean.csv
|   |-- pantry_signups.db      (generated locally)
|
|-- scripts/
|   |-- clean_data.py
|   |-- build_vector_db.py
|
|-- vector_db/                 (generated locally)
|-- requirements.txt
|-- README.md
|-- .gitignore
```

Generated databases, virtual environments, and local secrets are excluded from Git.

## Installation and Setup

The following instructions are intended for Windows PowerShell.

### 1. Install Prerequisites

Install:

- Python
- Git
- Ollama

Ollama is available at:

https://ollama.com/download

### 2. Clone the Repository

```powershell
git clone https://github.com/jaybee1299/ISU-Pantry-Mobile-App.git
cd ISU-Pantry-Mobile-App
```

### 3. Create a Python Virtual Environment

```powershell
python -m venv .venv
```

Activate it:

```powershell
.\.venv\Scripts\Activate.ps1
```

If PowerShell execution policy prevents activation, use the virtual environment's Python executable directly.

### 4. Install Python Dependencies

```powershell
python -m pip install -r requirements.txt
```

The first installation may take some time because Sentence Transformers and ChromaDB install additional dependencies.

### 5. Build the ChromaDB Knowledge Base

```powershell
python scripts/build_vector_db.py
```

This command reads `data/pantry_faq_clean.csv`, generates embeddings, and creates the local `vector_db/` directory.

The vector database is not stored in GitHub because it can be rebuilt from the included reference dataset.

### 6. Download the Qwen Model

```powershell
ollama pull qwen2.5:3b
```

Ensure the Ollama application or local service is running.

The application expects Ollama to be available at:

```text
http://127.0.0.1:11434
```

### 7. Start the Flask Application

```powershell
python app/app.py
```

### 8. Open the Website

Open:

http://127.0.0.1:5000/

The application should display the AI assistant and registration form.

## API Endpoints

### POST /api/ask

Accepts a user question and returns pantry-related information using the retrieval and AI workflow.

The application can report whether the answer was generated through Qwen or provided through an alternative response method.

### POST /api/signup

Accepts registration information for pantry users and volunteers.

The backend validates submitted information and saves successful submissions to the local SQLite database.

## Testing and Evaluation

The prototype was tested locally using Visual Studio Code, Flask, Ollama, and a web browser.

| Test Case | Observed Result |
|---|---|
| Start Flask application | Passed |
| Load web interface | Passed |
| Ask an eligibility question | Passed |
| Ask a pantry location question | Passed |
| Ask about volunteering | Passed |
| Generate a response using Qwen | Passed |
| Display FAQ source information | Passed |
| Submit volunteer registration | Passed |
| Verify registration in SQLite | Passed |
| Reject invalid email in the form | Passed |
| Provide guidance for a tested unrelated question | Passed |

The registration database was inspected directly using Python and SQLite queries. Test records were found for both pantry users and volunteers.

The assistant was tested using common pantry questions and returned responses through the local Qwen model.

These are functional prototype tests, not a formal security assessment, load test, or comprehensive AI accuracy evaluation.

## Reliability and Error Handling

The application includes basic validation for submitted questions and registration information.

The AI assistant can use a retrieved FAQ response when the local Qwen model is unavailable.

Using local FAQ information helps keep responses relevant to the pantry, although generated answers may still contain errors. Users should verify important details against official pantry information.

## Design Decisions

### Why Flask?

Flask is lightweight, integrates with Python-based AI libraries, and supports the backend API requirements of the prototype.

### Why SQLite?

SQLite provides simple local persistent storage without requiring a separate database server.

### Why ChromaDB?

ChromaDB supports semantic retrieval from the pantry FAQ dataset and works with Sentence Transformers.

### Why Qwen and Ollama?

Qwen provides natural-language response generation, while Ollama allows the model to run locally without requiring a cloud-based AI service for inference.

### Why Separate Databases?

FAQ reference information and registration submissions have different purposes.

ChromaDB is used for semantic retrieval, while SQLite is used for structured operational records.

## Performance and Scalability

The initial FAQ dataset contains only 10 records, so semantic retrieval operates on a small knowledge base.

AI response speed depends on the local computer's processing resources and available memory.

The current architecture is suitable for local academic demonstration. A production version would require additional performance testing, stronger security controls, and potentially a more scalable database and deployment environment.

## Current Limitations

- The system is a local web prototype rather than a native mobile application.
- The reference dataset contains only 10 FAQ records.
- User authentication and account management are not implemented.
- Volunteer scheduling is not implemented.
- The application is not deployed for public use.
- The system has not been tested with actual pantry users.
- Formal load testing and security testing have not been completed.
- AI answers require continued validation against official pantry information.
- Additional privacy protections would be needed before storing real user information in production.

## Future Improvements

Potential improvements include:

1. User authentication and account management.
2. Volunteer scheduling and availability management.
3. Additional verified pantry reference information.
4. More comprehensive AI accuracy testing.
5. Expanded backend validation and security protections.
6. Secure deployment and database hosting.
7. Accessibility and usability testing.
8. Feedback collection from pantry staff and users.

## Development Milestones

### Task 1 – Data Preparation and Initial AI Prototype

Created and cleaned the pantry FAQ dataset, generated vector embeddings, and established the initial ChromaDB-based retrieval system.

### Task 2 – Registration and Persistent Storage

Added pantry user and volunteer signup functionality, basic input validation, and SQLite persistence.

### Task 3 – AI Integration and System Evaluation

Integrated Qwen 2.5 3B through Ollama, connected AI generation to FAQ retrieval, and tested the registration and question-answering workflows.

### Final Project – Integration and Demonstration

Refined the Flask backend, updated the web interface, verified AI-generated responses and signup persistence, improved error handling, and prepared the repository for demonstration.

## Conclusion

The ISU School Street Pantry AI Assistant and Registration System demonstrates the integration of a local language model, semantic search, and structured data storage in a single Flask application.

The completed prototype supports pantry-related question answering and pantry user and volunteer registration. It provides a foundation for future development while remaining an academic demonstration system rather than a production service.
