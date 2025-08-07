# Azure OpenAI Migration Guide

This branch (`feature/azure-openai-agents`) contains the migration from regular OpenAI API to Azure OpenAI.

## Changes Made

### 1. Environment Configuration
- **Updated `.env`** with Azure OpenAI configuration
- **Created `env.example`** with template and instructions
- **Replaced** `OPENAI_API_KEY` with Azure-specific variables

### 2. Code Changes
- **`main.py`**: Added Azure OpenAI client initialization and set as default
- **Model names**: Updated from `gpt-4.1` and `gpt-4.1-mini` to use deployment names from environment variables

### 3. New Environment Variables
```bash
AZURE_OPENAI_API_KEY=your_azure_openai_api_key_here
AZURE_OPENAI_ENDPOINT=https://your-resource-name.openai.azure.com/
AZURE_OPENAI_API_VERSION=2024-08-01-preview
AZURE_OPENAI_GPT4_DEPLOYMENT=gpt-4-deployment-name
AZURE_OPENAI_GPT4_MINI_DEPLOYMENT=gpt-4-mini-deployment-name
```

## Setup Instructions

### Prerequisites
1. **Azure OpenAI resource** created in Azure Portal
2. **Model deployments** created for:
   - GPT-4 (for main agents)
   - GPT-4 Mini (for guardrails)

### Configuration Steps
1. **Copy environment file**:
   ```bash
   cd python-backend
   cp env.example .env
   ```

2. **Update `.env` file** with your actual values:
   - Replace `your_azure_openai_api_key_here` with your API key
   - Replace `your-resource-name` with your Azure resource name
   - Replace deployment names with your actual deployment names

3. **Install dependencies** (if not already done):
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # or `.venv\Scripts\activate` on Windows
   pip install -r requirements.txt
   ```

4. **Start the backend**:
   ```bash
   python -m uvicorn api:app --reload --port 8002
   ```

## What Stays The Same
- ✅ All agent logic and instructions
- ✅ Tool functions (FAQ lookup, seat booking, flight status, etc.)
- ✅ Guardrail logic (relevance and jailbreak detection)
- ✅ FastAPI endpoints and response models  
- ✅ Frontend integration (no changes needed)
- ✅ Agent orchestration and handoffs

## Architecture Benefits
- 🔒 **Enterprise Security**: Azure AD integration and compliance
- 🌍 **Data Residency**: Keep data in specific Azure regions
- 📊 **Monitoring**: Azure Monitor and Application Insights integration
- 💰 **Cost Management**: Azure billing and cost controls
- 🔧 **Management**: Centralized Azure resource management

## Troubleshooting

### Common Issues
1. **Authentication errors**: Verify API key and endpoint URL
2. **Model not found**: Ensure deployment names match exactly
3. **API version errors**: Try different API versions if needed

### Testing the Configuration
The backend will show errors immediately if Azure OpenAI is not configured correctly. Check the console output when starting the server.