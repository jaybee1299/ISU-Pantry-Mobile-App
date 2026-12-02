# ISU School Street Pantry – AI Assistant and Registration System

## About the Project

For my IT 244 individual project at Illinois State University, I developed a web application for the School Street Food Pantry. The idea behind the project was to make it easier for students to find information about the pantry and for people interested in volunteering to submit their information.

The application includes an AI assistant that answers questions about pantry services, eligibility, location, and volunteering. It also has registration forms for pantry users and volunteers. I built the backend using Python and Flask, used ChromaDB to search pantry information, and connected Qwen 2.5 3B through Ollama to generate answers.

This is a class project and is currently designed for local testing and demonstration. It is not an official Illinois State University application.

## What the Application Does

The application has two main functions.

**AI Pantry Assistant**

Users can type questions about the food pantry into the website. The application searches a small dataset of pantry questions and answers, retrieves relevant information, and uses Qwen to generate a response.

I also included quick-action buttons for common questions so users do not always have to type everything themselves.

If the local AI model is unavailable, the application can return information directly from the retrieved FAQ data.

**Pantry User and Volunteer Registration**

The application has a registration form where users can select whether they are signing up as a pantry user or a volunteer.

The form collects basic contact information and availability when applicable. After the information is submitted, Flask validates the fields and saves the registration in a local SQLite database.

The application does not currently include account login or volunteer scheduling.

## Software and Tools Used

| Technology | How I Used It |
|---|---|
| Python | Main programming language |
| Flask 3.0.3 | Backend and web application |
| HTML, CSS, JavaScript | Website interface |
| Sentence Transformers 3.0.1 | Converting text into embeddings |
| all-MiniLM-L6-v2 | Embedding model |
| ChromaDB 0.5.5 | Storing and searching pantry FAQ information |
| Qwen 2.5 3B | Generating AI responses |
| Ollama | Running Qwen locally |
| SQLite | Storing registration information |
| pandas 2.2.2 | Cleaning and preparing the dataset |
| Visual Studio Code | Writing and testing code |
| Git and GitHub | Version control and project documentation |

### Required Accounts, Models, and APIs

A GitHub account is needed to manage the repository. Python and Ollama must be installed to run the application locally.

The application uses two models:

- `all-MiniLM-L6-v2` for generating text embeddings.
- `qwen2.5:3b` for generating answers through Ollama.

The current Qwen setup runs locally and does not require a Hugging Face API key. An internet connection may be needed to install dependencies and download the models initially.

## Dataset

I started with 10 frequently asked questions about the School Street Food Pantry. The information was collected from publicly available Illinois State University sources, including the Center for Civic Engagement, ISU News, and Redbird Life.

The dataset contains six columns:

| Column | Description |
|---|---|
| id | Unique identifier |
| category | Type of question |
| audience | Intended users |
| question | Pantry-related question |
| answer | Reference answer |
| source | Where the information came from |

The original dataset is saved in `data/pantry_faq_raw.csv`.

I used `scripts/clean_data.py` to remove unnecessary spaces, standardize values, check for missing information, and remove duplicate questions. The cleaned information is saved in `data/pantry_faq_clean.csv`.

All 10 records were retained after cleaning.

The dataset is still small, so the assistant cannot answer every possible question about food assistance. Important pantry information should be checked against current official sources.

## How the AI Works

When someone submits a question, the application follows these steps:

1. Flask receives the question through `/api/ask`.
2. Sentence Transformers converts the question into an embedding.
3. ChromaDB searches for relevant information in the pantry FAQ dataset.
4. The retrieved information is sent to Qwen through Ollama.
5. Qwen generates an answer based on the available reference information.
6. The website displays the answer and its source.

If Qwen is unavailable, the application can use a retrieved FAQ answer as a fallback.

This approach helps the assistant answer questions using the pantry information I provided instead of relying only on the language model's general knowledge.

## Registration and Database

The registration feature uses SQLite to store information submitted through the website.

When a user completes the registration form, the information is sent to `/api/signup`. Flask checks the submitted fields before saving the record.

I used two different storage systems because they serve different purposes.

**ChromaDB** stores the pantry reference information and embeddings used by the AI assistant.

**SQLite** stores pantry user and volunteer registration records.

The SQLite database is generated locally and should not be uploaded to GitHub with real user information.

