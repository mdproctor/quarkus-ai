# QA Framework Implementation Notes

**Date:** 2026-03-30
**Source:** Modularized from skills repository QA framework

This document explains how the QA framework from the skills repository was adapted for the QuarkusAI advocacy project.

## What Was Modularized (Generic Components)

### 1. Deep Analysis Methodology ✅

**Applied to QuarkusAI:**
The manual deep analysis procedures are universal and work for any structured documentation:

- **Reference Accuracy** - Checking links, names, cross-references
- **Logical Soundness** - Verifying narrative coherence
- **Contradiction Detection** - Finding conflicts between documents
- **Completeness Analysis** - Identifying gaps
- **Readability & Clarity** - Ensuring clear language
- **Consistency** - Maintaining standards

**Location:** CLAUDE.md § Quality Assurance Framework, docs/QA-GUIDE.md

### 2. Custom Project Type Framework ✅

**Applied to QuarkusAI:**
The `type: custom` configuration in CLAUDE.md enables:
- User-defined Sync Rules table
- Primary document synchronization
- Bidirectional consistency strategy

**Configuration:**
```markdown
**Type:** custom
**Primary Document:** docs/quarkus-ai-vision.md
**Sync Strategy:** bidirectional-consistency
**Sync Rules:** [catalog, working-group, examples → vision sections]
```

### 3. Manual Review Procedures ✅

**Applied to QuarkusAI:**
The systematic 7-step deep analysis procedure:
1. Read all changed documents
2. Verify references
3. Check logic & coherence
4. Detect contradictions
5. Assess completeness
6. Evaluate clarity
7. Document findings

**Location:** docs/QA-GUIDE.md § Manual Deep Analysis Procedure

### 4. CI/CD Pattern ✅

**Applied to QuarkusAI:**
GitHub Actions workflow adapted for documentation validation:
- Markdown syntax checking
- Internal link validation
- Metadata header verification
- Sync rules alignment
- Phase consistency

**Location:** .github/workflows/documentation-validation.yml

## What Was NOT Modularized (Project-Specific)

### 1. Automated Validators ❌

**Skills-specific validators NOT applied:**
- `validate_frontmatter.py` - YAML frontmatter for skills
- `validate_cso.py` - Claude Search Optimization rules
- `validate_naming.py` - Skill naming patterns
- `validate_sections.py` - Required sections for skills
- `validate_structure.py` - Skill directory organization

**Why:** These are skills-specific and don't apply to advocacy documentation.

**Instead:** Created lightweight documentation-specific checks in GitHub Actions:
- Markdown linting
- Link validation
- Metadata header presence
- File structure alignment

### 2. Test Framework ❌

**Skills test framework NOT applied:**
- `test_cases.json` format
- Functional test execution
- Regression test suite
- Test coverage reporting

**Why:** QuarkusAI is a documentation project, not a code project. Tests don't make sense here.

**Instead:** Manual QA reviews and CI validation checks.

### 3. Skills-Specific Conventions ❌

**Not applicable to QuarkusAI:**
- CSO (Claude Search Optimization) rules
- Frontmatter requirements
- Skill chaining validation
- Flowchart syntax checking

**Why:** These are unique to the skills domain.

## Architecture Comparison

### Skills Repository QA

```
Level 1: Automated Validation (7 validators)
  ├─ Frontmatter, CSO, Flowcharts, References, Naming, Sections, Structure
  └─ Runs on every commit via skill-review

Level 2: Deep Analysis (Manual)
  ├─ Reference accuracy, Logic, Contradictions, Completeness, Clarity
  └─ Performed when explicitly requested

Level 3: Functional Testing
  ├─ test_cases.json execution
  └─ Regression test suite
```

### QuarkusAI Repository QA

```
Automated Validation (CI/CD)
  ├─ Markdown linting, Link checking, Metadata headers
  └─ Runs on every push/PR via GitHub Actions

Manual Deep Analysis (Systematic Review)
  ├─ Reference accuracy, Logic, Contradictions, Completeness, Clarity
  └─ Performed for major changes (documented in QA-GUIDE.md)

No Functional Testing
  └─ Not applicable to documentation projects
```

## Key Lessons Learned

### ✅ What Generalizes Well

**Deep analysis methodology** is universal:
- Works for skills documentation
- Works for advocacy documentation
- Works for any structured content

**Custom project type framework** is flexible:
- User defines their own Sync Rules
- No hardcoded assumptions
- Scales to any domain

**Manual review procedures** are systematic:
- Checklist-based approach
- Documented step-by-step
- Repeatable across projects

### ❌ What Doesn't Generalize

**Domain-specific validators** are exactly that - domain-specific:
- Skills need YAML frontmatter, CSO rules, skill naming
- QuarkusAI needs metadata headers, phase alignment, catalog structure
- Each project should write its own if needed

**Test frameworks** are only useful for code:
- Skills can be functionally tested
- Documentation projects use manual review

## How to Apply This to Other Projects

If you have another structured documentation project:

### Step 1: Configure CLAUDE.md

```markdown
## Project Type

**Type:** custom
**Primary Document:** [your primary doc path]

**Sync Strategy:** bidirectional-consistency

**Sync Rules:**
| Changed Files | Document Section | Update Type |
|---------------|------------------|-------------|
| [pattern] | [section] | [update guidance] |
```

### Step 2: Add QA Framework Section

Copy the QA methodology from CLAUDE.md § Quality Assurance Framework:
- Manual deep analysis procedures
- Success criteria
- When to perform reviews

### Step 3: Create QA Guide

Adapt `docs/QA-GUIDE.md` for your project:
- QA checklist specific to your content
- Common issues & fixes for your domain
- Integration with your git workflow

### Step 4: Set Up CI/CD (Optional)

Adapt `.github/workflows/documentation-validation.yml`:
- Markdown linting
- Link validation
- Your project-specific checks

### Step 5: Document Findings

When performing deep analysis, document results in `docs/reviews/`.

## Conclusion

**What's reusable:** Methodology, framework, procedures
**What's not:** Domain-specific validators and tests

**The value is in the approach, not the automation.** Each project defines its own validation rules but follows the same systematic review process.

This modular design means you can apply the QA framework to any structured documentation project without reimplementing domain-specific logic.
