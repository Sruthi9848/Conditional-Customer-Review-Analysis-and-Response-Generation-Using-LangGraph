# Conditional Customer Review Analysis and Response Generation Using LangGraph

## Project Overview

This project demonstrates how to build a conditional LLM workflow using **LangGraph** to analyze customer reviews and generate personalized customer support responses.

The workflow first identifies whether a customer review expresses a positive or negative sentiment. Based on the sentiment, it dynamically routes the review through different processing paths.

- **Positive Reviews:** Generates a personalized thank-you response.
- **Negative Reviews:** Analyzes the problem type and urgency before generating an appropriate customer support response.

This approach helps create structured, context-aware, and intelligent customer support workflows using Large Language Models (LLMs).

## Project Objectives

- Classify customer reviews into positive and negative sentiments.
- Implement conditional routing using LangGraph.
- Analyze negative reviews to identify the problem type.
- Determine the urgency level of negative customer reviews.
- Generate personalized responses based on review sentiment.
- Build a structured LLM-powered workflow.

## Workflow Architecture

```text
             Customer Review
                    |
                    v
             Find Sentiment
                    |
                    v
             Check Sentiment
                    |
           +--------+--------+
           |                 |
        Positive           Negative
           |                 |
           v                 v
    Positive Response   Negative Analysis
           |             (Problem Type
           |              & Urgency)
           |                 |
           |                 v
           |          Negative Response
           |                 |
           +--------+--------+
                    |
                    v
              Final Response
```

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| LangGraph | Building and managing the conditional workflow |
| LangChain | LLM integration |
| Groq | Accessing the language model |
| Pydantic | Structured output validation |
| TypedDict | Defining workflow state |
| Jupyter Notebook | Development environment |

## Workflow Components

### 1. Sentiment Classification

The `find_sentiment` node identifies whether the customer review expresses positive or negative sentiment.

A Pydantic model is used to structure the classification output.

### 2. Conditional Routing

The `check_sentiment` function determines the next node based on the classified sentiment.

- Positive sentiment routes to `positive_response`.
- Negative sentiment routes to `negative_analysis`.

### 3. Positive Response Generation

The `positive_response` node generates a personalized thank-you message for customers who provide positive feedback.

### 4. Negative Review Analysis

The `negative_analysis` node analyzes negative reviews and identifies:

- Problem Type:
  - Technical Issue
  - Billing Issue
  - Delivery Issue
  - Others
- Urgency Level:
  - Low
  - Medium
  - High

### 5. Negative Response Generation

The `negative_response` node uses the review and its analysis to generate an appropriate customer support response.

## Project Structure

```text
Conditional-Customer-Review-Workflow/
│
├── ConditionalWorkFlow.ipynb
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd Conditional-Customer-Review-Workflow
```

### 3. Install Required Libraries

```bash
pip install langchain langgraph langchain-groq langchain-core langchain-community pydantic
```

### 4. Configure the Groq API Key

Create an API key through the Groq platform and configure it as an environment variable.

```python
import os
from getpass import getpass

os.environ["GROQ_API_KEY"] = getpass("Enter your Groq API Key: ")
```

**Security Note:** Never upload API keys or other credentials to GitHub. Keep them private and use environment variables.

### 5. Run the Notebook

Open `ConditionalWorkFlow.ipynb` in Jupyter Notebook or JupyterLab and execute the cells in order.

## Key Concepts Demonstrated

- LangGraph State Management
- TypedDict
- Pydantic Structured Outputs
- LLM Integration Using Groq
- Conditional Edges
- Dynamic Workflow Routing
- Sentiment Classification
- Context-Aware Response Generation

## Conclusion

This project demonstrates how LangGraph can be used to build intelligent and conditional AI workflows for customer support applications.

By combining sentiment classification, conditional routing, negative-review analysis, and personalized response generation, the workflow provides different response strategies based on customer feedback.

It also provides practical experience in building structured LLM applications using LangGraph, LangChain, Groq, and Pydantic.

## Author

**Sruthi Aluvala**

*Data Science | Generative AI | LangGraph*
