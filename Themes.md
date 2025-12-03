# Themes

Comprehensive guide to the Noteworthy theme system.

## Overview

Noteworthy includes 13+ pre-built color schemes that provide consistent styling across all framework components. Themes control colors for:

- Page background
- Text (body, headings, accents, muted)
- Content blocks (definition, theorem, proof, etc.)
- Plots and visualizations
- Tables

## Available Themes

### rose-pine (Default)

Warm, cozy aesthetic with muted purple and pink tones.

- Perfect for: Late-night study sessions
- Mood: Warm, comfortable, elegant

### nord

Cool Nordic palette with blue and gray tones.

- Perfect for: Clean, professional documents
- Mood: Cool, calm, minimalist

### dracula

Vivid purple theme with high contrast.

- Perfect for: Eye-catching presentations
- Mood: Vibrant, energetic, modern

### gruvbox

Retro warm palette with earthy tones.

- Perfect for: Vintage-style documents
- Mood: Warm, nostalgic, comfortable

### tokyo-night

Neon night theme with blue and purple accents.

- Perfect for: Modern tech aesthetics
- Mood: Sleek, futuristic, cool

### catppuccin-mocha

Dark variant of Catppuccin with pastel accents.

- Perfect for: Soft, easy-on-eyes reading
- Mood: Gentle, cozy, modern

### catppuccin-latte

Light variant of Catppuccin with warm tones.

- Perfect for: Daytime reading, printable documents
- Mood: Bright, cheerful, clean

### solarized-dark

Dark variant of the famous Solarized palette.

- Perfect for: Balanced contrast, eye comfort
- Mood: Professional, timeless

### solarized-light

Light variant of the Solarized palette.

- Perfect for: High readability, printing
- Mood: Clean, professional, classic

### everforest

Natural green theme inspired by forests.

- Perfect for: Biology, environmental science materials
- Mood: Natural, calm, organic

### moonlight

Deep blue theme with purple highlights.

- Perfect for: Astronomy, physics documents
- Mood: Mysterious, elegant, deep

### dark

Simple high-contrast dark theme.

- Perfect for: Maximum readability in low light
- Mood: Minimal, functional, stark

### light

Clean white background with dark text.

- Perfect for: Printing, traditional documents
- Mood: Classic, professional, simple

### print

Optimized for physical printing with minimal colors.

- Perfect for: Black and white printing
- Mood: Economic, traditional, practical

## Switching Themes

Change theme in `config.typ`:

```typst
#let display-mode = "nord"
```

Then rebuild your document:

```bash
python3 build.py
```

## Theme Structure

Each theme is defined as a dictionary with the following structure:

```typst
#let scheme-example = (
  // Page and text colors
  page-fill: rgb("#1a1b26"),      // Background color
  text-main: rgb("#c0caf5"),      // Body text
  text-heading: rgb("#7aa2f7"),   // Section headings
  text-accent: rgb("#bb9af7"),    // Highlighted text
  text-muted: rgb("#565f89"),     // Secondary text
  
  // Plot colors
  plot: (
    stroke: rgb("#7dcfff"),       // Plot lines
    highlight: rgb("#bb9af7"),    // Accent elements
    grid: rgb("#414868"),         // Grid lines
    bg: none,                     // Plot background (or color)
  ),
  
  // Content block styles
  blocks: (
    definition: (
      fill: rgb("#283457"),
      stroke: rgb("#7aa2f7"),
      title: "Definition"
    ),
    theorem: (
      fill: rgb("#2d3f5f"),
      stroke: rgb("#82aaff"),
      title: "Theorem"
    ),
    proof: (
      fill: rgb("#1f2335"),
      stroke: rgb("#565f89"),
      title: "Proof"
    ),
    example: (
      fill: rgb("#2a2f3a"),
      stroke: rgb("#73daca"),
      title: "Example"
    ),
    solution: (
      fill: rgb("#1a1b26"),
      stroke: rgb("#9ece6a"),
      title: "Solution"
    ),
    note: (
      fill: rgb("#2a2a3e"),
      stroke: rgb("#f7768e"),
      title: "Note"
    ),
    notation: (
      fill: rgb("#252535"),
      stroke: rgb("#e0af68"),
      title: "Notation"
    ),
    analysis: (
      fill: rgb("#1e1e2e"),
      stroke: rgb("#cba6f7"),
      title: "Analysis"
    ),
    equation: (
      fill: rgb("#1a1b26"),
      stroke: rgb("#7aa2f7"),
      title: "Equation"
    ),
  ),
)
```

## Creating Custom Themes

### Step 1: Define Your Theme

Add your theme to `config.typ`:

