# 🤖 AI Code Summarizer - n8n Workflow

An intelligent automation workflow built with n8n that automatically analyzes code sent via email, generates comprehensive summaries and detailed comments using Google's Gemini Flash 2.0, and sends back beautifully formatted results.

![Workflow Diagram](code%20summarizer%20workflow.png)

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Prerequisites](#prerequisites)
- [Setup Instructions](#setup-instructions)
- [How It Works](#how-it-works)
- [Usage](#usage)
- [Workflow Structure](#workflow-structure)
- [Screenshots](#screenshots)
- [Configuration](#configuration)
- [License](#license)

## 🎯 Overview

This project automates the process of code analysis by leveraging AI to provide:
- **Code Summaries**: High-level explanations of what the code does
- **Inline Comments**: Detailed line-by-line explanations for better understanding
- **Email Integration**: Seamless workflow triggered by Gmail

Perfect for developers who want to quickly understand unfamiliar code or document their own code automatically.

## ✨ Features

- 📧 **Email-Triggered Automation**: Send code via Gmail to trigger the workflow
- 🧠 **Dual AI Analysis**: Parallel processing for summaries and comments
- ⚡ **Powered by Gemini Flash 2.0**: Fast and accurate AI-powered analysis
- 📝 **HTML Formatted Output**: Professional, syntax-highlighted email responses
- 🔄 **Parallel Processing**: Efficient workflow with simultaneous summary and comment generation
- 🎨 **Beautiful Email Formatting**: Code blocks with proper syntax highlighting

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| **n8n** | Workflow automation platform |
| **Docker** | Containerization for running n8n locally |
| **Google Gemini Flash 2.0** | AI language model for code analysis |
| **Gmail API** | Email trigger and sending |
| **Google Cloud Console** | API management and credentials |
| **Google AI Studio** | Gemini API key generation |

## 📦 Prerequisites

Before you begin, ensure you have:

- Docker installed on your machine
- Google Cloud account with Gmail API enabled
- Google AI Studio account for Gemini API access
- Basic understanding of n8n workflows

## 🚀 Setup Instructions

### 1. Run n8n with Docker

```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

Access n8n at: `http://localhost:5678`

### 2. Configure Google Cloud Console

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable **Gmail API**
4. Create OAuth 2.0 credentials
5. Download credentials JSON

### 3. Get Gemini API Key

1. Visit [Google AI Studio](https://aistudio.google.com/)
2. Create a new API key
3. Copy the API key for n8n configuration

### 4. Import Workflow

1. Open n8n at `http://localhost:5678`
2. Click **Import from File**
3. Select `Code Summarizer.json`
4. Configure credentials:
   - Gmail OAuth2
   - Google Gemini API

### 5. Configure Email

Update the email address in the workflow:
- **Gmail Trigger**: Set your email as the sender filter
- **Send Message**: Set your email as the recipient

## 🔄 How It Works

```mermaid
graph LR
    A[Gmail Trigger] --> B[Code Received]
    B --> C[Comments Addition]
    B --> D[Code Summary]
    C --> E[Merge Results]
    D --> E
    E --> F[Aggregate]
    F --> G[Format HTML]
    G --> H[Send Email]
```

### Workflow Steps:

1. **Gmail Trigger**: Monitors inbox for emails from specified sender
2. **Parallel Processing**:
   - **Comments Addition**: Gemini analyzes code and adds inline comments
   - **Code Summary**: Gemini generates a high-level summary
3. **Merge**: Combines both outputs
4. **Aggregate**: Consolidates data
5. **Format HTML**: Converts to beautiful HTML with syntax highlighting
6. **Send Email**: Delivers formatted results back to sender

## 📖 Usage

1. **Send an email** to your configured Gmail address
2. **Subject**: Any descriptive title (e.g., "RF code")
3. **Body**: Paste your code
4. **Wait**: The workflow processes automatically
5. **Receive**: Get back an email with:
   - Code with detailed inline comments
   - Comprehensive summary of functionality

### Example Email:

**Subject**: Python ML Code

**Body**:
```python
import numpy as np
from sklearn.ensemble import RandomForestClassifier

model = RandomForestClassifier()
model.fit(X_train, y_train)
```

## 🏗️ Workflow Structure

### Nodes Overview:

| Node | Type | Purpose |
|------|------|---------|
| **Gmail Trigger** | Trigger | Monitors inbox every minute |
| **Comments_addition** | LLM Chain | Adds inline code comments |
| **code_summary** | LLM Chain | Generates code summary |
| **Google Gemini Chat Model** | AI Model | Powers comment generation |
| **Google Gemini Chat Model1** | AI Model | Powers summary generation |
| **Merge** | Data Processing | Combines parallel outputs |
| **Aggregate** | Data Processing | Consolidates results |
| **Edit Fields** | Data Processing | Formats message structure |
| **Basic LLM Chain** | LLM Chain | Converts to HTML format |
| **Send a message** | Action | Sends formatted email |

## 📸 Screenshots

### Workflow Overview
![Workflow](code%20summarizer%20workflow.png)

### Additional Screenshots
- [Screenshot 1](Screenshot%202026-02-14%20151918.png)
- [Screenshot 2](Screenshot%202026-02-14%20151929.png)
- [Screenshot 3](Screenshot%202026-02-14%20151937.png)

## ⚙️ Configuration

### Environment Variables

If running n8n with environment variables:

```bash
# Gmail OAuth
GMAIL_CLIENT_ID=your_client_id
GMAIL_CLIENT_SECRET=your_client_secret

# Gemini API
GEMINI_API_KEY=your_gemini_api_key
```

### Customization Options

- **Polling Frequency**: Modify Gmail Trigger polling interval
- **AI Model**: Switch between Gemini models (Flash, Pro, etc.)
- **Email Template**: Customize HTML formatting in "Basic LLM Chain"
- **Sender Filter**: Change email address filter in Gmail Trigger

## 📚 Learning Resources

- [n8n Documentation](https://docs.n8n.io/)
- [Google Gemini API Docs](https://ai.google.dev/docs)
- [Gmail API Documentation](https://developers.google.com/gmail/api)

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest features
- Submit pull requests

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

Created with ❤️ using n8n, Docker, and Google Gemini Flash 2.0

---

**Note**: Remember to keep your API keys and credentials secure. Never commit them to version control.
