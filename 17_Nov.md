# Generative AI

## AI vs ML vs DL vs vs GenAi : The Family Tree

```mermaid
graph TD
    A[Artificial Intelligence] --> B[Machine Learning]
    B --> C[Deep Learning] --> D[Generative AI]
```

### Artificial Intelligence 
Machines doing tasks that need human-like smarts

### Machine Learning 
Learns patterns from past data to make predictions on new data

### Deep Learning 
Neural networks with many layers, inspired by the brain

### Generative AI
Creates New Stuff : Text, images, code, audio, video

## Traditional ML vs GenAI : The Glow Up
*Traditional ML* 
One Model, One Job
* Needs labelled data for each task 
* Spam filter model only filters spam
* Output : a prediction or a label
* New task ? Collect data, train a new model

*Generative AI*
One foundation model, many jobs 
* Pretrained on massive amounts of data 
* Summarise, write, translate, code, chat
* Output : brand new content
* New Task ? Often just change the instructions

## How an LLM Thinks : Tokens + Memory Limits
*Tokens :* un lock ing the pow er of Gen AI 
The model guesses the next token, again and again
1. *Text becomes tokens :* words get chopped into small pieces called tokens. Model read, count and charge in tokens.
2. *Predict the next one :* An LLM is autocomplete on steroids: it predicts the next token using everything before using it 
3. *Every model has a limit :* There is a max number of tokens it can look at in one request. Your backpack fits so much 

*ptr->* Model doesn't change between your request one prompt to another prompt to third prompt 
Context : information you gave it(models)


### Same Model, Different Vibes : Prompt + Context 
same model(Same settings, no retrainning): 
1. Instruction: "You are a senior. Summarise in 3 bullets."
Output: Crisp, Technical, Zero emojis, Very Linkedin.

2. Instruction: "Explain it like my bestie. With examples."
Output: chatty, friendly, anologies everywhere, Very Instagram

*Prompt Engineering = Your new superpower. What you say + What you give it = What you get*
 
 ### How Indian companies actually use GenAI
1. Zomato(Eternal): 85% of customer queries solved by AI
20M+ chats a month, 18+ Indic Languages, Support costs down 55%
2. UltraHuman: AI health coach on your own data
1400+ chats a day, LLM costs down 80%, chats 85% faster
3. IIHM(Indian Institute Of Hotel Management): AI interviews and personal tutors 
Mock tests, quizzes and interview prep for hospitality students 
4. Digital Lending(Reference Build): KYC with PAN + Aadhaar, automated 
AI agents verify ID, check credit and assess risk in minutes 

# GenAI Is Now Doing Jobs You Didn't Expect 

##  SECURITY
### AI agents that hack (ethically)

AWS Security Agent runs penetration tests with multi-step attack scenarios.  
Weeks of pentesting -> hours, with ready-to-apply fixes.

---

## LEGACY CODE
### COBOL to Java, on autopilot

AWS Transform uses AI agents to modernize old code at scale. Tech debt eats 20-30% of enterprise dev time.

---

## CODE BUILDING
### From idea to working app

Kiro turns an idea into specs, design and tasks, then writes the code. You review, it builds.

---

## CONTENT
### Your vibe, as a playlist

Amazon Music Maestro creates playlists from a simple prompt. Emojis work too.

---

##  OPERATIONS
### Find patterns in 1000s of tickets

AI classifies, clusters and summarises support cases to spot recurring problems that took humans weeks.

---

##  BUSINESS
### Data to story in seconds

Turn dashboards and reports into plain-language summaries for leaders.

---

> **Every one of these needs people who can BUILD with GenAI. That could be you. **

# Jobs Unlocked (Your LinkedIn Will Thank You)

## CLASS 1 - GenAI Developer
**Builds apps on top of foundation models**

- Python
- APIs
- RAG

---

## CLASS 2 - AI/ML Engineer
**Trains, tunes and deploys models**

- ML
- Data
- MLOps

---

## CLASS 3 - AI Solutions Architect
**Designs end-to-end AI systems on cloud**

- Cloud
- Security
- Design

---

## CLASS 4 - AI Product Manager
**Decides WHAT AI should build and why**

- Users
- Metrics
- Story

---

## CLASS 5 - Responsible AI Specialist
**Keeps AI fair, safe and trustworthy**

- Ethics
- Policy
- Testing

---

> **Plot twist: EVERY job becomes AI-assisted. Learn to build with AI, not just use it.**

# GenAI to Agentic AI: Why Everyone Says "Agents"

## STAGE 1 - AI Assistants
**You prompt, it replies. Human in the loop.**

---

## STAGE 2 - GenAI Agents
**Uses tools, does multi-step tasks, guardrails on.**

---

## STAGE 3 - Agentic Systems
**Plans, remembers, acts on its own. Human ON the loop.**

---

## STAGE 4 - Autonomous Multi-Agent
**Teams of agents run whole workflows. Humans govern.**

---

