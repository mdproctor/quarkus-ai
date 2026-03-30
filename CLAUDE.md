# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Type

**Type:** custom
**Primary Document:** docs/quarkus-ai-vision.md

**Sync Strategy:** bidirectional-consistency

**Sync Rules:**
| Changed Files | Document Section | Update Type |
|---------------|------------------|-------------|
| docs/catalog/*.md | Section 2: Current Landscape | Add/update project catalog entry |
| docs/working-group/meeting-notes/*.md | Section 5: Governance → Working Group | Add meeting summary |
| examples/*/ | Section 4: The Vision → Examples | Mark example as completed |

**Consistency Checks:**
- All catalog entries referenced in vision document exist
- Metadata headers present on major docs (Status, Version, Last Updated)
- Phase alignment with Current Milestone

**Current Milestone:** Phase 1 - Cataloging & Discovery

## Repository Overview

This is a **documentation and community coordination repository** for the Quarkus AI Initiative—a project to unify and connect AI-related efforts in the Quarkus ecosystem (LangChain4j, Quarkus Flow, Quarkus MCP, Memory Service, etc.).

**Current Phase:** Phase 1 - Cataloging & Discovery (targeting completion by early April 2026)

**Key Goals:**
- Catalog existing Quarkus AI projects and efforts
- Create unified documentation and examples
- Foster collaboration through a lightweight working group
- Build a compelling story about why Quarkus is ideal for AI workloads

## Repository Structure

```
/
├── docs/
│   ├── quarkus-ai-vision.md          # Comprehensive vision document (read this first)
│   ├── catalog/
│   │   ├── projects.md               # Living catalog of AI projects
│   │   ├── template.md               # Template for new catalog entries
│   │   └── README.md                 # Catalog documentation
│   ├── working-group/
│   │   ├── README.md                 # Working group information
│   │   ├── stakeholder-outreach-template.md
│   │   └── meeting-notes/            # Meeting notes directory
│   └── superpowers/
│       └── plans/                    # Implementation plans
├── examples/                         # Future unified examples (Phase 2)
├── CONTRIBUTING.md                   # Contribution guidelines
├── CODE_OF_CONDUCT.md               # Code of conduct
└── README.md                        # Main entry point
```

## Core Documentation Philosophy

**Vision Document (`docs/quarkus-ai-vision.md`)** is the authoritative source for:
- The problem we're solving
- Current landscape and gaps
- Unified vision for Quarkus AI
- Success metrics and working group structure

**Everything stems from this vision.** When making changes, ensure alignment with the vision document.

## Working with This Repository

### Documentation Conventions

**Markdown Style:**
- Use GitHub-flavored markdown
- Include tables of contents for long documents
- Add metadata headers (Status, Version, Last Updated) to major documents
- Use relative links for internal references

**Document Status:**
- Living documents are marked with "Status: Living Document"
- Version numbers use semantic versioning (e.g., "Version: 0.1 (Draft)")
- Always update "Last Updated" date when making changes

**Voice and Tone:**
- Clear, direct, and welcoming
- Avoid jargon where possible; explain when necessary
- Be respectful when discussing competing frameworks
- Use inclusive language

### Catalog Management

When adding projects to the catalog:

1. **Use the template:** Copy `docs/catalog/template.md`
2. **Research thoroughly:** Gather accurate information about:
   - Repository links and maintainers
   - Key capabilities and features
   - Current state (active/stable/experimental)
   - Stakeholder information
3. **Add to projects.md:** Update the main catalog file
4. **Mark as incomplete:** If information is missing, mark with `_[To be added]_` or `_[To be cataloged with stakeholder input]_`

**The catalog is explicitly incomplete and will evolve.** It's better to document what we know with placeholders than to wait for complete information.

### Commit Message Format

Use conventional commits:

```
type: brief description

Longer explanation if needed.
```

**Types:**
- `feat:` New feature or content
- `fix:` Bug fix or correction
- `docs:` Documentation changes
- `chore:` Maintenance tasks
- `refactor:` Restructuring without functional changes

**Examples:**
```
docs: add LangChain4j integration details to catalog

Added repository link, maintainer info, and key capabilities
based on stakeholder input.
```

```
feat: create stakeholder outreach template

Template for engaging with existing project maintainers to
join the working group and contribute to the catalog.
```

### Creating or Updating Documents

**For new major documents:**
- Add metadata header (Status, Version, Last Updated)
- Update README.md to link to the new document
- Consider updating the vision document if this changes strategic direction
- Create entry in table of contents for long documents

**For updates to existing documents:**
- Update "Last Updated" date
- Increment version number if it's a significant change
- For vision document changes, ensure working group alignment

### Phase-Based Work

