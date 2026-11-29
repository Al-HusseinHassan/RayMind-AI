# Project Structure and Setup Guide

This document explains the project's directory structure, the responsibility of each folder and file, and the steps required for collaborators to configure and run the project locally.

## 1. Project Structure

```text
RayMind-AI/
│
├── app.py
├── config.py
├── requirements.txt
├── README.md
│
├── machine_learning_model/
│   ├── best_model_CT.keras
│   ├── best_model_CXR.keras
│   ├── best_model_Cough_sound.keras
│   ├── class_names.json
│   ├── config.json
│   └── prediction.py
│
└── chatbot/
    │
    ├── agents/
    │   ├── llm_query_analyzer/
    │   ├── trigger/
    │   └── llm_response_generator/
    │
    └── knowledge/
        ├── chroma_db/
        ├── documents/
        ├── document_loader.py
        ├── embeddings.py
        ├── text_splitter.py
        ├── vector_store.py
        └── retriever.py
```

## 2. Machine Learning Module

### `machine_learning_model/`

Responsible for classifying medical images and predicting respiratory disease categories.

| File                           | Description                                                                                                                          |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `best_model_CT.keras`          | Selected trained model for CT scan classification.                                                                                   |
| `best_model_CXR.keras`         | Selected trained model for chest X-ray classification.                                                                               |
| `best_model_Cough_sound.keras` | Selected trained model for cough-sound spectrogram classification.                                                                   |
| `class_names.json`             | Stores the class labels used by the prediction models.                                                                               |
| `config.json`                  | Contains model configuration settings.                                                                                               |
| `prediction.py`                | Loads the appropriate model, preprocesses the input image, performs inference, and returns the predicted class and confidence score. |

For each modality, two training approaches were evaluated: training a CNN from scratch and transfer learning using VGG19. The best-performing model for each modality was selected for the final application.

## 3. Chatbot Module

The `chatbot/` directory contains the components responsible for the AI-powered medical chatbot, which combines language models with Retrieval-Augmented Generation (RAG).

### 3.1 `agents/`

Contains the agents and components responsible for processing user queries and generating responses.

| Folder                    | Description                                                                                                                  |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `llm_query_analyzer/`     | Analyzes user queries using an LLM and extracts metadata, such as relevant diseases, medical topics, and imaging modalities. |
| `trigger/`                | Coordinates the chatbot workflow by determining when to retrieve medical information or execute image prediction.            |
| `llm_response_generator/` | Generates contextual responses using the LLM, retrieved medical knowledge, prediction results, and conversation history.     |

### 3.2 `knowledge/`

Responsible for collecting, processing, storing, and retrieving medical information.

| File / Folder        | Description                                                                              |
| -------------------- | ---------------------------------------------------------------------------------------- |
| `documents/`         | Stores medical PDF documents used as the knowledge source.                               |
| `chroma_db/`         | Stores the persistent ChromaDB vector database.                                          |
| `document_loader.py` | Loads medical documents from PDF files.                                                  |
| `text_splitter.py`   | Splits loaded documents into smaller chunks for efficient retrieval.                     |
| `embeddings.py`      | Converts document chunks into numerical vector representations.                          |
| `vector_store.py`    | Creates and manages the ChromaDB vector store.                                           |
| `retriever.py`       | Retrieves relevant medical document chunks based on user queries and extracted metadata. |

## 4. Project Configuration

### `config.py`

Contains project-level configuration and path management, helping different modules access project resources consistently.

### `requirements.txt`

Contains the Python dependencies required to install and run the project.

### `app.py`

The main application entry point, built using Streamlit.

Its responsibilities include:

- Providing the user interface.
- Handling medical image uploads.
- Displaying image classification results.
- Providing the interactive chatbot interface.
- Managing user conversations.
- Connecting the machine learning and chatbot components.

## 5. Installation and Setup

Follow these steps to run RayMind-AI on your local machine.

### Step 1: Clone the repository

Make sure Git is installed, then open a terminal and run:

```bash
git clone https://github.com/Al-HusseinHassan/RayMind-AI.git
```

Navigate to the project directory:

```bash
cd RayMind-AI
```

### Step 2: Set up a Python environment

The project uses Python 3.11.

Create a virtual environment:

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\activate
```

On macOS or Linux:

```bash
source venv/bin/activate
```

### Step 3: Install dependencies

Install the required packages:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Step 4: Configure your own Gemini API key

The chatbot uses the Google Gemini API. Each collaborator must obtain their own API key rather than using another team member's personal key.

1. Visit [Google AI Studio](https://aistudio.google.com/).
2. Sign in with your Google account.
3. Create or obtain your Gemini API key.
4. In the project root directory, create a folder named `.streamlit` if it does not already exist.
5. Inside that folder, create a file named `secrets.toml`.

The directory should look like this:

```text
RayMind-AI/
│
├── .streamlit/
│   └── secrets.toml
│
├── app.py
├── config.py
└── ...
```

Add your own API key to `secrets.toml`:

```toml
GEMINI_API_KEY = "YOUR_PERSONAL_GEMINI_API_KEY"
```

Replace `YOUR_PERSONAL_GEMINI_API_KEY` with the key you obtained from Google AI Studio.

**Important security considerations:**

- Never commit `secrets.toml` to GitHub.
- Never share your API key publicly or include it in source code.
- Each collaborator should use their own API key.
- Make sure `.streamlit/secrets.toml` is included in `.gitignore`.

### Step 5: Run the application

Once the dependencies and API key are configured, start the application:

```bash
streamlit run app.py
```

Streamlit will start a local server and provide a URL, usually:

```text
http://localhost:8501
```

Open the URL in your browser to use RayMind-AI.

## 6. Collaborator Configuration

Every collaborator should independently complete the installation and configuration steps.

| Requirement         | Collaborator responsibility                         |
| ------------------- | --------------------------------------------------- |
| Python 3.11         | Install locally.                                    |
| Git                 | Install locally to clone and update the repository. |
| Python dependencies | Install using `requirements.txt`.                   |
| Gemini API key      | Obtain and configure their own key.                 |
| `secrets.toml`      | Create locally; do not commit it.                   |
| Project files       | Obtain through the shared GitHub repository.        |

The API key is personal to each collaborator. Each person's API usage is subject to their own Google account's API access, quotas, and applicable billing arrangements.

## 7. Important Notes

- Do not modify the shared repository to add personal API keys.
- Do not commit virtual environments, local secrets, or other personal configuration files.
- Pull the latest changes from the repository before starting new development work.
- Install any newly added dependencies when `requirements.txt` is updated.
- Keep the machine learning models and knowledge-base resources available in their expected project directories.

The project is designed with modular components, allowing the machine learning models, knowledge retrieval system, and chatbot agents to be maintained and extended independently.
