# 🎙️ AI-Based Recruiter Voice Agent

An AI-powered voice-based interview platform that automates the initial interview process using Speech Recognition, Natural Language Processing (NLP), Sentiment Analysis, and Generative AI.

The system analyzes candidate resumes, generates personalized interview questions based on job descriptions, evaluates spoken responses, and provides AI-generated feedback to help candidates improve their interview performance.

---

## 📌 Project Overview

The **Recruiter Voice Agent** is designed to simulate an AI-powered recruitment interview.

Candidates can upload their resume and the relevant Job Description (JD), participate in a voice-based mock interview, and receive an evaluation report based on their responses.

The application combines multiple AI technologies into a single platform to make interview preparation more interactive and efficient.

### 🎯 Objectives

- Automate initial interview question generation.
- Analyze candidate resumes against job descriptions.
- Convert spoken answers into text using Speech-to-Text.
- Perform sentiment analysis on candidate responses.
- Evaluate answers based on content relevance and clarity.
- Generate personalized feedback using Generative AI.
- Convert interview questions into speech using Text-to-Speech.
- Generate a final interview performance report.

---

## ✨ Key Features

### 1. Resume and Job Description Analysis
- Upload candidate resume in PDF format.
- Upload Job Description (JD) in PDF format.
- Extract text from both documents.
- Identify matching skills using keyword-based matching.
- Calculate resume-JD skill match percentage.

### 2. AI-Based Interview Question Generation
- Uses Google Gemini 2.5 Flash.
- Generates five interview questions based on the candidate's resume and JD.
- Includes an introductory question.
- Provides fallback questions if AI generation fails.

### 3. Speech-to-Text (STT)
- Accepts candidate responses through a microphone.
- Uses a custom Speech-to-Text module.
- Converts audio responses into text.
- Processes the transcribed text for further analysis.

### 4. Sentiment Analysis
- Uses the pretrained CardiffNLP RoBERTa sentiment model.
- Classifies candidate responses into:
  - Positive
  - Neutral
  - Negative
- Returns a sentiment confidence score.

### 5. Answer Evaluation
Evaluates candidate responses using two scoring parameters:

- **Content Score:** Checks keyword relevance between the interview question and candidate answer.
- **Clarity Score:** Evaluates answer length and filler-word usage.

### 6. AI-Generated Feedback
Uses Google Gemini to generate structured feedback:

- Clarity and confidence feedback.
- Content quality feedback.
- Suggestions for improvement.

### 7. Text-to-Speech (TTS)
- Converts interview questions into audio.
- Allows candidates to listen to questions instead of reading them.
- Returns generated audio in MP3 format.

### 8. Interview Summary
Generates a final performance report containing:

- Total questions answered.
- Average sentiment confidence.
- Average content score.
- Average clarity score.
- Overall interview score.
- Strengths and weaknesses.
- Improvement recommendations.

---

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask |
| Generative AI | Google Gemini 2.5 Flash |
| Speech Recognition | Whisper / Custom STT Module |
| NLP Framework | Hugging Face Transformers |
| Sentiment Analysis | CardiffNLP RoBERTa |
| Resume Processing | PDF Parser |
| Text-to-Speech | Custom TTS Module |
| Frontend | HTML, CSS, JavaScript |
| Environment Management | Python dotenv |
| API Communication | Flask REST APIs |

---

## 🏗️ System Architecture

The application follows a modular architecture in which Flask acts as the central backend controller.

```text
                  USER / CANDIDATE
                         |
                         v
              FRONTEND INTERFACE
              (HTML, CSS, JavaScript)
                         |
                         v
                FLASK BACKEND
                    app.py
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      RESUME/JD       INTERVIEW       VOICE
      ANALYSIS        GENERATION      PROCESSING
          |              |              |
          v              v              v
      PDF Parser      GEMINI API       STT MODULE
          |              |              |
          v              v              v
      Keyword       Personalized    Transcribed
      Matching       Questions        Text
          |                             |
          |                             v
          |                       SENTIMENT ANALYSIS
          |                       (RoBERTa Model)
          |                             |
          |                             v
          |                       ANSWER EVALUATION
          |                       (Content + Clarity)
          |                             |
          |                             v
          |                       GEMINI FEEDBACK
          |                             |
          +--------------+--------------+
                         |
                         v
                 INTERVIEW MANAGER
                         |
                         v
                 RESULTS GENERATION
                         |
                         v
                SUMMARY DASHBOARD
```

### System Workflow

