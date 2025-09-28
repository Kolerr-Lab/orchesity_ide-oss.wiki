# Orchesity IDE OSS Documentation

Welcome to **Orchesity IDE OSS** - an open-source IDE for intelligent Multi-LLM orchestration.

## 🎯 What It Does
Orchestrate multiple LLMs (OpenAI, Anthropic, Gemini, Grok) with intelligent load balancing and a web-based interface.

## 🚀 Quick Start (3 minutes)
```bash
pip install orchesity-ide-oss
python -m src.main
# Visit: http://localhost:8000

📚 Essential Guides
Quick Start - Get running fast
API Keys Setup - Configure LLM providers
API Reference - Endpoint documentation
Troubleshooting - Common issues

🔗 Links
Repository: https://github.com/Kolerr-Lab/orchesity_ide-oss
PyPI: https://pypi.org/project/orchesity-ide-oss
Issues: https://github.com/Kolerr-Lab/orchesity_ide-oss/issues

Quick Start Guide
Get Orchesity IDE OSS running in under 5 minutes.
📦 Installation
# Install from PyPI
pip install orchesity-ide-oss

# Or from source
git clone https://github.com/Kolerr-Lab/orchesity_ide-oss.git
cd orchesity_ide-oss
pip install -r [requirements.txt](http://_vscodecontentref_/0)

⚙️ Configuration (Optional)
For real LLM usage, add API keys:
# Create .env file
OPENAI_API_KEY=your_key_here
ANTHROPIC_API_KEY=your_key_here
GEMINI_API_KEY=your_key_here
GROK_API_KEY=your_key_here

🚀 Run
# Start server
python -m src.main

# Or with auto-reload
uvicorn src.main:app --reload --host 0.0.0.0 --port 8000

🌐 Access
Visit: http://localhost:8000

🧪 Test
Check /api/health endpoint
Try /api/llm/providers to see LLM status
Use the web interface for orchestration

API Keys Setup
Configure API keys for real LLM orchestration.

🔑 Required Keys
OpenAI: OPENAI_API_KEY - Get from https://platform.openai.com
Anthropic: ANTHROPIC_API_KEY - Get from https://console.anthropic.com
Gemini: GEMINI_API_KEY - Get from https://makersuite.google.com
Grok: GROK_API_KEY - Get from https://platform.x.ai

🚀 Setup Methods
Method 1: Environment Variables
export OPENAI_API_KEY="sk-your-key-here"
export ANTHROPIC_API_KEY="sk-ant-your-key-here"

Method 2: .env File
Create .env in project root:
OPENAI_API_KEY=sk-your-key-here
ANTHROPIC_API_KEY=sk-ant-your-key-here
GEMINI_API_KEY=your-gemini-key
GROK_API_KEY=your-grok-key

🧪 Test Configuration
# Start app
python -m src.main

# Check providers
curl http://localhost:8000/api/llm/providers

⚠️ Security Notes
Never commit keys to Git
Use different keys for dev/prod
Monitor usage costs
Rotate keys regularly

API Reference
REST API endpoints for Orchesity IDE OSS.

🌐 Base URL
http://localhost:8000/api

📋 Endpoints
Health
GET /health - System status
GET /health/detailed - Detailed service status
LLM Operations
GET /llm/providers - List available providers
POST /llm/orchestrate - Orchestrate LLM request
Sessions
POST /user/session - Create session
GET /user/session/{id} - Get session
Monitoring
GET /monitoring/load - System load info

📝 Orchestrate Example
curl -X POST http://localhost:8000/api/llm/orchestrate \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Hello world", "providers": ["openai"]}'

📖 Full Docs
Visit /docs or /redoc when running for interactive API documentation.

Troubleshooting
Common issues and solutions for Orchesity IDE OSS.

🚫 Port Already in Use
# Find process
lsof -ti:8000

# Kill it
lsof -ti:8000 | xargs kill -9

# Or use different port
uvicorn src.main:app --reload --port 8001

📦 Import Errors
# Ensure in project root
cd /path/to/orchesity-ide-oss

# Install properly
pip install -e .

# Or reinstall
pip install -r [requirements.txt](http://_vscodecontentref_/1)

🔑 API Key Issues
Check key format (starts with sk- for OpenAI)
Verify key is active in provider dashboard
Restart app after adding keys
Check .env file permissions

🐳 Docker Issues
# Build fresh
docker build --no-cache -t orchesity-ide-oss .

# Run with env file
docker run -p 8000:8000 --env-file .env orchesity-ide-oss

⚡ Performance Problems
Check system load: GET /api/monitoring/load
Reduce concurrent requests
Add more RAM if needed
Use async mode for heavy loads

🔍 Logs & Debugging
# Run with verbose logging
uvicorn src.main:app --reload --log-level debug

# Check health endpoints
curl http://localhost:8000/api/health/detailed

🆘 Still Having Issues?
Check https://github.com/Kolerr-Lab/orchesity_ide-oss/issues
Provide error logs and system info
Include steps to reproduce the problem

Version 1.0.0 - MIT License
