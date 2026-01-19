# Frontmatters CLI Examples

Practical examples organized by use case. All examples assume you've installed frontmatters and have `OPENROUTER_API_KEY` set for AI features.

---

## Obsidian Vault Management

### Find notes missing descriptions

```bash
# Scan your vault and list files without descriptions
frontmatters description missing ~/Documents/obsidian-vault

# Limit to top 2 directory levels (skip deep nested folders)
frontmatters description missing ~/Documents/obsidian-vault --depth 2
```

**Output:**
```
                    Files Missing Descriptions
+-----------------------------------------+-------+--------+------+
| File Path                               | Domain| Tags   | Date |
+-----------------------------------------+-------+--------+------+
| ~/obsidian-vault/projects/webapp.md     |       | dev    | 2024 |
| ~/obsidian-vault/notes/meeting-jan.md   |       |        | 2024 |
+-----------------------------------------+-------+--------+------+
Total files missing descriptions: 2
```

### Auto-generate descriptions for new notes

```bash
# Process a single note
frontmatters description add ~/Documents/obsidian-vault/notes/new-idea.md

# Batch process an entire folder (skips files that already have descriptions)
frontmatters description add ~/Documents/obsidian-vault/notes/

# Force regenerate all descriptions with a specific model
frontmatters description add ~/Documents/obsidian-vault/ --force --model anthropic/claude-3-haiku
```

### Browse vault structure with metadata

```bash
# Quick overview showing descriptions
frontmatters tree show ~/Documents/obsidian-vault --depth 2

# Show tags instead of descriptions
frontmatters tree show ~/Documents/obsidian-vault --tags

# Show everything - descriptions AND tags
frontmatters tree show ~/Documents/obsidian-vault --both --depth 3
```

**Output:**
```
obsidian-vault/
├── daily/
│   ├── 2024-01-15.md [Daily journal entry with meeting notes]
│   └── 2024-01-16.md [Project planning and task review]
├── projects/
│   ├── webapp.md [React application architecture docs] #react, #frontend
│   └── api-design.md [REST API specification] #backend, #api
└── templates/
    └── meeting.md [Meeting notes template]
```

### Filter notes by tags

```bash
# Find all notes tagged with "project"
frontmatters filter show ~/Documents/obsidian-vault --tag project

# Find notes with BOTH "ai" AND "research" tags
frontmatters filter show ~/Documents/obsidian-vault --tag ai --tag research

# Find notes where status is "active"
frontmatters filter show ~/Documents/obsidian-vault --field status=active
```

---

## Documentation Site Management

### Audit documentation coverage

```bash
# Export site structure to JSON for analysis
frontmatters tree show ./docs --json --output docs-tree.json

# Run organizational analysis
frontmatters organize analyze docs-tree.json

# Save analysis report
frontmatters organize analyze docs-tree.json --output audit-report.md
```

### Find docs needing work

```bash
# List all docs missing descriptions
frontmatters description missing ./docs --depth 5

# Find draft content
frontmatters filter show ./docs --field status=draft

# Find docs by category
frontmatters filter show ./docs --in category=api,reference
```

### Batch update API documentation

```bash
# Generate descriptions for all API docs
frontmatters description add ./docs/api/ --model openai/gpt-4

# See the results
frontmatters tree show ./docs/api/ --depth 2
```

**Output:**
```
api/
├── authentication.md [OAuth 2.0 authentication flow documentation]
├── endpoints/
│   ├── users.md [User management API endpoints and schemas]
│   ├── products.md [Product catalog CRUD operations]
│   └── orders.md [Order processing and fulfillment APIs]
└── errors.md [Error codes and troubleshooting guide]
```

---

## Blog Content Management

### Review content by status

```bash
# Find published posts
frontmatters filter show ./content/blog --field status=published

# Find drafts needing review
frontmatters filter show ./content/blog --field status=draft --frontmatter
```

**Output with --frontmatter:**
```
Found 2 matching file(s):

content/blog/ai-trends-2024.md
  Frontmatter:
    title: AI Trends for 2024
    status: draft
    tags: ['ai', 'trends']
    date: 2024-01-10

content/blog/getting-started.md
  Frontmatter:
    title: Getting Started Guide
    status: draft
    tags: ['tutorial']
```