1. Candidate uploads resume and Job Description.
2. PDF parser extracts document text.
3. The system performs resume-JD keyword matching.
4. Gemini generates personalized interview questions.
5. The candidate answers questions through a microphone.
6. Speech-to-Text converts audio into text.
7. RoBERTa performs sentiment classification.
8. The scoring module calculates content and clarity scores.
9. Gemini generates personalized feedback.
10. Interview Manager maintains questions and responses.
11. The system generates the final interview summary.

---

## 📂 Project Directory Structure

```text
recruiter_voice_agent/
│
├── app.py
│
├── src/
│   ├── stt/
│   │   └── speech_to_text.py
│   │
│   ├── tts/
│   │   └── text_to_speech.py
│   │
│   ├── nlu/
│   │   └── pdf_parser.py
│   │
│   └── interview/
│       └── interview_manager.py
│
├── templates/
│   ├── index.html
│   └── summary.html
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/Unnatiy200/recruiter_voice_agent.git

cd recruiter_voice_agent
```

### Step 2: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment:

**Windows:**
```bash
.venv\Scripts\activate
```

**Linux / macOS:**
```bash
source .venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create a `.env` file in the root directory.

```env
GOOGLE_API_KEY=your_google_gemini_api_key
```

Get your API key from Google AI Studio:

https://aistudio.google.com/apikey

Never upload your actual API key to GitHub.

### Step 5: Run the Application

```bash
python app.py
```

Open your browser and navigate to:

```text
http://127.0.0.1:5000/
```

---

## 🔗 API Endpoints

The Flask backend provides the following API endpoints:

| Endpoint | Method | Description |
|---|---|---|
| `/` | GET | Loads the home page |
| `/analyze_resume` | POST | Analyzes resume and JD |
| `/start_interview` | POST | Generates interview questions |
| `/voice_input` | POST | Processes candidate audio responses |
| `/speak_question` | POST | Converts questions into speech |
| `/summary` | GET | Displays interview performance report |

---

## 🧠 AI and ML Models

### 1. Whisper (Speech Recognition)

Used through the custom Speech-to-Text module to convert candidate audio responses into text.

### 2. CardiffNLP RoBERTa

Model:

`cardiffnlp/twitter-roberta-base-sentiment-latest`

Used for three-class sentiment classification:

- Positive
- Neutral
- Negative

Hugging Face model:
https://huggingface.co/cardiffnlp/twitter-roberta-base-sentiment-latest

### 3. Google Gemini 2.5 Flash

Used for:
- Personalized interview question generation.
- Context-based answer feedback.
- Suggestions for improving candidate responses.

### 4. Custom Scoring Mechanism

The application calculates content and clarity scores using a rule-based evaluation approach.

**Overall Interview Score:**

```text
Interview Score =
(Content Score + Clarity Score + Confidence Score) / 3
```

Where the confidence score is converted to a percentage before calculating the average.

---

## 📊 Evaluation Parameters

| Parameter | Evaluation Method |
|---|---|
| Sentiment | RoBERTa classification |
| Confidence | Sentiment model probability |
| Content | Question keyword matching |
| Clarity | Filler words and answer length |
| Overall Performance | Average of three scores |

Note: Sentiment probability is a model confidence measure, not a direct measurement of the candidate's actual speaking confidence.

---

## 🚀 Future Enhancements

- Implement semantic resume-JD matching using Sentence-BERT.
- Introduce advanced answer evaluation using transformer-based models.
- Add speech fluency, pronunciation, and pause analysis.
- Implement emotion and voice-tone analysis.
- Add candidate authentication and individual interview sessions.
- Store interview results using PostgreSQL or MongoDB.
- Build a recruiter dashboard for managing multiple candidates.
- Introduce multilingual interview support.
- Improve scoring using domain-specific evaluation datasets.

---

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Python backend development using Flask.
- Integrating pretrained NLP models using Hugging Face.
- Working with Speech-to-Text and Text-to-Speech technologies.
- Integrating Large Language Models using Gemini API.
- Building AI-powered REST API applications.
- Processing PDF documents and extracting information.
- Developing sentiment analysis and answer evaluation pipelines.
- Integrating multiple AI components into one application.

---

## 👩‍💻 Author

**Unnati Yadav**

B.Tech – Computer Science and Engineering (AI & ML)

GitHub: https://github.com/Unnatiy200

---

## ⭐ Acknowledgements

- Google Gemini API
- Hugging Face Transformers
- CardiffNLP
- OpenAI Whisper

---

*Built as an AI/ML project to explore intelligent recruitment automation and voice-based interview assistance.*