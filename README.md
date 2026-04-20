# TUTOR — Personalized KG-RAG Tutor System

An adaptive learning system built with Streamlit that turns your textbooks into a personalized learning experience. It combines **Knowledge Graphs**, **Retrieval-Augmented Generation (RAG)**, and a **Student Model** to create tailored learning paths, study sessions, and quizzes that adapt to your strengths and weaknesses.

## Features

- **Document Processing** — Upload PDF textbooks; the system chunks, embeds, and indexes them into a FAISS vector store.
- **Knowledge Graph** — Concepts and their prerequisite relationships are extracted and visualized as an interactive graph.
- **Personalized Learning Paths** — A topologically-ordered study plan is generated based on the graph and the student's current mastery.
- **Study Mode** — Topic-by-topic explanations grounded in your uploaded materials using RAG.
- **Adaptive Quizzes** — Auto-generated questions (MCQ, short answer) with difficulty tuned to the student model.
- **Student Model** — Tracks mastery, strengths, and weaknesses across topics and adapts future content.
- **Local-first LLM** — Uses [Ollama](https://ollama.com) so your data stays on your machine.

## Architecture

```
TUTOR/
├── app.py                  # Streamlit entry point
├── tutor_system.py         # Main PersonalizedTutorSystem class (LLM, embeddings, FAISS)
├── core/                   # Core domain logic
│   ├── document_processor.py   # PDF parsing, chunking, concept extraction
│   ├── knowledge_graph.py      # Graph building & visualization
│   ├── learning_path.py        # Learning path generation
│   ├── quiz_generator.py       # Quiz question generation
│   └── student_model.py        # Mastery tracking
├── ui/                     # Streamlit UI components
│   ├── sidebar.py
│   ├── components.py
│   ├── styling.py
│   ├── knowledge_graph_ui.py
│   ├── learning_path_ui.py
│   ├── study_mode_ui.py
│   └── quiz_ui.py
└── utils/                  # Helpers
    ├── file_handling.py
    ├── logging_config.py
    └── state_utils.py
```

## Requirements

- Python 3.10+
- [Ollama](https://ollama.com) running locally on port `11434`
- An Ollama model pulled (default: `llama3.2:latest`)
  ```bash
  ollama pull llama3.2
  ```
- (Optional) CUDA-enabled GPU for faster embeddings

## Installation

```bash
# 1. Clone the repository
git clone https://github.com/Lokiammu/TUTOR.git
cd TUTOR

# 2. Create a virtual environment
python -m venv .venv
source .venv/bin/activate      # on Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
```

## Running the App

Make sure Ollama is running, then:

```bash
streamlit run app.py
```

Open the URL Streamlit prints (usually `http://localhost:8501`).

## Usage

1. **Initialize** the tutor system from the sidebar (pick your Ollama model).
2. **Upload** one or more PDF textbooks and optionally a list of topics/questions.
3. Wait for processing — the system extracts concepts and builds the knowledge graph.
4. Navigate between:
   - **Knowledge Graph** — visual map of concepts and prerequisites
   - **Learning Path** — ordered study plan
   - **Study Mode** — topic-level explanations grounded in your materials
   - **Quiz** — adaptive quizzes with feedback
5. The **Student Model** updates as you study and take quizzes, adjusting future content.

## Tech Stack

- **UI**: Streamlit
- **LLM runtime**: Ollama (local)
- **RAG**: LangChain, FAISS
- **Embeddings**: `sentence-transformers/all-MiniLM-L6-v2` via HuggingFace
- **Graph**: NetworkX + Plotly
- **PDF**: PyPDF2
- **ML**: PyTorch

## Troubleshooting

- **Ollama not reachable** — ensure `ollama serve` is running on `http://localhost:11434`.
- **Out of memory when processing PDFs** — reduce `chunk_size` in `tutor_system.py` or process fewer PDFs at a time.
- **Slow embeddings** — install a CUDA build of PyTorch to enable GPU acceleration.
- **UI frozen** — restart the Streamlit app; check the terminal logs for errors.

## License

MIT
