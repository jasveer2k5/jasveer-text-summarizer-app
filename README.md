# 📝 AI Text Summarizer using Hugging Face Transformers

An AI-powered Text Summarization web application built using Python, FastAPI, and Hugging Face Transformers (T5). This project uses Natural Language Processing (NLP) to generate concise summaries from lengthy text.

## 🚀 Features

- AI-powered text summarization
- Uses Hugging Face T5 Transformer model
- Simple and user-friendly web interface
- FastAPI backend for processing requests
- Automatic text cleaning and preprocessing
- Generates concise summaries
- Supports CPU and GPU execution

## 🛠️ Technologies Used

- Python
- FastAPI
- Hugging Face Transformers
- T5 Model
- PyTorch
- HTML
- CSS
- JavaScript
- Jinja2

## 📂 Project Structure

```text
Text-Summarizer-Using-HuggingFace/
│
├── app.py
├── index.html
├── saved_summary_model/
│   ├── config.json
│   ├── generation_config.json
│   ├── model.safetensors
│   ├── tokenizer_config.json
│   └── tokenizer.json
│
├── requirements.txt
└── README.md
```

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/jasveer2k5/Text-Summarizer-Using-HuggingFace.git
```

### 2. Navigate to the Project Directory

```bash
cd Text-Summarizer-Using-HuggingFace
```

### 3. Install Required Libraries

```bash
pip install fastapi uvicorn transformers torch sentencepiece jinja2
```

### 4. Run the Application

```bash
python -m uvicorn app:app --reload
```

### 5. Open in Browser

Visit:

http://127.0.0.1:8000/

## 🧠 How It Works

1. User enters or pastes text into the web interface.
2. The input text is sent to the FastAPI backend.
3. Text is cleaned and tokenized.
4. The T5 Transformer model processes the input.
5. The model generates a summarized version.
6. The summary is displayed on the web page.

## 📌 API Endpoint

**POST /summarize/**

Request:

```json
{
  "dialogue": "Enter your text here."
}
```

Response:

```json
{
  "summary": "Generated summary appears here."
}
```

## 🎯 Applications

- Document Summarization
- Article Summarization
- Text Processing
- NLP-based Applications
- Educational Content Summarization

## 🔮 Future Improvements

- Support for multiple languages
- File upload functionality
- Summary download option
- Improved summarization accuracy
- Cloud deployment

## 👩‍💻 Developer

**GitHub Username:** jasveer2k5

**GitHub Profile:** https://github.com/jasveer2k5

**Project Repository:** https://github.com/jasveer2k5/Text-Summarizer-Using-HuggingFace

## 📄 License

No license has been specified for this project.
