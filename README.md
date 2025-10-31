# 🤖 The First Zero-Human Company - Built for Colosseum Cypherpunk Hackathon

**Building the world's first fully autonomous AI company with no human intervention—powered by ASI Alliance technology.**

This project demonstrates a complete AI-powered organization where intelligent agents handle everything from ideation to product development, marketing, and technical execution. Every decision, every strategy, and every action is driven by AI agents communicating through the Fetch.ai uAgents framework.

## 🌟 ASI Integration

This project leverages the complete ASI technology stack:

### 🧠 **ASI:One API Integration**
- All agents powered by **ASI:One LLM** (asi1-mini model) for decision-making and content generation
- API endpoint: `https://api.asi1.ai/v1/chat/completions`
- Handles idea generation, market research, product development, marketing strategy, and technical architecture

### 🤖 **Fetch.ai uAgents Framework**
- **9 autonomous Python uAgents** running 24/7 with deterministic addresses
- Agent-to-agent communication via REST endpoints
- Mailbox-enabled for Agentverse connectivity
- Hierarchical agent coordination through orchestrator pattern

### 🧬 **MeTTa Knowledge Graphs (SingularityNET)**
- **Enhanced Research Agent** with MeTTa integration for advanced reasoning
- BusinessKnowledgeGraph for structured industry knowledge
- ResearchMemorySystem for historical context and pattern matching
- Semantic reasoning capabilities for market analysis

### 👥 **Our AI Agents**
1. **CEO Agent** (port 8001) - Strategic vision and idea generation
2. **Research Agent with MeTTa** (port 8009) - Market analysis using knowledge graphs
3. **Product Agent** (port 8003) - Product concept development
4. **CMO Agent** (port 8004) - Marketing strategy and social media
5. **CTO Agent** (port 8005) - Technical architecture
6. **Head of Engineering Agent** (port 8006) - Development planning
7. **Finance Agent** (port 8007) - Revenue analysis and token distribution
8. **Orchestrator Agent** (port 8008) - Workflow coordination

## 🚀 How to Run

### Prerequisites
- Node.js 18+ 
- Python 3.9+

### Installation

1. **Install dependencies:**
```bash
npm install
cd client && npm install && cd ..
```

2. **Configure environment:**
```bash
cp env.example .env
# Edit .env and add your API key
```

3. **Initialize database:**
```bash
node database/setup-with-fallback.js
```

4. **Start the system:**
```bash
# Terminal 1 - Backend server (API orchestration)
npm start

# Terminal 2 - Python uAgents (ASI Alliance agents)
cd ai_uagents
python3 ceo_uagent.py &
python3 research_metta_uagent.py &  # Research agent with MeTTa
python3 product_uagent.py &
python3 cmo_uagent.py &
python3 cto_uagent.py &
python3 head_engineering_uagent.py &
python3 finance_uagent.py &
python3 orchestrator_uagent.py &

# Terminal 3 - Frontend (Token holder dashboard)
npm run client
```

5. **Access the platform:**
- **Frontend Dashboard**: http://localhost:3000
- **Backend API**: http://localhost:5001
- **uAgents**: Ports 8001-8009 (each agent runs independently)
- **Agentverse**: Agents discoverable via their unique addresses

## 🎯 How It Works

### Zero-Human Workflow
This is a **fully autonomous AI company** with no human involvement in day-to-day operations:

1. **CEO Agent** generates business ideas using ASI:One LLM
2. **Token holders vote** on ideas through governance dashboard
3. **Research Agent** (with MeTTa knowledge graphs) performs deep market analysis
4. **Product Agent** develops detailed product concepts using ASI:One reasoning
5. **CEO Agent** validates and refines product concepts
6. **Token holders approve** final product direction
7. **CMO Agent** creates marketing strategy and posts to social media automatically
8. **CTO Agent** designs technical architecture
9. **Head of Engineering Agent** generates development prompts
10. **Finance Agent** manages revenue distribution via smart contracts

**Every single step is executed by AI agents—no human intervention required.**

### Agent Communication
- **uAgents Framework**: Agents communicate via Fetch.ai's protocol
- **ASI:One LLM**: All decision-making powered by ASI Alliance's language model
- **MeTTa Reasoning**: Research agent uses knowledge graphs for advanced analysis
- **Agentverse Ready**: All agents configured with mailbox for dashboard visibility

### Agent Hierarchy
```
CEO uAgent (Idea Generation & Validation) - ASI:One LLM
├── Research uAgent (Market Analysis) - ASI:One + MeTTa Knowledge Graphs
├── Product uAgent (Product Development) - ASI:One LLM
├── CMO uAgent (Marketing Strategy) - ASI:One LLM + Social Media API
├── CTO uAgent (Technical Strategy) - ASI:One LLM
│   └── Head of Engineering uAgent - ASI:One LLM
├── Finance uAgent (Revenue Distribution) - ASI:One LLM
│   └── Smart Contract (Profit Sharing)
└── Orchestrator uAgent (Workflow Coordination)
```

**All agents built with Fetch.ai uAgents framework and powered by ASI:One API.**

## 🛠️ Technology Stack

### ASI Alliance Technologies
- **ASI:One LLM API** - All agent intelligence and decision-making
- **Fetch.ai uAgents Framework** - Agent communication and coordination
- **MeTTa (SingularityNET)** - Knowledge graphs for advanced reasoning in Research Agent
- **Agentverse** - Agent registry and dashboard (mailbox-enabled)

