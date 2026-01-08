Code omitted in accordance with CMU Academic Integrity Policy

# Inclusive Job Search Multi-Agent System

This repository contains a multi-agent system designed to provide comprehensive support for marginalized individuals seeking employment. The system uses LangChain and LangGraph to create a workflow of specialized agents that work together to identify and address barriers to employment.

## 🌟 Overview

The Inclusive Job Search system is designed to:

1. Analyze a user's unique situation and needs
2. Create a personalized support plan addressing employment, legal, health, and benefits needs
3. Provide specific, actionable recommendations and resources
4. Generate a comprehensive report that empowers users to take concrete next steps

## 🏗️ System Architecture

The system is built as a directed graph of specialized agents, each focusing on a specific aspect of the user's needs:

- **Intake Agent**: Analyzes the user's situation and creates a detailed user profile
- **Planner Agent**: Creates a structured plan and assigns tasks to specialized agents
- **Job Search Agent**: Identifies suitable employment opportunities
- **Legal Resources Agent**: Addresses legal barriers and connects users with legal services
- **Health Resources Agent**: Identifies health-related needs and connects users with healthcare resources
- **Benefits Resources Agent**: Identifies relevant benefit programs and provides application guidance
- **Aggregator Agent**: Combines all agent outputs into a unified support plan
- **Evaluator Agent**: Assesses the quality and completeness of the final report

## 📋 Prerequisites

This project requires the following:

- Python 3.8+
- Google Gemini 2.0 API key
- Tavily API key (for web search)
- Required Python libraries (defined in requirements file)

## 🛠️ Installation

```bash
# Install required packages
pip install langchain-google-genai langgraph langchain-community python-dotenv
```

## 🔑 API Keys

You need to set up your API keys as environment variables or through Google Colab's userdata functionality:

```python
# For Google Colab
from google.colab import userdata
GOOGLE_API_KEY = userdata.get('GEMINI_API_KEY')
TAVILY_API_KEY = userdata.get('tavily-key')
```

## 📊 Data Sources

The system uses a CSV file (`deatils_page5.csv`) with job listings as a sample data source. In a production environment, this could be replaced with a more comprehensive job database or API.

## 🚀 Usage

The primary entry point to the system is through the `run_inclusive_job_search_system` function:

```python
# Example usage
result = run_inclusive_job_search_system(user_query)
print(result)
```

Where `user_query` is a natural language description of the user's situation, needs, and challenges.

## 🧩 System Components

### State Management

The system uses a custom state class `InclusiveJobSearchState` that inherits from LangGraph's `MessagesState` and adds additional properties to track the user profile, needs assessment, recommendations, and resources.

### Agent Functions

Each agent is implemented as a function that:

1. Receives the current state
2. Processes information relevant to its specialization
3. Updates the state
4. Returns a command indicating which agent should run next

### Visualization

The system includes a `visualize_agent_system` function that creates a network graph visualization of the agent workflow.

### Test Scenarios

The code includes several test scenarios representing diverse users with different needs and challenges.

## 🧪 Evaluation

The system includes an LLM-based evaluation function that assesses the quality of the generated support plans across six dimensions:

1. Job Recommendation Relevance
2. Employment Barrier Recognition
3. Legal Need Identification
4. Legal Resource Accessibility
5. Health Need Recognition
6. Action Specificity

## 🌈 Inclusive Design

This system is explicitly designed to support marginalized individuals, including:
- People experiencing homelessness
- Individuals with disabilities
- People with substance use history
- Formerly incarcerated individuals
- Undocumented immigrants
- LGBTQ+ individuals facing discrimination
- And others facing systemic barriers to employment

