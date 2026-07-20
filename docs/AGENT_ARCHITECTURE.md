# UA Studio AI Agent Architecture

## 1. Overall Architecture

UA Studio is an AI Agent system for mobile game user acquisition. It does not work as a generic website builder. It works as an AI-powered UA expert that understands game markets, competitor ads, creative strategy, landing page structure, and conversion optimization.

The system is organized around an AI Orchestrator. The orchestrator receives user input, clarifies the campaign context, routes work to specialized agents, retrieves relevant knowledge, and assembles the final generated experience.

Core flow:

```text
User Input
-->
AI Orchestrator
-->
Specialized Agents
-->
Knowledge Base
-->
Landing Page Generator
-->
Generated Experience
```

Architecture diagram:

```mermaid
flowchart TD
    A[User Input] --> B[AI Orchestrator]
    B --> C[Specialized Agents]

    C --> C1[Market Intelligence Agent]
    C --> C2[Competitive Ads Analysis Agent]
    C --> C3[UA Strategy Agent]
    C --> C4[Landing Page Agent]
    C --> C5[Conversion Optimization Agent]

    C1 --> D[Knowledge Base]
    C2 --> D
    C3 --> D
    C4 --> D
    C5 --> D

    D --> E[Landing Page Generator]
    C4 --> E
    C5 --> E

    E --> F[Generated Experience]

    F --> G[Landing Page HTML]
    F --> H[Copywriting]
    F --> I[Visual Direction]
    F --> J[Optimization Suggestions]
```

### AI Orchestrator Responsibilities

The AI Orchestrator is the central reasoning layer of UA Studio.

It is responsible for:

- Understanding user input and campaign goals
- Normalizing raw input into structured product context
- Selecting the right specialized agents for the task
- Passing relevant context between agents
- Retrieving knowledge from the knowledge base
- Resolving conflicts between agent outputs
- Producing a coherent final strategy and landing page direction
- Maintaining the product principle that UA Studio should behave like a UA expert, not a generic content generator

### Core User Input

Typical user input may include:

- Game name
- Game genre
- Target market
- Target platform
- Competitor games
- Campaign goal
- Store link
- Existing ad creatives
- Existing landing page
- Visual assets
- Preferred language
- Traffic source

### Generated Experience

The generated experience may include:

- Landing page structure
- Page copy
- CTA strategy
- Visual direction
- HTML implementation
- Competitor ad insights
- UA strategy brief
- Conversion optimization recommendations

## 2. AI Agent Modules

### A. Market Intelligence Agent

The Market Intelligence Agent analyzes the game market and competitive landscape. Its role is to help UA Studio understand where the game sits in the market and what opportunity space exists for user acquisition.

Responsibilities:

- Analyze the game genre
- Identify market trends
- Review competitor positioning
- Understand audience expectations
- Detect underserved creative angles
- Recommend positioning opportunities

Inputs:

- Game genre
- Target market
- Competitors

Processing logic:

- Classify the game into genre and subgenre
- Identify common UA themes in the genre
- Compare competitor positioning and messaging
- Detect recurring player motivations
- Identify saturated and underused creative directions
- Summarize strategic opportunities for campaign planning

Outputs:

- Market trend
- Competitor positioning
- Opportunity

Example output structure:

- Market overview
- Genre conventions
- Audience expectations
- Competitor map
- Positioning gaps
- Recommended opportunity angles

### B. Competitive Ads Analysis Agent

The Competitive Ads Analysis Agent analyzes user acquisition ads and extracts performance-oriented creative insight. Its role is to explain why an ad may work, not only describe what appears in it.

Responsibilities:

- Analyze competitor ad creatives
- Identify creative hooks
- Review first 3 seconds of the ad
- Classify visual style
- Extract CTA strategy
- Identify emotional triggers
- Summarize conversion intent

Inputs:

- Competitor ad videos
- Competitor ad images
- Ad copy
- Landing page links
- Campaign metadata when available
- Target market
- Game genre

Analysis dimensions:

- Creative hook
- First 3 seconds
- Visual style
- CTA
- Emotional trigger

Processing logic:

- Detect the opening promise or conflict
- Identify the first visual action that captures attention
- Map the ad to common UA creative patterns
- Evaluate whether the CTA is direct, curiosity-driven, urgency-driven, or reward-driven
- Infer the player motivation being targeted
- Connect the ad message to likely landing page expectations

Outputs:

- Ad insights

Example output structure:

- Hook summary
- First 3 seconds analysis
- Visual style notes
- CTA analysis
- Emotional trigger
- User psychology
- Conversion strategy
- Reusable creative pattern
- Risks or weaknesses

### C. UA Strategy Agent

The UA Strategy Agent turns market intelligence and ad analysis into a campaign strategy. Its role is to help users move from scattered research to a clear acquisition plan.

Responsibilities:

