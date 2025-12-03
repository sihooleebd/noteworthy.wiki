# Advanced Usage

Learn how to extend and customize the Noteworthy framework.

## Extending Block Types

### Creating Custom Blocks

Add new content block types to match your document needs.

#### Step 1: Define Block in Theme

In `config.typ`, add your block to the theme:

```typst
#let scheme-custom = (
  // ... other theme properties
  blocks: (
    // ... existing blocks
    lemma: (fill: rgb("#2a2a3e"), stroke: rgb("#ff79c6"), title: "Lemma"),
    corollary: (fill: rgb("#2a2a3e"), stroke: rgb("#50fa7b"), title: "Corollary"),
    remark: (fill: rgb("#2a2a3e"), stroke: rgb("#ffb86c"), title: "Remark"),
  ),
)
```

#### Step 2: Create Block Function

In `templates/layouts/blocks.typ`:

```typst
#let create-lemma = create-block.with((
  fill: rgb("#2a2a3e"),
  stroke: rgb("#ff79c6"),
  title: "Lemma",
))

#let create-corollary = create-block.with((
  fill: rgb("#2a2a3e"),
  stroke: rgb("#50fa7b"),
  title: "Corollary",
))
```

#### Step 3: Export in Templater

In `templates/templater.typ`:

```typst
// Import the blocks module
#import "layouts/blocks.typ" as blocks

// Export custom blocks
#let lemma = blocks.create-lemma.with(active-theme.blocks.lemma)
#let corollary = blocks.create-corollary.with(active-theme.blocks.corollary)
```

#### Step 4: Use in Content

```typst
#import "/templates/templater.typ": *

#lemma("Fundamental Lemma")[
  If $a > b$ and $b > c$, then $a > c$.
]

#corollary[
  This implies that the relation is transitive.
]
```

## Custom Plotting Functions

### Creating New Plot Types

Add specialized plotting functions for your domain.

#### Example: Phase Diagram Plot

Create `templates/plots/phasediagram.typ`:

```typst
#import "@preview/cetz:0.2.2"

#let phase-plot(width: 10, height: 8, content) = {
  cetz.canvas(length: 1cm, {
    import cetz.draw: *
    
    // Set up phase space
    scale(x: width/10, y: height/10)
    
    // Custom axes for phase diagrams
    line((-5, 0), (5, 0), mark: (end: ">"))
    line((0, -4), (0, 4), mark: (end: ">"))
    
    content
  })
}
```

Export in `templater.typ`:

```typst
#import "plots/phasediagram.typ": phase-plot
```

Use in content:

```typst
#phase-plot({
  // Your phase diagram drawing
  line((0, 0), (2, 3))
  circle((1, 1), radius: 0.5)
})
```

## Conditional Content

### Solution Visibility

Control which content appears based on configuration:

```typst
#if show-solution [
  This content only appears when solutions are enabled.
]
```

In `config.typ`:

```typst
#let show-solution = true  // Show solutions
```

### Advanced Conditional Logic

```typst
#if display-mode == "print" [
  Grayscale version of the diagram.
] else [
  Full color version of the diagram.
]
```

### Conditional Blocks

```typst
#let advanced-mode = true

#if advanced-mode [
  #note[
    Advanced: This section uses concepts from differential geometry.
  ]
]
```

## Custom Math Snippets

### Defining Shortcuts

In `config.typ`:

```typst
// Vector notation
#let vec(x) = $arrow(#x)$
#let uvec(x) = $hat(#x)$

// Number sets
#let RR = $bb(R)$
#let CC = $bb(C)$
#let ZZ = $bb(Z)$
#let NN = $bb(N)$
#let QQ = $bb(Q)$

// Operations
#let norm(x) = $||#x||$
#let abs(x) = $|#x|$
#let ip(x, y) = $angle.l #x, #y angle.r$  // Inner product

// Calculus
#let dd = $dif$
#let pdv(f, x) = $frac(partial #f, partial #x)$
#let dv(f, x) = $frac(dif #f, dif #x)$

// Probability
#let Prob(x) = $PP(#x)$
#let Exp(x) = $EE[#x]$
#let Var(x) = $"Var"(#x)$
```

Usage:

```typst
Let $vec(v) in RR^3$ with $norm(vec(v)) = 1$.

The derivative is $dv(f, x) = 2x$.

For random variable $X$, $Exp(X) = mu$ and $Var(X) = sigma^2$.
```

