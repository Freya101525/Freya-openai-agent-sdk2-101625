# 🤖 Advanced Agentic Multi-Document Analysis System

A powerful, production-ready AI agent system for comprehensive document analysis with real-time monitoring, customizable agents, and advanced visualization features.

## ✨ Features

### Core Capabilities
- 🤖 **Multi-Agent System**: 15+ specialized AI agents for different analysis tasks
- 📊 **Advanced Dashboard**: Real-time monitoring with performance metrics and visualizations
- ⚙️ **Dynamic Agent Configuration**: Modify prompts, parameters, and models before execution
- 🎨 **10 Premium Themes**: Including Cyberpunk, Galaxy, Fireworks, and more
- 📈 **Analytics Dashboard**: Track token usage, costs, execution times, and success rates
- 🕸️ **Knowledge Graph**: Interactive network visualization of entities and relationships
- 🔄 **Multi-Model Support**: OpenAI GPT-4o and Google Gemini models

### Analysis Features
- 📄 Multi-document processing (PDF, TXT, MD)
- 🔍 OCR support (Pytesseract & EasyOCR)
- 🧠 Entity extraction & relationship mapping
- 📊 Sentiment & tone analysis
- 🎯 Keyword extraction with semantic clustering
- 📝 Executive summary generation
- ✅ Fact verification & consistency checking
- 🌐 Multilingual content processing
- 📅 Temporal pattern analysis
- 💼 Specialized analyzers (Technical, Legal, Financial)

## 🚀 Quick Start

### 1. Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd agentic-analysis-system

# Install dependencies
pip install -r requirements.txt

# Install system dependencies (for OCR)
# Ubuntu/Debian:
sudo apt-get install tesseract-ocr poppler-utils

# macOS:
brew install tesseract poppler

# Download NLTK data
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords')"
```

### 2. Configuration

Create a `.env` file:

```bash
# API Keys
OPENAI_API_KEY=your_openai_api_key_here
GEMINI_API_KEY=your_google_gemini_api_key_here

# Optional Configuration
DEFAULT_OCR_BACKEND=pytesseract
DEFAULT_THEME=Cyberpunk
```

### 3. Run Locally

```bash
streamlit run app.py
```

Visit `http://localhost:8501` in your browser.

## ☁️ Streamlit Cloud Deployment

### Step 1: Prepare Repository

Ensure your repository has:
- ✅ `app.py`
- ✅ `agents_manager.py`
- ✅ `processors.py`
- ✅ `kg.py`
- ✅ `agents.yaml`
- ✅ `requirements.txt`
- ✅ `.streamlit/config.toml` (optional, for theme defaults)

### Step 2: Deploy to Streamlit Cloud