**Phase 1 (Current): Cataloging & Discovery**
- Focus on documenting what exists
- Engage stakeholders and catalog their projects
- Build working group participation
- Plan (but don't build) example repository

**Phase 2 (Next): Example Repository**
- Create unified example structure
- Migrate and create examples
- Build quick-start tutorials
- Use-case focused example development

**Phase 3 (Future): Documentation & Production**
- Comprehensive documentation
- Reference architectures
- Best practices guides
- Production-ready patterns

**Respect the phases.** Don't jump ahead to Phase 2 work before Phase 1 goals are met.

## Key Architectural Concepts

### The Archipelago to Continent Metaphor

The core vision uses an architectural metaphor:
- **Current state:** Islands (separate projects like LangChain4j, Quarkus Flow, MCP, Memory Service)
- **Goal:** Continent (connected ecosystem with bridges, roads, and maps)
- **Not destroying islands:** Each project maintains autonomy and identity
- **Building infrastructure:** Shared examples, unified docs, clear integration patterns

This metaphor should guide decisions about how we structure examples, documentation, and working group coordination.

### Lightweight Coordination Philosophy

**Stakeholders remain autonomous** on their projects. The working group doesn't control individual projects—it coordinates shared vision, documentation, and integration patterns.

**Default to action:** If you want to contribute something, do it. Don't wait for approval.

### The Respectful Competition Approach

When discussing Spring AI or other frameworks:
- Acknowledge strengths genuinely
- Differentiate without disparaging
- Focus on "different priorities" not "better/worse"
- Embrace "rising tide lifts all boats" philosophy

This isn't marketing spin—it's genuinely how we approach the ecosystem.

## Common Tasks

### Adding a New Project to the Catalog

```bash
# 1. Copy the template
cp docs/catalog/template.md docs/catalog/your-project-name.md

# 2. Fill in the details
# Edit the file with project information

# 3. Add entry to projects.md
# Edit docs/catalog/projects.md to add a section linking to your new file

# 4. Commit with conventional commit message
git add docs/catalog/your-project-name.md docs/catalog/projects.md
git commit -m "docs: add [Project Name] to catalog"
```

### Updating Documentation

```bash
# 1. Make your changes
# Edit the relevant .md file(s)
# Update "Last Updated" date
# Increment version if significant change

# 2. Commit
git add [files]
git commit -m "docs: [description of changes]"
```

### Contributing Examples (Phase 2)

*Not yet active—will be updated when Phase 2 begins*

## Links to Key Documents

- **[Vision Document](docs/quarkus-ai-vision.md)** - Start here for comprehensive context
- **[Project Catalog](docs/catalog/projects.md)** - Current state of Quarkus AI ecosystem
- **[Working Group](docs/working-group/README.md)** - How to participate
- **[Contributing Guidelines](CONTRIBUTING.md)** - How to contribute
- **[Code of Conduct](CODE_OF_CONDUCT.md)** - Community standards

## Quality Assurance Framework

**This project uses a lightweight QA approach focused on documentation quality and consistency.**

### Manual Deep Analysis

When reviewing major changes to the vision document, catalog, or working group materials, perform these systematic checks:

#### Reference Accuracy
- ✅ All project catalog entries link to valid repositories
- ✅ All stakeholder names and contact info are current
- ✅ Cross-references between documents resolve correctly
- ✅ No references to deprecated projects or outdated information

#### Logical Soundness
- ✅ Phase alignment makes sense (not jumping Phase 1 → Phase 3)
- ✅ Vision goals are achievable and well-defined
- ✅ Catalog entries have consistent structure
- ✅ Meeting notes accurately reflect decisions

#### Contradiction Detection
- ✅ Vision document doesn't contradict catalog reality
- ✅ Sync Rules match actual repository structure
- ✅ Phase descriptions consistent across documents
- ✅ Working group governance aligns with stated philosophy

#### Completeness Analysis
- ✅ All catalog entries have required sections (even if marked "To be added")
- ✅ Vision document sections address all key questions
- ✅ Meeting notes capture decisions and action items
- ✅ Examples (when added) include setup instructions

#### Readability & Clarity
- ✅ Avoid jargon; explain technical terms when needed
- ✅ Use inclusive, welcoming language
- ✅ Archipelago metaphor used consistently
- ✅ Tables of contents for long documents

#### Consistency
- ✅ Metadata headers present (Status, Version, Last Updated)
- ✅ Markdown style consistent across documents
- ✅ Conventional commit messages followed
- ✅ Document status labels accurate (Living Document, Draft, etc.)

### When to Perform Deep Analysis

**Trigger deep analysis when:**
- Making significant changes to vision document
- Adding multiple catalog entries in one commit
- Updating governance or working group structure
- Preparing for phase transitions (Phase 1 → Phase 2)

**For routine updates** (single catalog entry, meeting notes), standard review is sufficient.

### Success Criteria

**Documentation quality is good when:**
- ✅ Vision document accurately reflects current landscape
- ✅ Catalog entries are up-to-date and link to valid resources
- ✅ No contradictions between vision and catalog
- ✅ All documents have current "Last Updated" dates
- ✅ Phase alignment is clear and consistent

**Not complete until** all criteria met and inconsistencies resolved.

## Future Plans

**Phase 2 will introduce:**
- Example repository with unified structure
- Build/test commands for examples
- CI/CD for documentation validation
- Automated documentation generation

**This CLAUDE.md will be updated** when those capabilities are added.
