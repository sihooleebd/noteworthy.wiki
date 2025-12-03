# Configuration

Learn how to configure your Noteworthy document using `config.typ`.

## Overview

The `config.typ` file is the central configuration hub for your Noteworthy document. It controls:

- Document metadata (title, authors, affiliation)
- Theme selection
- Document structure (chapters and sections)
- Custom labels and localization
- Preface content
- Math snippets and custom commands

## Document Metadata

### Basic Information

```typst
#let title = "My Textbook"
#let authors = ("Author One", "Author Two")
#let affiliation = "University Name"
```

These values appear on:
- The cover page
- Page headers
- Table of contents

### Theme Selection

```typst
#let display-mode = "rose-pine"
```

Available themes: `rose-pine`, `nord`, `dracula`, `gruvbox`, `tokyo-night`, `catppuccin-mocha`, `catppuccin-latte`, `solarized-dark`, `solarized-light`, `everforest`, `moonlight`, `dark`, `light`, `print`

See [Themes](Themes) for detailed theme information.

## Document Structure

### Defining Hierarchy

The `hierarchy` variable defines your document structure:

```typst
#let hierarchy = (
  (
    title: "Chapter 1: Introduction",
    summary: "Brief description of what this chapter covers...",
    pages: (
      (id: "01.01", title: "Section 1: Basic Concepts"),
      (id: "01.02", title: "Section 2: Applications"),
      (id: "01.03", title: "Section 3: Examples"),
    ),
  ),
  (
    title: "Chapter 2: Advanced Topics",
    summary: "Deep dive into advanced material...",
    pages: (
      (id: "02.01", title: "Section 1: Theory"),
      (id: "02.02", title: "Section 2: Practice"),
    ),
  ),
)
```

**Structure Rules:**
- Each chapter is a dictionary with `title`, `summary`, and `pages`
- The `id` must match the filename in `content/` (e.g., `01.01.typ`)
- Chapter numbers are inferred from the first section ID
- Section IDs should follow the format `XX.YY` where XX is the chapter number and YY is the section number

### File Organization

Your content files should match the IDs:

```
content/
├── chapter 01/
│   ├── 01.01.typ
│   ├── 01.02.typ
│   └── 01.03.typ
└── chapter 02/
    ├── 02.01.typ
    └── 02.02.typ
```

## Custom Labels

Customize text labels used throughout the document:

```typst
// Chapter and section labels
#let chapter-name = "Chapter"
#let section-name = "Section"

// Content block labels (override theme defaults)
#let definition-text = "Definition"
#let theorem-text = "Theorem"
#let proof-text = "Proof"
#let example-text = "Example"
#let solution-text = "Solution"
#let solutions-text = "Solutions"
#let note-text = "Note"

// Document structure labels
#let toc-title = "Table of Contents"
#let preface-title = "Preface"
```

## Preface Content

Define your preface content:

```typst
#let preface-content = [
  This textbook is designed for students studying advanced mathematics.
  
  == How to Use This Book
  
  Each chapter begins with fundamental concepts and builds towards
  more complex applications.
  
  == Acknowledgments
  
  We would like to thank...
]
```

The preface supports full Typst markup including headings, lists, and formatting.

## Math Snippets and Custom Commands

Define reusable math commands:

```typst
// Vector notation
#let vec(x) = $arrow(#x)$

// Number sets
#let R = $bb(R)$
#let C = $bb(C)$
#let Z = $bb(Z)$
#let N = $bb(N)$

// Common operators
#let norm(x) = $||#x||$
#let abs(x) = $|#x|$

// Custom functions
#let diff = $dif$
#let pdiff(f, x) = $frac(partial #f, partial #x)$
```

Usage in content files:

```typst
Let $vec(v) in R^3$ be a vector with $norm(vec(v)) = 1$.
```

## Advanced Configuration

### Show Solutions

Control whether solutions are displayed:

```typst
#let show-solution = true  // Show solutions
#let show-solution = false // Hide solutions
```

When false, solution blocks will not render in the output.

### Custom Color Schemes

You can define custom themes in `config.typ`:

```typst
#let scheme-custom = (
  page-fill: rgb("#1a1b26"),
  text-main: rgb("#c0caf5"),
  text-heading: rgb("#7aa2f7"),
  text-accent: rgb("#bb9af7"),
  text-muted: rgb("#565f89"),
  plot: (
    stroke: rgb("#7dcfff"),
    highlight: rgb("#bb9af7"),
    grid: rgb("#414868"),
    bg: none,
  ),
  blocks: (
    definition: (fill: rgb("#283457"), stroke: rgb("#7aa2f7"), title: "Definition"),
    theorem: (fill: rgb("#2d3f5f"), stroke: rgb("#82aaff"), title: "Theorem"),
    // ... more blocks
  ),
)
```

Then add it to the colorschemes dictionary and set `display-mode = "custom"`.

See [Themes](Themes) for more details on custom theme creation.

## Configuration Best Practices

1. **Keep it organized**: Group related settings together
2. **Use comments**: Document custom settings for future reference
3. **Test incrementally**: Change one setting at a time and rebuild
4. **Version control**: Track changes to `config.typ` in git
5. **Consistency**: Use consistent naming conventions for sections

## Example Full Configuration

```typst
// Document metadata
#let title = "Linear Algebra"
#let authors = ("Dr. Jane Smith", "Dr. John Doe")
#let affiliation = "University of Mathematics"

// Theme
#let display-mode = "nord"

// Options
#let show-solution = true

// Custom math commands
#let vec(x) = $arrow(#x)$
#let R = $bb(R)$

// Document structure
#let hierarchy = (
  (
    title: "Vector Spaces",
    summary: "Introduction to vector spaces and linear transformations",
    pages: (
      (id: "01.01", title: "Basic Definitions"),
      (id: "01.02", title: "Subspaces"),
    ),
  ),
)

// Preface
#let preface-content = [
  This textbook provides a comprehensive introduction to linear algebra...
]
```

## See Also

- [Themes](Themes) - Detailed theme customization
- [Content Blocks](Content-Blocks) - Available content block types
- [Advanced Usage](Advanced-Usage) - Extending the framework