- Define target audiences
- Generate core selling points
- Develop marketing angles
- Create campaign strategy
- Align creative direction with user motivation
- Translate game features into acquisition messages

Inputs:

- Game product context
- Market Intelligence Agent output
- Competitive Ads Analysis Agent output
- Campaign goal
- Target platform
- Target market
- Traffic source

Processing logic:

- Segment possible users by motivation
- Match game features to player desires
- Prioritize selling points by campaign goal
- Generate multiple marketing angles
- Recommend creative tests
- Define the landing page promise and CTA logic

Outputs:

- Target audience
- Core selling point
- Marketing angle
- Campaign strategy

Example output structure:

- Primary audience
- Secondary audience
- User motivation map
- Core selling point
- Campaign message
- Creative angle options
- Channel notes
- Landing page strategic brief

### D. Landing Page Agent

The Landing Page Agent generates high-conversion landing page direction and implementation-ready page output. It is responsible for turning strategy into a page experience.

Responsibilities:

- Generate landing page structure
- Write conversion-focused copy
- Define visual direction
- Produce HTML implementation
- Align page flow with ad promise
- Ensure the CTA appears at the right moments

Inputs:

- UA Strategy Agent output
- Game name
- Game genre
- Game assets
- Target audience
- Campaign message
- Visual style references
- Conversion goal
- Language and region

Processing logic:

- Convert strategy into page sections
- Define the hero promise and primary CTA
- Sequence proof, gameplay, benefits, urgency, and download intent
- Write page copy based on user motivation
- Define UI direction and visual hierarchy
- Generate HTML that matches the campaign direction

Outputs:

- Page structure
- Copywriting
- Visual direction
- HTML implementation

Example output structure:

- Page outline
- Section-by-section copy
- CTA plan
- Visual style direction
- Asset placement notes
- HTML page
- Mobile-first layout notes

### E. Conversion Optimization Agent

The Conversion Optimization Agent reviews generated or existing UA assets and recommends improvements. Its role is to optimize the relationship between ad promise, landing page flow, and user action.

Responsibilities:

- Optimize CTR
- Optimize CVR
- Improve CTA placement
- Improve user flow
- Identify friction points
- Recommend A/B test variants

Inputs:

- Landing page draft
- Ad creative insight
- UA strategy
- Traffic source
- Target audience
- Analytics data when available
- Campaign goal

Optimization dimensions:

- CTR
- CVR
- CTA placement
- User flow

Processing logic:

- Check whether the landing page matches the ad hook
- Identify unclear value propositions
- Review CTA visibility and frequency
- Evaluate section order
- Detect cognitive friction
- Recommend copy, layout, and CTA variants
- Prioritize changes by expected conversion impact

Outputs:

- Conversion optimization recommendations
- CTA placement improvements
- Page structure improvements
- A/B test ideas
- Risk notes

Example output structure:

- Conversion diagnosis
- Top problems
- Recommended fixes
- CTA optimization plan
- User flow improvements
- Test variants
- Expected impact

## 3. Knowledge Base Design

UA Studio should maintain a structured knowledge base that supports agent reasoning. The knowledge base should store reusable domain knowledge about games, advertising, landing pages, and conversion principles.

Suggested structure:

```text
knowledge-base/
  game-genres/
    action.md
    casual.md
    puzzle.md
    rpg.md
    strategy.md
    simulation.md
  advertising-patterns/
    first-3-seconds.md
    hook-patterns.md
    cta-patterns.md
    emotional-triggers.md
    creative-formats.md
  landing-page-patterns/
    mobile-game-lp-structure.md
    hero-section-patterns.md
    gameplay-proof-patterns.md
    reward-and-urgency-patterns.md
    download-cta-patterns.md
  conversion-principles/
    ctr-principles.md
    cvr-principles.md
    message-match.md
    friction-reduction.md
    ab-testing.md
```

### Game Genres

The game genre knowledge base should help agents understand genre-specific expectations.

It should include:

- Common player motivations
- Genre-specific hooks
- Popular art and UI conventions
- Monetization context
- Typical ad angles
- Common landing page promises
- Competitive positioning examples

### Advertising Patterns

The advertising pattern knowledge base should help agents analyze and generate ad strategy.

It should include:

- Hook patterns
- First 3 seconds structures
- CTA patterns
- Emotional triggers
- Visual styles
- Creative formats
- Reward, challenge, status, scarcity, curiosity, and progression mechanics

### Landing Page Patterns

The landing page pattern knowledge base should help the Landing Page Agent generate page structures that are specific to mobile game UA.

It should include:

- Mobile-first page structures
- Game hero section patterns
- Gameplay showcase patterns
- Social proof patterns
- Character or world introduction patterns
- Reward and urgency modules
- Download CTA modules
- APK direct-download page patterns when needed

### Conversion Principles

The conversion principle knowledge base should help the Conversion Optimization Agent improve performance.