## Project Files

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
|   |-- pantry_signups.db
|
|-- scripts/
|   |-- clean_data.py
|   |-- build_vector_db.py
|
|-- vector_db/
|-- requirements.txt
|-- README.md
|-- .gitignore
```

The SQLite database and `vector_db` folder are generated locally. Virtual environments, generated databases, and private configuration files should be excluded from Git.

## How to Run the Project

These instructions are for Windows PowerShell.

### Step 1: Install the Required Software

Install Python, Git, and Ollama.

Ollama can be downloaded from https://ollama.com/download.

### Step 2: Clone the Repository

Open a terminal and run:

```powershell
git clone https://github.com/jaybee1299/ISU-Pantry-Mobile-App.git
cd ISU-Pantry-Mobile-App
```

### Step 3: Create a Virtual Environment

```powershell
python -m venv .venv
```

### Step 4: Install Dependencies

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Using the virtual environment's Python executable directly also works when PowerShell blocks the activation script.

### Step 5: Prepare the FAQ Data

```powershell
.\.venv\Scripts\python.exe scripts/clean_data.py
```

### Step 6: Build the Vector Database

```powershell
.\.venv\Scripts\python.exe scripts/build_vector_db.py
```

This creates the local ChromaDB knowledge base from the cleaned FAQ data.

### Step 7: Download the Qwen Model

```powershell
ollama pull qwen2.5:3b
```

Make sure Ollama is running. The application expects the local Ollama service at `http://127.0.0.1:11434`.

### Step 8: Start the Application

```powershell
.\.venv\Scripts\python.exe app\app.py
```

Open the website in your browser:

http://127.0.0.1:5000/

You should see the pantry assistant and registration form.

## Testing

I tested the application locally using Visual Studio Code, Flask, Ollama, and a web browser.

Some of the tests included:

- Starting the Flask server and opening the website.
- Asking questions about pantry eligibility, location, and volunteering.
- Checking whether Qwen generated responses using the retrieved pantry information.
- Checking whether the assistant displayed reference sources.
- Submitting pantry user and volunteer registrations.
- Checking that registration records were saved in SQLite.
- Submitting an invalid email to test form validation.
- Asking an unrelated question to see how the assistant handled it.

The main features worked during local testing. These tests were performed for the class prototype and do not replace formal security, performance, or usability testing.

## Problems I Encountered

### Setting Up the Python Environment

One issue I encountered was that PowerShell would not allow me to activate my Python virtual environment. It displayed an error saying that scripts were disabled on the system.

Instead of changing the execution policy, I ran Python directly from the virtual environment. For example, on my development computer, I used:

```powershell
.\.venv64\Scripts\python.exe app\app.py
```

This allowed me to run Flask without activating the environment.

### Building the Vector Database

I had to make sure the pantry FAQ data was properly converted into embeddings and stored in ChromaDB.

I used the database-building script to create the collection and later rebuilt it while troubleshooting. I checked that the database files were present before testing the assistant again.

### Connecting the AI Model

Getting the AI model connected was another part of the project that required extra work.

I initially explored using Qwen through Hugging Face. I later used Ollama to run Qwen 2.5 3B locally.

I tested the AI connection separately and then checked that the application could retrieve pantry information and generate responses.

### Saving Registration Information

I needed a way to keep registration information after a form was submitted.

I added SQLite storage and input validation, then tested both pantry user and volunteer registrations. I also inspected the database to confirm that the records were saved.

## Current Limitations

There are still some features that would need to be added before this application could be used by the pantry.

- The website currently runs locally and is not publicly hosted.
- The FAQ dataset contains only 10 records.
- There is no user login or account management system.
- Volunteer scheduling has not been implemented.
- The application has not been tested with actual pantry users.
- More security and privacy protections would be needed before storing real registration information.
- AI responses may still be inaccurate and should be checked against official pantry information.

## Future Improvements

If I continue developing this project, I would like to expand the FAQ dataset, add more verified information about food assistance programs, and improve the assistant's ability to handle different questions.

I would also like to add account login, volunteer scheduling, and a way for pantry staff to manage registrations.

Another improvement would be deploying the website so students and volunteers could access it from their own devices instead of only through my local computer.

## Project Progress

**Task 1 – Data Preparation**

I collected the pantry FAQ information, cleaned the dataset, generated embeddings, and created the first ChromaDB knowledge base.

**Task 2 – Registration**

I added registration forms for pantry users and volunteers, implemented input validation, and connected the application to SQLite.

**Task 3 – AI Integration**

I connected Qwen through Ollama, used ChromaDB to retrieve relevant information, and tested the AI assistant.

**Final Project**

I brought the features together, tested the website and registration process, checked the AI responses, and updated the project documentation for the final demonstration.

## Final Notes

This project gave me experience working with a Python web application, a local language model, a vector database, and a traditional database in the same system.

The current version is a working class prototype. It shows how AI can be used to make pantry information easier to access, while also providing a starting point for future improvements.
