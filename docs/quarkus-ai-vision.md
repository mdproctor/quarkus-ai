# Quarkus AI: Vision & Goals

**Status:** Living Document
**Version:** 0.1 (Draft)
**Last Updated:** 2026-03-29
**Working Group:** Quarkus AI Initiative

---

## Executive Summary

**The Opportunity**

AI is fundamentally transforming how we build software. From chatbots to document processing, from intelligent agents to retrieval-augmented generation, AI capabilities are becoming essential features in modern applications. Java developers and enterprises have unique advantages in this space—proven reliability, rich ecosystems, strong typing, and battle-tested performance—but we lack a unified direction for AI development.

**The Problem**

The Quarkus ecosystem is home to brilliant AI-related work: LangChain4j integrations, Quarkus Flow with its agentic capabilities, Quarkus MCP (Model Context Protocol), Memory Service, and more. These are powerful technologies built by talented teams. But they exist as separate islands in an archipelago—each excellent in isolation, but without bridges between them. Developers face confusion: *Where do I start? Which tool for which job? How do these pieces fit together? Why should I choose Quarkus over Spring for AI?*

Meanwhile, Spring AI has created a unified, well-documented, cohesive narrative that's capturing mindshare in the Java AI space.

**The Vision**

We're creating **Quarkus AI**: a unified, opinionated, high-performance platform for building production AI applications in Java. We will:

- **Catalog and connect** existing efforts into a coherent ecosystem
- **Create a unified experience** through consolidated examples, clear documentation, and reference architectures
- **Build a compelling story** about why Quarkus's unique advantages (native compilation, cloud-native DNA, developer experience, cohesive philosophy) make it the ideal platform for AI workloads
- **Serve developers at every stage** from "why should I care?" to "I'm building production AI systems at scale"
- **Foster collaboration** through a lightweight, open working group

**The Approach**

- **Lightweight coordination** through an open working group with regular (but not weekly) community calls
- **Catalog existing efforts** and invite stakeholders to join the initiative
- **Unified example repository** at quarkus.io/ai with consistent structure and progressive learning paths
- **Comprehensive documentation** covering quick-starts, use cases, patterns, and reference architectures
- **Community-driven** with distributed tasks that welcome contributors at all skill levels

**Success Metrics**

In the first 6-12 months, we measure success through:
- **Adoption:** Extension downloads, GitHub engagement, active projects
- **Mindshare:** Social media buzz, blog posts, conference talks, search trends
- **Community:** Working group participation, contributors, ecosystem growth
- **Competitive position:** Feature parity and performance benchmarks vs. Spring AI

**Call to Action**

Join us. Whether you maintain an existing Quarkus AI project, want to contribute examples, write documentation, or simply build with these technologies—there's a place for you in this initiative. Together, we'll make Quarkus the best platform for AI in Java.

---

## 1. The Challenge: Why Quarkus AI Matters

### The AI Tsunami

We're living through a transformation as significant as the shift to cloud-native computing. AI is reshaping how we build software—not just in research labs or tech giants, but in everyday enterprise applications. Customer service chatbots that actually understand context. Document processing systems that extract meaning, not just text. Intelligent agents that orchestrate complex workflows. Retrieval-augmented generation that combines the power of LLMs with your proprietary data.

But here's the challenge: **Java developers are being left behind.**

The AI conversation is dominated by Python, with Node.js picking up momentum. Excellent frameworks and tooling exist in those ecosystems. Meanwhile, enterprise teams—the ones who need AI in production, at scale, with reliability and performance—are often forced to step outside their Java expertise or cobble together fragile bridges between worlds.

Yet Java has profound advantages for production AI: strong typing catches errors before they reach production, mature observability and monitoring, proven concurrency models, enterprise-grade security, and ecosystems that have powered mission-critical systems for decades. We're not trying to do exploratory research in Jupyter notebooks—we're building systems that need to run 24/7, handle millions of requests, and cost-effectively scale.

### The Fragmentation Problem

The Quarkus ecosystem actually has incredible AI-related work happening right now:

- **LangChain4j** bringing the popular LangChain patterns to Java
- **Quarkus Flow** with sophisticated agentic AI capabilities
- **Quarkus MCP** implementing Model Context Protocol
- **Memory Service** providing sophisticated context and memory management
- And more projects we haven't even cataloged yet

These are like separate islands in an archipelago—each beautiful and valuable in its own right, but with no bridges connecting them, no map showing how they relate, no unified story about what they enable together.

### Pain Points We Hear

**"I want to add AI to my Quarkus app—where do I even start?"**
There's no clear entry point, no quarkus.io/ai landing page that explains the landscape.

**"How do these different frameworks fit together?"**
Are they competing? Complementary? Do I need all of them, or just one? The relationships aren't clear.

**"Why should I choose Quarkus over Spring for AI workloads?"**
Spring AI has a unified story. We don't. Even when Quarkus has technical advantages, we can't articulate them clearly.

**"I found three different examples for RAG—which one should I use?"**
Examples are scattered across repos with different conventions, different structures, different assumptions. There's no curation or clear learning path.

**"I built a prototype, but how do I make it production-ready?"**
We have pieces, but we lack reference architectures showing patterns for observability, error handling, scaling, security, and cost optimization in production AI systems.

### The Spring AI Context

Let's be clear and respectful: Spring AI has done excellent work. They've created a unified framework with good documentation, clear examples, and a cohesive narrative. They're capturing mindshare in the Java AI space, and they deserve credit for making Java a more viable option for AI development.

This isn't about tearing them down—**we're all lifting the Java ecosystem together**. A rising tide lifts all boats. Competition drives innovation, and ultimately, developers win when they have excellent choices.

But Quarkus has unique advantages we're not yet leveraging. Spring AI serves one philosophy; Quarkus AI can serve another—one optimized for cloud-native performance, developer experience, and opinionated simplicity. There's room for both approaches, serving different needs in the Java ecosystem.

The urgency isn't panic—it's opportunity. We have the pieces. We have the technology. We have the community. What we need now is to **connect, unify, and tell our story**.

---

## 2. Current Landscape: What We Have Today

> **Note:** This is a living catalog. As we discover additional AI efforts in the Quarkus ecosystem, we'll update this section. If you know of projects we've missed, please contribute to the working group.

Before we can unify, we must understand what exists. Here's our current snapshot of Quarkus AI-related efforts:

### LangChain4j Integration

**Repository:** _[To be added]_
**Maintainers/Stakeholders:** _[To be added]_

**What it does:**
_[Brief description of LangChain4j integration in Quarkus—typically provides Java implementation of LangChain patterns for working with LLMs, including prompt templates, chains, memory, and integrations with various AI providers]_

