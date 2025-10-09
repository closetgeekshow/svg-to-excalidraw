# Codebase Analysis: svg-to-excalidraw

## Overview
**svg-to-excalidraw** is a TypeScript library that converts SVG graphics into Excalidraw's JSON format. It parses SVG elements and transforms them into Excalidraw drawing primitives (rectangles, ellipses, lines, paths).

---

## Tech Stack

### Core Technologies
- **TypeScript** - Primary language with strict mode enabled
- **Webpack** - Bundler producing both UMD and ESM outputs
- **Babel** - Transpilation with preset-env and TypeScript support

### Key Dependencies
- `gl-matrix` - Matrix transformations for SVG transforms
- `chroma-js` - Color manipulation and alpha channel handling
- `points-on-path` / `points-on-curve` - Path sampling for SVG paths
- `roughjs` - Excalidraw's hand-drawn style rendering
- `nanoid` - Unique ID generation
- `path-data-parser` - SVG path data parsing

### Development Tools
- ESLint + Prettier (using @excalidraw configs)
- TypeScript strict mode
- Conventional commits (commitlint)
- Husky for git hooks

---

## Architecture

### Entry Point Flow
```
src/index.ts → src/parser.ts → convert()
```

The main export is a single `convert()` function that takes an SVG string and returns:
```typescript
{
  hasErrors: boolean,
  errors: NodeListOf<Element> | null,
  content: any // Excalidraw JSON
}
```

### Core Processing Pipeline

#### 1. Parse SVG (`parser.ts`)
- Uses DOMParser to parse SVG string into DOM
- Checks for parsing errors via `parsererror` elements
- Returns early if parsing fails

#### 2. Tree Walking (`walker.ts`)
- Creates TreeWalker with node validator
- Only accepts supported SVG tags
- Recursively walks SVG DOM tree
- Dispatches to element-specific handlers

#### 3. Element Conversion (`walker.ts` walkers object)
**Supported tags:** `svg`, `path`, `g`, `use`, `circle`, `ellipse`, `rect`, `polyline`, `polygon`

Each tag has a dedicated walker function that:
- Extracts element attributes
- Applies transformations
- Creates corresponding Excalidraw element
- Adds to scene
- Continues tree traversal

**Special handling:**
- `<g>` - Creates group context for child elements
- `<use>` - Resolves references and merges attributes

#### 4. Transform Processing (`transform.ts`)
- Converts SVG transform attributes to CSS transforms
- Builds transformation matrices using gl-matrix (mat4)
- Accumulates transforms from parent groups
- Applies transforms to element coordinates and dimensions

**Transform flow:**
```
SVG transform string → CSS transform → DOMMatrix → mat4 → applied to points
```

#### 5. Attribute Mapping (`attributes.ts`)
Maps SVG presentation attributes to Excalidraw properties:
- `stroke` → `strokeColor`
- `fill` → `backgroundColor`
- `stroke-width` → `strokeWidth`
- `opacity`, `stroke-opacity`, `fill-opacity` → handled with alpha channels
- Position/dimension attributes: `x`, `y`, `width`, `height`

Uses chroma-js for color conversions with alpha channels.

#### 6. Scene Building (`elements/ExcalidrawScene.ts`)
- Accumulates converted elements in array
- Outputs final Excalidraw JSON format with metadata:
  - `type: "excalidraw"`
  - `version: 2`
  - `source: "https://excalidraw.com"`
  - `elements: []`

---

## Directory Structure