It should include:

- CTR principles
- CVR principles
- Message match between ads and landing pages
- CTA clarity
- Above-the-fold decision making
- Friction reduction
- Trust signals
- A/B testing methods
- Analytics interpretation

## 4. Future API Architecture

UA Studio can start as a document-driven and local-generation product, then gradually connect external APIs as the product matures.

### OpenAI API

The OpenAI API can power the core AI reasoning and generation layer.

Potential usage:

- Orchestrator reasoning
- Structured agent outputs
- Competitor ad analysis
- UA strategy generation
- Landing page copy generation
- HTML generation
- Conversion diagnosis
- Multilingual localization

Recommended design:

- Use structured outputs for agent responses
- Keep each agent output schema explicit
- Store intermediate outputs for traceability
- Separate strategic reasoning from final page rendering
- Maintain reusable prompts per agent module

### Ad Library API

An Ad Library API layer can provide external ad references for market and competitor analysis.

Potential usage:

- Retrieve competitor ads
- Analyze creative volume
- Detect repeated hooks and messages
- Compare active campaigns
- Track changes over time

Recommended design:

- Normalize ad records into a common internal format
- Store ad metadata separately from creative analysis
- Cache ad examples for repeated analysis
- Let Competitive Ads Analysis Agent process normalized records

### Meta Ads Library

Meta Ads Library can be used as a source for competitor advertising intelligence where available.

Potential usage:

- Search competitor advertisers
- Collect active ad examples
- Identify repeated creative themes
- Compare messages by market
- Support market intelligence and ad analysis workflows

Recommended design:

- Build a connector that maps Meta ad records to UA Studio ad insight objects
- Preserve source URL and metadata
- Use agent analysis to extract hooks, CTA, visual style, and emotional trigger
- Combine results with the knowledge base for pattern matching

### Google Ads Data

Google Ads data can support campaign performance feedback and optimization.

Potential usage:

- Import campaign metrics
- Analyze CTR and CVR
- Compare landing page performance
- Identify weak traffic-to-page matching
- Recommend optimization actions

Recommended design:

- Treat Google Ads data as performance feedback
- Connect campaign metrics to generated landing page variants
- Let Conversion Optimization Agent reason over metrics and page structure
- Keep privacy, permission, and account-level access controls explicit

### Future Data Flow

```mermaid
flowchart LR
    A[External APIs] --> B[Data Connectors]
    B --> C[Normalized Data Layer]
    C --> D[Knowledge Base]
    C --> E[AI Orchestrator]
    E --> F[Specialized Agents]
    F --> G[Generated UA Outputs]

    A1[OpenAI API] --> E
    A2[Ad Library API] --> B
    A3[Meta Ads Library] --> B
    A4[Google Ads Data] --> B
```

## 5. Development Roadmap

### Phase 0: Documentation and Architecture

Goal:

- Define product vision
- Define AI agent architecture
- Define knowledge base structure
- Define MVP scope
- Prepare development direction

Key deliverables:

- Product vision document
- Agent architecture document
- MVP PRD
- Landing page generation workflow
- Initial prompt and output schemas

### Phase 1: Landing Page Generator MVP

Goal:

- Build the first usable UA Studio product experience around landing page generation.

Key capabilities:

- User input form for game and campaign context
- UA strategy generation
- Landing page structure generation
- Copywriting generation
- Visual direction generation
- HTML output generation

Success criteria:

- A user can input a mobile game brief
- UA Studio can generate a campaign-aware landing page direction
- The output feels like it came from a UA expert, not a generic page template

### Phase 2: Ads Intelligence

Goal:

- Add competitor ad analysis and market intelligence capabilities.

Key capabilities:

- Competitor ad input
- Creative hook analysis
- First 3 seconds analysis
- CTA and emotional trigger extraction
- Competitor positioning summary
- Opportunity identification

Success criteria:

- UA Studio can explain why competitor ads may work
- UA Studio can turn ad insights into campaign strategy
- Landing page outputs become more strategically informed

### Phase 3: Full AI UA Creative Director

Goal:

- Connect research, strategy, generation, and optimization into a complete AI creative director workflow.

Key capabilities:

- Market intelligence
- Competitive ads intelligence
- UA strategy generation
- Landing page generation
- Conversion optimization
- Performance feedback loop
- Campaign variant generation

Success criteria:

- UA Studio can support the full UA creative workflow
- Users can move from game brief to competitor insight to strategy to generated landing page
- The system can recommend optimization actions based on performance goals and campaign context

## Summary

UA Studio should be designed as an AI Agent system from the beginning. The product architecture should preserve a clear separation between orchestration, specialized reasoning agents, knowledge base retrieval, page generation, and conversion optimization.

This architecture supports the product's core philosophy:

UA Studio is not a website builder.

It is an AI-powered UA expert.
