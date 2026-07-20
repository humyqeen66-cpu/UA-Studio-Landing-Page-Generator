# UA Studio Technical Architecture

## Goal

This document defines the future code architecture for UA Studio and prepares the project for Phase 1 development.

UA Studio is an AI-native web application. The architecture should support a premium frontend workspace, structured AI agent orchestration, reusable knowledge, and landing page template rendering.

This document is a planning artifact only. It describes the target engineering structure and does not require code initialization yet.

## 1. System Overview

UA Studio is an AI-native web application designed for mobile game user acquisition workflows. It turns game information into UA strategy, page structure, copywriting, visual direction, and generated landing page previews.

Overall architecture:

```text
User Interface
-->
Application Layer
-->
AI Agent Orchestration Layer
-->
Knowledge Base
-->
Template Rendering System
```

System architecture diagram:

```mermaid
flowchart TD
    A[User Interface] --> B[Application Layer]
    B --> C[AI Agent Orchestration Layer]
    C --> D[Knowledge Base]
    C --> E[Agent Modules]
    D --> E
    E --> F[Landing Page JSON]
    F --> G[Template Rendering System]
    G --> H[Generated Landing Page Preview]

    B --> I[State and Validation]
    B --> J[API Routes]
    J --> C

    E --> E1[Market Agent]
    E --> E2[Ads Agent]
    E --> E3[Strategy Agent]
    E --> E4[Landing Agent]
    E --> E5[Optimization Agent]
```

### Layer Responsibilities

User Interface:

- Collect game and campaign information
- Display AI analysis
- Display landing page strategy
- Render generated landing page previews
- Provide regeneration and editing controls

Application Layer:

- Manage workflow state
- Validate user input
- Transform UI form data into agent-ready payloads
- Call AI orchestration services
- Handle generated output display

AI Agent Orchestration Layer:

- Route requests to specialized agents
- Maintain shared context across agents
- Combine outputs into a coherent generation result
- Enforce structured output schemas

Knowledge Base:

- Store reusable domain knowledge
- Provide game genre patterns, ad patterns, landing page patterns, and conversion rules
- Support future retrieval-augmented generation

Template Rendering System:

- Convert generated landing page JSON into UI preview
- Select genre-specific templates
- Keep generated pages consistent with UA Studio design rules
- Support future export formats

## 2. Frontend Architecture

### Technology Stack

Frontend technologies:

- Next.js
- TypeScript
- Tailwind CSS
- Framer Motion

### Target Directory Structure

Planned structure:

```text
app/
components/
features/
lib/
types/
```

### app/

Responsibility:

- Define application routes
- Host the main product workspace pages
- Manage page-level layouts
- Provide API route entry points when needed

Expected future routes:

- Main workspace
- Landing page generator flow
- Generated preview route
- Future project or campaign detail pages

Phase 1 focus:

- Single MVP workspace route
- Form-to-preview generation flow

### components/

Responsibility:

- Store shared UI components
- Keep visual language consistent across the product
- Provide reusable building blocks for forms, cards, panels, buttons, tabs, and preview containers

Examples:

- Button
- Input
- Textarea
- Select
- Card
- Panel
- Stepper
- Badge
- PreviewFrame
- LoadingState

Design requirement:

- Components should follow the UA Studio Design System.
- Shared components should be generic enough to reuse, but not so abstract that they hide product intent.

### features/

Responsibility:

- Organize product-specific feature modules
- Keep business logic near the UI that uses it
- Separate the landing page generator from future ads intelligence and optimization features

Expected feature modules:

```text
features/
  game-input/
  ai-analysis/
  landing-strategy/
  landing-preview/
  generation-workflow/
```

Phase 1 focus:

- Game input form
- AI analysis result
- Landing page strategy
- Landing page preview

### lib/

Responsibility:

- Store shared utilities and service logic
- Provide integration wrappers
- Keep reusable non-UI logic out of components

Expected future modules:

```text
lib/
  ai/
  templates/
  validation/
  formatting/
  constants/
```

Phase 1 focus:

- Mock generation utilities
- Input validation
- Template selection helpers
- Future OpenAI API wrapper placeholder design

### types/

Responsibility:

- Store shared TypeScript types
- Define data contracts between UI, agents, templates, and API routes
- Make AI outputs explicit and predictable

Expected future types:

- GameInput
- AgentContext
- MarketAnalysis
- UAStrategy
- LandingPageStrategy
- LandingPageJSON
- TemplateType
- GeneratedLandingPage
- OptimizationSuggestion

Technical principle:

- All agent outputs should have clear data types before they are rendered in the UI.

## 3. AI Agent Architecture

### Target Directory Structure

Planned structure:

```text
agents/
  orchestrator/
  market-agent/
  ads-agent/
  strategy-agent/
  landing-agent/
  optimization-agent/
```