**Key Capabilities:**
- _[To be cataloged with stakeholder input]_
- Integration with major LLM providers
- Prompt engineering and template support
- Chain composition patterns
- Vector store integrations
- _[Additional capabilities to be added]_

**Current State:** _[Active development / Stable / Experimental / etc.]_

---

### Quarkus Flow (with langchain4j-agenticai integration)

**Repository:** _[To be added]_
**Maintainers/Stakeholders:** _[To be added]_

**What it does:**
_[Brief description of Quarkus Flow—appears to be a workflow/orchestration framework with AI agent capabilities, integrated with LangChain4j for agentic AI patterns]_

**Key Capabilities:**
- _[To be cataloged with stakeholder input]_
- Workflow definition and orchestration
- Agentic AI patterns
- LangChain4j integration for AI capabilities
- _[Additional capabilities to be added]_

**Current State:** _[Active development / Stable / Experimental / etc.]_

---

### Quarkus MCP (Model Context Protocol)

**Repository:** _[To be added]_
**Maintainers/Stakeholders:** _[To be added]_

**What it does:**
_[Brief description of Quarkus MCP implementation—Model Context Protocol is an emerging standard for AI context management]_

**Key Capabilities:**
- _[To be cataloged with stakeholder input]_
- Model Context Protocol implementation
- Context management for AI interactions
- _[Additional capabilities to be added]_

**Current State:** _[Active development / Stable / Experimental / etc.]_

---

### Memory Service

**Repository:** https://github.com/chirino/memory-service
**Maintainers/Stakeholders:** _[To be added]_

**What it does:**
_[Brief description of Memory Service—sophisticated memory and context management for AI applications]_

**Key Capabilities:**
- _[To be cataloged with stakeholder input]_
- Context and memory persistence
- Memory retrieval and search
- _[Additional capabilities to be added]_

**Current State:** _[Active development / Stable / Experimental / etc.]_

---

### Additional Efforts

**We know more exists.** This catalog is explicitly incomplete. Areas we're investigating:

- Additional AI extensions in the Quarkus ecosystem
- Community-contributed AI integrations
- Experimental AI-related work in progress
- Related tooling and utilities

**Help us complete this picture:** If you know of Quarkus AI-related efforts not listed here, please reach out to the working group or open an issue/discussion in our repository.

---

## 3. Gap Analysis: What We Need to Build

Understanding our gaps helps us prioritize and focus our efforts. This isn't about copying Spring AI feature-for-feature—it's about ensuring we're competitive where it matters and exceptional where Quarkus has unique advantages. Some gaps are technical; many are about documentation, developer experience, and ecosystem clarity.

> **Note:** This gap analysis will evolve as we engage with stakeholders and the community. The categories below represent our initial assessment.

### Discovery & Onboarding Gaps

**No Single Entry Point:**
- There's no quarkus.io/ai landing page
- No clear "What is Quarkus AI?" narrative
- Fragmented first impressions across multiple repos

**Missing "Why Quarkus for AI" Story:**
- We haven't articulated Quarkus's unique advantages for AI workloads
- No compelling performance comparisons (startup time, memory, throughput)
- Missing use case showcases that demonstrate value

**Lack of Quick-Start Tutorials:**
- No "5 minutes to your first AI app" experience
- Missing beginner-friendly introductions to key concepts
- Unclear setup process (which extensions, what configuration, API keys, etc.)

**No Clear Learning Path:**
- Learners don't know how to progress from beginner to advanced
- No structured curriculum or recommended sequence
- Unclear which examples to start with

### Documentation & Examples Gaps

**Examples Scattered Across Repos:**
- Different repositories with different conventions
- No consistent naming, structure, or organization
- Hard to discover what examples exist

**No Consistent Structure:**
- Examples vary in quality and completeness
- Different coding styles and patterns
- Unclear which examples represent best practices

**Missing Use-Case Focused Examples:**
- We have technology examples (how to use X) but not use case examples (how to build Y)
- Developers think in terms of "I want to build a chatbot" not "I want to use LangChain4j"
- Need examples organized by what people are trying to accomplish

**Lack of Reference Architectures:**
- No production-ready examples showing how pieces fit together
- Missing patterns for observability, error handling, scaling
- No guidance on security, cost optimization, or operational concerns
- Unclear how to combine multiple Quarkus AI technologies

### Technical & Feature Gaps

> **To be determined:** This section will be populated through:
> - Detailed Spring AI feature comparison
> - Stakeholder input on missing capabilities
> - Community feedback on desired features
> - Gap analysis from working group discussions

**Preliminary areas to investigate:**
- LLM provider coverage (OpenAI, Anthropic, local models, etc.)
- Vector store integrations
- Embedding model support
- Function calling capabilities
- Streaming response handling
- _[Additional technical gaps to be identified]_

### Integration & Interoperability Gaps

**Unclear How Components Work Together:**
- How does LangChain4j integrate with Quarkus Flow?
- When would I use MCP vs. Memory Service?
- Can these technologies be combined? Should they be?

**Missing Integration "Glue":**
- No clear patterns for composing multiple AI technologies
- Potential gaps in interoperability
- Unclear boundaries and responsibilities

**No Unified Configuration:**
- Different configuration approaches across components
- Inconsistent setup patterns
- No consolidated "one config for all AI features" approach

### Community & Ecosystem Gaps

**No Central Gathering Point:**
- Scattered across different GitHub repos
- No unified Quarkus AI community space (Discord/Zulip channel, forum, etc.)
- Hard to find other developers working on similar problems

**Lack of Shared Roadmap:**
- Individual projects have their own plans
- No visibility into how efforts align or coordinate
- Unclear what's coming next across the ecosystem

**Missing Contributor Guidelines:**
- No clear path for contributing to Quarkus AI efforts
- Inconsistent contribution processes across projects
- Unclear how to get help or review for AI-related work

**Limited Visibility:**
- Great work happening but not widely known
- Insufficient blog posts, talks, and social media presence
- Missing from major AI/Java conversations

---

## 4. The Vision: Unified Quarkus AI

### The North Star

**Quarkus AI: The fastest, most developer-friendly platform for building production AI applications in Java.**

One ecosystem. Unified vision. Infinite AI possibilities.

### From Archipelago to Continent

Imagine the Quarkus AI ecosystem as an archipelago—islands of brilliant work, each with its own beauty and value. LangChain4j island has rich LLM integration. Quarkus Flow island has powerful agentic workflows. MCP island brings protocol standardization. Memory Service island provides sophisticated context management.

Developers arrive by boat, landing on one island. They build something valuable, but they can see other islands in the distance. *How do I get there? What's on that island? Could I use both together?* Some brave souls build rickety rafts and attempt the crossing. Many give up.

**We're building the continent.**

