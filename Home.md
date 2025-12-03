# Noteworthy

**A powerful Typst framework for creating beautiful, themed educational documents.**

[![Typst](https://img.shields.io/badge/Typst-0.12%2B-239DAD?logo=typst)](https://typst.app/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## What is Noteworthy?

**Noteworthy** is not just a template—it's a comprehensive **framework** for building educational textbooks, lecture notes, and technical documentation with Typst. It provides a complete ecosystem of tools, themes, and components that work together seamlessly.

### Framework Components

- **Theme System**: 13+ pre-built color schemes with easy customization
- **Content Block Library**: Pre-styled components for definitions, theorems, examples, proofs, and solutions
- **Plotting Engine**: Advanced 2D/3D plotting, vector diagrams, and geometric constructions
- **Document Structure**: Automated table of contents, chapter covers, and page headers
- **Configuration Layer**: Centralized `config.typ` for complete control
- **Build System**: Incremental compilation with automatic PDF merging

## Key Features

- **Theme-Driven Design**: Switch between 13+ themes instantly
- **Modular Architecture**: Import only what you need
- **Rich Typography**: Beautiful math typesetting with custom snippets
- **Extensible**: Add custom blocks, themes, and plotting functions
- **Production-Ready**: Used for real educational materials
- **Incremental Build**: Compile sections individually, merge automatically

## Documentation

- **[Getting Started](Getting-Started)** - Installation and quick start guide
- **[Configuration](Configuration)** - Configure your document with config.typ
- **[Content Blocks](Content-Blocks)** - Available content blocks and usage
- **[Plotting Reference](Plotting-Reference)** - Complete plotting function reference
- **[Themes](Themes)** - Available themes and customization
- **[Build System](Build-System)** - Build script usage and options
- **[Advanced Usage](Advanced-Usage)** - Extending the framework
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

## Quick Example

```typst
#import "templates/templater.typ": *

= Vectors

#definition("Vector")[
  A *vector* is a quantity with both magnitude and direction.
]

#example("Calculate Magnitude")[
  Find $|vec(v)|$ where $vec(v) = angle.l 3, 4 angle.r$.
]

#solution[
  Using the Pythagorean theorem:
  $ |vec(v)| = sqrt(3^2 + 4^2) = sqrt(25) = 5 $
]

// Visualize the vector
#combi-plot({
  draw-vec((0, 0), (3, 4), label: $vec(v)$)
  draw-vec-comps((3, 4), label-x: "3", label-y: "4")
})
```

## Framework Philosophy

Noteworthy follows these principles:

1. **Modularity**: Use only what you need
2. **Consistency**: Unified theming across all components
3. **Extensibility**: Easy to add custom components
4. **Simplicity**: Configuration over code
5. **Beauty**: Professional aesthetics by default

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License - See [LICENSE](LICENSE) for details.

## Acknowledgments

Built with:
- [Typst](https://typst.app/) - The typesetting system
- [CeTZ](https://github.com/cetz-package/cetz) - Drawing library
- [CeTZ-Plot](https://github.com/cetz-package/cetz-plot) - Plotting extension

## Contact

Created by [Sihoo Lee](https://github.com/sihooleebd) & Hojun Lee

---

**Noteworthy** - *A framework for noteworthy educational documents.*
