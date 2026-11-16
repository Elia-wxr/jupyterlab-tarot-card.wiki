Welcome to the jupyterlab-tarot-card wiki!
# Welcome to Tarot JupyterLab Wiki

This Wiki provides comprehensive documentation for the **Tarot JupyterLab** project, detailing its motivation, innovative features, setup instructions, and example use cases as required by the course guidelines.

## 1. Motivation (Why we built this)
In the fast-paced environment of data science and programming, users often face high cognitive load and stress, especially when encountering bugs or complex logic in JupyterLab. We wanted to create a lightweight, interactive sidebar extension that provides a moment of mental respite. By integrating tarot card drawing with AI-driven interpretations, we aim to offer users a unique tool for self-reflection and stress relief directly within their coding environment.

## 2. Innovation (What makes it special)
Unlike standard productivity tools, **Tarot JupyterLab** introduces "Socratic AI reading" to a technical workspace. 
- **Integration**: Seamlessly embedded as a JupyterLab 4 sidebar. No need to switch tabs or applications.
- **Privacy-first**: All card drawings and reading results are saved locally.
- **Customizable AI**: Users can bring their own OpenAI-compatible API keys and models, ensuring full control over their AI interactions.

## 3. Example Use Cases
- **Taking a Coding Break**: When stuck on a stubborn bug for hours, drawing a card and reading the Socratic interpretation can help reset your focus and provide a fresh perspective.
- **Self-Reflection**: Journaling or reflecting on daily tasks with a customized AI model to process the day's work.
- **Classroom Demonstrations**: Using the tool to demonstrate how AI integration works within a JupyterLab environment (e.g., for HCI or Agentic Coding courses).

## 4. Setup & Installation Guide
To install and use the package, you can follow the steps below (assuming you are using an isolated Python environment).

### 4.1 Installation
Download the `.whl` file and install it in your terminal:
```bash
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install "jupyterlab==4.6.5" ".\tarot_jupyterlab-0.1.0-py3-none-any.whl"
.\.venv\Scripts\python.exe -m jupyterlab