The `agents/` directory represents the future AI reasoning layer. It may live inside `lib/ai/agents/` in the actual implementation if that better matches the Next.js project structure. The conceptual boundaries should remain the same.

### orchestrator/

Responsibility:

- Schedule and coordinate agent execution
- Maintain shared generation context
- Decide which agents are needed for a request
- Combine outputs into a final structured response
- Validate that downstream agents receive the right context

Input:

- Game information
- Campaign goal
- User preferences
- Optional competitor information
- Optional existing landing page or creative assets

Output:

- Complete generation result
- Agent execution summary
- Landing page JSON
- Preview metadata

Phase 1 behavior:

- Run a simplified flow: input -> strategy -> landing page JSON -> template renderer.

### market-agent/

Responsibility:

- Analyze the game market
- Identify genre expectations
- Identify positioning opportunities

Input:

- Game genre
- Target audience
- Target market
- Competitors when available

Output:

- Market trend
- Genre context
- Competitor positioning
- Opportunity summary

Phase 1 behavior:

- May use static genre knowledge and mock reasoning.

### ads-agent/

Responsibility:

- Analyze competitor ads
- Extract hooks, CTAs, first 3 seconds, visual style, and emotional triggers

Input:

- Competitor ad references
- Ad copy
- Creative description
- Game genre
- Target market

Output:

- Ad insights
- Hook analysis
- CTA analysis
- Emotional trigger analysis
- Reusable creative patterns

Phase 1 behavior:

- Out of scope for the MVP, but the architecture should leave room for it.

### strategy-agent/

Responsibility:

- Generate UA strategy from game context and market insight
- Translate game features into acquisition messaging

Input:

- Game information
- Market analysis
- Ad insights when available
- Campaign goal
- Target audience

Output:

- Target audience
- Target player persona
- Core selling point
- Marketing angle
- Campaign strategy

Phase 1 behavior:

- Must generate the core selling point, player persona, and marketing angle.

### landing-agent/

Responsibility:

- Generate landing page strategy and page JSON
- Convert UA strategy into page sections, copywriting, CTA logic, and visual direction

Input:

- UA strategy
- Game information
- Art style preference
- Target audience
- Template type

Output:

- Page structure
- Hero section
- Feature sections
- CTA strategy
- Copywriting
- Visual direction
- Landing page JSON

Phase 1 behavior:

- Must produce a renderable landing page JSON object for the template renderer.

### optimization-agent/

Responsibility:

- Improve CTR, CVR, CTA placement, and user flow
- Diagnose weak conversion structure
- Recommend A/B test variants

Input:

- Landing page JSON
- UA strategy
- Traffic source
- Performance metrics when available

Output:

- Conversion diagnosis
- CTA placement recommendations
- Page structure recommendations
- A/B test ideas

Phase 1 behavior:

- May provide simple rule-based recommendations after the preview is generated.

## 4. Knowledge Base Architecture

### Target Directory Structure

Planned structure:

```text
knowledge-base/
  games/
  advertising-patterns/
  landing-patterns/
  conversion-rules/
```

### games/

Responsibility:

- Store game genre knowledge
- Define player motivations by genre
- Store common hooks, art direction notes, and campaign angles

Examples:

- RPG
- SLG
- Casual
- Anime
- Strategy

### advertising-patterns/

Responsibility:

- Store common paid acquisition ad patterns
- Support future competitor ad analysis
- Help the ads agent classify hooks and CTAs

Examples:

- First 3 seconds patterns
- Hook patterns
- CTA patterns
- Emotional trigger patterns
- Visual creative patterns

### landing-patterns/

Responsibility:

- Store landing page structures for mobile game UA
- Define section order patterns
- Support genre-specific page generation

Examples:

- Hero section patterns
- Gameplay showcase patterns
- Feature section patterns
- Social proof patterns
- Reward and urgency patterns
- Download CTA patterns

### conversion-rules/

Responsibility:

- Store conversion optimization principles
- Support CTA placement logic
- Support future performance diagnosis

Examples:

- CTR rules
- CVR rules
- CTA placement rules
- Message match rules
- Friction reduction rules
- A/B testing rules

### Future Expansion

The knowledge base should expand from static Markdown or JSON resources into a more structured retrieval layer over time.

Possible future evolution:

- Phase 1: static knowledge files and hardcoded examples
- Phase 2: structured JSON knowledge objects
- Phase 3: retrieval-augmented generation with embeddings
- Phase 4: performance-informed knowledge updates from real campaign data

Key principle:

- The knowledge base should encode UA expertise, not generic website advice.

## 5. Template Engine

### Target Directory Structure

Planned structure:

```text
templates/
  rpg/
  slg/
  casual/
  anime/
  strategy/
```

### Supported Template Types

The template engine should support:

- RPG
- SLG
- Casual
- Anime
- Strategy

### Template Responsibilities

Each template should define:

- Section structure
- Visual layout pattern
- Hero composition
- CTA placement
- Gameplay showcase structure
- Genre-specific emotional trigger

