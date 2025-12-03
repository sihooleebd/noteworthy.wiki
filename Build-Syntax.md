# Build System

Complete guide to using the Noteworthy build system.

## Overview

The `build.py` script provides powerful incremental compilation for multi-chapter documents. It compiles each section separately, then merges them into a single PDF, significantly reducing memory usage and compilation time.

## Features

- **Incremental Compilation**: Compiles cover, preface, TOC, and each section separately
- **Automatic Merging**: Uses `pdfunite` or `ghostscript` to merge PDFs
- **Auto Cleanup**: Removes temporary build files after successful compilation
- **Archive Option**: Optionally preserve individual PDFs as a zip file
- **Progress Tracking**: Shows compilation progress for each section

## Requirements

### Required

- Python 3.x
- Typst (v0.12.0+)

### Optional (for PDF merging)

- **macOS**: `brew install poppler` (provides `pdfunite`)
- **Linux**: `apt-get install poppler-utils`
- **Fallback**: Ghostscript (`gs`) if pdfunite is not available

## Basic Usage

### Standard Build

```bash
python3 build.py
```

This will:
1. Extract document structure from `config.typ`
2. Compile all sections individually
3. Merge into `output.pdf`
4. Delete the `build/` directory

### Preserve Individual PDFs

```bash
python3 build.py --leave-individual
```

This will:
1. Compile all sections
2. Merge into `output.pdf`
3. Create `build_pdfs.zip` with all individual PDFs
4. Delete the `build/` directory but keep the zip

## Build Process

The build script follows this workflow:

### Step 1: Configuration Extraction

Reads `config.typ` to extract:
- Document title and metadata
- Chapter and section structure (from `hierarchy`)
- Theme settings

### Step 2: Cover and Front Matter

Compiles in order:
1. Cover page (`build/00_cover.pdf`)
2. Preface (`build/01_preface.pdf`)
3. Table of contents (`build/02_toc.pdf`)

### Step 3: Chapter Content

For each chapter:
1. Compiles chapter cover page
2. Compiles each section (e.g., `01.01.typ`, `01.02.typ`)

Example structure for a 2-chapter document:
```
build/
├── 00_cover.pdf
├── 01_preface.pdf
├── 02_toc.pdf
├── 03_chapter_01_cover.pdf
├── 04_section_01.01.pdf
├── 05_section_01.02.pdf
├── 06_chapter_02_cover.pdf
├── 07_section_02.01.pdf
└── 08_section_02.02.pdf
```

### Step 4: PDF Merging

Uses one of the following tools (in order of preference):
1. `pdfunite` (from poppler-utils) - fastest
2. `ghostscript` (`gs`) - fallback option

Merges all PDFs in numerical order into `output.pdf`.

### Step 5: Cleanup

- If no flags: Delete `build/` directory
- If `--leave-individual`: Zip `build/` directory contents into `build_pdfs.zip`, then delete `build/`

## Command-Line Options

### --leave-individual

Preserve individual chapter PDFs as a zip archive.

```bash
python3 build.py --leave-individual
```

**Output:**
- `output.pdf` - Complete merged document
- `build_pdfs.zip` - Archive of all individual PDFs

**Use cases:**
- Distributing individual chapters to students
- Publishing chapters separately online
- Archiving intermediate build artifacts

## Build Script Output

### Successful Build

```
Extracting document structure from config.typ...
Found 2 chapters with 5 total sections

Compiling cover page...
Compiling preface...
Compiling table of contents...

Compiling Chapter 1: Introduction
  Section 01.01: Basic Concepts
  Section 01.02: Applications

Compiling Chapter 2: Advanced Topics
  Section 02.01: Theory
  Section 02.02: Practice

Merging PDFs...
Build complete: output.pdf

Cleaning up build directory...
Done!
```

### With --leave-individual

```
...
Merging PDFs...
Build complete: output.pdf

Creating archive of individual PDFs...
Created: build_pdfs.zip (5 PDFs)

Cleaning up build directory...
Done!
```

## Incremental Compilation Benefits

### Memory Efficiency

Large documents with extensive plotting (especially using CeTZ) can cause memory issues. Incremental compilation solves this by:

- Compiling one section at a time
- Releasing memory between sections
- Preventing malloc errors from complex visualizations

### Faster Iteration

When editing a single section:
1. Compile just that section: `typst compile renderer.typ --input target=01.01 section.pdf`
2. Preview changes quickly
3. Run full build only when ready

### Parallel Processing

Future enhancement opportunity: sections can be compiled in parallel for even faster builds.

## Troubleshooting

### Build Script Fails to Find config.typ

**Error**: `File not found: config.typ`  
**Solution**: Run the script from the repository root directory

```bash
cd /path/to/noteworthy
python3 build.py
```

### PDF Merge Tool Not Found

**Error**: `pdfunite not found, trying ghostscript...`  
**Solution**: Install a PDF merge tool:

```bash
# macOS
brew install poppler

# Linux
sudo apt-get install poppler-utils

# Or install ghostscript as fallback
brew install ghostscript  # macOS
sudo apt-get install ghostscript  # Linux
```

### Section Compilation Fails

**Error**: `Error compiling section 01.01`  
**Solution**: 
1. Check the content file exists: `content/chapter 01/01.01.typ`
2. Test compilation directly: `typst compile renderer.typ --input target=01.01 test.pdf`
3. Check for syntax errors in the content file

### Incomplete PDF Output

**Issue**: Some sections missing from `output.pdf`  
**Solution**:
1. Check the console output for failed compilations
2. Verify all section IDs in `config.typ` match actual files
3. Ensure all section files have valid Typst syntax

### Memory Issues During Build

**Issue**: Build crashes with memory errors  
**Solution**: The incremental build should prevent this, but if it still occurs:
1. Reduce complexity in individual sections
2. Simplify plots (reduce sample points)
3. Split large sections into smaller ones

## Advanced Usage

### Custom Build Directory

Modify `build.py` to use a custom build directory:

```python
BUILD_DIR = "custom_build"
```

### Skipping Front Matter

Comment out front matter compilation in `build.py`:

```python
# compile_cover()
# compile_preface()
# compile_toc()
```

### Adding Custom Build Steps

Add custom compilation steps in `build.py`:

```python
def compile_appendix():
    run_command([
        "typst", "compile",
        "appendix.typ",
        f"{BUILD_DIR}/99_appendix.pdf"
    ])

# Call before merging
compile_appendix()
```

## Manual Compilation

### Compile Entire Document (Single Pass)

```bash
typst compile main.typ output.pdf
```

**Note**: This may fail for large documents with extensive CeTZ usage due to memory limitations.

### Compile Specific Section

```bash
typst compile renderer.typ --input target=01.01 section.pdf
```

### Live Preview

```bash
typst watch main.typ output.pdf
```

## Build Performance

Typical build times (example document with 15 sections):

- **Initial build**: 30-60 seconds
- **Incremental section**: 2-5 seconds
- **Full rebuild**: 30-60 seconds

Performance depends on:
- Number of sections
- Complexity of plots
- System resources

## See Also

- [Getting Started](Getting-Started) - Basic compilation commands
- [Configuration](Configuration) - Setting up document structure
- [Troubleshooting](Troubleshooting) - Common build issues
