# ISU School Street Pantry – AI Assistant and Registration System

## About the Project

For my IT 244 individual project at Illinois State University, I developed a web application for the School Street Food Pantry. The purpose of the project was to make it easier for students to find information about pantry services and provide a way for students and volunteers to submit their registration information.

The application includes an AI assistant that answers questions about pantry eligibility, location, services, and volunteering. It also includes a registration form that saves submitted information in a database.

I developed the application using Python, Flask, ChromaDB, SQLite, and Qwen through Ollama. This is a class project designed for local testing and demonstration, not an official Illinois State University application.

## Initial Development

I started by collecting information about the School Street Food Pantry and organizing it into a dataset of 10 frequently asked questions. The questions covered pantry services, eligibility, location, and volunteer opportunities.

I used Python and pandas to clean the dataset, check for missing information, and remove unnecessary spaces. The original data was saved in `data/pantry_faq_raw.csv`, while the cleaned version was saved in `data/pantry_faq_clean.csv`.

I then used Sentence Transformers to generate text embeddings and ChromaDB to store the information for searching. During this stage, I also created the Flask application and began working on the website interface.

My initial goal was to get the dataset, vector database, and basic application working before adding more features.

## Final Development

For the final version, I focused on improving the website, connecting the AI model, and completing the registration system.

**AI Assistant**

The AI assistant allows users to ask questions about the pantry. Flask receives the question through `/api/ask`, and ChromaDB searches the FAQ dataset for relevant information.

The retrieved information is passed to Qwen 2.5 3B through Ollama to generate a response. I also added quick-action buttons for common questions. If the AI model is unavailable, the application can return information directly from the FAQ dataset.

**Registration System**

I added registration forms for pantry users and volunteers. The forms collect contact information and availability when applicable.

Flask validates the submitted information through `/api/signup` and saves the records in SQLite. The registration system currently does not include account login or volunteer scheduling.

## Software, Models, and Requirements

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask 3.0.3 | Web application and API endpoints |
| HTML, CSS, JavaScript | Website interface |
| pandas 2.2.2 | Dataset preparation |
| Sentence Transformers 3.0.1 | Generating text embeddings |
| all-MiniLM-L6-v2 | Embedding model |
| ChromaDB 0.5.5 | Storing and retrieving FAQ information |
| Qwen 2.5 3B | Generating AI responses |
| Ollama | Running Qwen locally |
| SQLite | Storing registration records |
| Visual Studio Code | Development and testing |
| Git and GitHub | Version control and documentation |

A GitHub account is required to manage the repository. Python and Ollama must be installed to run the application locally.

I initially explored connecting Qwen through Hugging Face, but the final setup uses Ollama to run `qwen2.5:3b` locally without requiring a Hugging Face API key.

## Project Files

```text
ISU-Pantry-Mobile-App/
|
|-- app/
|   |-- app.py
|   |-- static/
|   |   |-- style.css
|   |-- templates/
|       |-- index.html
|
|-- data/
|   |-- pantry_faq_raw.csv
|   |-- pantry_faq_clean.csv
|
|-- scripts/
|   |-- clean_data.py
|   |-- build_vector_db.py
|
|-- requirements.txt
|-- README.md
|-- .gitignore
```

ChromaDB and SQLite database files are generated locally. Private configuration files, virtual environments, and registration data are excluded from GitHub.

## How to Run the Application

These instructions are for Windows PowerShell.

**1. Clone the repository**

```powershell
git clone https://github.com/jaybee1299/ISU-Pantry-Mobile-App.git
cd ISU-Pantry-Mobile-App
```

**2. Create a virtual environment**

```powershell
python -m venv .venv
```

**3. Install dependencies**

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**4. Prepare the FAQ dataset**

```powershell
.\.venv\Scripts\python.exe scripts/clean_data.py
```

**5. Build the vector database**

```powershell
.\.venv\Scripts\python.exe scripts/build_vector_db.py
```

**6. Download the AI model**

Install Ollama from https://ollama.com/download, then run:

```powershell
ollama pull qwen2.5:3b
```

Make sure Ollama is running.

**7. Start the Flask application**

```powershell
.\.venv\Scripts\python.exe app\app.py
```

Open `http://127.0.0.1:5000/` in a browser.

## Problems I Encountered and Solutions

**Python Environment:** PowerShell initially prevented me from activating my virtual environment because script execution was disabled. I worked around this by running Python directly from the virtual environment instead of changing the execution policy.

**Vector Database:** I encountered some difficulties while setting up ChromaDB and making sure the FAQ information was stored correctly. I rebuilt the vector database and checked that the collection and database files were created successfully.

**AI Integration:** Connecting Qwen required additional troubleshooting. I initially explored Hugging Face before switching to Ollama to run Qwen locally. I tested the connection and worked on getting the model to use the retrieved pantry information when answering questions.

**Registration Storage:** I needed to make sure submitted registration information was saved properly. I added SQLite storage and input validation, then tested the forms and checked the database records.

**GitHub:** During the final submission, my local Git branch and GitHub had different commits. I resolved an interrupted rebase, merged the changes, and pushed the updated project to GitHub.

## Testing

I tested the application locally using Visual Studio Code, Flask, Ollama, and a web browser.

My tests included asking pantry-related questions, checking the AI responses and sources, submitting user and volunteer registrations, testing invalid form entries, and confirming that registration records were saved in SQLite.

The main features worked during local testing. However, the application has not undergone formal security, performance, or usability testing.

## Limitations and Future Improvements

The application currently runs locally and is not publicly hosted. The FAQ dataset is also limited, so the assistant may not answer every question accurately.

In the future, I would like to expand the dataset, add account login, introduce volunteer scheduling, and create a dashboard for pantry staff. I would also like to deploy the application so students and volunteers could access it from their own devices.

## Final Reflection

This project helped me gain experience working with a web application, an AI model, a vector database, and a traditional database in one system.

I started with data preparation and a basic Flask prototype. By the end of the project, I had developed an AI assistant, added registration functionality, improved the website, and documented the issues I encountered.

Working through the technical problems also helped me become more comfortable with debugging, testing, and using GitHub to manage my code.

## Repository

https://github.com/jaybee1299/ISU-Pantry-Mobile-App
