# Getting Started

This guide will help you get started with the Noteworthy framework.

## Prerequisites

Before you begin, ensure you have the following installed:

- **Typst** (v0.12.0+): [Install Typst](https://github.com/typst/typst#installation)
- **PDF Merge Tool** (optional, for multi-chapter documents):
  - macOS: `brew install poppler` (provides `pdfunite`)
  - Linux: `apt-get install poppler-utils`

## Installation

Clone the Noteworthy repository:

```bash
git clone https://github.com/yourusername/noteworthy.git
cd noteworthy
```

## Build Your Document

### Standard Build

The easiest way to build your document is using the build script:

```bash
# Standard build (generates output.pdf)
python3 build.py

# Keep individual chapter PDFs as archive
python3 build.py --leave-individual
```

This will:
1. Compile the cover page, preface, and table of contents
2. Compile each chapter and section individually
3. Merge all PDFs into `output.pdf`
4. Clean up temporary build files (unless `--leave-individual` is used)

### Single File Compilation

For quick testing or single-section compilation:

```bash
# Compile entire document
typst compile main.typ output.pdf

# Compile specific section
typst compile renderer.typ --input target=01.01 section.pdf
```

### Live Preview

Use Typst's watch mode for live updates:

```bash
typst watch main.typ output.pdf
```

## Document Structure

Understanding the directory structure:

```
noteworthy/
├── config.typ              # Framework configuration
├── build.py                # Build system
├── renderer.typ            # Document processor
├── main.typ                # Full document entry
├── content/                # Your content goes here
│   ├── chapter 01/
│   │   ├── 01.01.typ
│   │   └── 01.02.typ
│   └── chapter 02/
│       └── 02.01.typ
└── templates/              # Framework core (don't modify)
    ├── parser.typ
    ├── templater.typ
    ├── default-schemes.typ
    ├── covers/
    ├── layouts/
    └── plots/
```

## Creating Your First Document

### Step 1: Configure Your Document

Edit `config.typ` to set your document metadata:

```typst
#let title = "My Textbook"
#let authors = ("Your Name",)
#let affiliation = "Your Institution"
#let display-mode = "rose-pine"  // Choose your theme
```

### Step 2: Define Document Structure

In `config.typ`, define your chapters and sections:

```typst
#let hierarchy = (
  (
    title: "Introduction",
    summary: "Getting started with the subject...",
    pages: (
      (id: "01.01", title: "Section 1"),
      (id: "01.02", title: "Section 2"),
    ),
  ),
  (
    title: "Advanced Topics",
    summary: "Deep dive into advanced concepts...",
    pages: (
      (id: "02.01", title: "Topic A"),
      (id: "02.02", title: "Topic B"),
    ),
  ),
)
```

### Step 3: Write Your Content

Create your content files in the `content/` directory. For example, `content/chapter 01/01.01.typ`:

```typst
#import "/templates/templater.typ": *

= Introduction

This is the introduction to my textbook.

#definition("Important Concept")[
  A *concept* is a fundamental idea that forms the basis of understanding.
]

#example("Basic Example")[
  Here is a simple example to illustrate the concept.
]
```

### Step 4: Build Your Document

Run the build script:

```bash
python3 build.py
```

Your compiled document will be available as `output.pdf`.

## Next Steps

- Learn about [Content Blocks](Content-Blocks) to structure your content
- Explore the [Plotting Reference](Plotting-Reference) for visualizations
- Customize your document with [Themes](Themes)
- Configure advanced settings in [Configuration](Configuration)

## Tips for Beginners

1. **Start Simple**: Use the default theme and basic content blocks first
2. **Preview Often**: Use `typst watch` for live updates while writing
3. **Use Examples**: Check the `content/` directory for working examples
4. **One Section at a Time**: Test each section individually before building the full document
5. **Read the Docs**: Explore the other wiki pages for detailed information

## Common First-Time Issues

**Issue**: Build script fails with PDF merge error  
**Solution**: Install a PDF merge tool (see Prerequisites)

**Issue**: Import errors when compiling  
**Solution**: Ensure you're using absolute paths in imports (starting with `/`)

**Issue**: Theme doesn't apply  
**Solution**: Clear Typst cache: `typst compile --clear-cache`

For more troubleshooting, see the [Troubleshooting](Troubleshooting) page.