```
src/
├── index.ts                  # Entry point (re-exports parser)
├── parser.ts                 # Main convert() function
├── walker.ts                 # Tree walking + element handlers
├── transform.ts              # SVG transform matrix handling
├── attributes.ts             # SVG attribute → Excalidraw mapping
├── types.ts                  # TypeScript type definitions
├── utils.ts                  # Helper utilities
└── elements/
    ├── ExcalidrawElement.ts  # Element factories (createExRect, etc.)
    ├── ExcalidrawScene.ts    # Scene container
    ├── Group.ts              # SVG group handling
    ├── index.ts              # Element exports
    ├── utils.ts              # Element utilities
    └── path/                 # Path-specific utilities

dev/
├── index.html                # Development test page
└── notes/                    # Development notes

dist/                         # Build output (generated)
├── bundle.js                 # UMD bundle
└── esm-bundle.js            # ES Module bundle

Configuration files:
├── package.json              # Dependencies and scripts
├── tsconfig.json             # TypeScript configuration
├── webpack.config.js         # Build configuration
├── .eslintrc.json           # Linting rules
├── .prettierignore          # Prettier ignore patterns
└── svg-to-excalidraw.d.ts   # Type definitions
```

---

## Key Patterns & Conventions

### 1. Element Creation Pattern
Each Excalidraw element type has a factory function:
```typescript
createExRect()    // Rectangle
createExEllipse() // Ellipse
createExLine()    // Line/polyline
createExDraw()    // Freehand path
```

All inherit from `createExElement()` which provides base properties:
- `id` - Unique identifier (nanoid)
- `seed` - Random integer for roughjs consistency
- `version` / `versionNonce` - For collaboration
- `strokeColor`, `backgroundColor`, `fillStyle`
- `strokeWidth`, `strokeStyle`, `strokeSharpness`
- `roughness`, `opacity`
- `x`, `y`, `width`, `height`, `angle`
- `groupIds`, `boundElementIds`
- `isDeleted`

### 2. Walker Pattern
The `walkers` object maps SVG tag names to handler functions:
```typescript
const walkers = {
  svg: (args: WalkerArgs) => { /* ... */ },
  rect: (args: WalkerArgs) => { /* ... */ },
  path: (args: WalkerArgs) => { /* ... */ },
  // ...
}
```

Each walker receives:
```typescript
type WalkerArgs = {
  root: Document;      // SVG document root
  tw: TreeWalker;      // Current tree walker
  scene: ExcalidrawScene;  // Scene to add elements to
  groups: Group[];     // Parent group stack
}
```

Walker responsibilities:
1. Extract element attributes
2. Apply transformations
3. Create Excalidraw element
4. Add to scene
5. Continue tree traversal (nextNode/nextSibling)

### 3. Transform Accumulation
Transforms are accumulated from parent groups down to leaf elements:
```typescript
getTransformMatrix(el, groups)
// Multiplies: group1.transform × group2.transform × ... × element.transform
```

This ensures nested transformations are correctly applied.

### 4. Coordinate System
- **Excalidraw uses relative coordinates** for line/draw points
- First point is at (0,0), others relative to it
- Element `x`, `y` represents the absolute position
- `width`, `height` calculated from point dimensions

Example:
```typescript
// SVG points: [[100, 200], [150, 250], [120, 280]]
// Excalidraw:
// x: 100, y: 200
// points: [[0, 0], [50, 50], [20, 80]]
```

### 5. Path Handling
SVG paths are converted to "draw" elements:
- Uses `points-on-path` to sample points along the path
- Handles fill rules:
  - **nonzero**: Uses winding order to determine holes (white fill)
  - **evenodd**: Alternating fill/hole based on crossing count
- Creates multiple grouped elements for complex paths with holes
- Each sub-path becomes a separate draw element

### 6. Group Handling
SVG `<g>` elements:
- Create new Group instance
- Push to groups stack
- Create new TreeWalker for children
- Pop from stack after processing
- Group IDs propagate to child elements

### 7. Use Element Resolution
SVG `<use>` elements:
- Resolve `href` or `xlink:href` to find definition
- Clone definition element
- Merge attributes (with special rules):
  - `x`, `y`, `width`, `height`, `href` always override
  - Other attributes only apply if not on definition
- Process in temporary scene
- Extract result and add to main scene

---

## Critical Developer Knowledge

### Getting Started

**Install dependencies:**
```bash
yarn install
```

