# SEO Content Generator

An AI-powered application that creates expert-level, data-driven articles through a systematic research and writing process. Built with Next.js 16, it leverages multiple AI models (Gemini, Perplexity, Grok) to generate comprehensive, SEO-optimized content.

## Features

### 🔍 Deep Research System
- **Automated Query Generation**: AI generates 12+ targeted research queries covering all aspects of your topic
- **Multi-Source Research**: Uses Perplexity AI to gather factual, up-to-date information from authoritative sources
- **Latest News Integration**: Fetches recent updates and announcements relevant to your topic
- **Batch Processing**: Executes research queries efficiently to avoid rate limits

### 📝 Intelligent Content Structure
- **Semantic H1 Generation**: Creates SEO-optimized article titles following proven patterns
- **Crisp H2 Headings**: Generates keyword-focused section headings (3-5 words each)
- **Hierarchical Outlines**: Structures content with intro paragraphs, main content, and H3 subsections
- **Content Type Selection**: Automatically determines optimal format (tables, bullets, paragraphs) for each section

### ✍️ Expert-Level Writing
- **Section-by-Section Generation**: Writes detailed, authoritative content for each heading
- **Data-Driven Tables**: Creates comprehensive comparison tables with complete, factual data
- **FAQ Generation**: Produces detailed 2-3 sentence answers to common questions
- **Quality Controls**: Enforces strict rules to eliminate fluff, vague language, and incomplete information

### 🎨 Modern UI/UX
- **Multi-Step Wizard**: Clear progression through Topic → Plan → Research → Structure → Write
- **Real-Time Progress**: Visual feedback during long-running AI operations
- **Dark/Light Mode**: Beautiful theme support with smooth transitions
- **Markdown Export**: Download generated articles in markdown format

## Getting Started

### Prerequisites

You'll need API keys for:
- **Gemini API** (for query generation and H1 creation)
- **Perplexity API** (for deep research)
- **Grok API** (for content structuring and writing)

### Installation

1. Clone or download this project
2. Install dependencies (handled automatically by v0)
3. Click the Settings icon in the top-right to configure your API keys

### Usage

1. **Enter Topic**: Provide your research topic and target country
2. **Review Plan**: AI generates research queries - review and approve
3. **Execute Research**: System fetches comprehensive data from multiple sources
4. **Structure Article**: Generate H1, H2 headings, and content outline
5. **Write Content**: AI writes sections, creates tables, and generates FAQs
6. **Export**: Download your complete article in markdown format

## Architecture

### API Routes

#### Research APIs
- `/api/research/plan` - Generates research queries using Gemini
- `/api/research/execute` - Executes queries using Perplexity
- `/api/research/news` - Fetches latest updates and news

#### Structure APIs
- `/api/structure/h1` - Creates semantic H1 title
- `/api/structure/h2` - Generates keyword-focused H2 headings
- `/api/structure/outline` - Creates hierarchical content outline

#### Writing APIs
- `/api/write/section` - Writes content for each section
- `/api/write/table` - Generates data-driven tables
- `/api/write/faq` - Creates detailed FAQ entries

### Components

- `StepInput` - Topic and country selection
- `StepPlan` - Research query generation and review
- `StepResearch` - Deep research execution with progress tracking
- `StepStructure` - H1/H2 generation and outline creation
- `StepWrite` - Content writing with live preview
- `SettingsDialog` - API key configuration

## Technology Stack

- **Next.js 16** - React framework with App Router
- **TypeScript** - Type-safe development
- **Tailwind CSS v4** - Modern utility-first styling
- **Radix UI** - Accessible component primitives
- **Gemini API** - Query planning and H1 generation
- **Perplexity API** - Deep research and fact-checking
- **Grok API** - Content structuring and writing

## Content Quality Features

### Writing Standards
- Direct, authoritative tone
- Varied sentence structure (8-25 words)
- Active voice predominantly
- Zero tolerance for fluff words
- No meta-commentary or filler phrases

### Data Integrity
- Only facts explicitly found in research
- No placeholders like "not available" or "varies"
- Complete data in all table cells
- Duplicate detection and prevention
- Source citation support

### SEO Optimization
- Semantic H1 following proven patterns
- Keyword-focused H2 headings
- Natural, searchable language
- Comprehensive coverage of topics
- FAQ sections for long-tail keywords

## Deployment

Deploy to Vercel with one click using the Publish button in the top-right corner of the v0 interface.

## Local Storage

API keys are stored securely in your browser's localStorage. Keys never leave your browser except when making direct API calls to their respective services.

## License

Created with v0.app by Vercel