Not by destroying the islands—each remains distinct, with its own character and strengths—but by building bridges, roads, and maps. A newcomer lands at a welcoming port with clear signage: "Welcome to Quarkus AI. Here's what we have. Here's where to start. Here's how to get anywhere you want to go."

We're creating infrastructure: shared examples, unified documentation, reference architectures that span multiple technologies. We're establishing common patterns and clear integration points. We're making it obvious how pieces fit together and when to use each.

And crucially, **we're telling a unified story** about what this continent offers that you can't get anywhere else.

### What Unified Quarkus AI Looks Like

#### For the Newcomer

You're a Java developer curious about AI. Maybe you've heard the buzz about LLMs, RAG, or AI agents. Maybe your boss asked you to explore AI capabilities. You Google "Quarkus AI" and find:

**A Clear Landing Page (quarkus.io/ai):**
- Immediate understanding: "Quarkus AI is the fastest, most developer-friendly platform for AI in Java"
- Value proposition: Why Quarkus? Performance, cloud-native, developer experience
- Use case showcase: "Build chatbots, RAG apps, AI agents, document processors, and more"
- Concrete benefits: See startup time comparisons, memory footprint, real performance data

**A 5-Minute Quick-Start:**
- Follow a tutorial, have a working AI app
- Actually works—no hidden complexity, no missing steps
- Success: You just made your first LLM call in Quarkus
- Ah-ha moment: "This is actually really easy, and it's fast"

**A Clear Learning Path:**
- Understand what you can build
- Know which technology to explore next
- See the progression: basics → patterns → production

You go from curious to capable in minutes, not days.

#### For the Builder

You're ready to build something specific. You have a use case in mind: a customer service chatbot, a document Q&A system, an AI agent that automates workflows.

**Browse Examples by Use Case:**
- Navigate to "Chatbots & Conversational AI" or "Retrieval-Augmented Generation"
- Find examples organized by what you're building, not which technology to use
- See variants: same use case, different technologies (LangChain4j, Quarkus Flow, etc.)
- Understand trade-offs: when to use which approach

**Find the Right Tool for the Job:**
- Clear guidance: "Use LangChain4j when..." vs. "Use Quarkus Flow when..."
- Understanding: these technologies are complementary, not competing
- Confidence: I know I'm using the right tool

**Copy-Paste Working Code:**
- Examples follow Quarkus conventions
- Consistent structure and patterns
- Actually run without modification (or minimal configuration)
- Learn by doing, then adapt to your needs

**Understand How Pieces Fit Together:**
- See examples combining Flow + LangChain4j
- Understand when to add MCP or Memory Service
- Reference architectures showing full systems
- Production patterns, not just toy examples

You go from "I have an idea" to "I have working code" in hours, not weeks.

#### For the Expert

You're building production AI systems at scale. You need sophisticated patterns, operational excellence, and the ability to contribute back to the ecosystem.

**Study Reference Architectures:**
- Enterprise RAG with security, observability, and scalability
- Multi-agent systems with coordination and error handling
- Hybrid AI/traditional workflows with clear integration patterns
- Production-grade examples with monitoring, logging, tracing

**Best Practices Embedded:**
- Error handling and retry strategies for LLM calls
- Cost optimization patterns (caching, prompt efficiency, model selection)
- Security considerations (prompt injection prevention, data privacy)
- Observability for AI workloads (token usage, latency tracking, quality metrics)

**Advanced Patterns:**
- Streaming responses with backpressure handling
- Combining multiple AI technologies elegantly
- Performance optimization techniques
- Testing strategies for AI applications

**Contribute to a Thriving Ecosystem:**
- Clear contribution guidelines
- Active working group coordinating efforts
- Shared roadmap showing where the ecosystem is heading
- Recognition and collaboration opportunities

You go from "prototype" to "production-ready, scalable system" with confidence.

---

## 5. The Quarkus Advantage: Why Quarkus AI Will Win

So why Quarkus? Why not Spring AI, or Python frameworks, or building directly on LLM APIs?

Because **Quarkus is architected for exactly the kinds of systems AI applications need to be.**

### Performance Advantages

**Native Compilation = Production Efficiency**

Quarkus's GraalVM native compilation isn't just a parlor trick—it's transformative for AI workloads:

- **Instant Startup:** Milliseconds, not seconds. When you're scaling based on demand (LLM traffic is bursty), fast startup means responsive scaling and lower costs.
- **Minimal Memory Footprint:** AI applications often juggle embeddings, vector stores, model clients, and business logic. Quarkus's tiny memory footprint leaves more room for what matters and reduces your cloud bill.
- **Lower Latency:** Every millisecond counts when you're making multiple LLM calls or searching vector stores. Quarkus's efficient runtime means faster responses.

**The Allegory:** While others are warming up and stretching before the race, Quarkus AI is already at the finish line.

**Real-World Impact:**
- Deploy AI microservices that start in 20ms and use 15MB of RAM
- Scale to thousands of instances without breaking the bank
- Respond to requests before competing frameworks finish initialization

**AI Workloads Need Speed:**
LLM calls themselves can be slow (100ms to seconds depending on the model and task). You can't afford to add seconds of application overhead on top. Quarkus gets out of your way.

### Developer Experience Advantages

**Live Reload = Rapid AI Iteration**

Building AI applications is fundamentally iterative. You tweak a prompt, change an embedding strategy, adjust a RAG retrieval threshold, modify an agent workflow. With traditional frameworks, each change means restart, wait, test. With Quarkus:

**Change code → see results instantly.**

No rebuild. No restart. No waiting. This is *crucial* for AI development where you're constantly experimenting.

**Unified Dev Mode:**
One command (`quarkus dev`), everything works:
- Backend code with live reload
- Extension configuration
- Dev services (databases, vector stores, etc.) automatically started
- Dev UI for debugging and exploration

**Less Boilerplate:**
Quarkus philosophy: sensible defaults, minimal configuration, clear patterns. You focus on your AI logic, not framework plumbing.

**Extension Ecosystem:**
Rich integrations ready to go—databases, message queues, observability, security—the building blocks AI applications need.

### Cloud-Native DNA

**Built for Kubernetes, Not Adapted to It**

AI applications are cloud applications. They need to scale, handle variable load, integrate with cloud services, and run cost-effectively. Quarkus wasn't adapted for cloud-native—it was *designed for it from day one*.

**Container-Optimized:**
- Small image sizes (native images ~50MB including your app)
- Fast startup for responsive scaling
- Minimal resource consumption for cost efficiency

**Reactive & Imperative:**
Choose your style. Build reactive AI pipelines for high throughput or imperative code for clarity—Quarkus supports both, often in the same application.

**Observability Built-in:**
AI workloads need sophisticated observability:
- How many tokens did we use? (cost tracking)
- What's the latency distribution for LLM calls? (performance)
- Are embeddings being generated correctly? (quality)
- Which prompts are failing? (debugging)

