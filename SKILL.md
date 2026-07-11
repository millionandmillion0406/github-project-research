---
name: github-project-research
description: >
  Deep-dive research on any GitHub repository. Fetches metadata, README, and key
  files, then produces a structured summary with actionable takeaways. Use when
  evaluating a library, learning from open-source code, or deciding whether to
  adopt a dependency. Saves tokens by following a standardized research pipeline.
---

# GitHub Project Research

## Overview

A standardized pipeline for researching GitHub repositories. Instead of manually browsing repos,
this skill automates the process of fetching metadata, reading documentation, analyzing architecture,
and distilling actionable insights — all in one structured pass.

## When to Use

- Someone shares a GitHub URL and asks "is this good?"
- You need to evaluate a library before adopting it
- You want to learn patterns from successful open-source projects
- You need a quick summary of what a project does and whether it's relevant
- Before building something, to check if someone already solved it

## Research Pipeline (Optimized)

### Step 1: Quick Scan (always)

Fetch these minimal data points first:

```
- Repository metadata: stars, description, language, license, last update
- README heading structure (h1/h2/h3) to understand the project shape
- README first section content (usually explains what/why/how)
```

### Step 2: Deep Dive (only if stars > 500 or explicitly requested)

```
- README full content
- Project directory structure (top 2 levels)
- Key documentation files (CONTRIBUTING, ARCHITECTURE, docs/ folder)
- Example code or usage sample
- Recent commits and release notes
```

### Step 3: Analysis (structured)

Extract specific takeaways:

```
Core Innovation:
  What makes this project different? (1 sentence)

Architecture:
  Tech stack, key design patterns, project structure

Best Practices to Steal:
  Things this project does well that we could adopt

Red Flags:
  Things to be aware of (complexity, maintenance concerns, license issues)

Relevance:
  How applicable is this to the current task?
```

### Step 4: Output Format

```markdown
# {Project Name}
⭐ {stars} | 🍴 {forks} | {license}

**{one-line summary}**

## 📦 基本信息
- 语言: {language} | 最后更新: {date}
- 描述: {description}

## 🎯 核心价值
{what makes this project notable}

## 💡 可学之处
- {lesson 1}
- {lesson 2}
- {lesson 3}

## ⚠️ 注意
{any concerns}

## 🔗 链接
{url}
```

### Step 5: Knowledge Preservation (if valuable)

If the project yields useful lessons, save the structured output to a notes file
in the project's knowledge base with the date prefix.

## Token Optimization Rules

1. **Start small**: Always begin with the quick scan (Step 1). Only go deeper if
   the project warrants it.
2. **Skip irrelevant sections**: If the README has a "Team" or "Sponsor" section,
   skip it unless the user asks.
3. **One structured pass**: Generate the output once, in the final format. No
   drafts, no "let me organize this better."
4. **Reference count**: Mention the star count early so the reader can calibrate
   attention — 50K⭐ projects deserve more depth than 50⭐ ones.
5. **No redundant commentary**: Don't say "this is a great project" or "I've
   finished researching" — just deliver the structured result.
