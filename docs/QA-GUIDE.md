# Quality Assurance Guide

**Status:** Living Document
**Version:** 1.0
**Last Updated:** 2026-03-30

This guide documents the quality assurance practices for the Quarkus AI Initiative documentation and advocacy project.

## Overview

This project uses a **lightweight, manual QA approach** focused on documentation quality rather than automated testing. The goal is to maintain consistency, accuracy, and clarity across all advocacy materials.

## When to Perform QA Reviews

### Always Review

**Before committing major changes to:**
- Vision document (`docs/quarkus-ai-vision.md`)
- Working group governance
- Phase transitions

### Standard Review

**For routine updates:**
- Adding catalog entries
- Meeting notes
- Minor documentation fixes

### Deep Analysis

**Trigger comprehensive review when:**
- Preparing for phase transitions (Phase 1 → Phase 2)
- Multiple stakeholders contributing simultaneously
- Significant restructuring of catalog or vision
- Major milestone completions

## QA Checklist

Use this checklist before committing significant changes:

### 1. Reference Accuracy ✓

- [ ] All catalog entries link to valid repositories
- [ ] Stakeholder contact information is current
- [ ] Internal links resolve correctly
- [ ] No references to deprecated projects
- [ ] External links are valid (spot check)

### 2. Logical Soundness ✓

- [ ] Phase alignment makes sense (no Phase 1 → Phase 3 jumps)
- [ ] Vision goals are achievable
- [ ] Catalog structure is consistent
- [ ] Meeting decisions are clearly documented

### 3. Contradiction Detection ✓

- [ ] Vision document aligns with catalog reality
- [ ] Sync Rules match actual file structure
- [ ] Phase descriptions consistent across documents
- [ ] Governance philosophy consistent with actions

### 4. Completeness ✓

- [ ] Catalog entries have all required sections
- [ ] Missing information marked with placeholders
- [ ] Vision addresses all key questions
- [ ] Meeting notes include action items and decisions

### 5. Readability & Clarity ✓

- [ ] Jargon explained or avoided
- [ ] Inclusive, welcoming language used
- [ ] Archipelago metaphor used consistently
- [ ] Long documents have table of contents

### 6. Consistency ✓

- [ ] Metadata headers present (Status, Version, Last Updated)
- [ ] Markdown style matches conventions
- [ ] Commit messages follow conventional commits
- [ ] Document status labels accurate

## Automated Validation

The GitHub Actions workflow (`documentation-validation.yml`) automatically checks:

- ✅ Markdown syntax correctness
- ✅ Internal link validity
- ✅ Metadata header presence
- ✅ Sync rules file structure alignment
- ✅ Phase consistency

**CI runs on:**
- Every push to `main` or `develop`
- Every pull request
- Manual trigger via Actions tab

## Manual Deep Analysis Procedure

For major changes, follow this systematic review process:

### Step 1: Read All Changed Documents

Read the full context of what changed, not just the diff.

### Step 2: Verify References

Check every link, name, and cross-reference:
- Click all internal links
- Verify external links (repositories, tools)
- Confirm stakeholder names and contact info

### Step 3: Check Logic & Coherence

Walk through the narrative:
- Does the vision make sense?
- Do catalog entries support the vision?
- Are phases progressing logically?
- Do meeting notes reflect realistic decisions?

### Step 4: Detect Contradictions

Look for conflicts:
- Vision vs. catalog reality
- Documented process vs. actual structure
- Phase descriptions across documents
- Governance philosophy vs. actions taken

### Step 5: Assess Completeness

Check for gaps:
- Are all sections filled (or properly marked as incomplete)?
- Do catalog entries have enough detail?
- Are decisions documented?
- Do examples (when added) have setup instructions?

### Step 6: Evaluate Clarity

Read as if you're a newcomer:
- Is the language clear?
- Is jargon explained?
- Is the metaphor consistent?
- Are instructions actionable?

### Step 7: Document Findings

Create a review summary:
```markdown
## QA Review - [Date]

**Scope:** [What was reviewed]

### Issues Found
- [ ] Issue 1 description
- [ ] Issue 2 description

### Recommendations
1. Recommendation 1
2. Recommendation 2

### Approval Status
- [ ] Approved for merge
- [ ] Requires fixes before merge
```

## Common Issues & Fixes

| Issue | Why It's Wrong | Fix |
|-------|----------------|-----|
| Catalog entry links to 404 | Broken reference | Verify repository URL, update or mark as deprecated |
| Vision contradicts catalog | Documentation drift | Update vision or add missing catalog entries |
| Phase 2 work in Phase 1 | Scope creep | Move to future plans or defer to Phase 2 |
| Missing metadata header | Inconsistent style | Add Status, Version, Last Updated |
| Jargon without explanation | Excludes newcomers | Define technical terms or link to glossary |
| Outdated stakeholder info | Broken communication | Verify contact info, update or mark as uncertain |
| Unmarked placeholders | Looks incomplete | Add "_[To be added]_" or similar marker |

## Success Criteria

**Documentation quality is good when:**

- ✅ All internal links resolve
- ✅ Vision document reflects current reality
- ✅ Catalog entries are accurate and up-to-date
- ✅ No contradictions between documents
- ✅ Phase alignment is clear
- ✅ Metadata headers are current
- ✅ Language is inclusive and clear

**Not ready to merge if:**

- ❌ Broken links exist
- ❌ Vision contradicts catalog
- ❌ Phase confusion (jumping ahead)
- ❌ Missing required metadata
- ❌ Unclear or exclusionary language

## Integration with Git Workflow

### Standard Workflow

```bash
# 1. Make changes
vim docs/catalog/new-project.md

# 2. Run mental QA checklist (above)
# - Is the catalog entry complete?
# - Does it follow the template?
# - Are links valid?

# 3. Commit with conventional message
git add docs/catalog/new-project.md
git commit -m "docs: add New Project to catalog"

# 4. CI validation runs automatically
# - Check GitHub Actions for results
```

### Deep Analysis Workflow

```bash
# 1. Make significant changes
vim docs/quarkus-ai-vision.md

# 2. Perform full manual deep analysis
# - Follow Step 1-7 procedure above
# - Document findings

# 3. Fix issues found

# 4. Create review summary
vim docs/reviews/review-2026-03-30.md

# 5. Commit
git add docs/quarkus-ai-vision.md docs/reviews/review-2026-03-30.md
git commit -m "docs: update vision with Phase 1 findings

Performed deep analysis review. See docs/reviews/review-2026-03-30.md
for detailed findings and resolutions."
```

## Tools & Resources

**Markdown Validation:**
- GitHub Actions (automated)
- VS Code with markdownlint extension (local)

**Link Checking:**
- GitHub Actions workflow (automated)
- Manual spot-checking for external links

**Spell Checking:**
- VS Code with Code Spell Checker extension (recommended)

**Consistency:**
- Manual review against conventions in CLAUDE.md

## Feedback & Improvement

This QA process is a living framework. If you find:
- Missing checks that would be valuable
- Automated validation that could replace manual steps
- Better ways to structure the review process

**Please contribute improvements!** Update this guide and submit a PR.

---

**Remember:** The goal is documentation quality, not bureaucracy. Use judgment about when deep analysis is needed vs. standard review. When in doubt, err on the side of thoroughness for major changes, speed for minor updates.