1. Go to [share.streamlit.io](https://share.streamlit.io)
2. Click "New app"
3. Connect your GitHub repository
4. Select:
   - **Repository**: your-username/your-repo
   - **Branch**: main
   - **Main file path**: app.py

### Step 3: Configure Secrets

In Streamlit Cloud dashboard, go to **App settings** → **Secrets** and add:

```toml
OPENAI_API_KEY = "sk-..."
GEMINI_API_KEY = "..."
```

### Step 4: Advanced Settings (Optional)

Create `.streamlit/config.toml`:

```toml
[theme]
primaryColor = "#00F5FF"
backgroundColor = "#0D0221"
secondaryBackgroundColor = "#1A0B2E"
textColor = "#E0E0E0"

[server]
maxUploadSize = 200
enableXsrfProtection = true
```

## 📖 Usage Guide

### 1. Dashboard Tab
- View real-time system metrics
- Monitor agent performance
- Track execution costs
- Analyze trends with interactive charts

### 2. Agent Configuration Tab
- Select and customize agents
- Modify prompts and parameters
- Adjust temperature and token limits
- Save configurations to YAML

### 3. Document Processing Tab
- Upload multiple documents (PDF/TXT/MD)
- Select OCR backend
- Choose agents to execute
- View results in real-time

### 4. Analytics Tab
- Deep dive into performance metrics
- Export data (JSON format)
- Visualize token distribution
- Analyze success rates

## 🤖 Available Agents

### Core Analysis
- **Summary Generation**: Executive summaries with action items
- **Entity Extraction**: Named entity recognition across documents
- **Relationship Extraction**: Entity relationships and connections
- **Keyword Extraction**: Semantic keyword analysis with clustering

### Visualization
- **Word Graph**: Co-occurrence network visualization
- **Mind Map Generator**: Hierarchical knowledge structures

### Comparative Analysis
- **Article Comparison**: Multi-document comparative analysis
- **Consistency Checker**: Cross-document validation

### Sentiment & Quality
- **Sentiment Analysis**: Multi-dimensional emotional analysis
- **Fact Verification**: Claim identification and verification

### Specialized Domain
- **Technical Summarizer**: Software/engineering documents
- **Legal Analyzer**: Contracts, policies, agreements
- **Financial Analyzer**: Financial metrics and insights

### Advanced Features
- **Dynamic Executor**: Multi-agent orchestration
- **Temporal Analyzer**: Time-based pattern detection
- **Multilingual Processor**: Cross-language content handling
- **Document Classifier**: Type and domain classification

## ⚙️ Agent Customization

Each agent can be customized with:

```yaml
- id: agent_id
  name: Display Name
  model: openai:gpt-4o-mini  # or google:gemini-2.0-flash-exp
  temperature: 0.0  # 0.0-2.0
  max_tokens: 1500
  system_prompt: "Optional system instructions"
  prompt_template: |
    Your custom prompt with {variables}
```

### Available Models

**OpenAI:**
- `gpt-4o` - Most capable, higher cost
- `gpt-4o-mini` - Balanced performance and cost (recommended)
- `gpt-4-turbo` - Previous generation
- `gpt-3.5-turbo` - Fast and economical

**Google Gemini:**
- `gemini-2.0-flash-exp` - Experimental, fast
- `gemini-2.0-flash` - Production ready
- `gemini-pro` - Advanced reasoning

## 📊 Cost Estimation

Approximate costs per 1M tokens:
- GPT-4o: $5.00
- GPT-4o-mini: $0.15 (recommended)
- GPT-3.5-turbo: $0.50
- Gemini Flash: $0.10
- Gemini Pro: $1.00

The system tracks costs in real-time in the dashboard.

## 🎨 Themes

Choose from 10 premium themes:
1. **Cyberpunk** - Neon futuristic
2. **Galaxy** - Deep space dark
3. **Blue Sky** - Professional light
4. **Sparkling Sky** - Golden elegance
5. **Fireworks** - Vibrant celebration
6. **Deep Ocean** - Aquatic serenity
7. **Alp Forest** - Natural green
8. **Fendi Casa** - Luxury beige
9. **Ferrari Sportscar** - Racing red
10. **Sunset** - Warm orange

## 🔧 Troubleshooting

### OCR Issues
```bash
# Verify Tesseract installation
tesseract --version

# Install language data
sudo apt-get install tesseract-ocr-eng
```

### Memory Issues
- Reduce `max_tokens` in agents.yaml
- Process fewer documents simultaneously
- Use streaming for large files

### API Rate Limits
- Implement delays between requests
- Use exponential backoff
- Monitor usage in dashboard

## 📚 Advanced Configuration

### Custom Agent Pipeline

Create sequential or parallel workflows:

```python
# In agents.yaml
- id: custom_pipeline
  name: Custom Analysis Pipeline
  model: openai:gpt-4o-mini
  dependencies: [summary_generation, entity_extraction]
  execution_mode: sequential
```

### Adding New Agents

1. Add agent definition to `agents.yaml`
2. Define prompt template with variables
3. Test in Agent Configuration tab
4. Save and reload configuration

## 🤝 Contributing

Contributions welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Add tests for new features
4. Submit a pull request

## 📄 License

MIT License - see LICENSE file for details

## 🆘 Support

- 📧 Email: support@example.com
- 💬 Issues: GitHub Issues
- 📖 Docs: [Full Documentation](https://docs.example.com)

## 🎯 Roadmap

- [ ] Parallel agent execution
- [ ] Real-time collaboration
- [ ] Custom model integration (Claude, LLaMA)
- [ ] Export to multiple formats (PDF, DOCX)
- [ ] REST API endpoints
- [ ] Batch processing
- [ ] Advanced caching
- [ ] Multi-user support

---

**Built with ❤️ using Streamlit, OpenAI, and Google Gemini**

*Version 2.0 - October 2025*