```typst
#let scheme-mytheme = (
  page-fill: rgb("#your-bg-color"),
  text-main: rgb("#your-text-color"),
  text-heading: rgb("#your-heading-color"),
  text-accent: rgb("#your-accent-color"),
  text-muted: rgb("#your-muted-color"),
  
  plot: (
    stroke: rgb("#plot-line-color"),
    highlight: rgb("#plot-highlight-color"),
    grid: rgb("#grid-color"),
    bg: none,  // or rgb("#plot-background")
  ),
  
  blocks: (
    definition: (fill: rgb("#..."), stroke: rgb("#..."), title: "Definition"),
    theorem: (fill: rgb("#..."), stroke: rgb("#..."), title: "Theorem"),
    proof: (fill: rgb("#..."), stroke: rgb("#..."), title: "Proof"),
    example: (fill: rgb("#..."), stroke: rgb("#..."), title: "Example"),
    solution: (fill: rgb("#..."), stroke: rgb("#..."), title: "Solution"),
    note: (fill: rgb("#..."), stroke: rgb("#..."), title: "Note"),
    notation: (fill: rgb("#..."), stroke: rgb("#..."), title: "Notation"),
    analysis: (fill: rgb("#..."), stroke: rgb("#..."), title: "Analysis"),
    equation: (fill: rgb("#..."), stroke: rgb("#..."), title: "Equation"),
  ),
)
```

### Step 2: Register Your Theme

Add it to the colorschemes dictionary in `config.typ`:

```typst
#let colorschemes = (
  "mytheme": scheme-mytheme,
  // ... other themes
)
```

### Step 3: Use Your Theme

```typst
#let display-mode = "mytheme"
```

## Color Selection Tips

1. **Contrast**: Ensure sufficient contrast between text and background
2. **Consistency**: Use a cohesive color palette
3. **Purpose**: Different blocks should have visually distinct colors
4. **Accessibility**: Consider color-blind friendly palettes
5. **Testing**: View your theme in different lighting conditions

### Recommended Tools

- [Coolors.co](https://coolors.co/) - Color palette generator
- [Adobe Color](https://color.adobe.com/) - Color wheel and harmony rules
- [Contrast Checker](https://webaim.org/resources/contrastchecker/) - WCAG contrast verification

## Partial Theme Customization

You can base your theme on an existing one and modify specific parts:

```typst
#import "templates/default-schemes.typ": *

#let scheme-mynord = scheme-nord
#scheme-mynord.blocks.definition.stroke = rgb("#ff0000")  // Red definition borders
#scheme-mynord.text-accent = rgb("#00ff00")  // Green accents
```

## Theme Best Practices

1. **Start with existing themes**: Modify rather than create from scratch
2. **Maintain consistency**: Use the same colors across similar elements
3. **Test with content**: Apply your theme to actual document content
4. **Consider printing**: If printing, test theme in grayscale
5. **Document your choices**: Comment why you chose specific colors

## Troubleshooting Themes

**Issue**: Theme changes don't apply  
**Solution**: Clear Typst cache: `typst compile --clear-cache`

**Issue**: Colors look different on screen vs. print  
**Solution**: Use the `print` theme or create a print-optimized variant

**Issue**: Text is hard to read  
**Solution**: Check contrast ratios, adjust text colors

**Issue**: Blocks are too similar  
**Solution**: Ensure each block type has distinct stroke colors

## Example: Creating a Custom Academic Theme

```typst
// Academic theme: professional blue and gray
#let scheme-academic = (
  page-fill: rgb("#ffffff"),
  text-main: rgb("#000000"),
  text-heading: rgb("#1a365d"),
  text-accent: rgb("#2563eb"),
  text-muted: rgb("#64748b"),
  
  plot: (
    stroke: rgb("#2563eb"),
    highlight: rgb("#dc2626"),
    grid: rgb("#e2e8f0"),
    bg: rgb("#f8fafc"),
  ),
  
  blocks: (
    definition: (fill: rgb("#eff6ff"), stroke: rgb("#2563eb"), title: "Definition"),
    theorem: (fill: rgb("#fef3c7"), stroke: rgb("#d97706"), title: "Theorem"),
    proof: (fill: rgb("#f0fdf4"), stroke: rgb("#16a34a"), title: "Proof"),
    example: (fill: rgb("#faf5ff"), stroke: rgb("#9333ea"), title: "Example"),
    solution: (fill: rgb("#ecfeff"), stroke: rgb("#06b6d4"), title: "Solution"),
    note: (fill: rgb("#fef2f2"), stroke: rgb("#dc2626"), title: "Note"),
    notation: (fill: rgb("#fff7ed"), stroke: rgb("#ea580c"), title: "Notation"),
    analysis: (fill: rgb("#f5f3ff"), stroke: rgb("#7c3aed"), title: "Analysis"),
    equation: (fill: rgb("#f0f9ff"), stroke: rgb("#0284c7"), title: "Equation"),
  ),
)

#let colorschemes.academic = scheme-academic
#let display-mode = "academic"
```

## See Also

- [Configuration](Configuration) - Set theme in config.typ
- [Content Blocks](Content-Blocks) - How blocks use theme colors
- [Plotting Reference](Plotting-Reference) - How plots use theme colors