**Build the project:**
```bash
yarn build          # One-time build
yarn build:watch    # Watch mode for development
```

**Development workflow:**
1. Run `yarn build:watch` in terminal
2. Open `dev/index.html` in browser
3. Upload SVG files to test conversion
4. Output appears in textarea (Excalidraw JSON)
5. Copy JSON and paste into Excalidraw

**Code quality checks:**
```bash
yarn test           # Run all checks (typecheck + eslint + prettier)
yarn test:typecheck # TypeScript type checking only
yarn test:code      # ESLint only
yarn test:other     # Prettier check only
yarn lint:write     # Auto-fix linting issues
yarn fix            # Fix code + other files
```

### Important Limitations

1. **No text support** - SVG `<text>` elements not implemented
2. **No rounded rectangles** - `rx`/`ry` attributes ignored (Excalidraw limitation at time of writing)
3. **Limited `<use>` support** - Some edge cases with attribute inheritance
4. **Path complexity** - Very complex paths may not convert perfectly
5. **No gradients/patterns** - Only solid colors supported
6. **No filters** - SVG filter effects not supported
7. **No animations** - Static conversion only
8. **Line element** - `<line>` tag walker is unimplemented

### Extending the Library

**To add a new SVG element type:**

1. Add tag to `SUPPORTED_TAGS` array in `walker.ts`:
```typescript
const SUPPORTED_TAGS = [
  "svg", "path", "g", "use", "circle", "ellipse", 
  "rect", "polyline", "polygon",
  "your-new-tag"  // Add here
];
```

2. Create walker function in `walkers` object:
```typescript
const walkers = {
  // ... existing walkers
  "your-new-tag": (args: WalkerArgs) => {
    const { tw, scene, groups } = args;
    const el = tw.currentNode as Element;
    
    // 1. Extract attributes
    const x = getNum(el, "x", 0);
    const y = getNum(el, "y", 0);
    
    // 2. Apply transforms
    const mat = getTransformMatrix(el, groups);
    
    // 3. Create Excalidraw element
    const element = {
      ...createExRect(), // or appropriate type
      ...presAttrs(el, groups),
      x, y,
      // ... other properties
    };
    
    // 4. Add to scene
    scene.elements.push(element);
    
    // 5. Continue traversal
    walk(args, tw.nextNode());
  }
};
```

3. Test with sample SVG containing your element

**Common utilities:**
```typescript
// Attribute helpers (attributes.ts)
getNum(el, attr, default)           // Get numeric attribute
get(el, attr, default)              // Get string attribute
has(el, attr)                       // Check attribute existence
presAttrsToElementValues(el)        // Extract presentation attributes
filterAttrsToElementValues(el)      // Extract position/dimension attrs
pointsAttrToPoints(el)              // Parse points attribute

// Transform helpers (transform.ts)
getTransformMatrix(el, groups)      // Get accumulated transform matrix
transformPoints(points, matrix)     // Apply transform to points array

// Element helpers (elements/ExcalidrawElement.ts)
createExElement()                   // Base element
createExRect()                      // Rectangle
createExEllipse()                   // Ellipse
createExLine()                      // Line
createExDraw()                      // Draw/path

// Utility helpers (utils.ts)
randomId()                          // Generate unique ID
randomInteger()                     // Random seed
dimensionsFromPoints(points)        // Calculate width/height
getWindingOrder(points)             // Clockwise/counterclockwise
```

### Build Output

**Generated files:**
- `dist/bundle.js` - UMD bundle (browser + Node.js)
  - Library name: `svg-to-excalidraw`
  - Can be used with `<script>` tag or `require()`
- `dist/esm-bundle.js` - ES Module bundle
  - For modern `import` statements
  - Used by `dev/index.html`

**Type definitions:**
- `svg-to-excalidraw.d.ts` - TypeScript declarations
- Exported types: `ConversionResult`, `convert` function