Quarkus has metrics, tracing, and health checks built in—ready for your AI-specific observability needs.

### The Philosophical Advantage

**Opinionated but Flexible**

Spring's philosophy: provide everything, let developers choose. Result: flexible but sometimes overwhelming, with many ways to do the same thing.

Quarkus's philosophy: provide clear defaults and recommended patterns, with escape hatches when you need them. Result: faster onboarding, more consistent code, easier maintenance.

For AI applications—where the AI part is already complex—having a clear, opinionated framework for everything else is a blessing.

**Cohesive Programming Model**

Unlike the fragmented Spring ecosystem (Spring Boot, Spring Cloud, Spring Data, etc., each with their own patterns), Quarkus offers a unified approach. Learn Quarkus once, apply it everywhere.

**Community-Driven Innovation**

Quarkus moves fast and listens to developers. New features, rapid iteration, responsive to community needs. As AI evolves quickly, having an agile framework matters.

**Modern Java**

Quarkus embraces modern Java features and patterns. Records, pattern matching, virtual threads—Quarkus is a forward-looking framework for developers who want to use the latest Java has to offer.

### The Respectful Spring AI Comparison

Let's be direct and respectful. Spring AI has done excellent work:

- **Mature Framework:** Well-tested, production-proven
- **Comprehensive Documentation:** Good guides and examples
- **Broad Ecosystem:** Integrations with Spring's vast ecosystem
- **Active Community:** Engaged developers and contributors

These are real strengths. We respect and acknowledge them.

**Where Quarkus AI differs:**

- **Performance-First:** Native compilation, minimal overhead, cloud-native efficiency
- **Developer Experience:** Live reload, unified dev mode, less boilerplate
- **Opinionated Cohesion:** Clear patterns vs. fragmented choices
- **Modern Architecture:** Built for containers and cloud, not adapted

**Different philosophies, different strengths, both make Java better for AI.**

When you choose Spring AI, you get Spring's ecosystem maturity and comprehensive approach. When you choose Quarkus AI, you get performance, developer experience, and cloud-native DNA.

**Rising tide lifts all boats.** Both frameworks push Java forward as a serious platform for AI. Competition drives innovation. Developers win when they have excellent, distinct choices.

---

## 6. The User Journey: How We'll Serve Every Developer

Great platforms meet developers where they are and guide them to where they want to be. Quarkus AI is designed around the developer's journey from discovery to mastery.

### Stage 1: Discovery - "Why Should I Care?"

**The Question:** *"What is Quarkus AI and why does it matter to me?"*

**The Developer:**
- Heard about AI, curious but maybe skeptical
- Wondering if this is hype or substance
- Needs to understand value before investing time
- May be comparing options (Spring AI, Python frameworks, etc.)

**What We'll Provide:**

**Clear Landing Page (quarkus.io/ai):**
- Compelling overview in 60 seconds
- Immediate value proposition: "Build production AI apps with the speed and efficiency only Quarkus delivers"
- Visual performance comparisons (startup time, memory, throughput)
- Use case showcase: "Build chatbots, RAG apps, AI agents, document processors, and more"

**"Why Quarkus AI?" Narrative:**
- Performance advantages explained clearly
- Developer experience benefits (live reload, unified dev mode)
- Cloud-native efficiency for cost-conscious teams
- When Quarkus AI is the right choice

**Proof Points:**
- Real performance benchmarks
- Example use cases (with screenshots or demos)
- Testimonials or case studies (when available)
- Video introduction (60-90 seconds)

**Goal:** In under 5 minutes, a developer understands what Quarkus AI is, why it matters, and feels motivated to try it.

---

### Stage 2: Getting Started - "Show Me How"

**The Question:** *"How do I build my first AI app in Quarkus?"*

**The Developer:**
- Motivated to try, but needs hand-holding
- Has never used LLMs in Java (or at all)
- Wants quick success to build confidence
- Needs gentle introduction to concepts

**What We'll Provide:**

**5-Minute Quick-Start Tutorials:**
- **"Your First LLM Call in Quarkus"**
  - Set up project, add extension, make one LLM call
  - See result, understand what just happened
  - Success in minutes

- **"Build a Simple Chatbot"**
  - Add conversation memory
  - Handle multiple exchanges
  - Deploy and test

- **"Add RAG to Your App"**
  - Understand Retrieval-Augmented Generation concept
  - Add vector store, embed documents, query
  - See how RAG enhances LLM responses

**Gentle Concept Introductions:**
- What are embeddings? (with analogy)
- What is a prompt? How does prompt engineering work?
- What are AI agents and why do they matter?
- Glossary of terms with clear definitions

**Clear Setup Instructions:**
- Which extensions to add
- How to configure API keys (securely)
- Which LLM providers are supported
- Troubleshooting common setup issues

**"Hello World" Examples That Actually Work:**
- No hidden complexity
- Copy-paste and run successfully
- Clear comments explaining what's happening
- Links to next steps

**Goal:** In under 30 minutes, a developer has a working AI app in Quarkus, understands basic concepts, and knows where to go next.

---

### Stage 3: Building - "I Want to Build X"

**The Question:** *"How do I build a [chatbot / RAG app / agent workflow / document processor]?"*

**The Developer:**
- Has a specific use case in mind
- Needs working code they can adapt
- Wants to understand patterns and best practices
- May need to choose between technologies

**What We'll Provide:**

**Use-Case Focused Examples:**

Examples organized by *what you're building*, not which technology you're using:

1. **Chatbots & Conversational AI**
   - Simple stateless chatbot
   - Stateful conversation with memory
   - Multi-turn conversations with context
   - Persona-based chatbots
   - Function-calling chatbots (tool use)

2. **Retrieval-Augmented Generation (RAG)**
   - Basic RAG with document ingestion
   - Advanced RAG with reranking
   - Multi-modal RAG (text + images)
   - Streaming RAG responses
   - Production RAG with caching and optimization

3. **AI Agents & Workflows**
   - Single-purpose agents
   - Multi-agent systems with coordination
   - Agent workflows with Quarkus Flow
   - Autonomous agents with function calling
   - Human-in-the-loop agent patterns

4. **Document Processing & Embeddings**
   - PDF/document parsing and extraction
   - Chunking strategies for embeddings
   - Embedding generation and storage
   - Semantic search over documents
   - Document classification with AI

5. **Function Calling & Tool Use**
   - Basic function calling with LLMs
   - Dynamic tool selection
   - Custom tool implementation
   - Error handling in tool use
   - Tool use with multiple agents

6. **Prompt Engineering Patterns**
   - Effective prompt templates
   - Few-shot learning examples
   - Chain-of-thought prompting
   - Prompt optimization techniques
   - Testing and evaluating prompts

