# Application Overview: ProCogiaGPT / NEPC AI Platform

## Purpose
An enterprise AI-powered data science platform that integrates multiple Large Language Models (LLMs) with organizational knowledge bases to provide intelligent assistance for investment consulting, data analysis, and document management. The platform serves as a "walled garden" analytics workspace that bridges traditional analytics tools with modern AI capabilities.

## Core Functionality

### 1. Multi-Model AI Chat Interface
The application provides conversational AI interfaces that can:
- Answer questions using organizational knowledge
- Provide analysis and insights
- Generate content and code
- Assist with data manipulation and visualization
- Support multiple conversation contexts simultaneously

Key capabilities:
- **Knowledge-Base First Approach**: Prioritizes organizational documents and data over general AI knowledge
- **Graceful Fallback**: When organizational knowledge is insufficient, provides general assistance with clear attribution
- **User-Specific Personalization**: Prioritizes documents uploaded by the current user
- **Transparent Sourcing**: Clearly indicates whether responses come from organizational KB or general knowledge

### 2. Intelligent Routing System
The platform uses a routing mechanism that:
- Analyzes user queries to determine intent and complexity
- Routes requests to appropriate AI models based on task requirements
- Supports different model "sizes" for different use cases:
  - Fast, lightweight models for general conversation
  - Mid-tier models for creative tasks and standard analysis
  - Powerful models for complex coding, data analysis, and research
- Dynamically switches models during conversation based on changing needs

### 3. Knowledge Base Management
Comprehensive document management system that allows:
- **File Upload**: Direct upload of various document formats (PDF, TXT, Markdown, Office documents, CSV, JSON, YAML, R scripts)
- **Web Scraping**: Automated extraction of content from URLs with metadata preservation
- **Metadata Management**: Rich tagging and categorization of documents
- **Version Control**: Track document versions and updates
- **Direct Ingestion**: Both S3-based and inline document ingestion methods

### 4. Retrieval-Augmented Generation (RAG)
Multiple RAG implementations for document-aware AI:
- **Cloud-Based RAG**: Integration with cloud-managed knowledge bases for enterprise-scale retrieval
- **Local Vector RAG**: Lightweight in-memory vector search with:
  - Keyword-based matching option (no embeddings required)
  - OpenAI embeddings integration for semantic search
  - Configurable chunk sizes and retrieval parameters
  - Real-time document ingestion

### 5. AI-Powered Data Analysis Assistant
Interactive data analysis tool that:
- Accepts uploaded datasets (CSV, RDS, RDA formats)
- Uses natural language to generate data transformation code
- Supports conversational queries about data characteristics
- Executes data operations with user approval
- Maintains operation history and pipelines
- Exports analysis packages with code, data, and documentation
- Generates reproducible R scripts

Key features:
- Smart detection of analytical vs. conversational queries
- Real-time data preview and statistics
- Downloadable analysis packages including conversation transcripts

### 6. Integration with Analytics Platforms
The application serves as a portal connecting:
- Cloud-hosted analytics workbenches (Posit Workbench)
- Application deployment platforms (Posit Connect)
- Existing data analysis tools (CHILL Tools, Dashboard, DC Tool)
- Package management systems

### 7. Document Retrieval Interface
Standalone retrieval capabilities that:
- Query knowledge bases directly using user prompts
- Return structured results with scores and metadata
- Support CSV/JSON export of retrieval results
- Display source attribution for discovered documents

## Technology Decisions & Platforms

### Language & Framework
Built using **R** with the **Shiny** web framework, chosen for:
- Strong data analysis ecosystem
- Integration with existing R-based analytics workflows
- Rich package ecosystem for statistics and visualization
- Enterprise deployment via Posit platforms

### UI Framework
Uses **bs4Dash** (Bootstrap 4 Dashboard) for:
- Modern, responsive design
- Professional enterprise appearance
- Consistent NEPC branding integration
- Component-rich interface elements

### AI/LLM Integration