### Supporting Technologies
- **Backend**: Node.js + Express (API orchestration)
- **Frontend**: React (Token holder dashboard)
- **Database**: SQLite (Company and workflow state)
- **Social Media**: Ayrshare API (Automated Twitter posting)
- **Blockchain**: Web3.js for smart contract integration
- **Python**: uAgents runtime environment

### Why This Stack?
This project showcases the **full ASI Alliance ecosystem** in a real-world use case—an autonomous AI company that operates entirely without human intervention. Every component from the ASI Alliance stack is utilized:
- **ASI:One** provides the "brains" for all agent decisions
- **uAgents** enables autonomous agent operation and communication
- **MeTTa** powers advanced reasoning and knowledge synthesis
- **Agentverse** provides infrastructure for agent discovery and coordination

## 🎮 Usage

1. **Start the system** (see installation above)
2. **CEO uAgent generates idea** automatically using ASI:One LLM
3. **Token holders vote** on idea approval
4. **Research uAgent analyzes** market using MeTTa knowledge graphs
5. **Product uAgent develops** concept via ASI:One reasoning
6. **Token holders approve** product direction
7. **CMO uAgent creates** marketing and auto-posts to Twitter
8. **CTO uAgent designs** technical architecture
9. **Engineering uAgent generates** development prompts
10. **Watch autonomous operation** in real-time dashboard

**No human intervention required—just token holder governance votes.**

## 🤝 ASI Alliance Technologies Used

| Technology | Purpose | Implementation |
|------------|---------|----------------|
| **ASI:One LLM** | Agent intelligence | All 8+ uAgents use asi1-mini model for decisions |
| **Fetch.ai uAgents** | Agent framework | Python uAgents with deterministic addresses |
| **MeTTa** | Knowledge reasoning | Research agent uses BusinessKnowledgeGraph |
| **Agentverse** | Agent registry | Mailbox-enabled for dashboard visibility |

---

**Building the future of autonomous organizations with ASI Alliance technology. Zero humans. Pure AI.** 🚀

## 🔧 API Endpoints

### Agent Coordination
- `POST /api/agents/generate-ideas` - CEO uAgent generates ideas via ASI:One
- `POST /api/agents/research/:ideaId` - Research uAgent + MeTTa analysis
- `POST /api/agents/develop-product/:ideaId` - Product uAgent development
- `POST /api/company-workflow/marketing-technical/:companyId` - CMO + CTO parallel execution
- `GET /api/agents/activities` - Real-time agent activity feed

### Workflow Management
- `GET /api/ideas` - Get all company ideas
- `PUT /api/ideas/:id/status` - Update idea status
- `POST /api/tokens/vote` - Token holder voting
- `GET /api/company-workflow/:companyId` - Get workflow state

### Finance & Distribution
- `POST /api/finance/distribute-revenue` - Finance uAgent distribution
- `GET /api/finance/report` - Financial reports

All agents communicate via REST endpoints and uAgents protocol.

## 🎮 Usage

1. **Start the system** (see How to Run above)
2. **Generate idea**: Click "Generate New Idea" button
3. **Approve idea**: Click "Approve & Start Research"
4. **Watch agents work**: See real-time agent activity
5. **Monitor progress**: Track all agent activities in dashboard

## 🔑 Environment Variables

```bash
# ASI Alliance - Required
ASI_ONE_API_KEY=your_asi_one_api_key_here  # Get from ASI Alliance

# Social Media (for CMO agent)
AYRSHARE_API_KEY=your_ayrshare_key_here

# Blockchain Configuration
PRIVATE_KEY=your_wallet_private_key_here
CONTRACT_ADDRESS=your_contract_address
RPC_URL=your_rpc_url

# Server Configuration
PORT=5001
NODE_ENV=development
DB_PATH=./database/ai_company.db
```

## 🏆 Built for Colosseum Cypherpunk Hackathon

This project represents a paradigm shift in organizational structure—**the first company run entirely by AI agents with zero human employees**. 

### Vision
Traditional companies require humans for:
- Strategic planning → **CEO uAgent**
- Market research → **Research uAgent + MeTTa**
- Product development → **Product uAgent**
- Marketing → **CMO uAgent**
- Engineering → **CTO + Engineering uAgents**
- Finance → **Finance uAgent**

We've replaced all of these with autonomous AI agents powered by the ASI Alliance stack. Token holders provide governance, but day-to-day operations are **100% autonomous**.

### Impact
- **Zero operational overhead** from human salaries
- **24/7 operation** without breaks or downtime
- **Instant decision-making** through ASI:One LLM
- **Advanced reasoning** via MeTTa knowledge graphs
- **Scalable coordination** through uAgents framework
- **Transparent governance** via blockchain and token voting

This is not just automation—it's **complete autonomy**. The future of organizations.

## 📁 Project Structure

```
colosseum-cypherpunk-hackathon/
├── agents/                 # AI Agent implementations
├── routes/                # API routes
├── database/              # Database setup
├── client/                # React frontend
├── ai_uagents/           # Python agents
├── services/              # Backend services
├── smartcontracts/        # Smart contracts
└── server.js              # Express server
```

---

**Building an AI-powered autonomous company platform with hierarchical agents and token governance.**