### Landing Agent Integration

The Landing Agent should call the template engine after generating landing page JSON.

Process:

```text
Landing Agent
-->
Landing Page JSON
-->
Template Selection
-->
Template Renderer
-->
Landing Page Preview
```

The Landing Agent should not manually control every visual detail. It should generate structured content and strategic direction, then let the template renderer apply consistent layout rules.

### Landing Page JSON Contract

The template renderer should eventually receive a structured object containing:

- Template type
- Game name
- Genre
- Hero headline
- Hero subheadline
- Primary CTA
- Feature sections
- Gameplay showcase content
- Emotional trigger
- Visual direction
- Trust or reward modules
- Final CTA

This contract keeps AI generation predictable and prevents random layout changes.

## 6. Data Flow

Complete user flow:

```text
User enters game information
-->
Agent analysis
-->
Strategy generation
-->
Landing page JSON generation
-->
Template Renderer
-->
Landing Page display
```

Data flow diagram:

```mermaid
sequenceDiagram
    participant User
    participant UI as User Interface
    participant App as Application Layer
    participant Orch as AI Orchestrator
    participant Agents as Specialized Agents
    participant KB as Knowledge Base
    participant Renderer as Template Renderer
    participant Preview as Landing Page Preview

    User->>UI: Enter game information
    UI->>App: Submit validated input
    App->>Orch: Create agent context
    Orch->>KB: Retrieve relevant knowledge
    KB-->>Orch: Return genre, pattern, and conversion context
    Orch->>Agents: Run strategy and landing agents
    Agents-->>Orch: Return analysis, strategy, and page JSON
    Orch-->>App: Return structured generation result
    App->>Renderer: Render landing page JSON
    Renderer-->>Preview: Display generated landing page
    Preview-->>User: Show landing page concept
```

### Phase 1 Data Contracts

Phase 1 should focus on these core data objects:

- Game input
- AI analysis result
- UA strategy result
- Landing page strategy
- Landing page JSON
- Rendered preview metadata

### Error and Empty States

The architecture should support:

- Missing or incomplete game information
- Unsupported genre
- AI generation failure
- Template rendering failure
- Empty preview state
- Regeneration request

These states should be treated as part of the product experience, not afterthoughts.

## 7. Development Strategy

### Phase 1: Frontend MVP

Goal:

- Build the visible product experience for the landing page generator MVP.

Scope:

- Next.js app setup
- Product workspace UI
- Game input form
- Mock AI analysis result
- Mock landing page strategy
- Mock landing page JSON
- Template-rendered preview
- Framer Motion transitions
- Design system application

Success criteria:

- A user can enter a game idea and see a convincing generated landing page concept.
- The product feels like a premium AI UA workspace.
- The flow is ready for real AI integration.

### Phase 2: AI Pipeline

Goal:

- Replace mock generation with structured AI agent outputs.

Scope:

- Orchestrator implementation
- Strategy agent implementation
- Landing agent implementation
- Structured output schemas
- OpenAI API integration
- Basic knowledge base retrieval

Success criteria:

- AI outputs are stable enough to render.
- Generated landing pages remain consistent across runs.
- The system can produce useful UA strategy, not only page copy.

### Phase 3: Real API Integration

Goal:

- Connect UA Studio to external data sources for stronger market and ads intelligence.

Scope:

- Competitor ad input
- Ad library connector architecture
- Meta Ads Library research flow when available
- Google Ads data import design
- Ads agent integration
- Market agent enhancement

Success criteria:

- UA Studio can use competitor and market signals to improve strategy.
- Generated landing pages are informed by real advertising context.

### Phase 4: Optimization System

Goal:

- Build a feedback loop that improves landing pages and campaign strategy over time.

Scope:

- Conversion optimization agent
- Performance metric interpretation
- CTA and page structure recommendations
- Variant generation
- A/B testing support
- Campaign iteration history

Success criteria:

- UA Studio can diagnose conversion problems.
- UA Studio can recommend meaningful page and strategy changes.
- The product evolves toward a full AI UA Creative Director.

## Implementation Principles

The future codebase should follow these principles:

- Keep UI, agent logic, knowledge, and templates clearly separated.
- Use typed data contracts between every major layer.
- Start with mock data, but design the shape around real AI outputs.
- Keep generated landing pages template-driven rather than random.
- Treat the knowledge base as domain expertise.
- Preserve the design system across product UI and generated pages.
- Prioritize conversion logic over decorative generation.

## Summary

UA Studio should be built as an AI-native web application with a clear layered architecture:

```text
User Interface
-->
Application Layer
-->
AI Agent Orchestration Layer
-->
Knowledge Base
-->
Template Rendering System
```

This architecture prepares the project for Phase 1 development while keeping the long-term goal intact:

UA Studio as an AI Creative Director for Mobile Game User Acquisition.