### Content categorization

```bash
# Find posts in specific categories
frontmatters filter show ./content --in category=tutorial,how-to

# Find posts with multiple required tags
frontmatters filter show ./content --tag python --tag beginner

# Complex filter: published tutorials about Python
frontmatters filter show ./content \
  --tag python \
  --field status=published \
  --in category=tutorial,guide
```

### Generate missing SEO descriptions

```bash
# Check which posts lack descriptions
frontmatters description missing ./content/blog

# Auto-generate with a quality model
frontmatters description add ./content/blog \
  --model anthropic/claude-sonnet-4 \
  --depth 3
```

---

## AI/Prompt Library Organization

### Inventory prompts by type

```bash
# Show all prompts with tags
frontmatters tree show ~/prompts --tags --depth 3
```

**Output:**
```
prompts/
├── agents/
│   ├── code-reviewer.md #agent, #code-review
│   ├── writer.md #agent, #content
│   └── analyst.md #agent, #data
├── system/
│   ├── base-assistant.md #system, #base
│   └── coding-assistant.md #system, #code
└── templates/
    ├── chain-of-thought.md #template, #reasoning
    └── few-shot.md #template, #examples
```

### Find prompts by capability

```bash
# Find all agent-type prompts
frontmatters filter show ~/prompts --tag agent

# Find prompts for code-related tasks
frontmatters filter show ~/prompts --in domain=code,programming,development

# Export as JSON for programmatic use
frontmatters filter show ~/prompts --tag system --json > system-prompts.json
```

### Deep organizational analysis

```bash
# Generate tree with full metadata
frontmatters tree show ~/prompts --both --json --output prompts-tree.json

# Run AI-powered analysis (requires OPENROUTER_API_KEY)
frontmatters organize analyze prompts-tree.json \
  --agents \
  --model anthropic/claude-sonnet-4 \
  --output prompt-org-strategy.md
```

---

## CI/CD and Automation

### Pre-commit check for descriptions

```bash
#!/bin/bash
# .git/hooks/pre-commit

missing=$(frontmatters description missing ./docs --depth 5 2>&1 | grep "Total files")
if [[ $missing != *"Total files missing descriptions: 0"* ]]; then
  echo "Error: Some docs are missing descriptions"
  frontmatters description missing ./docs --depth 5
  exit 1
fi
```

### Generate site index as JSON

```bash
# Create a JSON index of all content with metadata
frontmatters tree show ./content --json --both --depth 10 --output content-index.json
```

### Export filtered results for processing

```bash
# Get all published posts as JSON
frontmatters filter show ./content \
  --field status=published \
  --json > published-posts.json

# Use with jq to extract paths
frontmatters filter show ./content --field status=published --json | \
  jq -r '.files[].path'
```

---

## Quick Reference

### Common flag combinations

| Goal | Command |
|------|---------|
| See vault overview | `frontmatters tree show . --depth 2` |
| Find untagged files | `frontmatters filter show . --json \| jq '.files[] \| select(.frontmatter.tags == null)'` |
| Batch add descriptions | `frontmatters description add ./docs/ --depth 5` |
| Export for backup | `frontmatters tree show . --json --both -o backup.json` |
| Audit missing metadata | `frontmatters description missing . --depth 10` |

### Model recommendations

| Use Case | Model | Flag |
|----------|-------|------|
| Fast/cheap batch | `moonshotai/kimi-k2` | (default) |
| Quality descriptions | `anthropic/claude-3-haiku` | `--model anthropic/claude-3-haiku` |
| Best quality | `anthropic/claude-sonnet-4` | `--model anthropic/claude-sonnet-4` |
| Organization analysis | `anthropic/claude-sonnet-4.5` | `--agents --model anthropic/claude-sonnet-4.5` |

### Output formats

```bash
# Tree (default) - human readable
frontmatters tree show .

# JSON - machine readable, includes full frontmatter
frontmatters tree show . --json

# Table (filter command) - scannable list
frontmatters filter show . --tag important

# Detailed (filter command) - shows all frontmatter fields
frontmatters filter show . --tag important --frontmatter
```
