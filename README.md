# AI Video & Meeting Intelligence Assistant

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge)
![Whisper](https://img.shields.io/badge/Whisper-412991?style=for-the-badge)
![Mistral AI](https://img.shields.io/badge/Mistral_AI-FA520F?style=for-the-badge)
![ChromaDB](https://img.shields.io/badge/ChromaDB-8B5CF6?style=for-the-badge)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-0052CC?style=for-the-badge)

An AI-powered video and meeting intelligence assistant that transforms audio and video content into searchable transcripts, structured summaries, actionable insights, and interactive question-answering using Retrieval-Augmented Generation (RAG).

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Pipeline Components](#pipeline-components)
- [RAG Workflow](#rag-workflow)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Example Usage](#example-usage)
- [Applications](#applications)
- [Future Improvements](#future-improvements)

---

## Overview

Long meetings, lectures, interviews, and videos contain valuable information that often becomes difficult to revisit after the recording ends. Manually reviewing lengthy recordings to extract important discussions, decisions, and action items can be time-consuming.

The AI Video & Meeting Intelligence Assistant addresses this problem by combining speech-to-text models, Large Language Models (LLMs), and Retrieval-Augmented Generation into a unified processing pipeline.

The system accepts YouTube URLs or local audio/video files, transcribes their spoken content, generates structured insights, and enables users to interact with the extracted information through an intelligent conversational interface.

---

## Key Features

- **Flexible Input:** Supports YouTube URLs and local audio/video files.
- **Audio Preprocessing:** Extracts audio and splits lengthy recordings into manageable chunks.
- **Multilingual Speech-to-Text:** Uses local Whisper for English and Sarvam AI for Hindi/Hinglish transcription.
- **Language Translation:** Supports Hindi-to-English translation and transcript normalization.
- **Intelligent Summarization:** Generates titles and structured summaries using LLM-based map-reduce processing.
- **Action Item Extraction:** Identifies tasks, responsibilities, and deadlines when mentioned.
- **Decision Extraction:** Extracts important decisions and conclusions.
- **Open Question Detection:** Identifies unresolved questions and follow-up discussions.
- **RAG-Based Chat:** Enables context-aware question-answering over video transcripts.
- **Interactive Dashboard:** Provides a Streamlit interface with processing indicators, generated insights, and chat history.

---

## System Architecture

```mermaid
flowchart TD
    A[YouTube URL / Audio / Video] --> B[Audio Extraction]
    B --> C[Audio Preprocessing and Chunking]
    C --> D{Language Selection}

    D -->|English| E[Local Whisper]
    D -->|Hindi / Hinglish| F[Sarvam AI]

    E --> G[Transcript]
    F --> H[Translation and Normalization]
    H --> G

    G --> I[Map-Reduce Summarization]
    G --> J[Information Extraction]
    G --> K[Text Chunking]

    I --> L[Title and Summary]
    J --> M[Action Items and Decisions]

    K --> N[Hugging Face Embeddings]
    N --> O[(ChromaDB)]

    P[User Question] --> Q[Semantic Retrieval]
    O --> Q
    Q --> R[Mistral LLM]
    R --> S[Context-Aware Answer]

    L --> T[Streamlit Dashboard]
    M --> T
    S --> T

    style A fill:#2563EB,color:#fff
    style O fill:#7C3AED,color:#fff
    style T fill:#16A34A,color:#fff
```

---

## Pipeline Components

<details>
<summary><b>1. Audio Extraction and Preprocessing</b></summary>

The audio processing module handles different media inputs and prepares them for speech-to-text conversion.

### Responsibilities

- Acquire audio from YouTube URLs.
- Extract audio from local video files.
- Convert audio into suitable processing formats.
- Split lengthy recordings into smaller chunks.
- Prepare audio chunks for transcription.

### Technologies

- yt-dlp
- FFmpeg
- Pydub

```mermaid
flowchart LR
    A[Media Input] --> B[Audio Extraction]
    B --> C[Format Conversion]
    C --> D[Audio Chunking]
    D --> E[Processed Audio]
```

</details>

<details>
<summary><b>2. Speech-to-Text and Translation</b></summary>

The transcription module converts spoken content into textual information using different speech recognition models based on the selected language.

| Language | Transcription Model |
|---|---|
| English | OpenAI Whisper |
| Hindi | Sarvam AI |
| Hinglish | Sarvam AI |

Whisper runs locally, while Sarvam AI provides API-based transcription capabilities for Indian languages.

The generated transcript can then be translated and normalized into English for subsequent language model processing.

### Technologies

- OpenAI Whisper
- Sarvam AI
- Deep Translator

</details>

<details>
<summary><b>3. Map-Reduce Summarization</b></summary>

Long transcripts may exceed the context window of a language model. To handle lengthy recordings, the system uses a map-reduce summarization approach.

### Map Phase

The transcript is divided into smaller text chunks. Each chunk is processed independently by the language model to generate an intermediate summary.

### Reduce Phase

The intermediate summaries are combined and processed to generate a consolidated summary of the entire recording.

```mermaid
flowchart TD
    A[Complete Transcript] --> B[Chunk 1]
    A --> C[Chunk 2]
    A --> D[Chunk 3]

    B --> E[Summary 1]
    C --> F[Summary 2]
    D --> G[Summary 3]

    E --> H[Reduce Chain]
    F --> H
    G --> H

    H --> I[Final Summary]
```

The system also generates a meaningful title based on the transcript.

### Technologies

- LangChain
- LCEL
- Mistral AI
- Prompt Templates

</details>

<details>
<summary><b>4. Structured Information Extraction</b></summary>

Dedicated LLM processing chains extract useful structured information from the transcript.

| Information Type | Description |
|---|---|
| Action Items | Tasks and responsibilities discussed during the recording. |
| Owners | Individuals responsible for specific tasks, when stated. |
| Deadlines | Relevant dates and submission timelines. |
| Key Decisions | Important agreements and conclusions. |
| Open Questions | Unresolved issues requiring further discussion. |

This transforms unstructured conversational data into actionable insights.

### Technologies

- LangChain
- Mistral AI
- Prompt Engineering
- LCEL

</details>

<details>
<summary><b>5. Vector Store and Embedding Generation</b></summary>

The transcript is processed into a searchable knowledge base using semantic embeddings.

### Processing Steps

1. Divide the transcript into smaller text chunks.
2. Generate vector embeddings using a local Hugging Face embedding model.
3. Store the embeddings and corresponding text in ChromaDB.
4. Enable similarity-based retrieval for user queries.

The vector store allows the system to retrieve passages based on semantic relevance rather than relying solely on exact keyword matches.

### Technologies

- Hugging Face
- Sentence Transformers
- LangChain
- ChromaDB

</details>

<details>
<summary><b>6. RAG-Based Question Answering</b></summary>

The Retrieval-Augmented Generation pipeline enables users to ask questions directly about the processed video or meeting.

When a user submits a question, the system retrieves relevant transcript chunks from the vector database and provides them as context to the language model.

The language model then generates an answer based on the retrieved information.

### Responsibilities

- Process user questions.
- Retrieve semantically relevant transcript chunks.
- Construct contextual prompts.
- Generate transcript-grounded responses.

### Technologies

- LangChain
- ChromaDB
- Hugging Face Embeddings
- Mistral AI

</details>

<details>
<summary><b>7. Pipeline Orchestration and User Interface</b></summary>

The main pipeline integrates audio processing, transcription, summarization, information extraction, and RAG into a unified workflow.

The Streamlit interface allows users to:

- Enter a YouTube URL or media file path.
- Select the transcription language.
- Monitor processing progress.
- View generated summaries and transcripts.
- Explore extracted decisions and action items.
- Ask questions about the recording.
- View chat history within the current session.

### Technologies

- Python
- LangChain
- Streamlit

</details>

---

## RAG Workflow

### Phase 1: Knowledge Base Construction

```mermaid
flowchart LR
    A[Transcript] --> B[Text Splitting]
    B --> C[Embedding Generation]
    C --> D[(ChromaDB Vector Store)]

    style D fill:#7C3AED,color:#fff
```

### Phase 2: Retrieval and Answer Generation

```mermaid
sequenceDiagram
    participant U as User
    participant R as Retriever
    participant V as ChromaDB
    participant L as Mistral LLM

    U->>R: Ask a question
    R->>V: Semantic similarity search
    V-->>R: Relevant transcript chunks
    R->>L: Question and retrieved context
    L-->>U: Context-aware answer
```

Instead of passing the complete transcript to the language model for every question, the system retrieves relevant segments and uses them as context.

---

## Technology Stack

| Technology | Application |
|---|---|
| Python | Core application development |
| yt-dlp | YouTube audio acquisition |
| FFmpeg | Audio extraction and format conversion |
| Pydub | Audio preprocessing and chunking |
| OpenAI Whisper | Local speech-to-text |
| Sarvam AI | Hindi and Hinglish transcription |
| Deep Translator | Language translation |
| LangChain | LLM workflow orchestration |
| LCEL | Composition of language model chains |
| Mistral AI | Summarization, extraction, and answer generation |
| Hugging Face | Local text embeddings |
| Sentence Transformers | Semantic embedding generation |
| ChromaDB | Vector storage and semantic retrieval |
| Streamlit | Interactive frontend interface |

---

## Project Structure

```text
AI-Video-Assistant/
│
├── core/
│   ├── transcriber.py
│   ├── translator.py
│   ├── summarizer.py
│   ├── extractor.py
│   ├── vector_store.py
│   └── rag_engine.py
│
├── utils/
│   └── audio_processor.py
│
├── main.py
├── app.py
├── test.py
├── Requirements.txt
├── .gitignore
└── README.md
```

| Module | Responsibility |
|---|---|
| audio_processor.py | Audio acquisition and preprocessing |
| transcriber.py | Speech-to-text conversion |
| translator.py | Language translation |
| summarizer.py | Transcript summarization and title generation |
| extractor.py | Structured information extraction |
| vector_store.py | Embedding generation and vector storage |
| rag_engine.py | Retrieval-augmented question-answering |
| main.py | Pipeline orchestration |
| app.py | Streamlit interface |

---

## Installation and Setup

### 1. Prerequisites

- Python 3.10 or newer
- FFmpeg installed and accessible through the system PATH
- Mistral AI API key
- Sarvam AI API key for Hindi/Hinglish transcription

### 2. Clone the Repository

```bash
git clone <your-repository-url>
cd AI-Video-Assistant
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r Requirements.txt
```

Install the FFmpeg executable separately if it is not already available on your system.

### 5. Configure API Keys

Obtain API keys from:

- [Mistral AI](https://console.mistral.ai/)
- [Sarvam AI](https://dashboard.sarvam.ai/)

Create a `.env` file in the root directory.

Typical environment variable names are:

```env
MISTRAL_API_KEY=your_mistral_api_key
SARVAM_API_KEY=your_sarvam_api_key
```

Verify the variable names expected by the source code. Never upload API keys to a public repository.

### 6. Run the Application

```bash
streamlit run app.py
```

Alternatively, execute the command-line pipeline:

```bash
python main.py
```

---

## Example Usage

### Step 1: Provide Media Input

Enter a YouTube URL or a local audio/video file path.

### Step 2: Select Language

Choose the appropriate English or Hinglish transcription workflow.

### Step 3: Generate Insights

The system processes the recording and generates:

- Session title
- Complete transcript
- Structured summary
- Action items
- Important decisions
- Open questions

### Step 4: Interact with the Recording

Ask questions through the RAG-based chat interface.

### Example Questions

```text
What were the main topics discussed in this meeting?

Summarize the key decisions made.

What action items were assigned to the team?

Were any deadlines mentioned?

Explain the most important concept from this lecture.
```

### Illustrative Output

| Category | Generated Information |
|---|---|
| Title | Product Development Weekly Review |
| Summary | Discussion on feature development and testing progress. |
| Action Item | Prepare the updated product prototype. |
| Key Decision | Prioritize testing before the next release. |
| Open Question | When will the next testing phase begin? |

---

## Applications

- Meeting intelligence and productivity
- Educational lecture summarization
- Interview and podcast analysis
- YouTube content research
- Corporate knowledge management
- Automated note-taking
- Conversational access to recorded information

---

## Key Technical Concepts

This project demonstrates practical implementation of:

- Generative AI and LLM integration
- Speech-to-text inference
- Multilingual natural language processing
- Prompt engineering
- Map-reduce summarization
- Structured information extraction
- LangChain Expression Language
- Semantic embeddings
- Vector databases
- Retrieval-Augmented Generation
- Conversational AI
- Streamlit session management

---

## Limitations

- Transcription quality depends on audio clarity, background noise, and speech patterns.
- Long recordings may require additional processing time.
- Language models can generate inaccurate summaries or extract incorrect information.
- Semantic retrieval may not always identify all relevant transcript sections.
- The system primarily analyzes spoken content rather than visual video frames.
- Confidential recordings require appropriate privacy and data-handling measures.

---

## Future Improvements

- [ ] Speaker diarization and identification.
- [ ] Timestamp-based source citations.
- [ ] PDF and TXT report export.
- [ ] Hybrid retrieval using semantic and keyword search.
- [ ] Retrieval evaluation using Precision@K and Recall@K.
- [ ] Conversation-aware query reformulation.
- [ ] LangGraph-based workflow orchestration.
- [ ] Visual frame analysis for multimodal video understanding.

---
