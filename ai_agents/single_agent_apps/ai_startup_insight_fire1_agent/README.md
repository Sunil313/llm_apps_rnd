# 🔥 AI Startup Insight with Firecrawl FIRE-1 Agent

An advanced web extraction and analysis tool built using Firecrawl's FIRE-1 agent + extract v1 endpoint and the Agno Agent framework to get details of a new startup instantly! This application automatically extracts structured data from startup websites and provides AI-powered business analysis, making it easy to gather insights about companies without manual research.

## Features

- 🌐 **Intelligent Web Extraction**:

  - Extract structured data from any company website
  - Automatically identify company information, mission, and product features
  - Process multiple websites in sequence
- 🔍 **Advanced Web Navigation**:

  - Interact with buttons, links, and dynamic elements
  - Handle pagination and multi-step processes
  - Access information across multiple pages
- 🧠 **AI Business Analysis**:

  - Generate insightful summaries of extracted company data
  - Identify unique value propositions and market opportunities
  - Provide actionable business intelligence
- 📊 **Structured Data Output**:

  - Organize information in a consistent JSON schema
  - Extract company name, description, mission, and product features
  - Standardize output for further processing
- 🎯 **Interactive UI**:

  - User-friendly Streamlit interface
  - Process multiple URLs in parallel
  - Clear presentation of extracted data and analysis

## How to Run

   # Install dependencies


   ```
   pip install -r requirements.txt

   ```
**Configure API Keys**

   - Get Firecrawl API key from [Firecrawl](https://firecrawl.dev)
   - Get OpenAI API key from [OpenAI Platform](https://platform.openai.com)
**Run the Application**

   ```bash
   streamlit run ai_startup_insight_fire1_agent.py
   ```

## Usage

1. Launch the application using the command above
2. Provide your Firecrawl and OpenAI API keys in the sidebar
3. Enter one or more company website URLs in the text area (one per line)
4. Click "🚀 Start Analysis" to begin the extraction and analysis process
5. View the structured data and AI analysis for each website in the tabbed interface

