# Troubleshooting

Common issues and solutions for the Noteworthy framework.

## Compilation Errors

### Theme Changes Don't Apply

**Symptom**: Changed theme in config.typ but document still uses old theme.

**Solution**: Clear Typst cache:

```bash
typst compile --clear-cache main.typ output.pdf
```

**Why**: Typst caches compiled modules, including theme definitions.

### Import Errors

**Symptom**: `Error: file not found: templates/templater.typ`

**Solution**: Use absolute paths (starting with `/`):

```typst
// Correct
#import "/templates/templater.typ": *

// Incorrect
#import "templates/templater.typ": *
```

**Why**: Relative imports can fail depending on file location in the hierarchy.

### Malloc/Memory Errors

**Symptom**: `malloc: *** error` or out-of-memory errors during compilation.

**Solution**: Use the incremental build system:

```bash
# Instead of
typst compile main.typ output.pdf

# Use
python3 build.py
```

**Why**: Large documents with extensive CeTZ plotting can exhaust memory. Incremental compilation processes sections separately.

### Section Not Found

**Symptom**: `Error: could not find section 01.01`

**Solution**: 
1. Verify file exists: `content/chapter 01/01.01.typ`
2. Check filename matches section ID exactly
3. Ensure hierarchy in config.typ has matching ID

```typst
// In config.typ
#let hierarchy = (
  (
    title: "Chapter 1",
    pages: (
      (id: "01.01", title: "Section 1"),  // Must match filename
    ),
  ),
)
```

## Plot Rendering Issues

### Plot Doesn't Appear

**Symptom**: Plot function runs but nothing shows in output.

**Solution**: Ensure plot is in correct environment:

```typst
// Correct: geometry in rect-plot
#rect-plot({
  point((1, 2), "A")
})

// Correct: vectors in combi-plot
#combi-plot({
  draw-vec((0, 0), (2, 3))
})

// Incorrect: no plot environment
#point((1, 2), "A")  // Won't render
```

### 3D Plots Look Flat

**Symptom**: 3D plots don't show depth.

**Solution**: Adjust view angles:

```typst
#space-plot(
  view: (x: -70deg, z: 30deg),  // Experiment with these
  { /* content */ }
)
```

### Axis Labels Broken

**Symptom**: Axis labels misaligned after rotation.

**Solution**: This is a known issue with custom views. Use default view or adjust manually:

```typst
// Use default view
#space-plot({ /* content */ })

// Or specify axis-config
#space-plot(
  view: (x: -45deg, z: 30deg),
  axis-config: (/* custom config */),
  { /* content */ }
)
```

### Plot Colors Don't Match Theme

**Symptom**: Plots use wrong colors.

**Solution**: Plots automatically use theme colors. If override is needed:

```typst
#import "/templates/parser.typ": active-theme

#rect-plot({
  // Use theme colors explicitly
  line((0, 0), (1, 1), stroke: active-theme.plot.stroke)
})
```

## Content Block Issues

### Custom Block Doesn't Appear

**Symptom**: Created custom block but it doesn't render.

**Solution**: Ensure all three steps are complete:

1. Define in theme (config.typ)
2. Create function (blocks.typ)
3. Export (templater.typ)

See [Advanced Usage](Advanced-Usage) for details.

### Block Title Wrong

**Symptom**: Block shows wrong title or language.

**Solution**: Override in config.typ:

```typst
#let definition-text = "Definition"  // English
#let definition-text = "정의"         // Korean
```

### Solutions Don't Hide

**Symptom**: Solutions still show when `show-solution = false`.

**Solution**: 
1. Verify setting in config.typ: `#let show-solution = false`
2. Clear cache: `typst compile --clear-cache`
3. Rebuild: `python3 build.py`

## Build System Issues

### Build Script Can't Find config.typ

**Symptom**: `FileNotFoundError: config.typ`

**Solution**: Run from repository root:

```bash
cd /path/to/noteworthy
python3 build.py
```

### PDF Merge Fails

**Symptom**: Individual PDFs compile but merging fails.

**Solution**: Install PDF merge tool:

```bash
# macOS
brew install poppler

# Linux
sudo apt-get install poppler-utils

# Or use ghostscript
brew install ghostscript  # macOS
sudo apt-get install ghostscript  # Linux
```

### Build Incomplete

**Symptom**: output.pdf is missing some sections.

**Solution**:
1. Check console for compilation errors
2. Verify all files in hierarchy exist
3. Test individual section: `typst compile renderer.typ --input target=01.01 test.pdf`

### Build Too Slow

**Symptom**: Build takes too long.

**Solution**:
1. Reduce plot complexity (fewer sample points)
2. Simplify sections with intensive computations
3. Use `typst watch` for single-section development