## Multi-Language Support

### Custom Labels

For Korean documents:

```typst
#let chapter-name = "장"
#let section-name = "절"
#let definition-text = "정의"
#let theorem-text = "정리"
#let proof-text = "증명"
#let example-text = "예제"
#let solution-text = "풀이"
#let note-text = "참고"
```

For Spanish documents:

```typst
#let chapter-name = "Capítulo"
#let section-name = "Sección"
#let definition-text = "Definición"
#let theorem-text = "Teorema"
#let proof-text = "Demostración"
#let example-text = "Ejemplo"
#let solution-text = "Solución"
#let note-text = "Nota"
```

## Framework Philosophy

Noteworthy is built on these core principles:

### 1. Modularity

Import only what you need:

```typst
// Minimal import
#import "/templates/layouts/blocks.typ": definition, theorem

// Full framework
#import "/templates/templater.typ": *
```

### 2. Consistency

All components use the same theme:

- Blocks inherit theme colors
- Plots use theme.plot colors
- Text uses theme text colors

### 3. Extensibility

Easy to add new features:

- New block types: Add to blocks dictionary
- New plots: Create new function, export in templater
- New themes: Define color scheme in config

### 4. Configuration Over Code

Prefer configuration to modification:

- Change theme in config.typ, not in template files
- Define structure in hierarchy, not in content files
- Set options in config, not hardcoded

### 5. Beauty by Default

Every component is styled:

- No unstyled content blocks
- Consistent spacing and typography
- Professional appearance out of the box

## Modifying Core Templates

### When to Modify

Only modify core templates when:

1. Adding framework-wide features
2. Fixing bugs
3. Creating reusable components

For document-specific changes, use configuration instead.

### Safe Modification Areas

**Recommended to modify:**
- `config.typ` - Your configuration
- Content files in `content/` - Your content
- Custom theme definitions

**Modify with caution:**
- `templates/layouts/blocks.typ` - Adding new block types
- `templates/plots/` - Adding new plot functions
- `templates/default-schemes.typ` - Adding new themes

**Avoid modifying:**
- `templates/parser.typ` - Core document orchestration
- `templates/templater.typ` - Export system (only add exports)

## Advanced Theme Techniques

### Theme Inheritance

Base your theme on an existing one:

```typst
#import "templates/default-schemes.typ": scheme-nord

#let scheme-mynord = scheme-nord

// Customize specific elements
#scheme-mynord.text-accent = rgb("#ff0000")
#scheme-mynord.blocks.definition.stroke = rgb("#00ff00")
```

### Dynamic Theming

Switch themes based on context:

```typst
#let theme = if final-version { "print" } else { "rose-pine" }
#let display-mode = theme
```

## Tips and Best Practices

### 1. Start Simple

Begin with default components, extend as needed:

```typst
// Good: Start here
#definition("Term")[Content]

// Later: Add custom blocks when needed
#lemma("Helper")[Content]
```

### 2. Organize Content

Follow a consistent structure:

```
content/
├── chapter 01/
│   ├── 01.01.typ  # Introduction
│   ├── 01.02.typ  # Basic Concepts
│   └── 01.03.typ  # Applications
└── chapter 02/
    ├── 02.01.typ  # Advanced Theory
    └── 02.02.typ  # Case Studies
```

### 3. Use Named Parameters

Makes code more readable:

```typst
// Better
#rect-plot(
  x-domain: (-5, 5),
  y-domain: (-5, 5),
  { /* content */ }
)

// Avoid
#rect-plot((-5, 5), (-5, 5), { /* content */ })
```

### 4. Preview Often

Use watch mode for rapid iteration:

```bash
typst watch renderer.typ --input target=01.01 preview.pdf
```

### 5. Version Control

Track important files:

```bash
git add config.typ
git add content/
git commit -m "Updated chapter 1 examples"
```

### 6. Test Before Committing

Always test full build:

```bash
python3 build.py
```

### 7. Document Custom Features

Add comments for custom code:

```typst
// Custom block for code examples
#let code-example(title, content) = {
  // Implementation
}
```

## See Also

- [Configuration](Configuration) - Framework configuration
- [Themes](Themes) - Creating custom themes
- [Content Blocks](Content-Blocks) - Using blocks
- [Plotting Reference](Plotting-Reference) - Plotting functions
