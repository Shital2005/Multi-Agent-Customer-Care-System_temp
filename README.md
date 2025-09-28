# Intelligent Multi-Agent Customer Support Platform

A **production-ready demonstration** of AI agents working together to deliver exceptional customer service. Multiple specialized agents coordinate seamlessly to handle orders, technical support, product inquiries, and problem resolution - showcasing the future of automated customer care.

**Built with**: Python 3.10+, FastAPI, Streamlit, OpenAI GPT-4, Google Gemini 2.0-flash

##  **System Architecture**
- **Language**: Python 3.10+ (currently 3.13)
- **Backend**: FastAPI with async/await patterns
- **Frontend**: Streamlit with beautiful chat interface
- **AI Models**: OpenAI GPT-4 + Google Gemini 2.0-flash
- **Agent Coordination**: Sequential, Parallel, and Conditional execution modes

## 🚀 Quick Start

### 1. Set up Environment
```bash
# Activate virtual environment
source venv/bin/activate

# Install dependencies (Python 3.10+ required)
pip install -r requirements.txt
```

### 2. Configure API Keys (Optional)
```bash
# Copy environment template
cp .env.example .env

# Edit .env and add your API keys
OPENAI_API_KEY=your_openai_api_key_here
GEMINI_API_KEY=your_gemini_api_key_here
```

**Note**: The system works without API keys using mock responses for demonstration.

### 3. Choose Your Interface

#### Option A: Streamlit Demo (Recommended for Demos)
```bash
streamlit run streamlit_app.py
```
**Beautiful chat interface at: http://localhost:8501**
- 💬 Interactive chat with agent visualization
- 🤖 Real-time agent activity tracking
- 🧠 Memory context viewer
- 📋 Execution plan display

#### Option B: FastAPI Server (For API Access)
```bash
python main.py
```
**API available at: http://localhost:8000**
- 📖 Interactive docs at: http://localhost:8000/docs
- 🔧 RESTful endpoints for integration


## 🤖 How It Works

### Demo Scenario
Customer: *"My laptop order #12345 won't turn on, I need help!"*

1. **Orchestrator** analyzes request and creates execution plan
2. **Order Agent** retrieves order #12345 details and warranty info
3. **Tech Support Agent** provides troubleshooting steps for power issues
4. **Solutions Agent** offers resolution options (repair/replacement/refund)
5. **Orchestrator** synthesizes all responses into coherent customer service answer

### Multi-Agent System Components

1. **Orchestrator Agent** (`agents/orchestrator.py`)
   - Main coordinator that receives requests and manages specialist agents
   - Creates execution plans and synthesizes responses

2. **Specialist Agents**:
   - **Order Agent** (`agents/order_agent.py`) - Order lookups, tracking, returns
   - **Tech Support Agent** (`agents/tech_support_agent.py`) - Troubleshooting and technical help
   - **Product Agent** (`agents/product_agent.py`) - Product info, comparisons, recommendations  
   - **Solutions Agent** (`agents/solutions_agent.py`) - Returns, exchanges, problem resolution

3. **Supporting Systems**:
   - **Memory System** (`memory/session_memory.py`) - Conversation context and history
   - **Planning Module** (`planning/planner.py`) - Creates and validates execution plans
   - **Tool Library** (`tools/`) - Reusable functions for all agents

### Key Features

- ✅ **Works without API keys** (uses intelligent mock responses)
- ✅ **Real-time multi-agent coordination** with parallel/sequential execution
- ✅ **Session-based conversation memory** maintains context
- ✅ **Comprehensive logging** with colored output for demo visibility
- ✅ **30-second timeout protection** prevents hanging requests
- ✅ **Graceful error handling** with fallback strategies
- ✅ **RESTful API** with interactive documentation

### Project Structure
```
├── main.py                   # FastAPI backend server
├── streamlit_app.py          # Streamlit frontend interface
├── config.py                 # Configuration and API keys
├── agents/                   # Multi-agent system
│   ├── orchestrator.py       # Main coordinator
│   ├── order_agent.py        # Order management
│   ├── tech_support_agent.py # Technical support
│   └── solutions_agent.py    # Problem resolution
├── tools/                    # Agent capabilities
├── memory/                   # Session management
├── planning/                 # Agent coordination
└── data/                     # Mock data for demo
```

## **Known Limitations**

- **API Rate Limits**: OpenAI and Gemini APIs have rate limits for free tiers
- **Response Time**: Complex requests can take 20-30 seconds with real AI calls
- **Mock Data**: Limited to demonstration scenarios (3 orders, 4 products)
- **Memory Persistence**: Sessions cleared on restart (no database persistence)

## 🚀 **Future Scope**

- **Multi-modal AI**: Image, voice, and document processing capabilities
- **Database Integration**: PostgreSQL/MongoDB for persistent storage
- **Learning Agents**: Self-improving AI that learns from customer interactions
- **Enterprise Features**: Authentication, analytics dashboard, CRM integrations
- **Scalability**: Kubernetes deployment with auto-scaling
- **Voice Support**: Phone and omnichannel customer service integration