# THE ENGINEERING UNDER THE HOOD

###  Model
The brain that reasons.

###  Tools
APIs, code, search via MCP.

###  Memory
Remembers past steps.

###  Loop
Plan -> Act -> Check -> Repeat.

###  Team
Agents talk via A2A.

---

# WHERE IT IS HEADING · 2026 > 2027

- Single agent → multi-agent teams
- MCP + A2A become the standard plugs
- Pilots → production, with identity + observability
- Agents in every job: code, security, support

---

# The AWS AI Stack: Your GenAI Power-Up Tree 

##  BUILD WITH AI

### Kiro
Agentic IDE + CLI for spec-driven development. Specs, hooks, steering, MCP support.

---

##  RUN AGENTS

### Amazon Bedrock AgentCore
Deploy and operate agents securely at scale: runtime, memory, identity, gateway, observability.

---

##  USE TOP MODELS

### Amazon Bedrock
Leading foundation models via one API. Build GenAI apps without managing model servers.

---

##  BUILD YOUR OWN ML

### Amazon SageMaker AI
Build, train and deploy your own ML and foundation models with managed infrastructure.

---

##  POWER

### AWS Trainium + AWS Inferentia
Purpose-built chips for training and running models.

# Build Agents for $0. Ship Them with AgentCore.

## STEP 1 · BUILD (FREE)

### Strands Agents

- Open source (Apache 2.0) from AWS: $0 framework cost
- Agent = model + tools + prompt
- Any model: Bedrock, Anthropic, OpenAI, local Ollama
- 20+ built-in tools + thousands of MCP servers

```python
from strands import Agent

agent = Agent(tools=[my_tool])
agent("Plan my exam week")

# Build Agents for $0. Ship Them with AgentCore.

## STEP 1 · BUILD (FREE)

### Strands Agents

- Open source (Apache 2.0) from AWS: $0 framework cost
- Agent = model + tools + prompt
- Any model: Bedrock, Anthropic, OpenAI, local Ollama
- 20+ built-in tools + thousands of MCP servers

```python
from strands import Agent

agent = Agent(tools=[my_tool])
agent("Plan my exam week")

```
STEP 2 · SHIP TO PRODUCTION
## Amazon Bedrock AgentCore
Component	        Description
Runtime	            Serverless, isolated sessions
Memory	            Short + long term
Identity	        Who the agent acts as
Gateway	            Tools + APIs via MCP
Observability	    Traces, tokens, errors
Evaluations	        Score agent quality
Policy	            Rules on tool calls
Any framework	    Strands, LangGraph, CrewAI
 

# Your GenAI Journey on AWS: Idea to Agent 

## 01  Idea
**Spec it + build it in Kiro**

---

## 02 - Pick a brain
**Choose a model on Amazon Bedrock**

---

## 03 - Feed it facts
**Ground answers in your data (LVL 3)**

---

## 04 - Give it hands
**Add tools = an agent (LVL 4)**

---

## 05 - Ship it
**Run it in production on AgentCore**

---

>  Side quest: need a custom ML model (forecasting, fraud, vision)? Train it on Amazon SageMaker AI and plug it in.

# Building Blocks of a Real GenAI App

##  BLOCK 1 · PERMISSION

### Your app needs a key to call the model

On AWS, every call is checked by IAM. No permission = "access denied". Least privilege, always.

---

##  BLOCK 2 · RETRIEVAL

### Find the right info, the smart way

Search by MEANING (not just exact words), filter by tags like department, and push the most useful results to the top.

---

##  BLOCK 3 · OUTPUT

### Turn model text into data your code can use

Models return text. Frameworks like LangChain have helpers that convert it into structured data like a Python dict.

---

##  BLOCK 4 · SAFETY

### Guardrails around your AI

Hide personal info like emails, block bad topics, and check that answers actually match your source docs.

---

# RAG: GenAI That Knows YOUR Data 📚

**Problem:** your college policies change every month. The model was trained months ago. How does it stay up to date?

---

## PATH A

### Retrain the model

Every time the docs change?

---

## PATH B

### Look it up first, then answer

Fetch relevant info, hand it to the model.

---

## PATH C

### Paste it in a fixed prompt

Edit by hand when things change?

---

# AI Agents: GenAI That DOES Stuff 

## The Agent Loop

### THINK
↓
### ACT
↓
### OBSERVE
↓
<text>Repeat the loop until the task is done.</text>

---

##  Agent = model + tools + loop

It plans, uses tools, checks results, repeats until done.

##  MCP = USB-C for AI tools

One standard way to plug tools and data into any agent.

##  Strands Agents

Open-source SDK to build an agent in a few lines of Python.

##  Production on AWS

Run agents with sessions, memory, identity + monitoring (AgentCore).

---

##  DEMO SCREEN / GIF

**Strands agent + MCP tool:**

> "Find tomorrow's weather and draft a WhatsApp msg for my study group"

---

##  BOSS LEVEL

