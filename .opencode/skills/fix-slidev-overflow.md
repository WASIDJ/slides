---
name: fix-slidev-overflow
description: Detect and fix visual overflow issues in Slidev presentations. Use when: (1) user mentions "slidev overflow", "slide overflow", "content cut off", or "text clipped" in slides, (2) working with Slidev presentations and checking layout, (3) fixing broken slide layouts, (4) user says "check slides" or "verify slide layout". Triggers on keywords: slidev, slides, overflow, layout, presentation.
---

# Slidev Overflow Fixer

## Workflow

1. Ensure Slidev dev server is running (`npx slidev dev`)
2. Run checker to detect issues
3. Analyze output and fix markdown
4. Re-run to verify fixes

## Prerequisites

- Slidev dev server must be running
- Node.js 18+
- `npm install -g slidev-overflow-checker`

## Command

```bash
slidev-overflow-checker --url http://localhost:3030 --project ./ --verbose
```

## Key Options

| Option | Description |
|--------|-------------|
| `--url <url>` | Slidev server URL (required) |
| `--project <path>` | Project path for source mapping |
| `--verbose` | Show detailed issue information |
| `--threshold <n>` | Overflow detection threshold in px (default: 1) |
| `--pages <range>` | Check specific pages (e.g., 1-10, 5) |
| `--format <type>` | Output format: console, json, html |

## Output Format

```
Checking slide 19/40...
  ⚠ Element overflow detected:
    - Element: li
      Overflow: bottom 58.94px
      Content: "Black's King is exposed in center"

      Source: slides.md:520
      520 | 3. Black's King is exposed in center
```

## Issue Types and Fixes

### Text Overflow (Horizontal)

Text extends beyond slide width.

**Fix:** Shorten heading or split into heading + subheading.

### Element Overflow - Bottom

Too much content, extends below slide.

**Fix:** Split into multiple slides with `---` separator.

### Element Overflow - Right

Wide content like tables or code blocks.

**Fix:** Reduce columns or split into multiple slides.

### Large Images

**Fix:** Add width constraints.

```markdown
<img src="./image.png" class="w-2/3 mx-auto" />
```

Or with Slidev syntax:
```markdown
![Large Image](./image.png){width=500px}
```

## Common Patterns

| Pattern | Issue | Fix |
|---------|-------|-----|
| Long headings | Text overflow | Shorten or split into heading + subheading |
| Many list items | Bottom overflow | Split into multiple slides |
| Large code blocks | Bottom/right overflow | Use smaller font or split |
| Wide tables | Right overflow | Reduce columns or use scrollable container |
| Large images | Any overflow | Add width constraints |
| Dense paragraphs | Bottom overflow | Summarize or split content |

## Best Practices

1. **Run early and often** - Check after adding new content
2. **Fix highest overflow first** - Larger px values = bigger problems
3. **Aim for 3-5 bullet points** per slide
4. **Use Slidev layouts** - `two-cols`, `image-right` help distribute content
