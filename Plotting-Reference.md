# Plotting Reference

Complete reference for all plotting functions in the Noteworthy framework.

## Plot Types

### rect-plot

Standard 2D Cartesian plot with axes.

```typst
#rect-plot(
  x-domain: (-5, 5),
  y-domain: (-5, 5),
  {
    point((0, 0), "O")
    plot-function(x => x*x)
  }
)
```

**Parameters:**
- `x-domain`: Tuple of (min, max) for x-axis
- `y-domain`: Tuple of (min, max) for y-axis
- Content block: Drawing commands

### polar-plot

Polar coordinate plot.

```typst
#polar-plot(
  radius: 5,
  {
    plot-function(t => 2 * calc.sin(3*t), type: "polar")
  }
)
```

**Parameters:**
- `radius`: Maximum radius to display
- Content block: Drawing commands

### combi-plot

Blank canvas for custom diagrams (no axes).

```typst
#combi-plot({
  draw-boxes(3, (2, 1, 3))
  draw-vec((0, 0), (2, 3), label: $vec(v)$)
})
```

**Parameters:**
- Content block: Drawing commands

### space-plot

Creates a 3D coordinate system.

```typst
#space-plot(
  view: (x: -70deg, z: 30deg),
  {
    draw-vec((0, 0, 0), (1, 2, 3), label: $vec(v)$)
    point((1, 2, 3), "P")
  }
)
```

**Parameters:**
- `view`: Dictionary with `x` and `z` rotation angles
- Content block: Drawing commands (must use 3D coordinates)

---

## Geometry Module

### point

Draws a labeled point in 2D or 3D.

```typst
#rect-plot({
  point((1, 2), "A", pos: "north")
  point((3, 1), "B", color: red)
})
```

**Parameters:**
- First: Coordinates `(x, y)` or `(x, y, z)`
- Second: Label text
- `pos`: Label position (north, south, east, west, etc.)
- `color`: Point and label color

### add-polygon

Draws a polygon with optional fill and label.

```typst
#rect-plot({
  add-polygon(
    ((0, 0), (2, 0), (1, 2)),
    fill: blue.transparentize(80%),
    label: "Triangle"
  )
})
```

**Parameters:**
- First: Array of vertex coordinates
- `fill`: Fill color (use `.transparentize()` for transparency)
- `label`: Optional label for the polygon
- `stroke`: Stroke color (optional)

### add-angle

Draws an angle arc between two rays.

```typst
#rect-plot({
  add-angle((0, 0), 0deg, 45deg, $alpha$, radius: 1)
})
```

**Parameters:**
- First: Center point
- Second: Start angle
- Third: End angle
- Fourth: Label
- `radius`: Arc radius

### add-right-angle

Draws a right angle marker.

```typst
#rect-plot({
  add-right-angle((0, 0), 0deg, radius: 0.3)
})
```

**Parameters:**
- First: Vertex point
- Second: Angle orientation
- `radius`: Size of the marker

### add-xy-axes

Draws a rotated local coordinate system.

```typst
#rect-plot({
  add-xy-axes(30deg, scale: 2)
})
```

**Parameters:**
- First: Rotation angle
- `scale`: Axis length multiplier

---

## Vector Module

### draw-vec

Draws a vector arrow from start to end.

```typst
#combi-plot({
  draw-vec((0, 0), (2, 3), label: $vec(v)$)
})
```

**Parameters:**
- First: Start point (x, y) or (x, y, z)
- Second: End point (x, y) or (x, y, z)
- `label`: Vector label (positioned at midpoint)
- `color`: Arrow color

### draw-vec-comps

Visualizes vector components with dashed lines.

```typst
#combi-plot({
  draw-vec-comps((2, 3), label-x: "2", label-y: "3")
})
```

**Parameters:**
- First: Vector endpoint (assumes start at origin)
- `label-x`: X-component label
- `label-y`: Y-component label
- `label-z`: Z-component label (for 3D)

### draw-vec-sum

Visualizes vector addition (parallelogram or tip-to-tail).

```typst
#combi-plot({
  draw-vec-sum((2, 0), (1, 2), mode: "parallelogram")
})
```

**Parameters:**
- First: First vector
- Second: Second vector
- `mode`: "parallelogram" or "tip-to-tail"
- `show-result`: Show the resultant vector (default: true)

### draw-vec-proj

Visualizes vector projection of vec-a onto vec-b.

```typst
#combi-plot({
  draw-vec-proj(
    vec-a: (2, 3),
    vec-b: (4, 0)
  )
})
```

**Parameters:**
- `vec-a`: Vector to project
- `vec-b`: Vector to project onto
- Shows both vectors and the projection with dashed line