**Technology Variants:**
For each use case, show implementations using different Quarkus AI technologies:
- LangChain4j implementation
- Quarkus Flow implementation
- Combined approaches
- When to use which

**Pattern Library:**
Common patterns with clear explanations:
- Streaming responses
- Error handling and retries
- Caching for performance
- Cost optimization
- Rate limiting and backpressure

**How-To Guides:**
Step-by-step for specific tasks:
- "How to add vector search to your app"
- "How to implement conversation memory"
- "How to integrate with OpenAI vs. local models"
- "How to test AI applications"
- "How to deploy AI apps to Kubernetes"

**Goal:** A developer can find relevant example code for their use case, understand the patterns, and adapt it to their needs in a few hours.

---

### Stage 4: Mastering - "Production-Ready Systems"

**The Question:** *"How do I build production AI systems at scale?"*

**The Developer:**
- Building real systems for real users
- Needs operational excellence, not just working code
- Concerned about cost, performance, reliability, security
- Wants to learn from proven patterns

**What We'll Provide:**

**Reference Architectures:**

Complete, production-grade examples:

1. **Enterprise RAG with Security & Observability**
   - Multi-tenant architecture
   - Access control and data isolation
   - Comprehensive observability (metrics, traces, logs)
   - Cost tracking and optimization
   - Deployment architecture (Kubernetes, scaling, etc.)

2. **Multi-Agent Systems**
   - Agent coordination patterns
   - Error handling and recovery
   - State management for complex workflows
   - Performance optimization
   - Monitoring and debugging multi-agent systems

3. **AI-Powered Microservices**
   - Integrating AI capabilities into microservice architecture
   - Service mesh considerations
   - Event-driven AI workflows
   - Async processing patterns
   - Resilience patterns (circuit breakers, retries, etc.)

4. **Hybrid AI/Traditional Workflows**
   - Combining AI and rule-based logic
   - When to use AI vs. traditional approaches
   - Graceful degradation when AI fails
   - A/B testing AI vs. traditional systems
   - Migration strategies

**Best Practices:**

**Error Handling & Retry Strategies:**
- LLM API failures (rate limits, timeouts, errors)
- Retry logic with exponential backoff
- Circuit breakers for AI services
- Graceful degradation strategies

**Observability & Monitoring:**
- Token usage tracking (cost visibility)
- Latency and performance metrics
- Quality metrics (success rates, user feedback)
- Distributed tracing for AI workflows
- Alerting on anomalies

**Cost Optimization:**
- Prompt optimization for token efficiency
- Caching strategies (prompt caching, response caching)
- Model selection trade-offs (cost vs. quality)
- Batching for efficiency
- Monitoring and budgeting

**Security:**
- Prompt injection prevention
- Data privacy and PII handling
- Access control for AI features
- Audit logging for AI interactions
- Compliance considerations (GDPR, etc.)

**Advanced Patterns:**

**Combining Multiple Technologies:**
- When to use LangChain4j + Quarkus Flow together
- Integrating MCP for standardized context
- Memory Service for sophisticated state management
- Composing technologies elegantly

**Streaming Responses:**
- Server-Sent Events (SSE) for LLM streaming
- Backpressure handling
- Error handling in streams
- Client-side streaming consumption

**Performance Optimization:**
- Prompt caching strategies
- Embedding caching and reuse
- Parallel LLM calls where appropriate
- Efficient vector search
- Resource pooling and connection management

**Testing Strategies:**
- Unit testing AI components
- Integration testing with LLM mocks
- Evaluation frameworks for AI quality
- Load testing AI endpoints
- Regression testing for prompt changes

**Goal:** A developer can build and deploy production-ready, scalable AI systems with confidence, using proven patterns and best practices.

---

## 7. Success Metrics: How We'll Measure Impact

Success has many dimensions. We track quantitative metrics while staying grounded in qualitative impact. These metrics guide our priorities and help us stay accountable.

> **Note:** We'll revisit and refine these metrics quarterly as we learn what matters most.

### Primary Success Metrics (6-12 Months)

#### 1. Adoption Metrics

**Extension Downloads & Usage:**
- Downloads of Quarkus AI-related extensions
- Active usage trends (growing, stable, declining)
- Unique projects using Quarkus AI (where detectable)

**GitHub Engagement:**
- Stars and forks on example repository
- Issue reports (signals real usage)
- Pull request contributions
- Repository watchers

**Active Projects:**
- Self-reported projects using Quarkus AI
- Public projects we can identify
- Conference talks and workshops featuring Quarkus AI projects
- Case studies and testimonials

**Tutorial Completions:**
- If trackable, how many developers complete quick-starts
- Progression through learning paths

#### 2. Mindshare & Buzz Metrics

**Social Media Presence:**
- Twitter/X mentions of "Quarkus AI"
- LinkedIn posts and discussions
- Reddit threads (r/java, r/quarkus, r/MachineLearning)
- Hacker News mentions
- Sentiment analysis (positive, neutral, negative)

**Content Creation:**
- Blog posts about Quarkus AI (community + external)
- Video tutorials on YouTube
- Podcast mentions
- Webinars and workshops

**Conference Activity:**
- Speaking submissions mentioning Quarkus AI
- Accepted talks at Java and AI conferences
- Workshop sessions delivered
- Conference booth engagement (if applicable)

**Search & Discovery:**
- "Quarkus AI" search volume trends (Google Trends)
- Stack Overflow questions tagged Quarkus + AI
- SEO rankings for key terms

**Developer Conversations:**
- "Quarkus AI vs Spring AI" discussions (where do we appear?)
- Comparisons in choosing-a-framework discussions
- Recommendations in AI/Java communities

#### 3. Community Growth

**Working Group Participation:**
- Meeting attendance over time
- Number of active stakeholders engaged
- Number of contributing organizations
- Regular vs. one-time participants

**Contributors:**
- Number of contributors to example repository
- Contributors to documentation
- First-time contributors (welcoming signal)
- Repeat contributors (engagement signal)

**Community Spaces:**
- Members in Quarkus AI Discord/Zulip channels
- Activity level in community discussions
- Questions asked and answered
- Helpful community members emerging

**Issue & Feature Activity:**
- Issue reports (signals real usage)
- Feature requests (signals investment)
- Quality of feedback (detailed, thoughtful)

#### 4. Content & Documentation

**Quick-Start Tutorials:**
- Number published
- Coverage of use cases
- Completeness and quality

**Use-Case Examples:**
- Number of use cases covered
- Technology variants available
- Example quality and maintenance

**Reference Architectures:**
- Number of complete architectures
- Production-readiness level
- Adoption in real projects

**Documentation:**
- Page views on Quarkus AI documentation
- Time on page (engagement)
- Search queries leading to docs
- Feedback and ratings (if available)

