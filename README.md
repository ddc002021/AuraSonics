# Assignment 3: AuraSonics Business Agent

**AI-Powered Customer Service & Sales Assistant with RAG**

---

## Student Information

**Name:** Dany Chahine  
**Student ID:** 202107582  
**Course:** EECE798S

---

## Project Overview

This project implements a business agent for AuraSonics, a fictional generative AI audio company. The agent serves as a customer-facing assistant that handles inquiries, captures leads, schedules demos, and provides detailed business information through a Retrieval-Augmented Generation (RAG) system.

The agent uses OpenAI's GPT-4.1-nano model with function calling capabilities to interact naturally with customers while executing structured actions through predefined tools.

---

## Core Features

1. **Conversational AI Interface** - Natural language chat with context awareness and professional tone
2. **Lead Capture & Management** - Validates and records customer interest with service categorization  
3. **Demo Scheduling System** - Handles demo requests including scheduling, updates, and cancellations
4. **Retrieval-Augmented Generation (RAG)** - Semantic search of business documentation with relevance filtering
5. **Feedback & Issue Management** - Categorizes and routes customer feedback and technical issues
6. **Gradio Web Interface** - Chat UI with responsive design and example prompts

---

## Technical Architecture

### LLM Configuration
- **Model:** `gpt-4.1-nano-2025-04-14`
- **Rationale:** Selected for:
  - Superior instruction following
  - Efficient function/tool calling
  - Large context window
  - Low latency
  - Cost efficiency
  - Consistent behavior (snapshot model)

### Function Calling Implementation

The agent implements **7 specialized tools** that the LLM can invoke:

#### 1. `search_business_knowledge(query)` 
Searches the RAG knowledge base for detailed business information that is not provided in the system prompt

#### 2. `record_customer_interest(name, email, message, service_type)`
Captures leads when users express buying intent

#### 3. `record_feedback(question, category)`
Logs questions agent can't answer OR user feedback


#### 4. `schedule_demo(name, email, preferred_date, use_case)`
Schedules new demo requests

#### 5. `update_demo_request(email, new_date, new_use_case)`
Updates existing demo requests when the user asks for a change in the date or use case for example

#### 6. `cancel_demo_request(email)`
Removes demo requests

#### 7. `report_technical_issue(description, severity)`
Escalates technical problems to engineering

---

## RAG Implementation Details

### PDF Processing Pipeline

```
PDF → Markdown Extraction → Smart Chunking → Embedding → Vector Storage
```

**1. Markdown Extraction**
- Uses `pymupdf4llm` for structure-preserving extraction
- Retains headers, formatting, and semantic boundaries
- Preserves context better than plain text extraction

**2. Smart Chunking Strategy**
```python
chunk_by_markdown_sections(text, max_chunk_size=2000)
```
- Splits text at markdown headers (# Header, ## Subheader)
- Combines small sections to avoid fragmented context
- Maximum chunk size: 2000 characters
- Fallback: Paragraph-based splitting if no markdown structure

**3. Embedding Generation**
- Model: `text-embedding-3-small` (OpenAI)
- Batch processing for efficiency
- Stored as NumPy array for fast similarity computation

**4. Retrieval Logic**
```python
similarities = cosine_similarity(query_embedding, knowledge_embeddings)
```
- Cosine similarity for semantic matching
- Relevance threshold prevents low-confidence results
- Returns formatted results with confidence scores

### Preventing Hallucination

**Technique 1: Relevance Threshold**
```python
if score < RELEVANCE_THRESHOLD:
    return "NO_RELEVANT_INFORMATION: ..."
```
- Explicitly tells LLM when knowledge base lacks answer
- Instructs LLM to use `record_feedback()` or admit unknown

**Technique 2: Explicit Signaling**
- Tool response starts with `"NO_RELEVANT_INFORMATION:"` marker
- LLM trained to recognize this pattern
- Prevents fabrication of answers from low-quality chunks

---

## Prompt Engineering Strategies

### System Prompt Architecture

**1. Identity & Personality**
```
"You are the AI assistant for AuraSonics..."
```
- Establishes role and company context
- Defines tone: professional, enthusiastic, helpful

**2. Company Information Injection**
- Loads `business_summary.txt` into system prompt
- Provides baseline knowledge without RAG lookup
- Reduces unnecessary tool calls for basic questions

**3. Structured Responsibilities**
```
1. ANSWER QUESTIONS
2. IDENTIFY OPPORTUNITIES  
3. HANDLE UNKNOWNS AND FEEDBACK
4. TECHNICAL SUPPORT
```
- Clear categorization of agent duties
- Each section has specific instructions and tool guidance

**4. Critical Rules (Anti-Hallucination)**
```
- **CRITICAL**: NEVER call tools with incomplete information
- **CRITICAL**: If you tell user you're recording, you MUST call the tool
- **IMPORTANT**: If demo already scheduled, use update_demo_request()
```
- Bold, capital letters for emphasis
- Prevents common failure modes
- Explicit about when NOT to use tools

**5. Conversation Guidelines**
- Keep responses concise
- Natural, conversational language
- Ask for information one thing at a time
- Be enthusiastic but not pushy

### Tool Description Prompting

Each tool description includes:
1. **Purpose statement** - What the tool does
2. **Trigger conditions** - When to use it (with examples)
3. **Critical rules** - What NOT to do
4. **Parameter descriptions** - Clear explanation of each field

---

## Setup & Deployment

### Requirements
```
openai>=2.0.0
gradio>=5.0.0
python-dotenv>=1.0.0
pymupdf4llm>=0.0.20
numpy>=1.24.0
scikit-learn>=1.3.0
```

### Installation
```bash
# 1. Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure environment
echo "OPENAI_API_KEY=your_key_here" > .env
```
### Demo Video
https://github.com/user-attachments/assets/eaed7a9f-f7a2-4871-9594-75d076371895
