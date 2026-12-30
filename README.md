# 🔬 ResearchMind – Multi-Agent AI Research System

### From a single research topic to a structured, AI-generated research report.

ResearchMind is an AI-powered multi-agent research assistant designed to automate the research process. It uses specialized AI agents to search the web, extract relevant information, generate structured research reports, and evaluate the quality of the generated content.

Instead of depending on a single AI response, ResearchMind follows a collaborative multi-agent workflow where each agent performs a specific task.

<p align="center">
  <a href="https://researchmind-multi-agent-ai-hqfbwwdxw2appynmmydzfz3.streamlit.app/">
    <img src="https://img.shields.io/badge/🚀_Live_Demo-Launch_ResearchMind-orange?style=for-the-badge" />
  </a>
  <a href="https://github.com/parthphoenix/ResearchMind-Multi-Agent-AI">
    <img src="https://img.shields.io/badge/GitHub-Repository-black?style=for-the-badge&logo=github" />
  </a>
</p>

---

## 📸 Application Preview

### 1. ResearchMind Interface

The application provides a modern dark-themed interface for entering research topics and monitoring the research workflow.

![ResearchMind Interface](./Reasearch%20mind.png)

### 2. Search Results

The Search Agent collects relevant information from the web, including article titles, sources, URLs, and snippets.

![Search Results Dashboard](./Dark%20Quantum%20Computing%20Results%20Dashboard.png)

### 3. Generated Research Report

The Writer Chain converts the collected information into a structured report containing an introduction, key findings, conclusion, and sources.

![Research Report](./Quantum%20Computing%20Research%20Report.png)

### 4. Report Conclusion and Sources

The generated report includes a conclusion and references to the sources used during research. Users can download the report in Markdown format.

![Report Conclusion](./Dark%20Results%20Dashboard%20with%20Critic%20Feedback.png)

### 5. AI Critic Feedback

The Critic Chain evaluates the generated report, assigns a score out of 10, highlights strengths, identifies areas for improvement, and provides an overall verdict.

![Critic Feedback](./Quantum%20Computing%20Critic%20Feedback%20Dashboard.png)

---

## ✨ Key Features

- 🔍 **Intelligent Web Search:** Retrieves recent and relevant information using the Tavily Search API.
- 📄 **Automated Content Extraction:** Scrapes web pages and extracts useful information using BeautifulSoup.
- 🤖 **Multi-Agent Architecture:** Divides the research process into specialized agents and chains.
- ✍️ **AI Report Generation:** Produces structured and detailed research reports.
- 🧐 **AI-Powered Criticism:** Evaluates report quality and provides constructive feedback with a score out of 10.
- 📊 **Pipeline Tracking:** Displays the progress of individual research stages.
- 🌙 **Modern Dark UI:** Provides a clean and interactive Streamlit interface.
- ⬇️ **Report Download:** Allows users to download generated reports in Markdown format.
- 🔗 **Source References:** Includes source URLs in the generated research report.

---

## 🧠 Multi-Agent Architecture

ResearchMind follows a sequential four-stage workflow.

```text
             USER INPUT
                  |
                  ▼
          ┌───────────────┐
          │ SEARCH AGENT  │
          │               │
          │ Tavily Search │
          └───────┬───────┘
                  |
                  ▼
          ┌───────────────┐
          │ READER AGENT  │
          │               │
          │ Web Scraping  │
          │ BeautifulSoup │
          └───────┬───────┘
                  |
                  ▼
          ┌───────────────┐
          │ WRITER CHAIN  │
          │               │
          │ Report        │
          │ Generation    │
          └───────┬───────┘
                  |
                  ▼
          ┌───────────────┐
          │ CRITIC CHAIN  │
          │               │
          │ Evaluation &  │
          │ Scoring       │
          └───────┬───────┘
                  |
                  ▼
          ┌───────────────┐
          │ FINAL OUTPUT  │
          │               │
          │ Research      │
          │ Report +      │
          │ Feedback      │
          └───────────────┘
```

### How It Works

**1. Search Agent 🔍**

- Receives the research topic.
- Searches the web using Tavily.
- Retrieves relevant article titles, URLs, and descriptions.
- Provides the collected search results to the next stage.

**2. Reader Agent 📄**

- Analyzes the search results.
- Selects a relevant source URL.
- Scrapes the webpage using Requests and BeautifulSoup.
- Extracts useful textual information for deeper research.