#### 5. Competitive Position

**Feature Parity:**
- Percentage of Spring AI features available in Quarkus AI
- Unique features Quarkus AI offers
- Gap closure rate over time

**Performance Benchmarks:**
- Startup time comparison (Quarkus AI vs. Spring AI)
- Memory footprint comparison
- Request throughput comparison
- Published benchmark results

**Sentiment in Comparisons:**
- "Quarkus AI vs Spring AI" discussion sentiment
- Recommendations in comparative contexts
- Win/loss analysis (when we can identify)

### Secondary Success Indicators

**Positive Feedback:**
- Testimonials from early adopters
- Positive mentions in tech media
- Developer satisfaction surveys

**Enterprise Adoption:**
- Enterprise case studies
- Production deployments (when public)
- Enterprise support inquiries

**Ecosystem Contributions:**
- Community-built extensions or tools
- Third-party integrations
- Complementary projects emerging

**Platform Integrations:**
- Support for major LLM providers (OpenAI, Anthropic, local models, etc.)
- Vector store integrations available
- AI platform partnerships or collaborations

**Influence on Broader Ecosystem:**
- Quarkus AI patterns adopted elsewhere
- Citations in research or articles
- Influence on Java AI ecosystem direction

---

## 8. The Working Group: How We Collaborate

The Quarkus AI Working Group is our coordination hub—lightweight by design, open to all, focused on communication and collaboration rather than bureaucracy.

### Purpose

**Why We Exist:**
- Coordinate across different Quarkus AI efforts
- Share knowledge and avoid duplicate work
- Align on vision, messaging, and documentation
- Identify gaps and prioritize efforts collaboratively
- Foster collaboration between stakeholders and community

**What We're Not:**
- Not a governing body with approval authority
- Not a bottleneck for individual projects
- Not a committee that slows things down

### Governance Model

**Lightweight Coordination**

Stakeholders remain **autonomous** on their projects. You own your code, your roadmap, your decisions. The working group doesn't control what you build or when you release.

**What we coordinate:**
- Shared vision and messaging
- Documentation and examples that span projects
- Integration patterns between technologies
- Community communication and content

**How we decide:**
- Consensus when alignment is needed
- Discussion and collaboration, not voting
- Respect for project autonomy
- Default to action: if you want to contribute something, do it

### How We Operate

#### Regular Meetings

**Cadence:**
- Regular but not weekly (likely bi-weekly or monthly to start)
- Scheduled consistently so people can plan
- Adjusted based on community feedback

**Format:**
- Open to entire community—anyone can join
- Agenda published in advance (community can propose topics)
- Meeting notes shared publicly after
- Recorded when possible for async participation

**Topics:**
- Progress updates from different efforts
- Gap identification and prioritization
- Documentation and example planning
- Community feedback and questions
- Upcoming events and opportunities

#### Asynchronous Participation

We recognize not everyone can attend synchronous meetings:

**GitHub Discussions:**
- Longer-form discussions and proposals
- Decisions documented with rationale
- Community can comment and contribute