---

## Grapher Module

### plot-function

Plots mathematical functions.

```typst
#rect-plot({
  // Cartesian: y = f(x)
  plot-function(x => x*x, type: "y=x")
  
  // Parametric: (x(t), y(t))
  plot-function(
    t => (calc.cos(t), calc.sin(t)),
    type: "parametric",
    domain: (0, 2*calc.pi)
  )
  
  // Polar: r(theta)
  plot-function(
    t => 1 + calc.cos(t),
    type: "polar",
    domain: (0, 2*calc.pi)
  )
})
```

**Parameters:**
- First: Function (lambda expression)
- `type`: "y=x", "parametric", or "polar"
- `domain`: Tuple of (min, max) for the parameter
- `samples`: Number of sample points (default: 100)
- `color`: Line color
- `stroke`: Stroke style

---

## Combinatorics Module

### draw-boxes

Draws boxes with items (stars and bars visualization).

```typst
#combi-plot({
  draw-boxes(3, (2, 1, 3))  // 3 boxes with 2, 1, 3 items
})
```

**Parameters:**
- First: Number of boxes
- Second: Array of item counts per box

### draw-linear

Draws items arranged linearly.

```typst
#combi-plot({
  draw-linear(("A", "B", "C", "D"))
})
```

**Parameters:**
- First: Array of item labels
- `spacing`: Space between items (optional)

### draw-circular

Draws items arranged in a circle.

```typst
#combi-plot({
  draw-circular(("A", "B", "C", "D"), radius: 2)
})
```

**Parameters:**
- First: Array of item labels
- `radius`: Circle radius

---

## Table Module

### table-plot

Creates a themed table.

```typst
#table-plot(
  headers: ("Name", "Value", "Unit"),
  data: (
    ("Mass", "10", "kg"),
    ("Velocity", "5", "m/s"),
  )
)
```

**Parameters:**
- `headers`: Array of header labels
- `data`: Array of arrays (rows of data)

### compact-table

Creates a compact table without headers.

```typst
#compact-table(
  (
    ("A", "1"),
    ("B", "2"),
  )
)
```

**Parameters:**
- First: Array of arrays (rows of data)

### value-table

Creates a two-column key-value table.

```typst
#value-table(
  ("Parameter", "Value"),
  ("Mass", "10 kg"),
  ("Velocity", "5 m/s"),
)
```

**Parameters:**
- First: Header tuple (key name, value name)
- Remaining: Pairs of (key, value)

### grid-table

Creates a grid-style table for matrices or arrays.

```typst
#grid-table(
  (
    (1, 2, 3),
    (4, 5, 6),
    (7, 8, 9),
  )
)
```

**Parameters:**
- First: 2D array of values

---

## Complete Example

```typst
#import "/templates/templater.typ": *

= Vector Analysis

#example("Vector Addition")[
  Given $vec(a) = angle.l 2, 1 angle.r$ and
  $vec(b) = angle.l 1, 3 angle.r$, find $vec(a) + vec(b)$.
]

#solution[
  Visualizing the addition:
  
  #combi-plot({
    // Draw individual vectors
    draw-vec((0, 0), (2, 1), label: $vec(a)$)
    draw-vec((0, 0), (1, 3), label: $vec(b)$)
    
    // Show parallelogram method
    draw-vec-sum((2, 1), (1, 3), mode: "parallelogram")
  })
  
  Therefore: $vec(a) + vec(b) = angle.l 3, 4 angle.r$
]

#example("3D Vector")[
  Visualize the vector $vec(v) = angle.l 1, 2, 3 angle.r$.
]

#solution[
  #space-plot(
    view: (x: -70deg, z: 30deg),
    {
      draw-vec((0, 0, 0), (1, 2, 3), label: $vec(v)$)
      draw-vec-comps((1, 2, 3), label-x: "1", label-y: "2", label-z: "3")
      point((1, 2, 3), "P")
    }
  )
]
```

## Tips for Plotting

1. **Choose the right plot type**: Use `rect-plot` for graphs, `combi-plot` for diagrams, `space-plot` for 3D
2. **Set appropriate domains**: Ensure your domain captures the interesting parts of the function
3. **Use transparency**: For overlapping shapes, use `.transparentize(80%)`
4. **Label thoughtfully**: Place labels where they don't obscure the visualization
5. **Consistent colors**: Use theme colors for consistency

## See Also

- [Content Blocks](Content-Blocks) - Combine plots with examples and solutions
- [Themes](Themes) - Plot colors are theme-aware
- [Advanced Usage](Advanced-Usage) - Creating custom plotting functions