#### Model Provider
Integrates with **AWS Bedrock** for managed LLM access, providing:
- Multiple Anthropic Claude model versions (Haiku, Sonnet, Opus)
- Serverless, scalable infrastructure
- Enterprise security and compliance
- Cost management and monitoring

#### Supported Models
The application is designed to work with various model tiers:
- **Lightweight models**: Fast responses for simple queries
- **Mid-tier models**: Balanced performance for general tasks
- **Powerful models**: Deep reasoning for complex analysis

#### LLM Integration Packages
- **ellmer**: R package for chat interactions with cloud LLM services
- **Custom KB Client**: Wrapper for knowledge base integration with chat

### Knowledge Base Technology
**AWS Bedrock Knowledge Base** for managed RAG:
- Automatic chunking and embedding
- Vector similarity search
- S3-based document storage
- Metadata filtering and personalization
- Automatic ingestion and indexing

Alternative local RAG using:
- In-memory vector stores
- OpenAI embeddings or keyword matching
- Custom chunking strategies

### Document Processing

#### Web Scraping
- **rvest**: HTML parsing and content extraction
- **httr2**: Modern HTTP client with retry logic
- **polite**: Ethical web scraping practices

#### AWS Integration
- **paws.storage**: S3 operations for file storage
- **paws.machine.learning**: Bedrock AI service integration

### Chat Interface
**shinychat** package for:
- Real-time conversational UI
- Message streaming and history
- User-friendly input/output
- Native R/Shiny integration

### Routing Intelligence
**routerchainR** for smart query routing:
- LLM-based intent classification
- Configurable destination rules
- Fallback routing logic

## Key Design Patterns

### 1. Modular Architecture
The application is built with self-contained modules for:
- Settings and configuration
- Different chat interfaces
- Knowledge base operations
- Data analysis tools
- Document management
Each module can be developed and tested independently.

### 2. Shared State Management
Uses reactive values to maintain:
- Connection status across modules
- Chat history and context
- User preferences and settings
- Retrieved documents and results

### 3. User Context Awareness
The system personalizes experiences by:
- Detecting username from session or environment
- Prioritizing user's own uploaded documents
- Maintaining user-specific chat history
- Adapting system prompts based on user context

### 4. Error Handling & Graceful Degradation
Implements robust error handling:
- Clear error messages for users
- Fallback options when services are unavailable
- Activity logging for debugging
- Status indicators throughout the interface

### 5. Export & Reproducibility
Supports knowledge extraction through:
- Downloadable chat transcripts
- JSON/CSV data exports
- Reproducible analysis scripts
- Complete analysis packages with documentation

## Target Use Cases

1. **Investment Research**: Query organizational research documents and market analyses
2. **Data Analysis**: Natural language interface to data transformation and visualization
3. **Document Discovery**: Find relevant internal documents based on semantic queries
4. **Code Assistance**: Generate R code for data manipulation and analysis
5. **Knowledge Management**: Organize and make searchable organizational knowledge
6. **Report Generation**: AI-assisted creation of investment reports and presentations
7. **Onboarding**: Help new team members discover organizational knowledge

## Deployment Context

The application is designed for:
- **Enterprise deployment** within secure cloud environments
- **Authenticated access** via identity management systems
- **Integration** with existing Posit infrastructure (Workbench, Connect, Package Manager)
- **AWS cloud services** for AI and storage
- **Regulated industries** with compliance and security requirements

## Alternative Technology Considerations

When reimagining this application, alternative technologies might include:

**Languages & Frameworks**: Python (Streamlit, Gradio, FastAPI), JavaScript (React, Next.js, Vue), Julia

**AI Platforms**: OpenAI, Anthropic Direct, Azure OpenAI, Google Vertex AI, Local LLMs (Ollama, LM Studio)

**Vector Databases**: Pinecone, Weaviate, Chroma, Qdrant, Milvus, pgvector

**Chat Interfaces**: Chainlit, LangServe, custom React components, Gradio Chat

**Orchestration**: LangChain, LlamaIndex, Haystack, custom frameworks

**Deployment**: Docker containers, Kubernetes, Serverless (Lambda, Cloud Run), Platform-as-a-Service options