**Chat Platform:**
- [Discord/Zulip/etc.] for real-time discussion
- Async-friendly (don't expect immediate responses)
- Channels for different topics

**Mailing List (if applicable):**
- Important announcements
- Meeting summaries
- Major milestones

**Meeting Notes:**
- Detailed summaries of discussions
- Action items clearly identified
- Open for async feedback

#### Communication Channels

**GitHub Repository:**
- Unified example repository
- Issues for tracking tasks
- Pull requests for contributions
- Documentation source

**Chat:**
- [Platform TBD - Discord, Zulip, etc.]
- #quarkus-ai-general for broad discussion
- #quarkus-ai-dev for technical deep dives
- #quarkus-ai-docs for documentation efforts

**Social Media:**
- Twitter/X hashtag: #QuarkusAI
- LinkedIn group or tag
- Shared calendar for events

**Meeting Calendar:**
- Public calendar with meeting times
- Zoom/Google Meet links published
- Timezone-friendly rotation (if global participation)

### Who Should Join

#### Core Stakeholders

**Project Maintainers:**
- Maintainers of LangChain4j integration
- Quarkus Flow team
- Quarkus MCP developers
- Memory Service maintainers
- Any other AI-related Quarkus efforts

**Quarkus Core Team:**
- Team members interested in AI direction
- Extension maintainers with AI integration
- Documentation team

**Content Creators:**
- Technical writers
- Video tutorial creators
- Workshop/training developers

#### Welcome Contributors

**Java Developers Building AI Apps:**
- Your real-world feedback shapes priorities
- Share use cases and pain points
- Contribute examples from your work

**AI/ML Engineers Interested in Quarkus:**
- Bring AI expertise to the Java ecosystem
- Help us understand best practices
- Bridge AI and Java communities

**Technical Writers & Documentation:**
- Help make Quarkus AI accessible
- Improve learning paths and examples
- Ensure clarity and completeness

**Anyone Passionate About Quarkus AI:**
- Enthusiasts who want to help
- Students learning AI and Java
- Advocates who want to spread the word

### Ways to Participate

**Join Meetings:**
- Attend working group calls
- Contribute to discussions
- Represent your perspective

**Contribute Code:**
- Add examples to repository
- Improve existing examples
- Fix bugs and issues

**Write Documentation:**
- Quick-start tutorials
- How-to guides
- Reference architecture docs

**Share Knowledge:**
- Blog posts about your Quarkus AI work
- Video tutorials
- Conference talks
- Answer questions in community spaces

**Provide Feedback:**
- Use Quarkus AI and report issues
- Suggest improvements
- Participate in discussions

**Spread the Word:**
- Share Quarkus AI content on social media
- Recommend to colleagues
- Write reviews or comparisons

---

## 9. Get Involved: Stakeholder Engagement & Distributed Tasks

We need your help to make Quarkus AI a reality. Whether you have 1 hour or 10 hours per week, there's meaningful work to do. Contributions at all levels are welcome and valued.

### For Existing Project Stakeholders

**If you maintain a Quarkus AI-related project:**

**📋 Help Us Catalog Your Project:**
- Provide accurate description of capabilities
- Identify key features and current state
- List stakeholders and maintainers
- Share roadmap and future plans (if public)

**🤝 Join the Working Group:**
- Attend meetings (or review notes async)
- Share your perspective and needs
- Help shape unified vision while maintaining autonomy
- Collaborate on integration patterns

**📝 Contribute Examples:**
- Share examples demonstrating your technology
- Show integration patterns with other Quarkus AI components
- Contribute to use-case focused examples
- Review and improve existing examples

**📚 Collaborate on Documentation:**
- Review documentation for accuracy
- Contribute "when to use" guidance
- Help explain integration points
- Provide feedback on learning paths

### For Contributors: Distributed Tasks

Below are concrete tasks that helpers can pick up. We've organized them by phase and marked complexity levels:

- 🟢 **Beginner:** No deep Quarkus knowledge required
- 🟡 **Intermediate:** Requires Java/Quarkus familiarity
- 🔴 **Advanced:** Requires deep Quarkus/AI expertise

---

#### Phase 1: Cataloging & Discovery (Immediate)

**Research Additional AI Efforts** 🟢🟡
- Search Quarkus ecosystem for AI-related extensions
- Identify community AI projects using Quarkus
- Document experimental or in-progress AI work
- Create inventory of what exists

**Document Existing Projects** 🟡
- Research and document project capabilities
- Identify key features and APIs
- Document current state (active/stable/experimental)
- Identify project stakeholders and how to engage

**Spring AI Feature Comparison** 🟡🔴
- Catalog Spring AI features systematically
- Identify equivalent Quarkus AI capabilities
- Document gaps where features don't exist
- Assess effort required to close gaps

**Community Pain Point Survey** 🟢🟡
- Create survey for Quarkus AI users and interested developers
- Gather feedback on desired features
- Understand current pain points
- Identify most valuable use cases to prioritize

**LLM Provider Landscape** 🟡
- Document supported LLM providers (OpenAI, Anthropic, local, etc.)
- Identify gaps in provider support
- Research integration requirements for missing providers

---

#### Phase 2: Example Repository Setup (Near-term)

**Repository Structure Design** 🔴
- Design directory structure for examples
- Create templates for consistent examples
- Establish naming conventions
- Document contribution guidelines

**Example Migration** 🟡🔴
- Identify existing examples across repos
- Adapt examples to unified structure
- Ensure examples run successfully
- Add consistent documentation

**Quick-Start Tutorial Creation** 🟡🔴
- Write "Your First LLM Call in Quarkus" (5 min)
- Write "Build a Simple Chatbot" (10 min)
- Write "Add RAG to Your App" (15 min)
- Test with fresh developers, iterate based on feedback

**Use Case Example Development** 🔴
- **Chatbots:** Create chatbot examples (stateless, stateful, function-calling)
- **RAG:** Create RAG examples (basic, advanced, streaming)
- **Agents:** Create agent examples (single, multi-agent, workflows)
- **Document Processing:** Create document/embedding examples

**Technology Variant Examples** 🔴
- Show same use case with LangChain4j
- Show same use case with Quarkus Flow
- Show hybrid approaches
- Document when to use which

**Example Testing & Validation** 🟡
- Test all examples run successfully
- Document prerequisites clearly
- Fix broken examples
- Create automated tests for examples

---

#### Phase 3: Documentation (Ongoing)

**Landing Page Content** 🟢🟡
- Write compelling overview content
- Gather performance benchmarks for display
- Create use case showcases
- Design "why Quarkus AI" narrative

**Getting Started Guide** 🟡
- Write beginner-friendly introduction
- Explain AI concepts with analogies
- Create setup instructions (extensions, config, API keys)
- Design clear learning path

**Pattern Documentation** 🟡🔴
- Document common AI patterns in Quarkus
- Explain streaming response patterns
- Document error handling strategies
- Create caching and optimization guides

**Reference Architecture Documentation** 🔴
- Design enterprise RAG architecture
- Document multi-agent system patterns
- Create AI microservices architecture guide
- Write hybrid AI/traditional workflow docs

**How-To Guides** 🟡🔴
- "How to add vector search to your app"
- "How to implement conversation memory"
- "How to test AI applications"
- "How to deploy AI apps to Kubernetes"
- "How to integrate OpenAI vs. local models"

**Best Practices Guide** 🟡🔴
- Error handling and retry strategies
- Cost optimization techniques
- Security considerations (prompt injection, etc.)
- Observability for AI workloads

---

#### Phase 4: Community & Buzz (Continuous)

**Blog Post Writing** 🟢🟡
- "Building My First Quarkus AI App" (beginner perspective)
- "Why I Chose Quarkus for AI" (developer story)
- "RAG in Production with Quarkus" (technical deep dive)
- "Quarkus AI Performance Benchmarks" (data-driven)

**Social Media Content** 🟢
- Share examples and tutorials
- Highlight cool use cases
- Announce new capabilities
- Engage in AI/Java discussions

**Conference Talk Submissions** 🟡🔴
- Submit talks to Java conferences (Devoxx, JavaOne, etc.)
- Submit to AI/ML conferences
- Propose workshops on Quarkus AI
- Create talk materials (slides, demos)

**Video Tutorial Creation** 🟡
- "Quarkus AI in 5 Minutes" (quick intro)
- "Building a RAG App with Quarkus" (detailed tutorial)
- "Multi-Agent Systems in Quarkus Flow" (advanced)
- Live coding sessions

**Stack Overflow Engagement** 🟡
- Answer Quarkus + AI questions
- Create canonical Q&A for common issues
- Improve question visibility

**Community Support** 🟢🟡
- Answer questions in Discord/Zulip
- Help newcomers get started
- Review and test community contributions
- Welcome new contributors

---

### How to Claim a Task

**1. Find the Task List:**
- GitHub Issues in the Quarkus AI repository (to be created)
- Working group discussion threads
- Task tracking document (if applicable)

**2. Claim the Task:**
- Comment on the issue: "I'd like to work on this"
- Mention in working group chat
- Coordinate with others if it's collaborative

**3. Work on It:**
- Ask questions in community chat if stuck
- Share work-in-progress for early feedback
- Follow contribution guidelines

**4. Submit Your Work:**
- Create pull request for code/docs
- Share blog posts or videos in community
- Present at working group meeting (optional)

**5. Get Recognition:**
- Contributor acknowledgment
- Potential speaking opportunities
- Building portfolio and expertise

---

## 10. Appendix: Competitive Landscape

*This appendix provides context on the competitive landscape, particularly Spring AI. Understanding where we are relative to alternatives helps us position Quarkus AI effectively and identify opportunities.*

### Introduction

Quarkus AI exists in a competitive landscape. Understanding that landscape—particularly Spring AI, our most direct Java competitor—helps us make strategic decisions and position ourselves effectively.

**This analysis is respectful and grounded in reality.** Spring AI has done excellent work for the Java AI ecosystem. We learn from their success, acknowledge their strengths, and compete through differentiation rather than disparagement.

**Our philosophy: Rising tide lifts all boats.** Both Quarkus AI and Spring AI make Java a better platform for AI development. Competition drives innovation. Developers win when they have excellent, distinct choices.

### Spring AI: Respectful Acknowledgment

Spring AI brings significant strengths to the Java AI ecosystem:

**Maturity & Documentation:**
- Well-documented framework with comprehensive guides
- Clear examples and getting-started paths
- Established best practices and patterns

**Spring Ecosystem Integration:**
- Deep integration with Spring Boot, Spring Cloud, Spring Data
- Familiar patterns for Spring developers
- Leverage existing Spring knowledge

**Active Community:**
- Engaged developer community
- Regular updates and improvements
- Community contributions and support

**Broad Provider Support:**
- Integration with major LLM providers
- Vector store support
- Comprehensive AI tooling

**These are real strengths that serve many developers well.**

### Quarkus AI: Differentiation, Not Superiority

Where Quarkus AI offers distinct value:

#### Performance & Efficiency

**Native Compilation:**
- GraalVM native images: instant startup, minimal memory
- Spring AI runs on JVM (longer startup, larger footprint)
- Concrete difference: Quarkus AI apps start in 20ms vs. seconds, use 15MB vs. 100MB+

**Cloud-Native Efficiency:**
- Built for containers from day one
- Lower cloud costs at scale
- Faster scaling (instant startup matters)

**Production Optimization:**
- Optimized for high-throughput, low-latency AI workloads
- Efficient resource usage leaves more room for AI processing

#### Developer Experience

**Live Reload:**
- Change code, see results instantly—no restart
- Critical for AI iteration (tweaking prompts, adjusting logic)
- Spring DevTools offers restart, but not live reload

**Unified Dev Mode:**
- One command, everything works (including dev services)
- Less configuration, faster onboarding
- Clearer, more opinionated defaults

**Modern Java:**
- Embraces latest Java features (records, pattern matching, virtual threads)
- Forward-looking framework for developers who want modern Java

#### Philosophical Approach

**Opinionated Cohesion:**
- Unified programming model across Quarkus
- Spring ecosystem is more fragmented (Boot, Cloud, Data, etc., each with patterns)
- Clearer patterns, less decision fatigue

**Performance-First Philosophy:**
- Quarkus designed for efficiency from day one
- Spring optimizes for flexibility and ecosystem breadth
- Different priorities, different outcomes

**Cloud-Native DNA:**
- Built for Kubernetes, not adapted to it
- Reactive and imperative in one framework
- Modern architecture patterns baked in

### Feature Comparison Matrix

> **To be completed:** Detailed feature-by-feature comparison will be developed with stakeholder input.

**Preliminary Categories:**

| Feature Category | Spring AI | Quarkus AI | Notes |
|-----------------|-----------|------------|-------|
| **LLM Providers** | ✅ Comprehensive | 🔄 Growing | _To be detailed_ |
| **Vector Stores** | ✅ Comprehensive | 🔄 Growing | _To be detailed_ |
| **Embeddings** | ✅ Supported | ✅ Supported | _To be detailed_ |
| **Function Calling** | ✅ Supported | ✅ Supported | _To be detailed_ |
| **Streaming** | ✅ Supported | ✅ Supported | _To be detailed_ |
| **Native Compilation** | ❌ Not available | ✅ Core feature | Unique advantage |
| **Startup Time** | Slower (JVM) | ⚡ Instant (native) | Measurable difference |
| **Memory Footprint** | Larger (JVM) | 🪶 Minimal (native) | Significant at scale |
| **Live Reload** | Restart-based | ✅ True live reload | DX advantage |
| **Documentation** | ✅ Mature | 🔄 Growing | Gap to close |

### When to Choose Quarkus AI

Quarkus AI is ideal when:

**Performance Matters:**
- Cost-sensitive deployments (lower memory = lower cloud bills)
- High-scale applications (startup time matters for scaling)
- Latency-critical AI workloads

**Cloud-Native First:**
- Kubernetes-based deployments
- Container-optimized applications
- Modern cloud architectures

**Developer Experience Priority:**
- Teams value rapid iteration (live reload)
- Prefer opinionated, cohesive frameworks
- Want less configuration, clearer patterns

**Already Using Quarkus:**
- Existing Quarkus applications adding AI
- Teams with Quarkus expertise
- Consistent tech stack across services

**Modern Java Adoption:**
- Teams using latest Java features
- Forward-looking technology choices

### When Spring AI Might Be Better

Spring AI may be preferable when:

**Deep Spring Investment:**
- Teams heavily invested in Spring ecosystem
- Existing Spring Boot applications
- Spring expertise across organization

**Spring-Specific Integrations:**
- Need deep Spring Cloud integration
- Rely on Spring-specific patterns
- Existing Spring Data/Security/etc. usage

**Maturity Priority:**
- Need most mature documentation
- Want largest community (currently)
- Prefer established, proven path

**Different priorities, both valid choices.**

### The Rising Tide Philosophy

**We're not trying to "beat" Spring AI.** We're offering a differentiated alternative that serves different needs and philosophies.

**What we share:**
- Goal: Make Java a first-class platform for AI
- Commitment to developer experience
- Focus on production-ready solutions
- Respect for the broader Java ecosystem

**How we differ:**
- Quarkus prioritizes performance, cloud-native efficiency, opinionated simplicity
- Spring prioritizes ecosystem breadth, flexibility, Spring-specific integration
- Both are excellent; choice depends on priorities

**The Java ecosystem wins when both exist and compete:**
- Competition drives innovation
- Developers get meaningful choices
- Different approaches serve different needs
- Together, we make Java relevant in the AI era

**Academic excellence and collaboration, not zero-sum competition.**

---

## Conclusion: Join the Journey

The Quarkus AI initiative is about **connection, unification, and opportunity.**

We have brilliant work happening across the Quarkus ecosystem—LangChain4j, Quarkus Flow, MCP, Memory Service, and more. Now we're building the bridges, creating the maps, and telling the unified story that lets developers navigate this landscape with confidence.

**This is a journey from archipelago to continent.** From fragmented efforts to cohesive ecosystem. From hidden capabilities to visible, compelling platform. From "I'm not sure where to start" to "I know exactly what to do."

**We need you to make this happen:**
- Project maintainers bringing your expertise
- Contributors adding examples and documentation
- Advocates spreading the word
- Users providing feedback and sharing your experiences

**The working group is open. The repository will be open. The community is welcoming.**

Whether you have an hour or a hundred, there's meaningful work to do and a place for you in this initiative.

**Together, we'll make Quarkus AI the fastest, most developer-friendly platform for building production AI applications in Java.**

Join us. Build with us. Let's shape the future of AI in Java.

---

## Document Information

**Version:** 0.1 (Draft)
**Status:** Living Document - will evolve as we learn and grow
**Last Updated:** 2026-03-29
**Feedback:** [To be added: link to GitHub discussions or feedback channel]
**Working Group:** [To be added: link to meeting calendar and participation info]

---

*This document is maintained by the Quarkus AI Working Group and is open for community feedback and contributions.*