## Theme Issues

### Custom Theme Not Working

**Symptom**: Custom theme defined but not applied.

**Solution**: Ensure theme is registered:

```typst
// Define theme
#let scheme-mytheme = ( /* ... */ )

// Register in dictionary
#let colorschemes = (
  "mytheme": scheme-mytheme,
  // ... other themes
)

// Activate
#let display-mode = "mytheme"
```

### Colors Look Wrong

**Symptom**: Theme colors appear different than expected.

**Solution**:
1. Check RGB values: `rgb("#rrggbb")`
2. Verify contrast ratios
3. Test in actual conditions (print, different screens)

### Print Theme Issues

**Symptom**: Document doesn't print well.

**Solution**: Use print theme:

```typst
#let display-mode = "print"
```

Or create custom print theme with high contrast and minimal colors.

## Typography Issues

### Math Rendering Wrong

**Symptom**: Math equations don't render correctly.

**Solution**:
1. Ensure using Typst math mode: `$ equation $`
2. Check for unclosed delimiters
3. Use proper Typst syntax (not LaTeX)

```typst
// Correct (Typst)
$ frac(a, b) $

// Incorrect (LaTeX)
$ \frac{a}{b} $  // Won't work
```

### Missing Fonts

**Symptom**: `Font not found` error.

**Solution**: Use system fonts or Typst built-in fonts:

```typst
// Built-in fonts
#set text(font: "New Computer Modern")
#set text(font: "Linux Libertine")

// System fonts (may not be portable)
#set text(font: "Arial")
```

## Performance Issues

### Slow Compilation

**Symptom**: Document takes very long to compile.

**Solution**:
1. Use incremental build: `python3 build.py`
2. Reduce plot samples
3. Simplify complex visualizations
4. Break large sections into smaller ones

### High Memory Usage

**Symptom**: System runs out of memory during compilation.

**Solution**:
1. Use build script (not single-pass compile)
2. Close other applications
3. Reduce plot complexity
4. Compile sections individually

## File Organization Issues

### Content Not Loading

**Symptom**: Content file exists but doesn't appear in output.

**Solution**: Verify hierarchy configuration:

```typst
#let hierarchy = (
  (
    title: "Chapter 1",
    pages: (
      (id: "01.01", title: "Section 1"),  // ID must match filename
    ),
  ),
)
```

File must be: `content/chapter 01/01.01.typ`

### Wrong Chapter Number

**Symptom**: Chapter labeled incorrectly.

**Solution**: Chapter number is inferred from first section ID:

```typst
// Chapter 2
pages: (
  (id: "02.01", title: "First Section"),  // "02" sets chapter number
  (id: "02.02", title: "Second Section"),
)
```

## Getting More Help

### Check Examples

Look at working examples in `content/` directory:

```
content/
├── chapter 01/  # Content blocks
├── chapter 02/  # Plotting examples
└── chapter 03/  # Data visualization
```

### Typst Documentation

Consult official Typst documentation:
- [Typst Documentation](https://typst.app/docs)
- [Typst Tutorial](https://typst.app/docs/tutorial)

### Framework Updates

Update to latest version:

```bash
cd noteworthy
git pull origin main
python3 build.py  # Rebuild to test
```

Check changelog for breaking changes.

### Common Error Messages

**"Expected content, found end of block"**
- Missing closing bracket `]`
- Check all content blocks are closed

**"Unexpected token"**
- Syntax error in Typst code
- Check for typos, missing commas

**"Type mismatch"**
- Passing wrong type to function
- Check function parameters

**"Cyclic import"**
- Circular import dependency
- Review import structure

### Debugging Techniques

#### 1. Isolate the Problem

Create minimal test file:

```typst
#import "/templates/templater.typ": *

#definition("Test")[
  Simple content to test.
]
```

#### 2. Check One Section

Test individual sections:

```bash
typst compile renderer.typ --input target=01.01 test.pdf
```

#### 3. Clear Everything

Nuclear option:

```bash
# Clear cache
typst compile --clear-cache

# Delete build directory
rm -rf build/

# Rebuild
python3 build.py
```

#### 4. Verify Configuration

Print config values to debug:

```typst
#import "/config.typ": *

// Debug print
#display-mode  // Shows current theme
#hierarchy.len()  // Shows number of chapters
```

## Still Having Issues?

If problems persist:

1. Check the issue tracker on GitHub
2. Ensure you're using latest Typst version (v0.12.0+)
3. Verify all dependencies are installed
4. Try with a fresh clone of the repository

## See Also

- [Getting Started](Getting-Started) - Setup guide
- [Configuration](Configuration) - Config.typ reference
- [Build System](Build-System) - Build.py usage
- [Advanced Usage](Advanced-Usage) - Customization
