# Sfera UI
Building reusable user interfaces while experiment with different frameworks.

# Design System

[penpot](https://penpot.app/) will be utilised to come up with designs of the user interfaces 

## Colour Swatches

The aim is to have well defined colours to be used in the design system. The following colours can be obtained by uploading [Penpot Colour Palette](designs/colour-palette.penpot) in your  Penpot workspace, pressing on Assets and press on publish. If more colours are to be utilised it is recommended to keep [Penpot Colour Palette](designs/colour-palette.penpot) updated.

![colour swatches](designs/colour-palette.png)

## Creating a Design System

The colour palette is the starting point of the design system. For background, see [Penpot for Design Systems 101](https://penpot.app/blog/penpot-for-design-systems-101/). To extend the design system in Penpot:

1. Import and publish the colour palette as described above, then connect it as a library to the file being designed.
2. Define the remaining foundations, such as typography and spacing, before drawing components.
3. Build reusable components from those foundations. Use the library colours rather than typing in colour values, so that a palette change reaches every component.
4. Export the file as `.penpot` to `designs/`, together with a `.png` preview, and add both to this README. `.penpot` files are binary and cannot be merged, so avoid editing the same design in parallel pull requests.

# Documentation

[docusaurus](https://docusaurus.io/docs) will be utilised for documentation

# Development Lifecycle

```mermaid
flowchart TD
    D[Design]
    C[Code]
    T[Test]
    DOC[Docs]
    PR[Pull Request]

    D --> C
    C --> T
    T --> DOC
    DOC --> PR
    PR --> D
```