**3. Writer Chain ✍️**

- Receives the research topic and extracted information.
- Organizes the collected information.
- Generates a detailed research report containing:
  - Introduction
  - Key Findings
  - Conclusion
  - Sources

**4. Critic Chain 🧐**

- Reviews the generated research report.
- Assigns a quality score out of 10.
- Identifies the strengths of the report.
- Highlights areas that require improvement.
- Provides a final one-line verdict.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangChain | Agent and chain orchestration |
| OpenAI GPT-4o-mini | Language model |
| Tavily API | Web search |
| BeautifulSoup | Web content extraction |
| Requests | HTTP requests |
| Streamlit | Frontend and web application |
| Python-dotenv | Environment variable management |

---

## 📂 Project Structure

```text
ResearchMind-Multi-Agent-AI/
│
├── app.py
│   └── Streamlit user interface
│
├── agents.py
│   └── Search Agent, Reader Agent,
│       Writer Chain and Critic Chain
│
├── tools.py
│   └── Web search and web scraping tools
│
├── pipeline.py
│   └── Research workflow execution
│
├── requirements.txt
│   └── Project dependencies
│
├── README.md
│   └── Project documentation
│
├── .env.example
│   └── Example environment configuration
│
├── .gitignore
│   └── Files excluded from Git
│
└── Screenshots/
    └── Application screenshots
```

---

## ⚙️ Installation and Setup

Follow these steps to run ResearchMind locally.

### 1. Clone the Repository

```bash
git clone https://github.com/parthphoenix/ResearchMind-Multi-Agent-AI.git
```

### 2. Navigate to the Project Directory

```bash
cd ResearchMind-Multi-Agent-AI
```

### 3. Create a Virtual Environment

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

### 4. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Configure API Keys

Create a `.env` file in the root directory.

Add your API credentials:

```env
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
```

API keys can be obtained from:

- OpenAI: https://platform.openai.com/api-keys
- Tavily: https://app.tavily.com/

### 6. Run the Application

```bash
streamlit run app.py
```

The application will open in your browser, usually at:

```text
http://localhost:8501
```

---

## ☁️ Deployment

ResearchMind is deployed using Streamlit Community Cloud.

**Live Application:**

https://researchmind-multi-agent-ai-hqfbwwdxw2appynmmydzfz3.streamlit.app/

Deployment configuration:

- Hosting: Streamlit Community Cloud
- Source Code: GitHub
- Main File: `app.py`
- Secrets: OpenAI and Tavily API keys configured through Streamlit Secrets

---

## 🔐 Environment Variables and Security

The project requires API credentials to communicate with external services.

For security:

- Never upload your `.env` file to GitHub.
- Never expose API keys in Python source files.
- Use Streamlit Secrets for cloud deployment.
- Add `.env`, `.venv/`, and `__pycache__/` to `.gitignore`.

---

## 🎯 Learning Outcomes

Developing ResearchMind provides practical experience in:

- Multi-Agent AI Systems
- Large Language Models (LLMs)
- LangChain Agents and Chains
- Prompt Engineering
- Web Search API Integration
- Web Scraping and Data Extraction
- Sequential AI Workflows
- AI-Based Content Evaluation
- Streamlit Application Development
- Cloud Deployment

---

## 🔮 Future Enhancements

Potential improvements for future versions include:

- Support for multiple LLM providers.
- Research across multiple webpages in parallel.
- Automatic report revision based on critic feedback.
- Improved source verification and fact-checking.
- PDF and DOCX report exports.
- Research history and report storage.
- Advanced research analytics and visualization.

---

## ⚠️ Limitations

- Results depend on the quality and availability of external web sources.
- Some websites may restrict automated scraping.
- AI-generated content may contain inaccuracies and should be independently verified.
- OpenAI and Tavily API usage may incur costs or be subject to rate limits.
- The application requires valid API credentials to perform research.

---

## 👨‍💻 Author

**Parth Parkar**

GitHub: [@parthphoenix](https://github.com/parthphoenix)

Project: [ResearchMind – Multi-Agent AI](https://github.com/parthphoenix/ResearchMind-Multi-Agent-AI)

---

## ⭐ Support

If you find ResearchMind interesting, consider giving the repository a star ⭐ on GitHub.

Suggestions, feedback, and contributions are welcome!

**ResearchMind – Search. Read. Write. Critique.**
