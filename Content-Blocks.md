# Content Blocks

Pre-styled content blocks for structuring educational documents.

## Overview

Noteworthy provides a comprehensive library of themed content blocks for educational writing. All blocks automatically adapt to your selected theme and provide consistent styling throughout your document.

## Available Blocks

### Definition Block

Use for formal definitions of terms and concepts.

```typst
#definition("Vector")[
  A *vector* is a quantity with both magnitude and direction.
]
```

**Parameters:**
- First argument: Title of the definition
- Content block: The definition text

### Theorem Block

Use for mathematical theorems and formal statements.

```typst
#theorem("Pythagorean Theorem")[
  In a right triangle, $a^2 + b^2 = c^2$, where $c$ is the hypotenuse.
]
```

**Parameters:**
- First argument: Name of the theorem
- Content block: The theorem statement

### Proof Block

Use for mathematical proofs.

```typst
#proof[
  Assume $a$ and $b$ are the legs of a right triangle.
  
  By construction, we can show...
  
  Therefore, $a^2 + b^2 = c^2$.
]
```

**Parameters:**
- Content block: The proof steps

**Note:** The proof block automatically includes a QED symbol at the end.

### Example Block

Use for worked examples and illustrations.

```typst
#example("Calculate Magnitude")[
  Find $|vec(v)|$ where $vec(v) = angle.l 3, 4 angle.r$.
]
```

**Parameters:**
- First argument: Title/description of the example
- Content block: The example content

### Solution Block

Use for solutions to examples and exercises.

```typst
#solution[
  Using the Pythagorean theorem:
  $ |vec(v)| = sqrt(3^2 + 4^2) = sqrt(25) = 5 $
]
```

**Parameters:**
- Content block: The solution steps

**Note:** Solution blocks can be hidden globally using `show-solution = false` in `config.typ`.

### Note Block

Use for important notes, remarks, and observations.

```typst
#note[
  This property only holds when the vectors are in Euclidean space.
]
```

**Parameters:**
- Content block: The note text

### Notation Block

Use for introducing notation and conventions.

```typst
#notation[
  We denote the set of real numbers by $bb(R)$ and the set of
  complex numbers by $bb(C)$.
]
```

**Parameters:**
- Content block: The notation explanation

### Analysis Block

Use for detailed analysis and discussion of concepts.

```typst
#analysis[
  The behavior of this function changes dramatically at $x = 0$.
  We can observe that as $x arrow 0^+$, the function approaches
  infinity, while as $x arrow 0^-$, it approaches negative infinity.
]
```

**Parameters:**
- Content block: The analysis text

### Equation Block

Use for important numbered equations.

```typst
#equation("Quadratic Formula")[
  $ x = frac(-b plus.minus sqrt(b^2 - 4a c), 2a) $
]
```

**Parameters:**
- First argument: Name/description of the equation
- Content block: The equation

## Block Styling

All blocks automatically inherit styling from your selected theme. Each theme defines:

- **Fill color**: Background color of the block
- **Stroke color**: Border color
- **Title**: Default title text (can be overridden per theme in config.typ)

## Complete Example

```typst
#import "/templates/templater.typ": *

= Quadratic Equations

#definition("Quadratic Equation")[
  A *quadratic equation* is an equation of the form:
  $ a x^2 + b x + c = 0 $
  where $a != 0$.
]

#theorem("Discriminant")[
  The discriminant $Delta = b^2 - 4a c$ determines the nature of the roots:
  - If $Delta > 0$: two distinct real roots
  - If $Delta = 0$: one repeated real root
  - If $Delta < 0$: two complex conjugate roots
]

#proof[
  We can complete the square to derive the quadratic formula.
  
  Starting with $a x^2 + b x + c = 0$, divide by $a$:
  $ x^2 + b/a x + c/a = 0 $
  
  Complete the square:
  $ (x + b/(2a))^2 = b^2/(4a^2) - c/a $
  
  Simplifying the right side gives us the discriminant over $4a^2$.
  Therefore, the nature of the roots depends on the sign of $Delta$.
]

#example("Solve a Quadratic Equation")[
  Solve $x^2 - 5x + 6 = 0$.
]

#solution[
  Using the quadratic formula with $a=1$, $b=-5$, $c=6$:
  
  $ Delta = (-5)^2 - 4(1)(6) = 25 - 24 = 1 $
  
  Since $Delta > 0$, there are two distinct real roots:
  
  $ x = frac(5 plus.minus sqrt(1), 2) = frac(5 plus.minus 1, 2) $
  
  Therefore: $x = 3$ or $x = 2$.
]

#note[
  We can verify: $(x-2)(x-3) = x^2 - 5x + 6$.
]
```

## Nested Blocks

Blocks can be nested, but use sparingly for clarity:

```typst
#theorem("Main Result")[
  The following holds for all $x in bb(R)$:
  $ f(x) = x^2 $
  
  #note[
    This assumes we're working in Euclidean space.
  ]
]
```

## Customizing Block Titles

Block titles can be customized in `config.typ`:

```typst
#let definition-text = "Definition"
#let theorem-text = "Theorem"
#let example-text = "Example"
// etc.
```

For language localization:

```typst
// Korean
#let definition-text = "정의"
#let theorem-text = "정리"
#let example-text = "예제"
#let solution-text = "풀이"
```

## Best Practices

1. **Use appropriate blocks**: Choose the block type that matches your content
2. **Provide titles**: Give descriptive titles to definitions, theorems, and examples
3. **Keep blocks focused**: One concept per block
4. **Consistent formatting**: Use the same block types for similar content
5. **Don't overuse**: Not every paragraph needs a block

## See Also

- [Configuration](Configuration) - Customize block labels
- [Themes](Themes) - Block styling per theme
- [Getting Started](Getting-Started) - Basic usage examples