**Package.json main fields:**
```json
{
  "main": "dist/bundle.js",      // Default entry point
  "types": "svg-to-excalidraw.d.ts"  // Type definitions
}
```

### Testing Strategy

**Current state:** No automated tests (README says "TODO")

**Manual testing:**
1. Build project: `yarn build`
2. Open `dev/index.html` in browser
3. Upload test SVG files
4. Verify JSON output
5. Paste into Excalidraw to verify visual result

**Recommended test additions:**
- Unit tests for attribute parsing
- Unit tests for transform calculations
- Integration tests for element conversion
- Visual regression tests comparing SVG → Excalidraw output

### Common Issues & Solutions

**Issue: Transform not applied correctly**
- Check parent group transforms are accumulated
- Verify transform string parsing (SVG vs CSS format)
- Test with identity matrix first

**Issue: Colors not matching**
- Check opacity/alpha channel handling
- Verify chroma-js color parsing
- Test with hex, rgb, rgba, named colors

**Issue: Points offset incorrectly**
- Ensure first point is (0,0) relative
- Check coordinate system conversion
- Verify width/height calculation

**Issue: Element not appearing**
- Check if tag is in `SUPPORTED_TAGS`
- Verify walker function exists
- Check element is added to scene
- Ensure tree traversal continues

---

## Code Style & Conventions

### TypeScript
- Strict mode enabled
- Explicit types preferred
- Use `readonly` for immutable arrays
- Type imports from `types.ts`

### Naming
- camelCase for variables and functions
- PascalCase for types and classes
- UPPER_CASE for constants
- Descriptive names (avoid abbreviations except common ones)

### File Organization
- One main export per file
- Group related functionality
- Keep files focused and cohesive
- Use index.ts for re-exports

### Comments
- Document "why" not "what"
- Explain non-obvious logic
- Reference specs/standards when applicable
- Keep comments up-to-date

### Imports
- Node built-ins first
- External dependencies second
- Local modules last
- Use relative paths for local imports

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

**Quick checklist:**
- ✅ Follow existing code style
- ✅ Run `yarn test` before committing
- ✅ Use conventional commit messages
- ✅ Update documentation if needed
- ✅ Test manually with `dev/index.html`

**Commit message format:**
```
type(scope): subject

body

footer
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

---

## Quick Reference

### Build Commands
```bash
yarn build          # Production build
yarn build:watch    # Development watch mode
yarn clean          # Remove dist folder
```

### Quality Commands
```bash
yarn test           # All checks
yarn test:typecheck # TypeScript only
yarn test:code      # ESLint only
yarn test:other     # Prettier only
yarn lint:check     # Check linting
yarn lint:write     # Fix linting
yarn fix            # Fix all
```

### Key Files to Understand
1. `src/parser.ts` - Entry point and main logic
2. `src/walker.ts` - Element conversion handlers
3. `src/transform.ts` - Transform calculations
4. `src/attributes.ts` - Attribute mapping
5. `src/elements/ExcalidrawElement.ts` - Element factories

### Supported SVG Elements
- ✅ `<svg>` - Root container
- ✅ `<g>` - Groups
- ✅ `<use>` - Reusable definitions
- ✅ `<rect>` - Rectangles
- ✅ `<circle>` - Circles
- ✅ `<ellipse>` - Ellipses
- ✅ `<path>` - Paths
- ✅ `<polyline>` - Polylines
- ✅ `<polygon>` - Polygons
- ❌ `<line>` - Lines (unimplemented)
- ❌ `<text>` - Text (not supported)

---

## Resources

- [Excalidraw](https://excalidraw.com) - Target application
- [SVG Specification](https://www.w3.org/TR/SVG2/) - SVG reference
- [gl-matrix](https://glmatrix.net/) - Matrix math library
- [RoughJS](https://roughjs.com/) - Hand-drawn graphics
- [Excalidraw Discord](https://discord.gg/UexuTaE) - Community support

---

*This analysis was generated to help developers understand and contribute to the svg-to-excalidraw project.*
